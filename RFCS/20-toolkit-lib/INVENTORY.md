# Capability inventory: `@aws-cdk/toolkit-lib` and the `cdktn` CLI

> RFC number 20 is a placeholder chosen to avoid collisions with RFCs in open pull requests.

Companion to [`PROPOSAL.md`](PROPOSAL.md). Every row was read in source unless marked *(inferred)*.

**Sources.**
- **TL**: `packages/@aws-cdk/toolkit-lib/lib/` in [cdktn-io/aws-cdk-cli, branch `seam/deployment-engine`][tl]
  (commit `58eec105`), a fork of `aws/aws-cdk-cli`. Rows that are not about the deployment-engine
  addition describe code that the fork leaves as upstream has it.
- **CC**: `packages/@cdktn/cli-core/src/lib/` in [open-constructs/cdk-terrain at `cfc7853bb`][cc].
- **Core**: `packages/cdktn/src/` in the same commit.

**Classes.** **(a)** cloud neutral in concept; **(b)** specific to one cloud but separable behind an
interface; **(c)** specific to CloudFormation.

## `@aws-cdk/toolkit-lib`

| Capability | Class | Reference |
| --- | --- | --- |
| `Toolkit` class: one method per action, each taking an `ICloudAssemblySource` | mixed (below) | TL `toolkit/toolkit.ts` (2,145 lines; actions at 287-2012) |
| Assembly sources: `fromCdkApp`, `fromCdkAppDirectory`, `fromAssemblyBuilder`, `fromAssemblyDirectory`; cached assemblies; read/write lock on the output directory | a | TL `api/cloud-assembly/source-builder.ts:407,473,536,568` |
| Context store (`MemoryContext`, `CdkAppMultiContext`) and the missing-context loop: run the app, read `manifest.missing`, look the values up, run again, give up when the same keys repeat | a | TL `api/cloud-assembly/private/context-aware-source.ts:66-100` |
| Context provider registry and plugin providers (`registerContextProviderAlpha`) | a | TL `context-providers/index.ts:71-150`, `api/plugin/plugin.ts:141` |
| Context provider implementations: AMI, availability zones, VPC, SSM, hosted zone, load balancer, security group, KMS key, Cloud Control | b | TL `context-providers/*.ts` |
| `IIoHost` (`notify`, `requestResponse` with a default response), message levels and codes, spans; a non-interactive IoHost | a | TL `api/io/io-host.ts:3-16`, `api/io/io-message.ts:7-83` |
| Stack selection (patterns, stages, upstream/downstream expansion) and the work graph (concurrency, asset build and publish nodes ahead of their stack) | a | TL `api/cloud-assembly/stack-selector.ts`, `api/work-graph/work-graph-builder.ts:151-228` |
| `list`, `watch`, feature-flag report, notices, typed `ToolkitError` | a | TL `toolkit/toolkit.ts:627,1220-1294,2012` |
| Approval facts: permission-change type and destructive changes, carried by one approval request | a (facts); c (the template diff that computes them for CloudFormation) | TL `api/deployment-engine/private/engine-deployments.ts` (approval block) |
| Plugin host that loads modules by specifier | a | TL `api/plugin/plugin.ts:17-73` |
| Deployment-engine contract and dispatch (fork only): structural `IDeploymentEngine` with prepare, execute, discard, destroy, outputs, capabilities | a | TL `api/deployment-engine/deployment-engine.ts`, `api/deployment-engine/private/engine-deployments.ts` |
| Credentials: SDK provider, credential plugins, role assumption, environment resolution (`aws://account/region`) and placeholders | b | TL `api/aws-auth/`, `api/environment/`, `context-providers/index.ts:100-115` |
| Asset build and publish through `@aws-cdk/cdk-assets-lib` (S3, ECR, Docker; an `IAws` client interface) | b | `packages/@aws-cdk/cdk-assets-lib/lib/aws.ts:81-97`, `lib/publishing.ts:87` |
| Bootstrap version check, publishing roles, cross-account check against the bootstrap stack | b/c | TL `api/deployments/`, `api/environment/` |
| Asset garbage collection (in-use assets found from CloudFormation templates) | c (b for the storage side) | TL `api/garbage-collection/` |
| `bootstrap`, `deploy` (change sets, stack monitoring), `diff` (template diff), `drift`, `rollback`, `orphan`, `refactor`, resource import, hotswap, `validate`, `diagnose`, logs monitor | c | TL `toolkit/toolkit.ts:287,413,474,649,700,801,1532,1606,1668,1843`; `api/deployments/`, `api/hotswap/`, `api/refactoring/` |

