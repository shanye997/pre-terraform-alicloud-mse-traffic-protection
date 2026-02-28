阿里云 MSE 全方位流量防护 Terraform 模块

================================================ 

# terraform-alicloud-mse-traffic-protection

[English](https://github.com/alibabacloud-automation/terraform-alicloud-mse-traffic-protection/blob/main/README.md) | 简体中文

在阿里云上使用微服务引擎（MSE）实现全方位流量防护的 Terraform 模块。此模块旨在帮助用户部署和配置基于 MSE 的流量防护解决方案，为其应用程序提供流量治理、服务发现和配置管理等功能。有关解决方案的更多信息，请参考 [MSE 助力实现全方位流量防护](https://www.aliyun.com/solution/tech-solution/use-mse-to-implement-comprehensive-traffic-protection)。

## 使用方法

要使用此模块实现 MSE 全方位流量防护，您需要提供 MSE License Key 并配置基础设施，包括 VPC、ECS 实例和相关资源。

```terraform
data "alicloud_zones" "default" {
  available_disk_category     = "cloud_essd"
  available_resource_creation = "VSwitch"
  available_instance_type     = "ecs.t6-c1m2.large"
}

data "alicloud_images" "default" {
  name_regex  = "^aliyun_3_x64_20G_alibase_.*"
  most_recent = true
  owners      = "system"
}

module "mse_traffic_protection" {
  source = "alibabacloud-automation/mse-traffic-protection/alicloud"

  mse_license_key = "your-mse-license-key"

  vpc_config = {
    cidr_block = "192.168.0.0/16"
    vpc_name   = "mse-vpc"
  }

  vswitch_config = {
    cidr_block   = "192.168.0.0/24"
    zone_id      = data.alicloud_zones.default.zones[0].id
    vswitch_name = "mse-vswitch"
  }

  instance_config = {
    image_id             = data.alicloud_images.default.images[0].id
    instance_type        = "ecs.t6-c1m2.large"
    system_disk_category = "cloud_essd"
    password             = "YourSecurePassword123!"
    instance_name        = "mse-ecs-instance"
  }
}
```

## 示例

* [完整示例](https://github.com/alibabacloud-automation/terraform-alicloud-mse-traffic-protection/tree/main/examples/complete)

<!-- BEGIN_TF_DOCS -->
<!-- END_TF_DOCS -->

## 提交问题

如果您在使用此模块时遇到任何问题，请提交一个 [provider issue](https://github.com/aliyun/terraform-provider-alicloud/issues/new) 并告知我们。

**注意：** 不建议在此仓库中提交问题。

## 作者

由阿里云 Terraform 团队创建和维护(terraform@alibabacloud.com)。

## 许可证

MIT 许可。有关完整详细信息，请参阅 LICENSE。

## 参考

* [Terraform-Provider-Alicloud Github](https://github.com/aliyun/terraform-provider-alicloud)
* [Terraform-Provider-Alicloud Release](https://releases.hashicorp.com/terraform-provider-alicloud/)
* [Terraform-Provider-Alicloud Docs](https://registry.terraform.io/providers/aliyun/alicloud/latest/docs)