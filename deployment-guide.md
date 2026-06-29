# RuoYi-Cloud Minikube 部署指南

> **服务器规格**: 4核8G 120GB | **操作系统**: Rocky Linux 9.4 64bit | **部署方式**: Minikube 单节点集群

## 目录

1. [架构概览](#1-架构概览)
2. [密码凭证清单](#2-密码凭证清单)
3. [系统初始化与安全加固](#3-系统初始化与安全加固)
4. [安装 Docker 与 Minikube](#4-安装-docker-与-minikube)
5. [构建项目与镜像](#5-构建项目与镜像)
6. [Kubernetes 资源部署](#6-kubernetes-资源部署)
7. [初始化数据与验证部署](#7-初始化数据与验证部署)
8. [安全加固(应用层)](#8-安全加固应用层)
9. [操作手册](#9-操作手册)
10. [备份与恢复](#10-备份与恢复)
11. [常见问题排查](#11-常见问题排查)

---

## 1. 架构概览

```
用户 → Ingress(:443 HTTPS) ─→ Nginx(:80) 前端静态资源 (/)
                            ─→ Gateway(:8080) API 网关 (/prod-api/*)
                                    → Auth / System / Gen / Job / File
                                         ↕
                      Nacos(注册/配置中心) ←→ MySQL(ry-cloud / ry-config)
                                         ←→ Redis(缓存)

* HTTP :80 自动 301 重定向到 HTTPS :443
* TLS 终结在 Ingress Controller，内部服务间 HTTP 通信
```

### 服务端口映射

| 服务 | K8s Service名 | 内部端口 | 外部访问 | 说明 |
|------|---------------|---------|---------|------|
| Ingress | - | - | **:443 HTTPS** | TLS 终结入口 |
| Nginx前端 | ruoyi-nginx | 80 | 仅内部 | 前端静态资源 |
| Gateway网关 | ruoyi-gateway | 8080 | 仅内部 | API网关 |
| Auth认证 | ruoyi-auth | 9200 | 仅内部 | 认证服务 |
| System系统 | ruoyi-system | 9201 | 仅内部 | 系统模块 |
| Gen代码生成 | ruoyi-gen | 9202 | 仅内部 | 代码生成 |
| Job定时任务 | ruoyi-job | 9203 | 仅内部 | 定时任务 |
| File文件 | ruoyi-file | 9300 | 仅内部 | 文件服务 |
| Monitor监控 | ruoyi-monitor | 9100 | 仅内部 | 服务监控 |
| Nacos | ruoyi-nacos | 8848 | 仅内部 | 注册/配置中心 |
| MySQL | ruoyi-mysql | 3306 | 仅内部 | 数据库 |
| Redis | ruoyi-redis | 6379 | 仅内部 | 缓存 |

> **安全原则**: 仅暴露 HTTPS 443 端口，所有内部服务（MySQL、Redis、Nacos、Gateway 等）**禁止暴露到公网**。

---

## 2. 密码凭证清单

> **⚠️ 所有密码均为高强度随机密码（16-24位，含大小写+数字+特殊字符），部署完成后请立即修改！**
> 密码已 Base64 编码存入 K8s Secret，下方表格列出明文供初始记录。

| 用途 | 用户名 | 初始密码 | K8s Secret引用 |
|------|--------|----------|----------------|
| MySQL root | root | `k8sRy@2026#Mx9pL` | mysql-secret |
| MySQL 应用 | ruoyi_app | `k8sRyApp@2026#nQ7` | mysql-secret |
| Redis | - | `k8sRyRedis@2026#vT4` | redis-secret |
| Nacos管理员 | nacos | `k8sRyNacos@2026#bH8` | nacos-secret |
| Spring Boot Admin | ruoyi_admin | `k8sRySba@2026#wK5jN` | monitor-secret |
| MinIO管理员 | ruoyi_minio | `k8sRyMinio@2026#zD6rP` | minio-secret |
| Druid监控 | ruoyi_druid | `k8sRyDruid@2026#yC3` | Nacos配置 |
| 系统管理员(Web) | admin | `Ry@admin#2026!` | 数据库BCrypt存储 |
| 测试用户(Web) | ry | `Ry@user#2026!` | 数据库BCrypt存储 |
| Nacos JWT签名 | - | `RyNacos2026SecretKeyForJWTAuthSigningMustBeLongEnough256Bits` | nacos-secret |

> **重要**: 请将此表格妥善保存，部署完成后建议通过各管理界面修改初始密码。

---

## 3. 系统初始化与安全加固

以 root 用户 SSH 登录服务器后执行以下步骤：

### 3.1 系统更新

```bash
dnf update -y
dnf install -y epel-release
dnf update -y
```

### 3.2 配置防火墙（仅开放必要端口）

```bash
systemctl enable firewalld --now
firewall-cmd --permanent --add-service=http
firewall-cmd --permanent --add-service=https
firewall-cmd --permanent --add-port=22/tcp
firewall-cmd --permanent --remove-service=dhcpv6-client
firewall-cmd --permanent --remove-service=cockpit
firewall-cmd --reload
firewall-cmd --list-all
```

> **绝对不要**开放 3306、6379、8848、9200-9300 等内部端口！

### 3.3 安装配置 fail2ban（防暴力破解）

```bash
dnf install -y fail2ban
cat > /etc/fail2ban/jail.local << 'EOF'
[DEFAULT]
bantime  = 3600
findtime = 600
maxretry = 3
banaction = firewallcmd-rich

[sshd]
enabled  = true
port     = ssh
filter   = sshd
logpath  = /var/log/secure
maxretry = 3
bantime  = 86400
EOF
systemctl enable fail2ban --now
```

### 3.4 SSH 安全加固

```bash
cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
cat >> /etc/ssh/sshd_config << 'EOF'

# === 安全加固 ===
PermitRootLogin no
PasswordAuthentication no
PermitEmptyPasswords no
MaxAuthTries 3
ClientAliveInterval 300
ClientAliveCountMax 2
X11Forwarding no
EOF
systemctl restart sshd
```

> **⚠️ 执行此步前，请确保已配置好 SSH 密钥登录！否则会锁死无法登录！**
> 配置密钥方法（在本地电脑执行）：`ssh-copy-id user@your-server-ip`

### 3.5 内核参数优化

```bash
cat > /etc/sysctl.d/99-ruoyi.conf << 'EOF'
net.core.somaxconn = 32768
net.ipv4.tcp_max_syn_backlog = 16384
net.ipv4.tcp_fin_timeout = 15
net.ipv4.tcp_tw_reuse = 1
net.ipv4.ip_local_port_range = 10000 65535
fs.file-max = 1048576
vm.swappiness = 10
EOF
sysctl --system
```

### 3.6 创建部署用户

```bash
useradd -m -s /bin/bash ruoyi
echo "ruoyi ALL=(ALL) NOPASSWD: ALL" > /etc/sudoers.d/ruoyi
# 配置 SSH 密钥（从本地电脑执行）
# ssh-copy-id ruoyi@your-server-ip
```

**后续步骤请切换到 ruoyi 用户执行**：`su - ruoyi`

---

## 4. 安装 Docker 与 Minikube

### 4.1 安装 Docker

```bash
sudo dnf config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
sudo dnf install -y docker-ce docker-ce-cli containerd.io
sudo mkdir -p /etc/docker
sudo tee /etc/docker/daemon.json << 'EOF'
{
  "registry-mirrors": [
    "https://mirror.ccs.tencentyun.com",
    "https://docker.m.daocloud.io"
  ],
  "log-driver": "json-file",
  "log-opts": {"max-size": "50m", "max-file": "3"},
  "live-restore": true
}
EOF
sudo systemctl enable docker --now
sudo usermod -aG docker $USER
newgrp docker
```

### 4.2 安装 kubectl

```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x kubectl
sudo mv kubectl /usr/local/bin/
kubectl version --client
```

### 4.3 安装 Minikube

```bash
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
chmod +x minikube-linux-amd64
sudo mv minikube-linux-amd64 /usr/local/bin/minikube
```

### 4.4 启动 Minikube 集群

```bash
minikube start --driver=docker \
  --cpus=4 --memory=6144 --disk-size=80g \
  --registry-mirror=https://mirror.ccs.tencentyun.com \
  --image-mirror-country=cn

minikube status
kubectl get nodes
```

> Minikube 分配 6GB 内存给集群，剩余 2GB 留给宿主机操作系统。

### 4.5 启用 Ingress 和 Metrics

```bash
minikube addons enable ingress
minikube addons enable metrics-server
```

---

## 5. 构建项目与镜像

### 5.1 安装 JDK 8 和 Maven

```bash
sudo dnf install -y java-1.8.0-openjdk-devel
curl -LO https://dlcdn.apache.org/maven/maven-3/3.9.9/binaries/apache-maven-3.9.9-bin.tar.gz
sudo tar -xzf apache-maven-3.9.9-bin.tar.gz -C /opt
cat >> ~/.bashrc << 'EOF'
export JAVA_HOME=/usr/lib/jvm/java-1.8.0-openjdk
export M2_HOME=/opt/apache-maven-3.9.9
export PATH=$M2_HOME/bin:$PATH
EOF
source ~/.bashrc
mvn -version && java -version
```

### 5.2 构建 Java 后端

```bash
cd ~/RuoYi-Cloud
mvn clean package -DskipTests -pl ruoyi-gateway,ruoyi-auth,ruoyi-modules/ruoyi-system,ruoyi-modules/ruoyi-gen,ruoyi-modules/ruoyi-job,ruoyi-modules/ruoyi-file,ruoyi-visual/ruoyi-monitor -am
```

### 5.3 构建前端

```bash
# 安装 Node.js 16
curl -fsSL https://rpm.nodesource.com/setup_16.x | sudo bash -
sudo dnf install -y nodejs
cd ~/RuoYi-Cloud/ruoyi-ui
npm install --registry=https://registry.npmmirror.com
npm run build:prod
```

### 5.4 构建 Docker 镜像

```bash
cd ~/RuoYi-Cloud

# --- 后端服务镜像 ---
# Gateway
mkdir -p /tmp/build/gateway
cp ruoyi-gateway/target/ruoyi-gateway.jar /tmp/build/gateway/
cat > /tmp/build/gateway/Dockerfile << 'EOF'
FROM openjdk:8-jre-slim
RUN groupadd -r ruoyi && useradd -r -g ruoyi ruoyi
WORKDIR /app
COPY *.jar app.jar
RUN chown -R ruoyi:ruoyi /app
USER ruoyi
EXPOSE 8080
ENTRYPOINT ["java","-Xmx256m","-Xms128m","-jar","/app/app.jar"]
EOF
docker build -t ruoyi-gateway:1.0 /tmp/build/gateway

# Auth
mkdir -p /tmp/build/auth && cp ruoyi-auth/target/ruoyi-auth.jar /tmp/build/auth/
sed 's/8080/9200/' /tmp/build/gateway/Dockerfile > /tmp/build/auth/Dockerfile
docker build -t ruoyi-auth:1.0 /tmp/build/auth

# System
mkdir -p /tmp/build/system && cp ruoyi-modules/ruoyi-system/target/ruoyi-modules-system.jar /tmp/build/system/
sed 's/8080/9201/' /tmp/build/gateway/Dockerfile > /tmp/build/system/Dockerfile
docker build -t ruoyi-system:1.0 /tmp/build/system

# Gen
mkdir -p /tmp/build/gen && cp ruoyi-modules/ruoyi-gen/target/ruoyi-modules-gen.jar /tmp/build/gen/
sed 's/8080/9202/' /tmp/build/gateway/Dockerfile > /tmp/build/gen/Dockerfile
docker build -t ruoyi-gen:1.0 /tmp/build/gen

# Job
mkdir -p /tmp/build/job && cp ruoyi-modules/ruoyi-job/target/ruoyi-modules-job.jar /tmp/build/job/
sed 's/8080/9203/' /tmp/build/gateway/Dockerfile > /tmp/build/job/Dockerfile
docker build -t ruoyi-job:1.0 /tmp/build/job

# File
mkdir -p /tmp/build/file && cp ruoyi-modules/ruoyi-file/target/ruoyi-modules-file.jar /tmp/build/file/
sed 's/8080/9300/' /tmp/build/gateway/Dockerfile > /tmp/build/file/Dockerfile
docker build -t ruoyi-file:1.0 /tmp/build/file

# Monitor
mkdir -p /tmp/build/monitor && cp ruoyi-visual/ruoyi-monitor/target/ruoyi-visual-monitor.jar /tmp/build/monitor/
sed 's/8080/9100/' /tmp/build/gateway/Dockerfile > /tmp/build/monitor/Dockerfile
docker build -t ruoyi-monitor:1.0 /tmp/build/monitor

# --- 前端镜像 ---
mkdir -p /tmp/build/nginx
cp -r ruoyi-ui/dist /tmp/build/nginx/
cat > /tmp/build/nginx/Dockerfile << 'EOF'
FROM nginx:stable-alpine
COPY dist/ /usr/share/nginx/html/
RUN chown -R nginx:nginx /usr/share/nginx/html
EXPOSE 80
EOF
docker build -t ruoyi-nginx:1.0 /tmp/build/nginx
```

### 5.5 加载镜像到 Minikube

```bash
for img in ruoyi-gateway ruoyi-auth ruoyi-system ruoyi-gen ruoyi-job ruoyi-file ruoyi-monitor ruoyi-nginx; do
  minikube image load ${img}:1.0
done
minikube image ls | grep ruoyi
```

---

## 6. Kubernetes 资源部署

> 所有 K8s 清单文件位于 `deployment/k8s/` 目录，按顺序执行。

### 6.1 创建命名空间和 Secret

```bash
kubectl apply -f deployment/k8s/00-namespace.yaml
kubectl apply -f deployment/k8s/01-secrets.yaml
```

### 6.2 部署中间件（MySQL + Redis + Nacos）

```bash
kubectl apply -f deployment/k8s/02-mysql.yaml
kubectl apply -f deployment/k8s/03-redis.yaml

# 等待 MySQL 就绪
kubectl wait --for=condition=ready pod -l app=ruoyi-mysql -n ruoyi --timeout=180s

kubectl apply -f deployment/k8s/04-nacos.yaml
kubectl wait --for=condition=ready pod -l app=ruoyi-nacos -n ruoyi --timeout=180s
```

### 6.3 初始化数据库

```bash
MYSQL_POD=$(kubectl get pod -l app=ruoyi-mysql -n ruoyi -o jsonpath='{.items[0].metadata.name}')

# 创建 ry-cloud 数据库并导入业务表
kubectl exec -n ruoyi $MYSQL_POD -- \
  mysql -uroot -p'k8sRy@2026#Mx9pL' \
  -e "CREATE DATABASE IF NOT EXISTS \`ry-cloud\` DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"

kubectl cp sql/ry_20260417.sql ruoyi/$MYSQL_POD:/tmp/ry-cloud.sql
kubectl cp sql/quartz.sql ruoyi/$MYSQL_POD:/tmp/quartz.sql
kubectl exec -n ruoyi $MYSQL_POD -- bash -c "
  mysql -uroot -p'k8sRy@2026#Mx9pL' \`ry-cloud\` < /tmp/ry-cloud.sql
  mysql -uroot -p'k8sRy@2026#Mx9pL' \`ry-cloud\` < /tmp/quartz.sql
"

# ry-config 数据库由 Nacos 首次启动时自动初始化表结构
```

### 6.4 更新管理员密码（BCrypt）

```bash
# 方式一：使用 Spring Boot 生成 BCrypt 哈希（推荐）
# 在任意有 Spring Security 的项目中执行：
cat > /tmp/GenHash.java << 'JEOF'
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
public class GenHash {
    public static void main(String[] args) {
        BCryptPasswordEncoder e = new BCryptPasswordEncoder();
        System.out.println(e.encode("Ry@admin#2026!"));
    }
}
JEOF
# 编译运行后将输出的哈希值替换下方 SQL

# 方式二：登录后修改（简单方式）
# 先用默认密码 admin123 登录系统，然后在「个人中心」修改密码
# 系统会自动生成新的 BCrypt 哈希并存储
```

### 6.5 发布 Nacos 配置（K8s 适配）

> 部署脚本 `deploy.sh` 会自动通过 Nacos Open API 发布 K8s 适配配置。
> 手动操作时，通过 port-forward 访问 Nacos API 发布：

```bash
# 通过 port-forward 访问 Nacos
kubectl port-forward -n ruoyi svc/ruoyi-nacos 18848:8848 &
sleep 5

# 登录获取 Token
TOKEN=$(curl -s -X POST 'http://localhost:18848/nacos/v1/auth/login' \
  -d 'username=nacos&password=k8sRyNacos@2026%23bH8' | python3 -c "import sys,json; print(json.load(sys.stdin)['accessToken'])")

# 发布各模块配置（以系统模块为例）
curl -X POST 'http://localhost:18848/nacos/v1/cs/configs' \
  -d "dataId=ruoyi-system-dev.yml&group=DEFAULT_GROUP&type=yaml&accessToken=$TOKEN" \
  -d 'content=<K8s适配后的YAML内容>'

# 所有配置已内置在 deploy.sh 的 publish_nacos_configs 函数中
# 核心变更：localhost → K8s Service名（ruoyi-mysql/ruoyi-redis）
#         添加 Redis 密码、MySQL 安全密码
#         禁用 Swagger/Druid 监控页面

kill %1  # 关闭 port-forward
```

### 6.6 部署应用服务

```bash
kubectl apply -f deployment/k8s/05-gateway.yaml
kubectl apply -f deployment/k8s/06-auth.yaml
kubectl apply -f deployment/k8s/07-system.yaml
kubectl apply -f deployment/k8s/08-gen.yaml
kubectl apply -f deployment/k8s/09-job.yaml
kubectl apply -f deployment/k8s/10-file.yaml
kubectl apply -f deployment/k8s/11-monitor.yaml
kubectl apply -f deployment/k8s/12-nginx.yaml
```

### 6.7 配置 TLS 证书 + Ingress 入口 (HTTPS 443)

> 所有外部流量均通过 HTTPS 443 进入，由 Ingress Controller 做 TLS 终结，
> 内部服务间仍使用 HTTP 通信，保证端到端加密的同时降低内部复杂度。

#### 方式一：自签证书（测试/内网）

```bash
# 生成自签名证书（有效期 365 天）
openssl req -x509 -nodes -days 365 \
  -newkey rsa:2048 \
  -keyout /tmp/tls.key -out /tmp/tls.crt \
  -subj "/CN=ruoyi.example.com/O=RuoYi" \
  -addext "subjectAltName=DNS:ruoyi.example.com"

# 创建 K8s TLS Secret
kubectl create secret tls ruoyi-tls \
  --cert=/tmp/tls.crt --key=/tmp/tls.key -n ruoyi
```

#### 方式二：Let’s Encrypt 自动证书（推荐，需域名）

```bash
# 安装 cert-manager
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.15.0/cert-manager.yaml
kubectl wait --for=condition=ready pod -l app=cert-manager -n cert-manager --timeout=120s

# 创建 ClusterIssuer
cat <<EOF | kubectl apply -f -
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: your-email@example.com
    privateKeySecretRef:
      name: letsencrypt-prod-key
    solvers:
      - http01:
          ingress:
            class: nginx
EOF

# 在 13-ingress.yaml 中取消 cert-manager 注解的注释
```

#### 方式三：商业证书

```bash
# 将购买的证书文件导入
kubectl create secret tls ruoyi-tls \
  --cert=your_domain.crt --key=your_domain.key -n ruoyi
```

#### 应用 Ingress

```bash
# 替换域名
sed -i 's/ruoyi.example.com/YOUR_DOMAIN/g' deployment/k8s/13-ingress.yaml
kubectl apply -f deployment/k8s/13-ingress.yaml
```

> **架构说明**：Ingress 直接路由 `/prod-api/*` 到 Gateway（含 URL 重写去除前缀），
> `/` 路由到 Nginx 前端，无需经过 Nginx 二次代理。

### 6.8 DNS 解析配置

```bash
# 获取 Minikube IP
MINIKUBE_IP=$(minikube ip)
echo "Minikube IP: $MINIKUBE_IP"

# 方式一：配置域名 A 记录指向云服务器公网 IP（推荐）
# 方式二：测试环境修改 hosts
# echo "$MINIKUBE_IP ruoyi.example.com" | sudo tee -a /etc/hosts
```

> 如果使用公网IP直接访问（无域名），需配置 Minikube NodePort 方式暴露服务，见操作手册。

### 6.9 验证部署

```bash
kubectl get pods -n ruoyi -o wide
kubectl get svc -n ruoyi
kubectl get ingress -n ruoyi

# 检查所有 Pod 日志是否正常
for pod in $(kubectl get pods -n ruoyi -o jsonpath='{.items[*].metadata.name}'); do
  echo "=== $pod ==="
  kubectl logs -n ruoyi $pod --tail=5
done
```

---

## 7. 初始化数据与验证部署

### 7.1 Nacos 配置验证

```bash
# 访问 Nacos 控制台（通过端口转发）
kubectl port-forward -n ruoyi svc/ruoyi-nacos 8848:8848 &
# 浏览器打开 http://localhost:8848/nacos
# 用户名: nacos  密码: k8sRyNacos@2026#bH8
# 确认以下配置已加载：
#   application-dev.yml, ruoyi-gateway-dev.yml, ruoyi-auth-dev.yml,
#   ruoyi-system-dev.yml, ruoyi-gen-dev.yml, ruoyi-job-dev.yml,
#   ruoyi-file-dev.yml, ruoyi-monitor-dev.yml
```

### 7.2 服务注册验证

```bash
# 检查所有服务是否注册到 Nacos
curl -s "http://$(minikube ip):30848/nacos/v1/ns/service/list?pageNo=1&pageSize=20" | python3 -m json.tool
```

### 7.3 前端访问验证

浏览器打开 `https://你的域名`：
- 使用管理员账号 `admin` / `Ry@admin#2026!` 登录
- 确认浏览器地址栏显示 🔒 锁标志（HTTPS 生效）
- 验证系统管理、监控等功能正常
- 打开浏览器 DevTools → Network，确认 API 请求均为 `https://` 协议

---

## 8. 安全加固(应用层)

### 8.1 禁用 Swagger/API文档（生产环境）

在 Nacos 配置中心修改各模块配置，添加：

```yaml
# ruoyi-system-dev.yml / ruoyi-gen-dev.yml / ruoyi-job-dev.yml
springdoc:
  api-docs:
    enabled: false
```

```yaml
# ruoyi-gateway-dev.yml
springdoc:
  swagger-ui:
    enabled: false
  api-docs:
    enabled: false
```

### 8.2 限制 Actuator 端点

在 Nacos 的 `application-dev.yml` 中修改：

```yaml
management:
  endpoints:
    web:
      exposure:
        include: 'health,info'  # 仅暴露 health 和 info
```

### 8.3 Nacos 安全配置

确认 `nacos-config-k8s.sql` 中已启用：
- `nacos.core.auth.enabled=true`
- `nacos.core.auth.server.identity.key/value` 已设置
- JWT Token Secret 已替换为高强度密钥

### 8.4 HTTPS 与安全头（已由 Ingress 统一配置）

以下安全头已在 `13-ingress.yaml` 中统一配置，无需在 Nginx 重复设置：
- `Strict-Transport-Security: max-age=31536000; includeSubDomains; preload`（HSTS）
- `X-Frame-Options: SAMEORIGIN`
- `X-Content-Type-Options: nosniff`
- `X-XSS-Protection: 1; mode=block`
- `Referrer-Policy: strict-origin-when-cross-origin`
- `Permissions-Policy: camera=(), microphone=(), geolocation=()`

> HTTP 请求会被 Ingress 301 永久重定向到 HTTPS（`force-ssl-redirect: true`）

### 8.5 关闭 Druid 监控页面

在 Nacos 的 `ruoyi-system-dev.yml` 中设置：

```yaml
spring:
  datasource:
    druid:
      stat-view-servlet:
        enabled: false
```

---

## 9. 操作手册

### 9.1 日常运维命令

```bash
# 查看所有 Pod 状态
kubectl get pods -n ruoyi -o wide

# 查看 Pod 日志
kubectl logs -f -n ruoyi deployment/ruoyi-gateway
kubectl logs -f -n ruoyi statefulset/ruoyi-mysql

# 查看资源使用情况
kubectl top pods -n ruoyi
kubectl top nodes

# 重启某个服务
kubectl rollout restart deployment/ruoyi-gateway -n ruoyi

# 滚动更新（更新镜像后）
kubectl set image deployment/ruoyi-gateway gateway=ruoyi-gateway:1.1 -n ruoyi
```

### 9.2 扩缩容

```bash
# 扩容网关到 2 副本
kubectl scale deployment/ruoyi-gateway --replicas=2 -n ruoyi

# 扩容系统模块
kubectl scale deployment/ruoyi-system --replicas=2 -n ruoyi

# 注意：MySQL、Redis、Nacos 为 StatefulSet，不建议直接扩容
```

### 9.3 Minikube 管理

```bash
minikube status          # 查看状态
minikube stop            # 停止集群
minikube start           # 启动集群
minikube dashboard       # 打开 Web 控制台
minikube ssh             # 进入 Minikube 虚拟机
minikube ip              # 获取集群 IP
```

### 9.4 查看 NodePort 端口（无域名时使用）

```bash
# 获取 Ingress Controller 的 NodePort
kubectl get svc -n ingress-nginx

# 通过 云服务器IP:NodePort 访问
# 例：http://YOUR_SERVER_IP:30080
```

### 9.5 更新部署流程

```bash
# 1. 重新构建 Jar
cd ~/RuoYi-Cloud && mvn clean package -DskipTests

# 2. 重新构建镜像（以 gateway 为例）
cp ruoyi-gateway/target/ruoyi-gateway.jar /tmp/build/gateway/
docker build -t ruoyi-gateway:1.1 /tmp/build/gateway
minikube image load ruoyi-gateway:1.1

# 3. 滚动更新
kubectl set image deployment/ruoyi-gateway gateway=ruoyi-gateway:1.1 -n ruoyi
kubectl rollout status deployment/ruoyi-gateway -n ruoyi
```

### 9.6 定期安全维护

| 任务 | 频率 | 命令 |
|------|------|------|
| 系统安全更新 | 每周 | `sudo dnf update --security -y` |
| 检查 fail2ban | 每日 | `sudo fail2ban-client status sshd` |
| 检查 Pod 状态 | 每日 | `kubectl get pods -n ruoyi` |
| 清理旧镜像 | 每月 | `docker image prune -af --filter "until=720h"` |
| MySQL 备份 | 每日 | 见备份章节 |
| 检查异常登录 | 每周 | `sudo last \| head -20` |
| 更新 K8s 证书 | 每年 | `minikube stop && minikube start` |

---

## 10. 备份与恢复

### 10.1 MySQL 自动备份

```bash
# 创建备份脚本
cat > ~/backup-mysql.sh << 'SCRIPT'
#!/bin/bash
BACKUP_DIR=~/backups/mysql
DATE=$(date +%Y%m%d_%H%M%S)
mkdir -p $BACKUP_DIR

MYSQL_POD=$(kubectl get pod -l app=ruoyi-mysql -n ruoyi -o jsonpath='{.items[0].metadata.name}')

kubectl exec -n ruoyi $MYSQL_POD -- mysqldump -uroot -p'k8sRy@2026#Mx9pL' --single-transaction --routines --triggers ry-cloud | gzip > $BACKUP_DIR/ry-cloud_$DATE.sql.gz
kubectl exec -n ruoyi $MYSQL_POD -- mysqldump -uroot -p'k8sRy@2026#Mx9pL' --single-transaction --routines --triggers ry-config | gzip > $BACKUP_DIR/ry-config_$DATE.sql.gz

# 保留最近 30 天的备份
find $BACKUP_DIR -name "*.sql.gz" -mtime +30 -delete
echo "Backup completed: $DATE"
SCRIPT
chmod +x ~/backup-mysql.sh

# 设置每天凌晨 3 点自动备份
crontab -e
# 添加：0 3 * * * /home/ruoyi/backup-mysql.sh >> /home/ruoyi/backups/backup.log 2>&1
```

### 10.2 数据恢复

```bash
# 恢复 ry-cloud 数据库
MYSQL_POD=$(kubectl get pod -l app=ruoyi-mysql -n ruoyi -o jsonpath='{.items[0].metadata.name}')
gunzip < ~/backups/mysql/ry-cloud_XXXXXXXX.sql.gz | kubectl exec -i -n ruoyi $MYSQL_POD -- mysql -uroot -p'k8sRy@2026#Mx9pL' ry-cloud
```

### 10.3 Redis 持久化

Redis 已配置 AOF 持久化，数据存储在 PVC 中。备份命令：

```bash
REDIS_POD=$(kubectl get pod -l app=ruoyi-redis -n ruoyi -o jsonpath='{.items[0].metadata.name}')
kubectl exec -n ruoyi $REDIS_POD -- redis-cli -a 'k8sRyRedis@2026#vT4' BGSAVE
kubectl cp ruoyi/${REDIS_POD}:/data/dump.rdb ~/backups/redis/dump_$(date +%Y%m%d).rdb
```

---

## 11. 常见问题排查

### 问题1：Pod 一直处于 Pending/CrashLoopBackOff

```bash
# 查看 Pod 事件
kubectl describe pod <pod-name> -n ruoyi
# 查看 Pod 日志
kubectl logs <pod-name> -n ruoyi --previous
# 常见原因：镜像拉取失败、内存不足(OOMKilled)、配置错误
```

### 问题2：Nacos 无法连接 MySQL

```bash
# 检查 MySQL Service 是否正常
kubectl get svc ruoyi-mysql -n ruoyi
# 检查 MySQL Pod 日志
kubectl logs statefulset/ruoyi-mysql -n ruoyi
# 测试从 Nacos Pod 连接 MySQL
kubectl exec -n ruoyi $(kubectl get pod -l app=ruoyi-nacos -o jsonpath='{.items[0].metadata.name}' -n ruoyi) -- curl -s ruoyi-mysql:3306
```

### 问题3：服务未注册到 Nacos

```bash
# 检查 Nacos 是否正常运行
kubectl logs statefulset/ruoyi-nacos -n ruoyi --tail=50
# 检查服务 Pod 日志中 Nacos 连接信息
kubectl logs deployment/ruoyi-gateway -n ruoyi | grep -i nacos
```

### 问题4：Ingress 无法访问

```bash
# 检查 Ingress Controller 状态
kubectl get pods -n ingress-nginx
# 检查 Ingress 规则
kubectl describe ingress ruoyi-ingress -n ruoyi
# 检查 Minikube Ingress 插件
minikube addons list | grep ingress
```

### 问题5：Minikube 内存不足

```bash
# 停止并重新分配内存
minikube stop
minikube start --memory=6144 --cpus=4
# 或减少非核心服务副本数
kubectl scale deployment/ruoyi-gen --replicas=0 -n ruoyi   # 临时关闭代码生成
kubectl scale deployment/ruoyi-monitor --replicas=0 -n ruoyi # 临时关闭监控
```

### 问题6：Minikube 重启后服务异常

```bash
# Minikube 重启后等待所有 Pod 自动恢复
minikube start
sleep 60
kubectl get pods -n ruoyi
# 如有异常，按依赖顺序重启：MySQL → Redis → Nacos → 应用服务
kubectl rollout restart statefulset/ruoyi-mysql -n ruoyi
kubectl rollout restart statefulset/ruoyi-redis -n ruoyi
sleep 30
kubectl rollout restart statefulset/ruoyi-nacos -n ruoyi
sleep 30
kubectl rollout restart deployment -n ruoyi
```
