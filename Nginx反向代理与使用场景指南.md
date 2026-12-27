# Nginx 反向代理与核心使用场景指南

本文档旨在梳理 Nginx 作为反向代理的核心配置方法，深度解析 `proxy_pass` 路径匹配的"斜杠"机制，并总结其在现代架构中的主要使用场景。

---

## 一、 Nginx 核心配置示例

假设当前环境拓扑如下：

* **Nginx 所在服务器（入口）**：IP 为 `192.168.1.10`，监听端口 `80`。
* **后端真实服务（出口）**：IP 为 `10.0.0.5`，运行在端口 `8080`。

### 1. 基础反向代理配置（不带斜杠）

```nginx
http {
    server {
        listen 80;
        server_name 192.168.1.10; # Nginx所在机器的IP

        # 匹配所有以 /api/ 开头的请求
        location /api/ {
            # 【情况 A】结尾不带斜杠：保留 /api/ 前缀
            proxy_pass http://10.0.0.5:8080;

            # 传递真实的客户端信息给后端
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        }
    }
}
```

* **用户请求**：`http://192.168.1.10/api/user/login`
* **后端实际收到**：`http://10.0.0.5:8080/api/user/login`
* **适用场景**：后端 Java 应用的 Controller 映射本身就带有 `/api` 前缀（如 `@RequestMapping("/api/user")`）。

### 2. 路径重写配置（带斜杠）

```nginx
http {
    server {
        listen 80;
        server_name 192.168.1.10;

        location /api/ {
            # 【情况 B】结尾带斜杠：剥离 /api/ 前缀
            proxy_pass http://10.0.0.5:8080/;

            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        }
    }
}
```

* **用户请求**：`http://192.168.1.10/api/user/login`
* **后端实际收到**：`http://10.0.0.5:8080/user/login` （注意：`api/` 被截断替换了）
* **适用场景**：后端应用没有 `/api` 前缀，Nginx 充当了网关，负责剥离前缀并路由。

### 3. 四层代理配置（非 HTTP 协议）

如果需要代理 MySQL (3306) 或 Redis (6379) 等非 HTTP 协议的请求，需在 `stream` 块中配置：

```nginx
stream {
    upstream mysql_backend {
        server 10.0.0.5:3306; # 后端数据库地址
    }

    server {
        listen 3306; # Nginx 监听的端口
        proxy_pass mysql_backend;
    }
}
```

---

## 二、 深度解析：proxy_pass 结尾的"斜杠"玄机

这是 Nginx 反向代理中最容易踩坑的细节。Nginx 会根据 `proxy_pass` 结尾是否带有 `/` 来决定如何拼接最终转发给后端的 URL。

| 配置方式 | location 匹配 | proxy_pass 配置 | 用户请求路径 | 后端实际接收路径 | 核心逻辑 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 不带斜杠 | `/api/` | `http://IP:Port` | `/api/login` | `/api/login` | **原样追加**：Nginx 将用户请求的完整路径直接拼接到后端地址后。 |
| 带斜杠 | `/api/` | `http://IP:Port/` | `/api/login` | `/login` | **截断替换**：Nginx 将 location 匹配到的部分（`/api/`）替换为 proxy_pass 结尾的 `/`。 |

**实战建议**：

在进行 Java 应用部署时，如果后端服务统一配置了 `server.servlet.context-path=/api`，那么 Nginx 的 `proxy_pass` 结尾**千万不要加斜杠**；如果后端服务没有配置上下文路径，而是直接暴露接口，通常需要在 `proxy_pass` 结尾**加上斜杠**来剥离 Nginx 层面的路由前缀。

---

## 三、 Nginx 的核心使用场景

除了上述的路径代理，Nginx 在现代架构中还有以下不可替代的作用：

### 1. 动静分离（提升并发性能）

Java 应用（如 Tomcat）处理静态资源（HTML/CSS/JS/图片）的效率远低于 Nginx。

* **做法**：将静态资源存放在 Nginx 所在的服务器上，在 `location` 中配置 `root` 或 `alias` 直接返回文件；只有动态请求（如 `/api/`）才通过 `proxy_pass` 转发给后端。
* **收益**：极大减轻后端应用服务器的 I/O 压力。

### 2. 负载均衡（高可用架构）

当单台后端服务器无法承受高并发时，Nginx 可以将请求分发到多台后端服务器上。

```nginx
upstream backend_servers {
    server 10.0.0.5:8080 weight=3; # 权重为3
    server 10.0.0.6:8080;          # 默认权重为1
    server 10.0.0.7:8080 backup;   # 备用节点，其他节点全挂了才启用
}
```

### 3. 统一网关与 SSL 卸载

* **HTTPS 终结**：只需在 Nginx 上配置 SSL 证书，Nginx 与客户端进行 HTTPS 加密通信，而 Nginx 与后端内网服务器之间使用 HTTP 明文通信。
* **收益**：避免了后端每台应用服务器都去配置和维护证书，同时节省了后端服务器进行加解密计算的 CPU 资源。

### 4. 灰度发布与 A/B 测试

通过 Nginx 的 `split_clients` 或基于请求头（如 Cookie、User-Agent）的判断，可以将特定比例或特定特征的流量转发到新版本的服务节点上，实现平滑上线。
