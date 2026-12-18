# Magnitude Community Edition on Compute Nest

## Overview

Magnitude is an open-source local LLM inference engine. It spreads model weights across GPU, RAM and SSD, runs on CPU only, and exposes a browser chat UI plus OpenAI- and Anthropic-compatible APIs. This Compute Nest service runs on a single ECS instance whose custom image already contains the Docker runtime and the `magnitudedev/magnitude:0.3.34` image, so the deployment pulls nothing from an external registry, and all model files stay on the instance.

The service is authenticated. The entry point is port 10100 on the instance's public IP, and the page asks for a **network access key** (`NetworkKey`), which Compute Nest generates randomly per deployment and shows in the instance outputs. The same key is used for the web UI and the API.

## Billing

Deploying this service template itself is free. When you create a service instance you pay for:

- ECS instance type (minimum 4 vCPU / 8 GiB, 16 GiB or more recommended)
- System disk (fixed 200 GiB ESSD)
- Public bandwidth (fixed 5 Mbps)

Both pay-as-you-go and subscription billing are supported, and the estimated cost is shown before deployment.

## Required RAM permissions

A RAM user needs the following policies before creating a service instance.

| Policy name | Description |
| --- | --- |
| AliyunECSFullAccess | Manage ECS |
| AliyunVPCFullAccess | Manage VPC |
| AliyunROSFullAccess | Manage Resource Orchestration Service |
| AliyunComputeNestUserFullAccess | Manage Compute Nest consumer-side resources |

## Deployment

1. Open the service instance creation page, choose the region and zone, and provide the instance type and instance password. You can create a new VPC or reuse an existing VPC and vSwitch. No application parameter is required, because the network access key is generated automatically.

   [Deploy link](https://computenest.console.aliyun.com/service/instance/create/cn-hangzhou?type=user&ServiceId=service-e7145d07bafb4afc820c)

   ![Create instance](create-instance.png)

   Available instance types:

   | Instance type | vCPU | Memory |
   | --- | --- | --- |
   | ecs.u1-c1m2.xlarge | 4 | 8 GiB |
   | ecs.e-c1m2.xlarge | 4 | 8 GiB |
   | ecs.u1-c1m4.xlarge | 4 | 16 GiB |
   | ecs.e-c1m4.xlarge | 4 | 16 GiB |
   | ecs.u1-c1m2.2xlarge | 8 | 16 GiB |
   | ecs.u1-c1m4.2xlarge | 8 | 32 GiB |

2. Review the price and click **Create**.

3. When the instance is deployed, the **Outputs** section shows `magnitude_10100_url` and the `NetworkKey` access key.

   ![Instance details](service-detail.png)

4. Open `http://<public-ip>:10100` and sign in with that network access key.

   ![Magnitude UI](app.png)

## First use

### 1. Download a model

The image ships the engine only, no weights. Sign in to the instance over SSH and pull a model that fits your hardware:

```bash
docker exec magnitude magnitude models recommend --limit 5
docker exec magnitude magnitude models pull "<model id>"
```

Quote the model id. Models come from Hugging Face, so the instance must be able to reach that site; chatting works only after a download finishes.

### 2. Call the API

| Protocol | Endpoint |
| --- | --- |
| OpenAI compatible | `http://<public-ip>:10100/inference/v1` |
| Anthropic compatible | `http://<public-ip>:10100/inference/anthropic` |

Use the network access key from the instance outputs as the API key, sent through `Authorization: Bearer <key>` or `x-api-key`. `/health` needs no key.

### 3. Rotate the access key

The key is injected as an environment variable. To change it, edit `/opt/magnitude/.env` on the instance and run `docker compose up -d`. A key must be 16 to 512 printable characters without spaces.

### 4. Data persistence

Models, configuration and the installation identity live in the Docker named volume `magnitude_magnitude_data`. Restarting or recreating the container keeps them; only `docker compose down -v` removes the volume. To upgrade, change the image tag in `/opt/magnitude/docker-compose.yml` and run `docker compose up -d`.

### 5. Optional GPU acceleration

CPU-only inference works but is throughput-limited. For NVIDIA acceleration, install the driver and NVIDIA Container Toolkit on the instance yourself, add the GPU section to `/opt/magnitude/docker-compose.yml`, and recreate the container.

## Parameters

| Parameter | Description | Default |
| --- | --- | --- |
| VpcOption | NewVPC or ExistingVPC | NewVPC |
| VpcCidrBlock | CIDR of the new VPC | 192.168.0.0/16 |
| VSwitchCidrBlock | CIDR of the new vSwitch | 192.168.1.0/24 |
| EcsInstanceType | ECS instance type (4 vCPU / 8 GiB minimum) | none |
| InstancePassword | ECS login password | none |
| PayType | PostPaid or PrePaid | PostPaid |
| PayPeriodUnit / PayPeriod | Billing cycle unit and length | Month / 1 |
| ZoneId | Availability zone | none |
| VpcId / VSwitchId | Existing VPC and vSwitch (ExistingVPC only) | empty |

## Outputs

| Output | Description |
| --- | --- |
| magnitude_10100_url | Magnitude URL (port 10100) |
| NetworkKey | Network access key, shared by the web UI and the API, generated per deployment |
| QuickStartGuide, ModelDownloadGuide, ApiUsageNote, HardwareNote, DataPersistenceNote, KeyManageNote | Explanatory texts about getting started, model download, API access, hardware, persistence and key management |

## Security notes

- Every endpoint except `/health` requires the network access key; a missing or wrong key returns 401.
- The service is exposed on port 10100 of the public IP. Keep the key private and restrict the source IP range in the security group when access is not needed.
- Model weights are pulled from Hugging Face, so the instance needs outbound access to that site; downloaded models are large, so leave room on the system disk.
- Releasing the instance deletes the named volume together with it, so back up models and configuration beforehand.

## FAQ

**Chat does not work after signing in?**
No model has been downloaded yet. Run `docker exec magnitude magnitude models pull "<model id>"` over SSH and retry once it finishes.

**Inference is slow.**
CPU-only throughput is limited, and the smallest recommended models still need more than 8 GiB of memory. Use a 16 GiB or larger instance, or set up GPU acceleration as described above.

**Lost or want to change the access key?**
Edit the key in `/opt/magnitude/.env` on the instance and run `docker compose up -d`. Models and configuration in the named volume are unaffected.
