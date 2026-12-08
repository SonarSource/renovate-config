# @SonarSource/renovate-config

[Shareable config](https://renovatebot.com/docs/config-presets/) for Renovate.

## Presets

## Rebase policy

The shared `default` preset sets `rebaseWhen` to `conflicted`. With this policy, Renovate:

- **Rebases on conflict** -- automatically rebases a PR branch when a merge
  conflict with the default branch is detected.
- **Does not rebase on every base-branch update** -- avoids rebasing every time the
  default branch moves forward, which limits CI spikes when many Renovate PRs are
  open.

Renovate still updates open PRs when newer dependency versions are released; that
behavior is independent of `rebaseWhen`.

If a manual rebase is still needed, use the Renovate UI:

1. Open [developer.mend.io](https://developer.mend.io/) and log in with GitHub.
2. Select the `Renovate` app (not `Forking Renovate`).
3. Open your repository and the target Renovate PR.
4. Trigger a manual rebase from the UI (Rebase action).

### [`default`](default.json)

```json
  "extends": ["github>SonarSource/renovate-config"]
```

#### Dependency grouping

To reduce Renovate PR volume, the shared `default` preset groups updates by manager using `packageRules`.
Manager-based groups currently include: `github-actions`, `maven`, `gradle` (including `gradle-wrapper`), `npm`, `poetry`, `pipenv`, `pip_requirements`, `nuget`, `terraform`, `helmfile`, and `mise`.
The preset also includes an additional non-manager grouping rule that groups all `mise` updates together.

#### Temporary pause for HashiCorp updates

The shared preset temporarily disables the entire `terraform` manager in response to
[HCSEC-2026-64](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844).
This also pauses third-party Terraform providers and modules. Registry module and provider
updates are paused across managers, including Terragrunt. HashiCorp has not identified
evidence that published releases were compromised; the pause is a precaution during its investigation.

Other managers remain active. Targeted rules pause HashiCorp GitHub releases, tags and
actions, HashiCorp Docker images, the `vault` chart from `https://helm.releases.hashicorp.com`,
and HashiCorp tool aliases in mise and asdf. These aliases include Terraform, Vault,
Consul, Nomad, Packer, Boundary,
Waypoint, Vagrant, terraform-ls, Sentinel and HCP. The pause also covers the StepSecurity
copy of `setup-terraform`, so action replacement cannot bypass it. Unrelated tools and
packages remain subject to the existing update policy.

Consumer repositories can override shared settings. Private mirrors, renamed packages
and custom download sources with different identities need a separate check by their owners.

There is no automatic expiry. A maintainer must review HashiCorp follow-up guidance and
confirm that automated upgrades can resume after the investigation and relevant credential
remediation. Then remove `terraform.enabled: false` and the temporary HashiCorp package
rules from `default.json` in a reviewed change. Keep the existing grouping and replacement rules.

#### Maven registries

Maven and Gradle dependency version lookups use Repox through Renovate's Maven datasource. Internal SonarSource release artifacts keep their dedicated registry. This routing applies to both Mend-hosted and self-hosted Renovate, independently of Maven and Gradle build settings.

#### Authentication

Provides authentication credentials to https://repox.jfrog.io and to the production JFrog Edge at https://repox.sonar.build, so repositories can reference either host. Default lookups go through https://repox.jfrog.io. The following package managers were tested for compatibility: `npm`, `maven`, `gradle`, `pipenv`, `poetry`, `nuget`, and `uv`.

The preset reads credentials from the `REPOX_TOKEN` Renovate secret. Self-hosted and local runs must supply this secret or equivalent `hostRules` credentials. For local runs, see [local testing](#local-testing).

### [`dev-infra-squad`](dev-infra-squad.json)
```json
  "extends": ["github>SonarSource/renovate-config:dev-infra-squad"]
```

Enables the `github-actions` manager and `custom` managers for updating Amazon Machine Images, Cirrus CI modules, and Cirrus CI CLI.

#### AWS Machine Images in Terraform and Packer projects

Replaces version strings in `*.pkrvars.hcl` and `*.tfvars` files.

##### Example

```bash
# amiFilter=[{"Name":"image-type","Values":["machine"]},{"Name":"name","Values":["sonar-image"]},{"Name":"state","Values":["available"]},{"Name":"is-public","Values":["false"]}]
# currentImageName=sonar-image-1.0
sonar_ami_id = "ami-123456789012"

amis = {
  # amiFilter=[{"Name":"image-type","Values":["machine"]},{"Name":"name","Values":["sonar-image"]},{"Name":"state","Values":["available"]},{"Name":"is-public","Values":["false"]}]
  # currentImageName=sonar-image-1.0
  "ubuntu-20.04" = "ami-123456789012"
}
```

- amiFilter: Use
  the [DescribeImages filter parameter](https://docs.aws.amazon.com/AWSJavaScriptSDK/v3/latest/client/ec2/command/DescribeImagesCommand/) in
  minified JSON format.
- currentImageName: The name of the current image. Managed by renovate.
- image_id: The ID of the current image. Managed by renovate.

#### AWS Machine Images in Helm gotmpl files

Replaces AMI IDs in Helm `*.gotmpl` files (e.g. Karpenter EC2NodeClass values). Uses the same `aws-machine-image` datasource.

##### Example

```yaml
# renovate: amiFilter=[{"Name":"image-type","Values":["machine"]},{"Name":"name","Values":["sonar-amazon-eks-node-1-32 *"]},{"Name":"state","Values":["available"]},{"Name":"is-public","Values":["false"]}]
# currentImageName=sonar-amazon-eks-node-1-32 2026-02-09T14-00-00.000000Z
{{- $karpenter_ami_id := "ami-0b900a757ae0f2a4c" }}
```

- Supports both `# amiFilter=` and `# renovate: amiFilter=` prefixes
- `currentImageName`: Image name and timestamp. Managed by Renovate
- The Go template variable (`$var := "ami-xxx"`) is automatically updated

#### AWS Machine Images in CDK projects

Replaces version strings in `cdk.context.json` files. Works
with [LookupMachineImage](https://docs.aws.amazon.com/cdk/api/v2/python/aws_cdk.aws_ec2/LookupMachineImage.html). Only the `name` parameter
is used by the manager. Any additional parameters such as `filters` are ignored.

#### ghcr.io Docker images in Cirrus CI YAML file

Replaces ghcr.io Docker images version in `.cirrus.yaml`, `.cirrus.yml`.

##### Example

```yaml
  image: ghcr.io/cirruslabs/cirrus-cli:v0.106.0
```
or
```yaml
  image: ghcr.io/cirruslabs/cirrus-cli@sha256:d3fab24e08d1fd7f85826dc1513186bb5423710fdd497e6d9b85debd08d88b42 # v0.106.0
```

#### GitHub Runners ECR Images in YAML files

Replaces Amazon ECR Docker image versions in the GitHub runners configuration file located in `infra/applications/github-runners/values/config.yaml`.

##### Example

```yaml
RunnerImage: "275878209202.dkr.ecr.eu-central-1.amazonaws.com/base:20241201123456"
```

- `depName`: The ECR repository URL (e.g., `275878209202.dkr.ecr.eu-central-1.amazonaws.com/base`)
- `currentValue`: The current image tag in timestamp format (e.g., `20241201123456`)
- The manager automatically detects and updates the ECR image tags to their latest available versions

### [`languages-team`](languages-team.json)
```json
  "extends": ["github>SonarSource/renovate-config:languages-team"]
```

Enables the `custom` manager for replacing version strings in `snapshot-generation.sh`.

##### Example

```bash
# renovate: datasource=github-releases depName=SonarSource/sonar-kotlin
export KOTLIN_VERSION=2.15.0.2579
```

- `datasource`: The renovate datasource. Should be **github-releases**.
- `depName`: GitHub owner/repo name to check for new releases.
- after the `export` directive use a descriptive variable name for storing the release version. The version number in the format
  of `MAJOR.MINOR.PATCH.BUILD` and is managed by Renovate.

### [`quality-platform-analysis-squad`](quality-platform-analysis-squad.json)
```json
  "extends": ["github>SonarSource/renovate-config:quality-platform-analysis-squad"]
```

Shared preset for Core Languages & Parsers repositories. It extends the shared `default` preset, keeps `minimumReleaseAgeBehaviour: "timestamp-optional"`, creates PRs immediately, keeps `rebaseWhen: "never"`, adds the `dependencies` label, and enables only `github-actions`, `maven`, `nuget`, `gradle`, `gradle-wrapper`, `npm`, `cargo`, `dockerfile`, `pre-commit`, `mise`, and `pep621`.

On top of the shared default behavior, it:

- disables grouping by default
- leaves `SonarSource/**` GitHub Actions on floating major refs such as `@v3`
- schedules `jdx/mise` binary updates before 04:00 on the first day of each month, in the inherited timezone (`CET`), and prevents existing branches from updating outside that window; the inherited minimum release age still applies
- groups MSTest dependencies, including `Verify.MSTest`
- groups `Google.Protobuf` with `Grpc.Tools`
- keeps `FluentAssertions` below `8.0.0` due to change to paid license
- groups Sonar parent POM updates
- groups Roslyn dependencies
- groups Python dependencies

The monthly mise policy applies to the binary package `jdx/mise`, including versions selected by `mise-action`. It does not change the schedule for the `jdx/mise-action` action itself or tools declared in `mise.toml`. Urgent mise fixes can be requested explicitly through the Dependency Dashboard without waiting for the monthly window.

## Development

### Prerequisites

- NodeJS
- [Renovate CLI](https://www.npmjs.com/package/renovate)

### Local Testing

Make changes in your local `.github/renovate.json` file. You might want to reference a shareable config from a branch:

```json
    "extends": ["github>SonarSource/renovate-config:dev-infra-squad#feat/BUILD-1234"]
```


then run Renovate locally:

```bash
GITHUB_COM_TOKEN=$(gh auth token) LOG_LEVEL=debug npx -- renovate --platform=local --secrets '{"REPOX_TOKEN": "${REPOX_TOKEN}"}'
```
