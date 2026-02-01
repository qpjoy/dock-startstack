# DevOps Integrated Stack (Ops-Stack)

这是一个为个人或小团队（1-10人）设计的轻量级、集成化的 DevOps 运维平台部署方案。

## 包含组件

- **GitLab**: 代码仓库管理与基础 CI/CD
- **Jenkins**: 自动化构建与部署引擎
- **ELK Stack**: 日志收集与可视化 (Elasticsearch, Logstash, Kibana)
- **Monitoring**: 性能指标与监控 (Prometheus, Grafana)

## 快速开始

### 1. 环境准备

复制并修改环境变量文件：
```bash
cp .env.example .env  # 如果提供了 example 的话，目前直接编辑 .env
```

### 2. 启动服务

您可以选择启动全部服务，或者按需启动特定模块。

**启动全部：**
```bash
make up
```

**启动特定模块：**
```bash
make gitlab
make jenkins
make elk
make monitor
```

### 3. 访问地址

| 组件 | 地址 | 默认凭据 |
| :--- | :--- | :--- |
| GitLab | `http://localhost:8880` | `root` / `Qpjoy12345678` |
| Jenkins | `http://localhost:8080` | 初次启动见日志或 `/var/jenkins_home/secrets/initialAdminPassword` |
| Kibana | `http://localhost:5601` | - |
| Grafana | `http://localhost:3000` | `admin` / `admin123` |
| Prometheus | `http://localhost:9090` | - |

## 目录结构

```text
de/ops-stack/
├── Makefile            # 快捷管理脚本
├── docker-compose.yml  # 主编排文件
├── .env               # 环境变量配置
└── config/             # 各组件配置文件
    ├── prometheus/
    ├── grafana/
    ├── logstash/
    └── ...
```

## 注意事项

- **资源占用**: 启动完整栈约需 4GB-8GB 内存。请根据物理机配置调整 `.env` 中的内存限制。
- **持久化**: 所有数据存储在 Docker Named Volumes 中，使用 `make clean` 会清除所有数据卷。
