# Magnitude 计算巢部署文档

## 服务说明

Magnitude 是一款开源本地大模型推理引擎，可以把模型分布在 GPU、内存与 SSD 上运行，纯 CPU 也能跑，并提供浏览器聊天界面与 OpenAI / Anthropic 兼容接口。

本计算巢服务采用单机 ECS 部署，ECS 镜像内已预置 Docker 运行环境与 `magnitudedev/magnitude:0.3.34` 镜像，部署阶段不访问任何外部镜像仓库。

访问入口为实例公网 IP 的 10100 端口。服务自带鉴权：打开地址后需要输入**网络访问密钥**，该密钥由计算巢在每次部署时随机生成，显示在服务实例输出的 `NetworkKey` 中。

## 计费说明

通过此服务模板构建服务不产生费用。用户部署服务实例时，资源费用主要涉及：

- ECS 实例规格（最低 4 vCPU、8 GiB 内存；建议 16 GiB 及以上）
- 系统盘容量（模板固定 200 GiB ESSD）
- 公网带宽（模板固定 5 Mbps）

计费方式支持按量付费和包年包月，预估费用会在部署前实时展示。

## RAM账号所需权限

若使用 RAM 用户创建服务实例，需要在创建服务实例前为该 RAM 用户添加相应权限。

| 权限策略名称 | 备注 |
| --- | --- |
| AliyunECSFullAccess | 管理云服务器 ECS 的权限 |
| AliyunVPCFullAccess | 管理专有网络 VPC 的权限 |
| AliyunROSFullAccess | 管理资源编排 ROS 的权限 |
| AliyunComputeNestUserFullAccess | 管理计算巢服务用户侧资源的权限 |

## 服务实例部署流程

### 部署步骤

1. 打开计算巢服务实例创建页面，选择部署地域与可用区，填写实例类型、实例密码。网络可选择新建 VPC，也可以选择已有的 VPC 与交换机。

   [部署链接](https://computenest.console.aliyun.com/service/instance/create/cn-hangzhou?type=user&ServiceId=service-e7145d07bafb4afc820c)

   ![创建服务实例](create-instance.png)

   可选实例类型：

   | 实例类型 | vCPU | 内存 |
   | --- | --- | --- |
   | ecs.u1-c1m2.xlarge | 4 | 8 GiB |
   | ecs.e-c1m2.xlarge | 4 | 8 GiB |
   | ecs.u1-c1m4.xlarge | 4 | 16 GiB |
   | ecs.e-c1m4.xlarge | 4 | 16 GiB |
   | ecs.u1-c1m2.2xlarge | 8 | 16 GiB |
   | ecs.u1-c1m4.2xlarge | 8 | 32 GiB |

2. 确认询价明细后点击 **下一步：确认订单**，同意服务协议并点击 **立即创建**。

3. 等待服务实例部署完成。部署完成后，在服务实例详情页的 **输出** 区域查看 `magnitude_10100_url` 访问地址与 `NetworkKey`（网络访问密钥）。

   ![服务实例详情](instance-detail.png)

4. 用浏览器打开访问地址（`http://<实例公网IP>:10100`），在登录页粘贴 `NetworkKey` 进入界面。

   ![Magnitude 登录页](app.png)

## 首次使用说明

### 1. 下载模型后才能对话

镜像内不含模型权重。首次使用需 SSH 登录实例，在实例上执行：

```bash
docker exec magnitude magnitude models recommend --limit 5
docker exec magnitude magnitude models pull "<模型ID>"
```

模型从 huggingface.co 拉取，要求实例具备公网出境能力；首次下载会同时拉取按硬件调优的内核，耗时较长。单个模型通常数 GB，请留意 200 GiB 系统盘的剩余容量。选择模型时建议优先看 Apache-2.0 或 MIT 协议，各模型权重的许可以模型目录标注为准。

### 2. 网络访问密钥

密钥由计算巢每实例随机生成，在服务实例输出中展示，并通过环境变量注入容器生效。如需更换，编辑实例上的 `/opt/magnitude/.env` 后执行 `docker compose up -d`；密钥须为 16 到 512 个不含空格的可打印字符。

### 3. 调用兼容接口

| 接口 | 地址 |
| --- | --- |
| OpenAI 兼容 | `http://<实例公网IP>:10100/inference/v1` |
| Anthropic 兼容 | `http://<实例公网IP>:10100/inference/anthropic` |
| 健康检查 | `http://<实例公网IP>:10100/health`（无需密钥） |

API Key 使用输出中的 `NetworkKey`，通过 `Authorization: Bearer <密钥>` 或 `x-api-key` 头发送。

### 4. 数据与升级

模型、配置与安装身份保存在 Docker 命名卷 `magnitude_magnitude_data` 中，重启或重建容器不会丢数据，只有 `docker compose down -v` 会删除该卷。升级时修改 `/opt/magnitude/docker-compose.yml` 中的镜像 tag，再执行 `docker compose up -d`；密钥由环境变量注入，不受升级影响。

### 5. GPU 加速（可选）

默认按纯 CPU 运行。需要 NVIDIA GPU 加速时，自行在实例上安装驱动与 NVIDIA Container Toolkit，在 `/opt/magnitude/docker-compose.yml` 中追加 GPU 配置后执行 `docker compose up -d`。

## 卸载与清理

不再使用时，在计算巢控制台删除服务实例即可释放 ECS、云盘、EIP 与网络资源。删除实例会一并释放命名卷中的模型与配置，请提前备份。

## 技术支持

- 官方仓库：https://github.com/magnitudedev/magnitude
- 官方网站：https://magnitude.dev
- 问题反馈：GitHub Issues
