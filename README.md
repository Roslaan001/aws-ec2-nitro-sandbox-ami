# EC2 Nitro Sandbox parent AMI

Published Amazon Linux 2023 EC2 parent AMIs prepared to run AWS Nitro Sandboxes with Firecracker and an operator-managed launcher. **You do not need to build the AMI or run this repository's scripts to use a published image.** The Packer pipeline adds the Nitro Sandbox-capable kernel, Nitro Enclaves CLI, Firecracker, and jailer to AWS's current AL2023 kernel 6.18 image, then publishes unencrypted copies to selected AWS Regions.

## One-click Launch Template (CloudFormation)

Because `EnclaveOptions.Enabled = true` and the instance type are EC2 launch-time settings (not AMI attributes), you can create a ready-to-use EC2 Launch Template with Nitro Enclaves enabled, IMDSv2 required, and automatic 33-Region AMI lookup (`amd64` / `x86_64` or `arm64` Graviton) in one click:

[![Launch Stack](https://s3.amazonaws.com/cloudformation-examples/cloudformation-launch-stack.png)](https://console.aws.amazon.com/cloudformation/home#/stacks/quickcreate?templateURL=https://roslaan-nitro-sandbox-templates.s3.eu-west-2.amazonaws.com/ec2/launch-template.yaml&stackName=ec2-nitro-sandbox-launch-template)

Switch to your target AWS Region in the console, pick `amd64` (`m8i.xlarge` default) or `arm64` (`m8g.xlarge` default), and click **Create stack**. Template source: [`cloudformation/launch-template.yaml`](cloudformation/launch-template.yaml).

## Use a published AMI

For `x86_64` and `arm64` (Graviton) with the 4 GiB default sandbox memory pool, select the AMI ID for your AWS Region. The image is public in 33 of the 34 enabled commercial AWS Regions. `me-south-1` is omitted because its EC2 endpoint timed out during publication.

| AWS Region | EC2 x86_64 AMI | EC2 arm64 (Graviton) AMI |
| --- | --- | --- |
| `af-south-1` | [`ami-04b3e865547b820b2`](releases/ec2-af-south-1-x86_64-20261208-1.json) | [`ami-0fa2340a69fd0901b`](releases/ec2-af-south-1-arm64-20261209-1.json) |
| `ap-east-1` | [`ami-0a8a1935d1909bad3`](releases/ec2-ap-east-1-x86_64-20261208-1.json) | [`ami-03ccb77d50e99de22`](releases/ec2-ap-east-1-arm64-20261209-1.json) |
| `ap-east-2` | [`ami-017c96a8d17fb4f7f`](releases/ec2-ap-east-2-x86_64-20261208-1.json) | [`ami-0b3a05a94ce178349`](releases/ec2-ap-east-2-arm64-20261209-1.json) |
| `ap-northeast-1` | [`ami-0dda8d6b0d13643dc`](releases/ec2-ap-northeast-1-x86_64-20261208-1.json) | [`ami-0c855c0edf6e82f03`](releases/ec2-ap-northeast-1-arm64-20261209-1.json) |
| `ap-northeast-2` | [`ami-0fce39c85bc40bb32`](releases/ec2-ap-northeast-2-x86_64-20261208-1.json) | [`ami-09088ded030094b20`](releases/ec2-ap-northeast-2-arm64-20261209-1.json) |
| `ap-northeast-3` | [`ami-0dccaca7fe10978a3`](releases/ec2-ap-northeast-3-x86_64-20261208-1.json) | [`ami-03b9fd2d9abac932a`](releases/ec2-ap-northeast-3-arm64-20261209-1.json) |
| `ap-south-1` | [`ami-00eac0f9182f092a2`](releases/ec2-ap-south-1-x86_64-20261208-1.json) | [`ami-053ba718ac7f70492`](releases/ec2-ap-south-1-arm64-20261209-1.json) |
| `ap-south-2` | [`ami-030c0c62b9ab62796`](releases/ec2-ap-south-2-x86_64-20261208-1.json) | [`ami-0ae6a0c32bd566848`](releases/ec2-ap-south-2-arm64-20261209-1.json) |
| `ap-southeast-1` | [`ami-04e4493ed2d8385cd`](releases/ec2-ap-southeast-1-x86_64-20261208-1.json) | [`ami-0ea48d8487f22cca4`](releases/ec2-ap-southeast-1-arm64-20261209-1.json) |
| `ap-southeast-2` | [`ami-0c3cb1c81c6c8e809`](releases/ec2-ap-southeast-2-x86_64-20261208-1.json) | [`ami-0265d8b36df70c946`](releases/ec2-ap-southeast-2-arm64-20261209-1.json) |
| `ap-southeast-3` | [`ami-0e78141c598c69e53`](releases/ec2-ap-southeast-3-x86_64-20261208-1.json) | [`ami-0ce0616f45086ad27`](releases/ec2-ap-southeast-3-arm64-20261209-1.json) |
| `ap-southeast-4` | [`ami-05257d7e7a063c3a4`](releases/ec2-ap-southeast-4-x86_64-20261208-1.json) | [`ami-0e15bad1dbcec7a86`](releases/ec2-ap-southeast-4-arm64-20261209-1.json) |
| `ap-southeast-5` | [`ami-0dd8665c409ea3190`](releases/ec2-ap-southeast-5-x86_64-20261208-1.json) | [`ami-08f95e511ee21dbe5`](releases/ec2-ap-southeast-5-arm64-20261209-1.json) |
| `ap-southeast-6` | [`ami-062afd764f775df29`](releases/ec2-ap-southeast-6-x86_64-20261208-1.json) | [`ami-04047801cd7234b4e`](releases/ec2-ap-southeast-6-arm64-20261209-1.json) |
| `ap-southeast-7` | [`ami-02f6f72fefd3a547b`](releases/ec2-ap-southeast-7-x86_64-20261208-1.json) | [`ami-0b631549b6680e943`](releases/ec2-ap-southeast-7-arm64-20261209-1.json) |
| `ca-central-1` | [`ami-06fb20d25754dc1eb`](releases/ec2-ca-central-1-x86_64-20261208-1.json) | [`ami-053dd3b12c303b376`](releases/ec2-ca-central-1-arm64-20261209-1.json) |
| `ca-west-1` | [`ami-0b2ba653eef720c24`](releases/ec2-ca-west-1-x86_64-20261208-1.json) | [`ami-0131102869d4433eb`](releases/ec2-ca-west-1-arm64-20261209-1.json) |
| `eu-central-1` | [`ami-0c5108feefb20bca2`](releases/ec2-eu-central-1-x86_64-20261208-1.json) | [`ami-054bc3bab31939926`](releases/ec2-eu-central-1-arm64-20261209-1.json) |
| `eu-central-2` | [`ami-05a18083097474dce`](releases/ec2-eu-central-2-x86_64-20261208-1.json) | [`ami-00e016b9808c76944`](releases/ec2-eu-central-2-arm64-20261209-1.json) |
| `eu-north-1` | [`ami-07db58c793ef3ca79`](releases/ec2-eu-north-1-x86_64-20261208-1.json) | [`ami-0c8a416e67047828d`](releases/ec2-eu-north-1-arm64-20261209-1.json) |
| `eu-south-1` | [`ami-0422dac7c4813c8fb`](releases/ec2-eu-south-1-x86_64-20261208-1.json) | [`ami-0174235e9ae282d98`](releases/ec2-eu-south-1-arm64-20261209-1.json) |
| `eu-south-2` | [`ami-08ab960e691bed109`](releases/ec2-eu-south-2-x86_64-20261208-1.json) | [`ami-08cbe36855c4bfd9c`](releases/ec2-eu-south-2-arm64-20261209-1.json) |
| `eu-west-1` | [`ami-04b4d43d9f51641c9`](releases/ec2-eu-west-1-x86_64-20261208-1.json) | [`ami-0602bf7cdafec4ef2`](releases/ec2-eu-west-1-arm64-20261209-1.json) |
| `eu-west-2` | [`ami-0997d60c66840d771`](releases/ec2-eu-west-2-x86_64-20261208-1.json) | [`ami-0622eb4246e3658bf`](releases/ec2-eu-west-2-arm64-20261209-1.json) |
| `eu-west-3` | [`ami-0d35a83309551db39`](releases/ec2-eu-west-3-x86_64-20261208-1.json) | [`ami-0e1102cd87886cc3b`](releases/ec2-eu-west-3-arm64-20261209-1.json) |
| `il-central-1` | [`ami-061bc59e50c4d2bf6`](releases/ec2-il-central-1-x86_64-20261208-1.json) | [`ami-0a2d02fa848d0b791`](releases/ec2-il-central-1-arm64-20261209-1.json) |
| `me-central-1` | [`ami-0da56d8051bbe35e8`](releases/ec2-me-central-1-x86_64-20261208-1.json) | [`ami-02ee7f1a08f5acdec`](releases/ec2-me-central-1-arm64-20261209-1.json) |
| `mx-central-1` | [`ami-0bdcd6e24c226fcd1`](releases/ec2-mx-central-1-x86_64-20261208-1.json) | [`ami-0d71bd3c689d9e85e`](releases/ec2-mx-central-1-arm64-20261209-1.json) |
| `sa-east-1` | [`ami-0d60cbd3688024ba0`](releases/ec2-sa-east-1-x86_64-20261208-1.json) | [`ami-00c0cf4520437ed21`](releases/ec2-sa-east-1-arm64-20261209-1.json) |
| `us-east-1` | [`ami-0c7701b4a14d1bea7`](releases/ec2-us-east-1-x86_64-20261208-1.json) | [`ami-08486bb8a4d2375cf`](releases/ec2-us-east-1-arm64-20261209-1.json) |
| `us-east-2` | [`ami-08b7f8517fa2efa9a`](releases/ec2-us-east-2-x86_64-20261208-1.json) | [`ami-0980f4c159a449b11`](releases/ec2-us-east-2-arm64-20261209-1.json) |
| `us-west-1` | [`ami-0ab1fac0a96afdc52`](releases/ec2-us-west-1-x86_64-20261208-1.json) | [`ami-008c07734bcc108ee`](releases/ec2-us-west-1-arm64-20261209-1.json) |
| `us-west-2` | [`ami-03ca9da5814c0ede2`](releases/ec2-us-west-2-x86_64-20261208-1.json) | [`ami-0dca3440f9a8fec4d`](releases/ec2-us-west-2-arm64-20261209-1.json) |

### In the EC2 console

1. Switch the EC2 console to a Region where this AMI has been published.
2. Choose **Launch instance**. Under **Application and OS Images**, open **Community AMIs** and search for the AMI ID from the table above (or search for `Roslaan-EC2-Nitro-Sandbox-AL2023`). Public images may take a short time to appear in the catalog.
3. Choose an enclave-capable instance type with enough RAM for the parent host, the configured memory pool, and your workload. Review the supported instance types in the AWS Nitro Sandbox guide.
4. In **Advanced details**, set **Nitro Enclave** to **Enable**. Selecting the AMI does not turn on this instance setting.
5. Choose your key pair, VPC/subnet, security group, storage, and (if needed) IAM instance profile, then launch.

The AMI is the EC2 parent host image. It reserves its configured memory pool at boot and installs the host software. You still provide the guest image, sandbox launcher, networking, and workload orchestration. An EC2 instance launched from the console is usable as the parent; no local image build is required. Follow AWS's [Run Nitro Sandboxes with Firecracker](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/nitro-sandboxes-run-firecracker.html) guide for guest preparation and sandbox lifecycle.

To launch with automation, use the regional AMI ID from the table or release manifest and set `EnclaveOptions.Enabled = true` in the EC2 launch template or API request. Add an IAM instance profile if your launcher needs AWS APIs such as KMS attestation.

### With Terraform

Pin your Region's AMI ID from the table above (or look it up with `data "aws_ami"` filtering `name = "Roslaan-EC2-Nitro-Sandbox-AL2023-x86_64-*"`):

```hcl
resource "aws_instance" "nitro_parent" {
  ami                    = "ami-0997d60c66840d771" # eu-west-2 (replace for your Region)
  instance_type          = "m8i.xlarge"            # enclave-capable x86_64 instance
  subnet_id              = var.subnet_id
  vpc_security_group_ids = [var.security_group_id]
  iam_instance_profile   = var.instance_profile_name # optional, e.g. SSM or KMS attestation

  enclave_options {
    enabled = true
  }

  metadata_options {
    http_endpoint = "enabled"
    http_tokens   = "required"
  }
}
```

### Other IaC tools and AWS SDKs

All IaC tools and AWS SDKs pass the same EC2 instance or launch template parameters:

| Tool | Nitro Enclaves setting | Key notes |
| --- | --- | --- |
| **AWS CDK** | `Instance` with `enclaveEnabled: true` (or `CfnLaunchTemplate` `enclaveOptions: { enabled: true }`) | Pass `MachineImage.genericLinux({ '<region>': '<ami-id>' })` and an enclave-capable instance type. |
| **Pulumi** | `aws.ec2.Instance` / `aws.ec2.LaunchTemplate` with `enclaveOptions: { enabled: true }` | Require IMDSv2 (`metadataOptions: { httpTokens: "required" }`) and attach an instance profile if needed. |
| **CloudFormation** | `AWS::EC2::Instance` or `AWS::EC2::LaunchTemplate` with `EnclaveOptions: { Enabled: true }` | Set `ImageId` to the regional AMI ID and choose an enclave-capable `InstanceType`. |
| **AWS SDKs** (`boto3`, JS, Go) | `run_instances` / `create_launch_template` with `EnclaveOptions={'Enabled': True}` | Use `ec2.describe_images` to resolve the AMI dynamically if not pinning the regional ID. |

## Image contents

- Amazon Linux 2023 kernel 6.18 source AMI for x86_64 or arm64
- `kernel6.18` at or above `6.18.51-120.162.amzn2023`, selected as the default boot kernel
- AWS Nitro Enclaves CLI
- Firecracker and jailer v1.18.0, checked against pinned SHA-256 values
- Configurable Nitro Sandbox memory pool, default 4 GiB
- IMDSv2 required and unencrypted EBS snapshots for public sharing

The memory pool is reserved from the parent instance's RAM at boot. Select an EC2 type with enough memory for the host and all planned sandboxes. Rebuild with a different memory-pool value (`1`, `2`, `4`, `8`, or `16` GiB in the workflow) when needed.

## What the AMI does

The image prepares the EC2 **parent host**. It does not create a guest image, configure per-sandbox networking, launch or supervise sandboxes, relay attestation, or manage sandbox workloads. You provide those pieces with your own orchestrator. AWS documents these responsibilities and the supported instance requirements in [Run Nitro Sandboxes with Firecracker](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/nitro-sandboxes-run-firecracker.html).

## Build your own AMI

If you want to build a custom variant (for example `arm64`, a different memory-pool size, or a private/encrypted AMI), fork this repository and run the GitHub Actions workflow in your fork, or run `./scripts/build-ami.sh` locally with your own AWS credentials and build subnet.

The GitHub Actions workflow uses GitHub OIDC to assume an AWS role. It starts a temporary Packer instance in your build subnet, builds the AMI, then copies it and optionally makes it public in target Regions. The temporary build instance and copied AMIs incur AWS charges.

Run **Build and publish EC2 Nitro Sandbox AMI** from the Actions tab. Provide the AWS role ARN, build Region, subnet, target Regions (or `all-enabled`), architecture, memory-pool size, and public-sharing choice. The IAM role must be trusted for this repository's GitHub OIDC subject and allow access to the public SSM base-image parameter plus the required EC2 build, copy, tagging, and AMI launch-permission operations. Public sharing also requires inspecting and temporarily changing EC2 image block-public-access settings in target Regions.

The workflow writes one JSON manifest per successfully published Region under `releases/` and attaches them to a GitHub Release. If a Region's EC2 endpoint is unavailable, the workflow skips it and lists it in the release notes.

## Validation

```shell
packer fmt -check -recursive packer
packer init packer/ec2-nitro-sandbox.pkr.hcl
```

Local builds require AWS credentials and a build subnet. GitHub Actions builds the published images.

## Related

- [ECS self-managed EC2 Nitro Sandbox parent AMI](https://github.com/Roslaan001/aws-ecs-ec2-nitro-sandbox-ami)
- [EC2 Nitro Sandboxes Terraform module](https://github.com/Roslaan001/terraform-aws-ec2-nitro-sandboxes)

## License

MIT
