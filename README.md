# EC2 Nitro Sandbox parent AMI

Packer pipeline for a public Amazon Linux 2023 EC2 parent AMI prepared to run AWS Nitro Sandboxes with Firecracker and an operator-managed launcher. It adds the Nitro Sandbox-capable kernel, Nitro Enclaves CLI, Firecracker, and jailer to AWS's current AL2023 kernel 6.18 image, then publishes unencrypted copies to selected AWS Regions.

## Image contents

- Amazon Linux 2023 kernel 6.18 source AMI for x86_64 or arm64
- `kernel6.18` at or above `6.18.51-120.162.amzn2023`, selected as the default boot kernel
- AWS Nitro Enclaves CLI
- Firecracker and jailer v1.18.0, checked against pinned SHA-256 values
- Configurable Nitro Sandbox memory pool, default 4 GiB
- IMDSv2 required and unencrypted EBS snapshots for public sharing

The memory pool is reserved from the parent instance's RAM at boot. Select an EC2 type with enough memory for the host and all planned sandboxes. Rebuild with a different memory-pool value from 1 to 16 GiB when needed.

## What the AMI does

The image prepares the EC2 **parent host**. It does not create a guest image, configure per-sandbox networking, launch or supervise sandboxes, relay attestation, or manage sandbox workloads. You provide those pieces with your own orchestrator. AWS documents these responsibilities and the supported instance requirements in [Run Nitro Sandboxes with Firecracker](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/nitro-sandboxes-run-firecracker.html).

## Build and publish

The GitHub Actions workflow uses GitHub OIDC to assume an AWS role. It starts a temporary Packer instance in your build subnet, builds the AMI, then copies it and optionally makes it public in target Regions. The temporary build instance and copied AMIs incur AWS charges.

Run **Build and publish EC2 Nitro Sandbox AMI** from the Actions tab. Provide the AWS role ARN, build Region, subnet, target Regions (or `all-enabled`), architecture, memory-pool size, and public-sharing choice. The IAM role must be trusted for this repository's GitHub OIDC subject and allow access to the public SSM base-image parameter plus the required EC2 build, copy, tagging, and AMI launch-permission operations.

The workflow attaches one JSON manifest for each successfully published Region to a GitHub Release. If a Region's EC2 endpoint is unavailable, the workflow skips it and lists it in the release notes. Use the AMI ID from the manifest for your Region and architecture.

## Launch

Launch the AMI on a Nitro Sandbox-capable EC2 instance type with Nitro Enclaves enabled. The AMI reserves its configured memory pool at boot. Provide an IAM instance profile if your launcher needs AWS APIs such as KMS attestation, and configure the networking and metadata protections described by AWS before starting guest code.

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
