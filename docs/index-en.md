# Magnitude Deployment Guide on Compute Nest

## Overview

Magnitude is an open-source local inference engine that spreads models across GPU, RAM and SSD, runs on CPU-only machines, and ships a browser chat UI together with OpenAI- and Anthropic-compatible endpoints.

This Compute Nest service deploys a single ECS instance. The custom ECS image already contains the Docker runtime and the `magnitudedev/magnitude:0.3.34` image, so no external registry is contacted during deployment.

The entry point is port 10100 on the instance's public IP. The service is authenticated: after opening the address you must provide the **network access key**, which Compute Nest generates randomly for every deployment and shows in the `NetworkKey` output of the service instance.

## Billing

Deploying this service template itself is free. When you create a service instance you pay for:

- ECS instance type (minimum 4 vCPU / 8 GiB; 16 GiB or more recommended)
- System disk (fixed 200 GiB ESSD)
- Public bandwidth (fixed 5 Mbps)

Both pay-as-you-go and subscription billing are supported, and the estimated cost is shown before deployment.

## RAM permissions

A RAM user needs the following policies before creating a service instance.

| Policy name | Description |
| --- | --- |
| AliyunECSFullAccess | Manage ECS |
| AliyunVPCFullAccess | Manage VPC |
| AliyunROSFullAccess | Manage Resource Orchestration Service |
| AliyunComputeNestUserFullAccess | Manage Compute Nest consumer-side resources |

## Deployment procedure

1. Open the service instance creation page, select the region and zone, and provide the instance type and instance password. You can create a new VPC or reuse an existing VPC and vSwitch.

   [Deploy link](https://computenest.console.aliyun.com/service/instance/create/cn-hangzhou?type=user&ServiceId=service-e7145d07bafb4afc820c)

   ![Create service instance](create-instance.png)

   Available instance types:

   | Instance type | vCPU | Memory |
   | --- | --- | --- |
   | ecs.u1-c1m2.xlarge | 4 | 8 GiB |
   | ecs.e-c1m2.xlarge | 4 | 8 GiB |
   | ecs.u1-c1m4.xlarge | 4 | 16 GiB |
   | ecs.e-c1m4.xlarge | 4 | 16 GiB |
   | ecs.u1-c1m2.2xlarge | 8 | 16 GiB |
   | ecs.u1-c1m4.2xlarge | 8 | 32 GiB |

2. Review the cost breakdown, click **Next: Confirm Order**, accept the terms and click **Create Now**.

3. Wait until the instance reaches **Deployed**, then read `magnitude_10100_url` and `NetworkKey` in the **Outputs** section of the instance detail page.

   ![Instance detail](instance-detail.png)

4. Open `http://<public-ip>:10100` in a browser and paste the `NetworkKey` on the sign-in page.

   ![Magnitude sign-in](app.png)

## After deployment

### 1. Pull a model before chatting

The image does not include model weights. Sign in to the instance over SSH and run:

```bash
docker exec magnitude magnitude models recommend --limit 5
docker exec magnitude magnitude models pull "<model-id>"
```

Models are downloaded from huggingface.co, so the instance needs outbound internet access, and the first download also fetches hardware-tuned kernels, which takes a while. Each model is several GB — keep an eye on the free space of the 200 GiB system disk. Prefer models under Apache-2.0 or MIT; the license of each set of weights is stated in the model catalog.

### 2. Network access key

The key is generated per instance, shown in the outputs and injected as an environment variable on every start. To rotate it, edit `/opt/magnitude/.env` on the instance and run `docker compose up -d`. The key must be 16–512 printable characters without spaces.

### 3. Compatible endpoints

| Endpoint | URL |
| --- | --- |
| OpenAI-compatible | `http://<public-ip>:10100/inference/v1` |
| Anthropic-compatible | `http://<public-ip>:10100/inference/anthropic` |
| Health check | `http://<public-ip>:10100/health` (no key required) |

Send the key as `Authorization: Bearer <key>` or in the `x-api-key` header.

### 4. Data and upgrades

Models, configuration and the installation identity live in the Docker named volume `magnitude_magnitude_data`; restarting or recreating the container keeps them, only `docker compose down -v` removes the volume. To upgrade, change the image tag in `/opt/magnitude/docker-compose.yml` and run `docker compose up -d`. The key is injected from the environment, so upgrades do not affect it.

### 5. Optional GPU acceleration

The service runs on CPU by default. For NVIDIA acceleration, install the driver and NVIDIA Container Toolkit on the instance, add the GPU configuration to `/opt/magnitude/docker-compose.yml`, then run `docker compose up -d`.

## Cleanup

Delete the service instance in the Compute Nest console to release the ECS instance, disks, EIP and network resources. Deleting the instance also removes the models and configuration stored in the named volume, so back up beforehand.

## Support

- Repository: https://github.com/magnitudedev/magnitude
- Website: https://magnitude.dev
- Issues: GitHub Issues
