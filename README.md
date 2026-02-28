Alibaba Cloud MSE Comprehensive Traffic Protection Terraform Module

================================================ 

# terraform-alicloud-mse-traffic-protection

English | [简体中文](https://github.com/alibabacloud-automation/terraform-alicloud-mse-traffic-protection/blob/main/README-CN.md)

Terraform module which implements comprehensive traffic protection using Microservices Engine (MSE) on Alibaba Cloud. This module is designed to help users deploy and configure MSE-based traffic protection solutions for their applications, providing capabilities such as traffic governance, service discovery, and configuration management. For more information about the solution, please refer to [MSE 助力实现全方位流量防护](https://www.aliyun.com/solution/tech-solution/use-mse-to-implement-comprehensive-traffic-protection).

## Usage

To use this module to implement MSE comprehensive traffic protection, you need to provide the MSE License Key and configure the basic infrastructure including VPC, ECS instance, and related resources.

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

## Examples

* [Complete Example](https://github.com/alibabacloud-automation/terraform-alicloud-mse-traffic-protection/tree/main/examples/complete)

<!-- BEGIN_TF_DOCS -->
<!-- END_TF_DOCS -->

## Submit Issues

If you have any problems when using this module, please opening
a [provider issue](https://github.com/aliyun/terraform-provider-alicloud/issues/new) and let us know.

**Note:** There does not recommend opening an issue on this repo.

## Authors

Created and maintained by Alibaba Cloud Terraform Team(terraform@alibabacloud.com).

## License

MIT Licensed. See LICENSE for full details.

## Reference

* [Terraform-Provider-Alicloud Github](https://github.com/aliyun/terraform-provider-alicloud)
* [Terraform-Provider-Alicloud Release](https://releases.hashicorp.com/terraform-provider-alicloud/)
* [Terraform-Provider-Alicloud Docs](https://registry.terraform.io/providers/aliyun/alicloud/latest/docs)