# magnitude社区版计算巢部署文档

## 服务说明

Magnitude 是一款开源的本地大模型推理引擎，可把模型权重分布在 GPU、内存与 SSD 上运行，纯 CPU 也能跑，支持 NVIDIA、AMD、Intel 显卡，并提供浏览器聊天界面与 OpenAI、Anthropic 兼容接口。本计算巢服务采用单机 ECS 部署，ECS 镜像内已预置 Docker 运行环境与 `magnitudedev/magnitude:0.3.34` 镜像，部署阶段不访问任何外部镜像仓库，模型文件与配置全部保存在实例本机。

该服务带有内置鉴权，访问入口为实例公网 IP 的 10100 端口，打开后需输入**网络访问密钥**（`NetworkKey`）登录；该密钥由计算巢在每次部署时随机生成，显示在服务实例的输出中，浏览器界面与 API 调用共用。

## 计费说明

通过此服务模板构建服务不产生费用。用户部署服务实例时，资源费用主要涉及：

- ECS 实例规格（最低 4 vCPU、8 GiB 内存，建议 16 GiB 及以上）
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

1. 打开计算巢服务实例创建页面，选择部署地域与可用区，填写实例规格与实例密码。网络可选择新建 VPC，也可以选择已有的 VPC 与交换机。应用侧无需额外参数，网络访问密钥由系统随机生成。

   [部署链接](https://computenest.console.aliyun.com/service/instance/create/cn-hangzhou?type=user&ServiceId=service-e7145d07bafb4afc820c)

   ![创建服务实例](create-instance.png)

   可选实例规格：

   | 实例规格 | vCPU | 内存 |
   | --- | --- | --- |
   | ecs.u1-c1m2.xlarge | 4 | 8 GiB |
   | ecs.e-c1m2.xlarge | 4 | 8 GiB |
   | ecs.u1-c1m4.xlarge | 4 | 16 GiB |
   | ecs.e-c1m4.xlarge | 4 | 16 GiB |
   | ecs.u1-c1m2.2xlarge | 8 | 16 GiB |
   | ecs.u1-c1m4.2xlarge | 8 | 32 GiB |

2. 确认询价明细后点击 **下一步：确认订单**，同意服务协议并点击 **立即创建**。

3. 等待服务实例部署完成。部署完成后，在服务实例详情页的 **输出** 区域查看 `magnitude_10100_url` 访问地址和 `NetworkKey` 网络访问密钥。服务详情页信息如下：

   ![服务详情](service-detail.png)

4. 用浏览器打开 `http://<实例公网IP>:10100`，输入输出中的网络访问密钥登录。

   ![Magnitude 界面](app.png)

## 首次使用配置

### 1. 下载模型

镜像只内置推理引擎，不附带任何模型权重。首次使用需 SSH 登录实例，先查看与当前硬件匹配的推荐模型，再下载：

```bash
docker exec magnitude magnitude models recommend --limit 5
docker exec magnitude magnitude models pull "<模型ID>"
```

模型 ID 需用引号包裹。模型从 Hugging Face 拉取，请确保实例可访问该站点；下载完成后浏览器界面才能开始对话。

### 2. 接入 API

| 兼容协议 | 接口地址 |
| --- | --- |
| OpenAI 兼容 | `http://<实例公网IP>:10100/inference/v1` |
| Anthropic 兼容 | `http://<实例公网IP>:10100/inference/anthropic` |

API Key 直接填服务实例输出中的网络访问密钥，通过 `Authorization: Bearer <密钥>` 或 `x-api-key` 头传入。健康检查 `/health` 无需密钥。

### 3. 更换网络访问密钥

密钥由环境变量注入，如需更换请编辑实例上的 `/opt/magnitude/.env`，执行 `docker compose up -d` 重启容器。密钥须为 16 到 512 个不含空格的可打印字符。

### 4. 数据持久化

模型、配置与安装身份保存在 Docker 命名卷 `magnitude_magnitude_data` 中，重启或重建容器不会丢失；仅 `docker compose down -v` 会删除该卷。升级时修改 `/opt/magnitude/docker-compose.yml` 中的镜像 tag 后执行 `docker compose up -d` 即可。

### 5. GPU 加速（可选）

纯 CPU 可运行但吞吐受限。需要 NVIDIA GPU 加速时，请自行在实例上安装驱动与 NVIDIA Container Toolkit，在 `/opt/magnitude/docker-compose.yml` 中追加 GPU 配置后重建容器。

## 参数说明

| 参数 | 说明 | 默认值 |
| --- | --- | --- |
| VpcOption | 网络类型，新建 VPC 或使用已有 VPC | NewVPC |
| VpcCidrBlock | 新建 VPC 的网段 | 192.168.0.0/16 |
| VSwitchCidrBlock | 新建交换机的网段 | 192.168.1.0/24 |
| EcsInstanceType | ECS 实例规格，最低 4 vCPU 8 GiB | 无 |
| InstancePassword | 实例登录密码 | 无 |
| PayType | 付费类型 | PostPaid |
| PayPeriodUnit / PayPeriod | 包年包月的周期单位与时长 | Month / 1 |
| ZoneId | 可用区 | 无 |
| VpcId / VSwitchId | 已有 VPC 与交换机 ID（选择已有 VPC 时填写） | 空 |

## 输出说明

| 输出 | 说明 |
| --- | --- |
| magnitude_10100_url | Magnitude 访问地址（端口 10100） |
| NetworkKey | 网络访问密钥，浏览器登录与 API 调用共用，每次部署随机生成 |
| QuickStartGuide、ModelDownloadGuide、ApiUsageNote、HardwareNote、DataPersistenceNote、KeyManageNote | 上手、模型下载、API 接入、硬件、数据持久化与密钥管理的说明文本 |

## 安全与使用说明

- 除 `/health` 外的所有接口都要求网络访问密钥，未携带或密钥错误返回 401。
- 服务通过公网 IP 的 10100 端口对外暴露，请妥善保管网络访问密钥，不需要访问时在安全组中限制来源 IP。
- 模型权重从 Hugging Face 下载，实例需要能访问境外站点；下载完成的模型体积较大，请预留系统盘空间。
- 释放服务实例会连同命名卷一起删除，请提前备份需要保留的模型与配置。

## 常见问题

**登录后无法对话或推理？**
说明尚未下载模型。SSH 登录实例执行 `docker exec magnitude magnitude models pull "<模型ID>"`，下载完成后重试。

**推理速度很慢？**
纯 CPU 运行吞吐有限，内存低于 8 GiB 时最小的推荐模型也无法加载。建议选用 16 GiB 及以上内存规格，或按上文配置 GPU 加速。

**忘记或想更换网络访问密钥怎么办？**
SSH 登录实例编辑 `/opt/magnitude/.env` 中的密钥值，执行 `docker compose up -d` 重启容器生效；已下载的模型与配置保存在命名卷中，不受影响。
