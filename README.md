# Docker-CIS 安全部署方案

## Nginx 安全部署方案

基于 CIS Docker Benchmark、CIS Nginx Benchmark 和 PCI DSS v4.0 标准的 Nginx 安全容器化部署方案。

### 项目概述

本项目提供一套**生产级**的 Nginx Docker 安全部署方案，目标是：

- ✅ 通过 **CIS Docker Benchmark v1.6.0** 安全检查（覆盖 70+ 检查项）
- ✅ 符合 **CIS Nginx Benchmark v2.0.1** 安全配置（覆盖率 94%）
- ✅ 满足 **PCI DSS v4.0** 合规要求
- ✅ 集成 **ModSecurity WAF**（OWASP CRS 规则集）
- ✅ 实施 **纵深防御**：Seccomp + AppArmor + Capabilities 限制 + 非 root 运行
- ✅ 提供完整的**审计日志**和**监控**方案
- ✅ 支持 **Docker Secrets** 安全管理 SSL 证书和密钥

**核心安全特性**：

|安全层面|实现方式|效果|
|---|---|---|
|内核级防护|Seccomp + AppArmor|系统调用白名单 + 强制访问控制|
|容器级防护|非 root + 只读文件系统 + Capabilities 限制|最小权限原则|
|应用级防护|ModSecurity WAF + 安全头 + TLS 1.2/1.3|Web 应用防火墙 + 传输加密|
|运维级防护|审计日志 + Docker Secrets + 健康检查|安全运维|

### 目录结构

```
.github/
└── workflows/
    ├── docker-build-push-nginx.yml    # GitHub Actions 构建并发布到 Docker Hub
    ├── image-scan.yml                 # 已发布的 Docker Hub 镜像做 Trivy 漏洞扫描
    ├── cleanup-cache.yml              # 清理 Actions 缓存
    └── static-checks.yml              # 静态检查
	
nginx/
├── Dockerfile                         # 多阶段构建（源码编译 Nginx + ModSecurity）
├── docker-compose.yml                 # 本地构建用 Compose
├── docker-compose.hub.yml             # 拉取 Docker Hub 预构建镜像
├── docker-compose.ghcr.yml            # hub.yml 兼容别名（历史文件名）
├── docker-entrypoint.sh               # 入口：种子初始化 / CRS 补齐 / 权限 / nginx -t
├── site.sh                            # 站点自动化（acme.sh / DNS / WordPress）
├── README.md / DOCKER-USAGE.md
├── conf/                              # 构建时 COPY；也可 bind-mount（缺 rules 时 entrypoint 补齐）
├── conf.d/ ssl/ logs/ wwwroot/        # 宿主机挂载占位目录
├── security/                          # Seccomp / AppArmor / CIS / PCI / Secrets
├── deploy/                            # 可独立分发的部署包
└──  tests/validate.sh                 # 安全验证
```

## PHP-FPM 安全部署方案

基于 CIS Docker Benchmark 标准的 PHP-FPM 安全容器化部署方案。

### 项目概述

本项目提供一套**生产级**的 PHP-FPM Docker 安全部署方案，目标是：

- ✅ 通过 **CIS Docker Benchmark** 安全检查
- ✅ 源码编译 PHP-FPM，灵活控制扩展和编译选项
- ✅ 实施 **纵深防御**：Capabilities 限制 + 非 root 运行 + 只读文件系统
- ✅ 支持多种 PECL 扩展（Redis、Memcached、ImageMagick、MongoDB、Swoole）
- ✅ 生产环境优化配置（OPcache JIT、安全 php.ini）
- ✅ 与 Nginx 容器无缝集成

**核心安全特性**：

|安全层面|实现方式|效果|
|---|---|---|
|容器级防护|非 root + 只读文件系统 + Capabilities 限制|最小权限原则|
|应用级防护|disable_functions + expose_php=Off + 安全 php.ini|减少攻击面|
|运维级防护|健康检查 + 日志收集 + 资源限制|安全运维|

### 目录结构

```
.github/
└── workflows/
    └── docker-build-push-php.yml      # GitHub Actions 构建并发布到 Docker Hub

php/
├── Dockerfile                         # 多阶段 Docker 构建（源码编译 PHP-FPM）
├── docker-compose.yml                 # Docker Compose - 本地构建用
├── docker-compose.ghcr.yml            # Docker Compose - 拉取 Docker Hub 预构建镜像用
├── docker-entrypoint.sh               # 容器入口脚本（权限检查）
├── .dockerignore                      # 构建上下文排除规则
├── README.md                          # 📖 编译构建教程（本文件）
├── DOCKER-USAGE.md                    # 📖 Docker 使用教程（可独立发布）
│
├── conf/                              # PHP 配置文件（内置，构建时 COPY 到镜像）
│   ├── php.ini                        # PHP 主配置文件（生产优化）
│   ├── php-fpm.conf                   # PHP-FPM 主配置文件
│   └── www.conf                       # PHP-FPM 进程池配置
│
├── deploy/                            # 部署包（可发布到其他仓库供用户使用）
│   ├── README.md                      # Docker 使用教程
│   ├── DOCKER-USAGE.md                # Docker 使用详细教程
│   └── docker-compose.yml             # 用户部署用 Compose 文件
│
└── tests/
    ├── validate.sh                    # 自动化安全验证脚本
    └── README.md                      # 📖 测试说明
```
