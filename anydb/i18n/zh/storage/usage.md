# 读写与客户端接入

完成 [开通与部署](./provision.md) 并拿到 `Access Key ID` 与 `Secret Access Key` 后，即可通过 AWS CLI 或任意兼容 S3 协议的客户端接入。

## 使用 AWS CLI 读写对象

导出凭据与默认区域（签名校验需要传入任意合法区域名）：

```sh
export AWS_ACCESS_KEY_ID='<你的-access-key-id>'
export AWS_SECRET_ACCESS_KEY='<你的-init-password>'
export AWS_DEFAULT_REGION=us-east-1
```

通过 `--endpoint-url` 指向 AnyDB 的 S3 端口创建存储桶并读写对象：

```sh
# 创建存储桶
aws --endpoint-url http://127.0.0.1:9000 s3 mb s3://demo

# 上传文件
echo "hello anydb" > hello.txt
aws --endpoint-url http://127.0.0.1:9000 s3 cp hello.txt s3://demo/hello.txt

# 列出对象
aws --endpoint-url http://127.0.0.1:9000 s3 ls s3://demo/

# 下载文件
aws --endpoint-url http://127.0.0.1:9000 s3 cp s3://demo/hello.txt ./downloaded.txt

# 删除对象
aws --endpoint-url http://127.0.0.1:9000 s3 rm s3://demo/hello.txt
```

## 访问风格与 SDK 接入

默认开箱支持路径风格访问，地址格式为 `http://127.0.0.1:9000/<bucket>/<key>`。

使用 IP 或 `localhost` 接入 AWS SDK、MinIO Client（`mc`）、`rclone` 等工具时，请显式开启强制路径风格（Force Path Style）。

如需虚拟主机风格访问，可在 `s3.nt` 中配置 `virtual_host_domain_li`，详见 [配置文件参考](../deploy/config.md)。

目前网关已支持以下常用能力：

- SigV4 请求头签名与分块流式签名。
- 预签名 URL 下载与上传。
- 分片上传（Multipart Upload）。
- 范围读取（Range）。
- 客户端自带密钥加密（SSE-C）。

## 下一步

- [在线扩容与运维](./ops.md)：了解存储池热扩容、权重引流与故障盘切换。
- [访问数据库与对象存储](../fn/binding.md)：在函数运行时中绕过 S3 网关、同进程直连读写对象。