Packaging facts that matter for reuse:
- The package depends on about 25 `@aws-sdk/*` clients, `@aws-cdk/cloudformation-diff` and `cdk-from-cfn`
  (TL `../package.json:87-127`).
- `package.json` exports only `.`, and the root index does not re-export `context-providers`, so the
  provider classes and `provideContextValues` cannot be imported directly. They are reachable through a
  `Toolkit` assembly source with lookups enabled.
- `ICloudAssemblySource.produce` is documented as not to be called by users of the library
  (TL `api/cloud-assembly/types.ts:7-8`); `Toolkit.synth` is the supported entry, and its stack selector
  accepts `failOnEmpty: false` (TL `api/cloud-assembly/stack-selector.ts:112`).
- Of `toolkit-lib`, `cdk-assets-lib`, `cloud-assembly-api` and `cloud-assembly-schema`, only the schema
  package is a jsii module (`"jsii"` key in each `package.json`).

## The `cdktn` CLI today

| Capability | Class | Reference |
| --- | --- | --- |
| Programmatic core `CdktfProject`: synth, diff, deploy, destroy, fetch outputs; events through an `onUpdate` callback; approval updates carry `approve`/`dismiss`/`stop` closures | a | CC `cdktf-project.ts:38-56,140-722` |
| Published as `@cdktn/cli-core`, with the note that its interfaces are not stable | a | CC `index.ts:3-4` |
| Front end: stream renderer over the core (no Ink dependency any more) | a | `packages/cdktn-cli/package.json`; `packages/cdktn-cli/src/bin/cmds/ui/deploy.ts` |
| Synth: run the `app` command with `CDKTF_OUTDIR`, `CDKTF_CONTEXT_JSON` and the `cdktn:bundlingStacks` key (deferred bundling, cdk-terrain#617); read `manifest.json` | a | CC `synth-stack.ts:93-155,238-278`; Core `manifest.ts:15-28` |
| Several stacks: order and parallelism from manifest `dependencies`; dependants checked on destroy | a | CC `helpers/stack-helpers.ts`, `cdktf-project.ts:563-615` |
| `Terraform` interface with one implementation, `TerraformCli`: init, plan with `-out`, apply, `output -json`, provider lock | a | CC `models/terraform.ts:132-171`, `models/terraform-cli.ts`, `terraform-provider-lock.ts` |
| Approval: reacts to the text of terraform's interactive prompts; Sentinel override (remote runs) | a, fragile | CC `models/deploy-machine.ts:132` (`handleLineReceived`) |
| Runs terraform in each stack's `workingDirectory`, `stacks/<id>` inside the output directory | a; conflicts with a read-only output | Core `manifest.ts:68`; CC `models/terraform-cli.ts:103,146` |
| Assets: hashing, staging, packaging and `IAssetBundler` in the construct library; no publish step in core or CLI | a | Core `assets.ts`, `asset-staging.ts:42-53`, `terraform-asset.ts` |
| Context lookups: none; `CDKTF_CONTEXT_JSON` is passed through to the app | — | CC `synth-stack.ts:136-150`; no `missing` field in Core `manifest.ts` |
| Credentials: none; terraform and its providers use the process environment | — | *(inferred)* no credential code in CC |
| Project tooling: `get`, `provider add/list/upgrade`, `init`, `convert`, watch (files listed in `cdktf.json`) | a | CC `get.ts`, `provider-add.ts`, `init.ts`, `watch.ts:14-20` |

[tl]: https://github.com/cdktn-io/aws-cdk-cli/tree/seam/deployment-engine/packages/@aws-cdk/toolkit-lib/lib
[cc]: https://github.com/open-constructs/cdk-terrain/tree/cfc7853bb0e98b2bd0143b660baf699fba838c2f/packages/@cdktn/cli-core/src/lib
