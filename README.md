# EC2 Nitro Sandbox parent AMI

Published Amazon Linux 2023 EC2 parent AMIs prepared to run AWS Nitro Sandboxes with Firecracker and an operator-managed launcher. **You do not need to build the AMI or run this repository's scripts to use a published image.** The Packer pipeline adds the Nitro Sandbox-capable kernel, Nitro Enclaves CLI, Firecracker, and jailer to AWS's current AL2023 kernel 6.18 image, then publishes unencrypted copies to selected AWS Regions.

## Use a published AMI

For `x86_64` (4 GiB default sandbox memory pool), select the AMI ID for your AWS Region. The image is public in 33 of the 34 enabled commercial AWS Regions. `me-south-1` is omitted because its EC2 endpoint timed out during publication.

| AWS Region | EC2 x86_64 AMI |
| --- | --- |
| `af-south-1` | [`ami-04b3e865547b820b2`](releases/ec2-af-south-1-x86_64-20261208-1.json) |
| `ap-east-1` | [`ami-0a8a1935d1909bad3`](releases/ec2-ap-east-1-x86_64-20261208-1.json) |
| `ap-east-2` | [`ami-017c96a8d17fb4f7f`](releases/ec2-ap-east-2-x86_64-20261208-1.json) |
| `ap-northeast-1` | [`ami-0dda8d6b0d13643dc`](releases/ec2-ap-northeast-1-x86_64-20261208-1.json) |
| `ap-northeast-2` | [`ami-0fce39c85bc40bb32`](releases/ec2-ap-northeast-2-x86_64-20261208-1.json) |
| `ap-northeast-3` | [`ami-0dccaca7fe10978a3`](releases/ec2-ap-northeast-3-x86_64-20261208-1.json) |
| `ap-south-1` | [`ami-00eac0f9182f092a2`](releases/ec2-ap-south-1-x86_64-20261208-1.json) |
| `ap-south-2` | [`ami-030c0c62b9ab62796`](releases/ec2-ap-south-2-x86_64-20261208-1.json) |
| `ap-southeast-1` | [`ami-04e4493ed2d8385cd`](releases/ec2-ap-southeast-1-x86_64-20261208-1.json) |
| `ap-southeast-2` | [`ami-0c3cb1c81c6c8e809`](releases/ec2-ap-southeast-2-x86_64-20261208-1.json) |
| `ap-southeast-3` | [`ami-0e78141c598c69e53`](releases/ec2-ap-southeast-3-x86_64-20261208-1.json) |
| `ap-southeast-4` | [`ami-05257d7e7a063c3a4`](releases/ec2-ap-southeast-4-x86_64-20261208-1.json) |
| `ap-southeast-5` | [`ami-0dd8665c409ea3190`](releases/ec2-ap-southeast-5-x86_64-20261208-1.json) |
| `ap-southeast-6` | [`ami-062afd764f775df29`](releases/ec2-ap-southeast-6-x86_64-20261208-1.json) |
| `ap-southeast-7` | [`ami-02f6f72fefd3a547b`](releases/ec2-ap-southeast-7-x86_64-20261208-1.json) |
| `ca-central-1` | [`ami-06fb20d25754dc1eb`](releases/ec2-ca-central-1-x86_64-20261208-1.json) |
| `ca-west-1` | [`ami-0b2ba653eef720c24`](releases/ec2-ca-west-1-x86_64-20261208-1.json) |
| `eu-central-1` | [`ami-0c5108feefb20bca2`](releases/ec2-eu-central-1-x86_64-20261208-1.json) |
| `eu-central-2` | [`ami-05a18083097474dce`](releases/ec2-eu-central-2-x86_64-20261208-1.json) |
| `eu-north-1` | [`ami-07db58c793ef3ca79`](releases/ec2-eu-north-1-x86_64-20261208-1.json) |
| `eu-south-1` | [`ami-0422dac7c4813c8fb`](releases/ec2-eu-south-1-x86_64-20261208-1.json) |
| `eu-south-2` | [`ami-08ab960e691bed109`](releases/ec2-eu-south-2-x86_64-20261208-1.json) |
| `eu-west-1` | [`ami-04b4d43d9f51641c9`](releases/ec2-eu-west-1-x86_64-20261208-1.json) |
| `eu-west-2` | [`ami-0997d60c66840d771`](releases/ec2-eu-west-2-x86_64-20261208-1.json) |
| `eu-west-3` | [`ami-0d35a83309551db39`](releases/ec2-eu-west-3-x86_64-20261208-1.json) |
| `il-central-1` | [`ami-061bc59e50c4d2bf6`](releases/ec2-il-central-1-x86_64-20261208-1.json) |
| `me-central-1` | [`ami-0da56d8051bbe35e8`](releases/ec2-me-central-1-x86_64-20261208-1.json) |
| `mx-central-1` | [`ami-0bdcd6e24c226fcd1`](releases/ec2-mx-central-1-x86_64-20261208-1.json) |
| `sa-east-1` | [`ami-0d60cbd3688024ba0`](releases/ec2-sa-east-1-x86_64-20261208-1.json) |
| `us-east-1` | [`ami-0c7701b4a14d1bea7`](releases/ec2-us-east-1-x86_64-20261208-1.json) |
| `us-east-2` | [`ami-08b7f8517fa2efa9a`](releases/ec2-us-east-2-x86_64-20261208-1.json) |
| `us-west-1` | [`ami-0ab1fac0a96afdc52`](releases/ec2-us-west-1-x86_64-20261208-1.json) |
| `us-west-2` | [`ami-03ca9da5814c0ede2`](releases/ec2-us-west-2-x86_64-20261208-1.json) |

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

- [ECS self-managed EC2 Nitro Sandbox parent AMI](https://github.com/Roslaan001/terraform-aws-ecs-ec2-nitro-sandbox-ami)
- [EC2 Nitro Sandboxes Terraform module](https://github.com/Roslaan001/terraform-aws-ec2-nitro-sandboxes)

## License

MIT
