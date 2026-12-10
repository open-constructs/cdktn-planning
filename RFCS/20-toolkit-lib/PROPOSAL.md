# Proposal: `@cdktn/toolkit-lib`, a cloud-independent programmatic toolkit for CDK Terrain

> The number 20 is a placeholder, chosen to avoid colliding with RFCs that are still in open pull
> requests. It will be renumbered when this RFC is merged.

Status: **draft** · Code/architecture proposal. The evidence is source read directly; the capability
tables are in [`INVENTORY.md`](INVENTORY.md). Claims are marked **[src]** (read in source, with a
reference), **[docs]** (read in an issue, pull request or README) or **[inf]** (inferred). Nothing
was prototyped for this RFC, and effort is not estimated.

## Problem

The `cdktn` CLI synthesizes an app, then runs `terraform` or `tofu` for each stack in dependency order.
Everything it does is reachable only through the CLI's terminal front end. Three groups would gain
from the same work as a library:

1. **cdktn users on any cloud** who script deployments (CI steps, test harnesses, internal platforms)
   and today drive the binary and parse its output.
2. **Tools and products built on cdktn** that want synth, plan, approval and apply in-process, with their
   own UI, logging and approval policy.
3. **Construct libraries for other clouds** (the Azure library of the open RFC-07 in
   cdktn-planning#2 is one) that need run-time services such as lookups and asset upload without
   writing their own CLI.

The precedent is `@aws-cdk/toolkit-lib`: the AWS CDK CLI's actions (synth, context lookups, asset
publishing, deploy, destroy, diff, watch) as a TypeScript library with an `IIoHost` for messages and
approvals and a plugin host. Public AWS products embed it:

- Amplify Gen 2 builds its own `Toolkit` with an IoHost and SDK configuration [src][amplify-factory],
  and synthesizes through `fromAssemblyBuilder` with an in-memory context store [src][amplify-deployer].
- The AgentCore CLI builds a `Toolkit` and deploys an assembly from a directory through
  `fromAssemblyDirectory` [src][agentcore-toolkit].

`@aws-cdk/toolkit-lib` is tied to AWS and to CloudFormation: about 25 AWS SDK clients, a CloudFormation
template diff, change sets and stack monitoring [src] (INVENTORY.md). cdktn targets every cloud with a
Terraform provider, so it cannot reuse that library as its base. This RFC asks what a cloud-independent
equivalent would contain and how cloud specifics attach to it.

## Goals

- Every action of the `cdktn` CLI that touches stacks (synth, list, plan, deploy, destroy, output,
  watch) available as a TypeScript library with a stable, documented message contract.
- No cloud SDK and no cloud concept in the library. Cloud specifics live in separate packages that
  implement named extension points.
- The CLI becomes a thin front end over the library, so both stay in step.
- One terraform/tofu execution engine that other hosts can also run.

## Non-goals

- CloudFormation concepts: change sets, rollback, hotswap, stack refactoring, CloudFormation drift.
- Replacing the aws-cdk CLI for aws-cdk users, or arguing against a deployment-engine seam there.
  An aws-cdk user keeps `cdk`; a cdktn user uses `cdktn`. This RFC shares an engine package with
  that seam but does not depend on it.
- Project tooling (`init`, `convert`, `get`, `provider *`) in the library. It stays in the CLI.
- Changing where cdktn publishes assets by default. That is the subject of cdk-terrain#380.

## Findings: where cdktn stands today

### F1 — A programmatic core already exists

`CdktfProject` in `@cdktn/cli-core` implements synth, diff, deploy, destroy and output retrieval over
several stacks [src] (CC `cdktf-project.ts:140-722`). The package is published, with the note that its
interfaces are not stable [src] (CC `index.ts:3-4`). Progress reaches the caller as a union of update
objects through an `onUpdate` callback, and an approval update carries `approve`, `dismiss` and `stop`
closures [src] (CC `cdktf-project.ts:38-56`). The terminal front end no longer uses Ink; it renders a
stream over this core [src] (`packages/cdktn-cli/package.json`). So the starting point is re-layering,
not a new library [inf].

### F2 — Approval is decided by parsing terraform's prompt text

The deploy state machine watches terraform's output for "Do you want to perform these actions" and
similar strings, and raises an approval request when it sees them [src] (CC
`models/deploy-machine.ts:132`). A library caller cannot see the plan as data, cannot apply a policy such
as "ask only when permissions broaden", and depends on the wording of each binary version [inf].

### F3 — Terraform runs inside the output directory

Each stack's `workingDirectory` is `stacks/<id>` inside the output directory [src] (Core
`manifest.ts:68`), and `TerraformCli` runs every command there [src] (CC `models/terraform-cli.ts:103,146`).
State of the local backend, `.terraform/` and plan files therefore live in the synthesized output. A
library whose callers synthesize to temporary or shared directories needs a workspace that outlives the
output and an output that can be read-only [inf].

### F4 — No context lookups

The CLI passes `CDKTF_CONTEXT_JSON` through to the app and has no notion of a value the app could not
compute [src] (CC `synth-stack.ts:136-150`). The cdktn manifest has no field for missing context [src]
(Core `manifest.ts:15-28`). For native cdktn apps Terraform data sources cover most lookups at plan time
[inf]; synth-time lookups matter for apps whose structure depends on the answer (for example the number
of availability zones) and for aws-cdk apps.

### F5 — No publish step

The construct library hashes, stages, packages and bundles assets (`AssetStaging`, `IAssetBundler`) and
defers bundling for stacks a command does not target (cdk-terrain#617) [src] (Core `assets.ts`,
`asset-staging.ts:42-53`). Nothing in core or the CLI uploads an asset; publishing is expected to happen
as Terraform resources at apply time (see [Assets](#7-assets-relation-to-cdk-terrain380-and-339)).

### F6 — A neutral engine contract has been prototyped elsewhere

The public fork `cdktn-io/aws-cdk-cli` (branch `seam/deployment-engine`) adds to `@aws-cdk/toolkit-lib`
an `IDeploymentEngine` contract whose types are plain strings, booleans, records and functions, so an
engine can implement it without importing the toolkit [src] (TL
`api/deployment-engine/deployment-engine.ts:1-7`). A terraform/tofu engine for it lives in
`cdktn-io/cdktn-awscdk-backend` (`engine/`): it copies each stack into a workspace outside the output
directory, runs `plan -json -out`, reads `show -json`, classifies the plan for approval, applies the
saved plan and reads `output -json` [docs][backend-cli]. That engine is the deploy half this RFC needs
[inf].

## Design

### 1. Actions

Methods on a `Toolkit` class, each taking an assembly source and a stack selection:

| Action | Behaviour |
| --- | --- |
| `synth` | Run the app, perform context lookups for `missing` entries and run again until none remain or the same keys repeat |
| `list` | Stacks with environment, engine and dependencies |
| `plan` (CLI `diff`) | Per selected stack: `plan -out` plus `show -json`; returns a typed change model and rendered text; works on several stacks |
| `deploy` | Per stack in dependency order: publish out-of-band assets, prepare (plan), ask for approval through the IoHost, apply exactly the approved plan, read outputs |
| `destroy` | Reverse order; the destroy plan is shown in the approval request |
| `output` | Current outputs of selected stacks |
| `watch` | Synth plus deploy on file changes |
| `refresh` | `plan -refresh-only`; reports drift between state and real resources |
| `publishAssets` | The asset step alone |

Later candidates: `import` (import blocks), `bootstrap` (delegated to cloud packages, for asset
destinations and state backends).

### 2. The manifest it reads

cdktn's `manifest.json` gains optional fields, so existing apps keep working:

| Field | Level | Meaning |
| --- | --- | --- |
| `environment` | stack | A URI whose scheme names the cloud: `aws://<account>/<region>`, `azure://<subscription>/<location>`, `gcp://<project>/<region>`. Opaque to the toolkit; resolved by the cloud package that owns the scheme |
| `assets` | stack | Path of a staged-asset manifest and the id of the publisher that handles it, for assets published before apply |
| `engine` | stack | Binary constraints (`terraform`, `opentofu` versions) |
| `missing` | top | Missing context entries: `key`, namespaced `provider` (for example `aws:vpc-provider`), `props` — the shape of the cloud-assembly schema's `MissingContext` |

An **assembly reader** extension lets a cloud package present another format as stacks. The AWS package
uses it to read an aws-cdk cloud assembly ([§6](#6-the-aws-plug-in)).

### 3. IoHost

Adopt the structural shape of `@aws-cdk/toolkit-lib`'s `IIoHost`: `notify(message)` and
`requestResponse(request)` with a default response, message levels, codes and spans [src] (TL
`api/io/io-host.ts:3-16`, `api/io/io-message.ts`), under a cdktn code namespace. Approval becomes a
request carrying `noOp`, the destructive changes (delete, replace, forget) and a permission
classification, instead of the closures of F1. Keeping the same shape lets one IoHost implementation
serve both libraries [inf].

### 4. Engine

The toolkit drives each stack through an engine interface modelled on the fork's `IDeploymentEngine`
(capabilities, prepare, execute, discard, destroy, outputs) [src] (TL
`api/deployment-engine/deployment-engine.ts`). The terraform/tofu engine from
`cdktn-io/cdktn-awscdk-backend` and cdktn's `TerraformCli` merge into one package that both hosts run:
the aws-cdk CLI with a deployment-engine seam, and `@cdktn/toolkit-lib` [inf]. A remote-run engine
(a hosted Terraform runner) would be a second implementation of the same interface [inf]. The workspace
lives outside the output directory (`.cdktn/<engine>/<environment>/<stack>/`), as the existing engine's
does [docs][backend-cli].

### 5. Extension points

| Extension point | Interface (sketch) | What a cloud package implements |
| --- | --- | --- |
| Context lookups | `IContextProvider.getValue(props, environment, credentials)`, registered by provider id | Lookups whose answers shape the synthesized configuration (AWS: VPCs, availability zones, AMIs, SSM parameters; Azure/GCP: locations, zones) |
| Out-of-band asset publishing | `IAssetPublisher.publish(manifest, environment, credentials, io)`: idempotent, skips what is present, runs before plan | Uploads to object storage and image registries for assets that must exist before apply |
| Credentials | `ICredentials.forEnvironment(environment, purpose)` returning environment variables and an expiry; purpose is lookup, publish, plan or apply | The cloud's default credential chain and optional role or identity impersonation, handed to the child process as environment variables |
| Change classification | `IChangeClassifier.classify(resourceChange)` returning `none`, `non-broadening` or `broadening` | Tables of permission-bearing resource types per provider (IAM policies and roles, role assignments, IAM bindings, security groups, key policies). The neutral default reports destructive changes from plan actions and treats anything unknown as `broadening` |
| State backend | `IBackendResolver.coordinates(stack, environment)` and an optional `bootstrap(environment)` | Fill backend keys from templates (bucket or container per account and region) and create the backend storage |
| Assembly reader | `IAssemblyReader.read(directory)` returning stack descriptors | Other synthesized formats (AWS: an aws-cdk cloud assembly) |

The library ships neutral defaults for each: no lookups, no publishers, the process environment as
credentials, the conservative classifier, backends as written in the configuration.

### 6. The AWS plug-in

| Piece | Reused from aws-cdk, as published libraries | New code |
| --- | --- | --- |
| Synth and lookups of an aws-cdk app | `Toolkit.fromCdkApp(app, { lookups: true })` and `Toolkit.synth` with `failOnEmpty: false` [src] (TL `api/cloud-assembly/source-builder.ts:536`, `stack-selector.ts:112`) | Assembly reader for the stacks the app wrote |
| Lookups for native cdktn apps | The same providers, reachable only through a `Toolkit` assembly source, because the provider classes are not exported [src] (INVENTORY.md) | An adapter that presents the cdktn app as an assembly source, or a request to export the providers |
| Asset publishing | `@aws-cdk/cdk-assets-lib`: reads an asset manifest by path, builds and pushes Docker images, uploads files, fills account and region placeholders, skips existing objects [src] (`cdk-assets-lib/lib/index.ts`, `aws.ts:81-97`) | Wrapper that maps its progress to the IoHost |
| Credentials | AWS SDK credential providers | Environment-variable hand-off to terraform |
| Classifier, backend | — | AWS permission tables; S3 backend coordinates |

**One consumer: aws-cdk apps synthesized to Terraform.** `cdktn-io/cdktn-awscdk-backend` lets an
unmodified aws-cdk app synthesize Terraform JSON through a synthesis-backend seam in a fork of
`aws-cdk-lib`. Its output already uses stock formats for everything a deploy tool needs:

- missing context goes into `manifest.json` `missing` through the stock `session.assembly.addMissing`;
  the list comes from the seam's `SynthesisBackendSupportBeta1.missingContext(stack)` [src][backend-synth-missing];
- assets go into a standard asset manifest built with the public `AssetManifestBuilder` [src][backend-synth-assets];
- stacks appear twice: as `cdk:deployable` artifacts, which are not in the stock cloud-assembly schema
  [src][backend-synth-deployable], and in the cdktn manifest under `cdk.out/terraform/` [docs][backend-cli].

So with the AWS plug-in, `cdktn deploy` could drive such an app without a fork of the aws-cdk CLI [inf]:
lookups through toolkit-lib's loop, assets through `cdk-assets-lib`, stacks from the cdktn manifest,
execution through the shared engine. What remains needed from aws-cdk is the library seam in
`aws-cdk-lib` (backend selection and access to a stack's missing context) [src]. A deployment-engine seam
in the aws-cdk CLI is needed only for `cdk deploy` to handle these stacks, which is that project's
concern, not this RFC's. Caveats: asset garbage collection in the aws-cdk CLI counts only assets named
in CloudFormation templates and must not run on shared buckets [docs][backend-cli]; manifest
`dependencies` hold construct paths while cdktn's scheduler compares stack names, which agree only for
top-level stacks [inf].

### 7. Assets: relation to cdk-terrain#380 and #339

cdk-terrain#380 proposes that publishing happens **in the construct tree, at apply time**: a publisher
interface `IAssetPublisher.publish(id, StagedAsset): AssetReference` emits ordinary Terraform resources,
"no new CLI phase" is added, and cloud publishers are sibling interfaces because jsii rejects a
sub-interface that narrows a return type (JSII5015) [docs]. The follow-up comment there sketches an
image publisher (`IImagePublisher`, `ImageReference`) and leaves the phase model for container images
open [docs]. #339 carries the Docker bundling part of that work; the identity, staging and bundling
interfaces landed in #371, #433 and #442 [docs].

A toolkit publish step is in tension with that model. Stated plainly: if every asset is published by a
Terraform resource, the toolkit has nothing to publish, and adding a step invites a second way to do
the same thing. This RFC therefore limits the toolkit step to cases #380 leaves to something other than
a Terraform resource:

1. **Out-of-band publishing** ("level 1" in #380: cdktn keeps identity, writes a manifest of staged
   assets, an external step publishes them). The toolkit step would be that external step when the user
   wants one command.
2. **Container images**, whose phase #380 leaves open. Pushing before plan keeps Docker off the apply
   machine [inf].
3. **aws-cdk apps through the bridge**, whose assets must be in S3 or ECR before apply, as described in
   their asset manifest.

The construct-level publisher interfaces of #380 and the toolkit-level publisher should share one
vocabulary (asset hash, staged path, packaging), and the level-1 manifest is the natural hand-over
between them [inf]. The cloud-neutral interface names (for object storage and container images) are not
settled anywhere this RFC could find; see [Open questions](#open-questions).

### 8. jsii

`@aws-cdk/toolkit-lib` itself is not a jsii module; of its neighbours only `cloud-assembly-schema` is
[src] (INVENTORY.md). This RFC proposes the same split: the library is TypeScript only, and the
**manifest** is language-neutral (a JSON schema, optionally with jsii structs), so construct libraries
in every language can write it. Users of Python, Java, C# and Go keep running the `cdktn` binary [inf].

If jsii were required, it would constrain the design: no generic message types (`IoMessage<T>`); string
unions become enums and result unions become classes; no top-level functions (jsii drops them silently,
as noted in #380); no `AbortSignal`, `AsyncIterable` or other Node types in signatures; no redeclared
interface members (JSII5015); plugins loaded by module specifier do not apply to host-language
implementations; every message crosses the jsii process boundary. Whether host-language implementations
of asynchronous callbacks such as `requestResponse` work well under jsii was not examined.

## Alternatives considered

| | (A) Extract from the cdktn CLI and add extension points (proposed) | (B) Build on `@aws-cdk/toolkit-lib` with a deployment-engine seam | (C) Keep separate CLIs; share only small libraries |
| --- | --- | --- | --- |
| Starting point | `CdktfProject` (F1) and the existing terraform engine (F6) | The fork in `cdktn-io/aws-cdk-cli`: 78 files, +3,066/−86 lines including tests over upstream [src] | The engine package and an approval classifier |
| Depends on, outside cdktn | The `aws-cdk-lib` seam, for the aws-cdk consumer only; `toolkit-lib` and `cdk-assets-lib` releases for the AWS plug-in | Upstream acceptance of the seam, or a permanent fork; every user installs the AWS SDK clients | The aws-cdk CLI fork, for aws-cdk users |
| Cloud independent | Yes | No: environments and credentials are resolved the AWS way for every stack [src] (TL `context-providers/index.ts:100-110`) | n/a |
| Main risk | Scope growth toward the AWS library's breadth | Fork drift; Azure and GCP users carry AWS dependencies | Two front ends drift apart |
| Who benefits | cdktn users on every cloud; aws-cdk users targeting Terraform; TypeScript embedders | aws-cdk users who keep `cdk deploy` | aws-cdk users first |

(A) is proposed because cloud independence is the goal and rules (B) out as a base, and because most of
(A) exists already. Its first phase is (C)'s shared engine package, so the aws-cdk path keeps working
at no extra cost.

## Phases

1. **Engine package.** Merge the terraform/tofu engine of `cdktn-io/cdktn-awscdk-backend` with
   `TerraformCli`: workspaces outside the output directory, plan JSON, approval classification, saved-plan
   apply, interrupt handling. `cdktn` and the aws-cdk engine plugin both consume it.
2. **IoHost and approval in `@cdktn/cli-core`.** Replace prompt parsing (F2) and the `onUpdate` closures
   (F1) with IoHost messages and requests; the CLI front end becomes an IoHost.
3. **Library surface.** Publish `@cdktn/toolkit-lib` with the actions of §1 and neutral defaults for every
   extension point; mark the surface experimental until two external consumers use it.
4. **Manifest fields** (§2) in `cdktn` core, written by `TerraformStack` and by hosted synthesis.
5. **AWS plug-in**: lookups, assets, credentials, classifier, backend, assembly reader (§6).
6. **Further cloud packages** once the publisher interfaces of #380 exist for their storage services.

## Risks

1. **The asset model.** A toolkit publish step may go unused by native apps or read as reversing #380's
   apply-time model. Mitigation: confine it to the three cases of §7 and agree that with maintainers
   before building it.
2. **Upstream dependence of the AWS plug-in.** Its value for aws-cdk apps rests on a library seam in
   `aws-cdk-lib` that is not upstream, and on `toolkit-lib` internals that are not exported (the context
   providers). The core library carries no such dependency.
3. **Breadth.** `@aws-cdk/toolkit-lib`'s `Toolkit` class is 2,145 lines with about 15 actions [src]. Without
   a fixed action list the library could stall half-built with an unstable API. Mitigation: the action
   list of §1, and experimental status until consumers exist.

## Open questions

1. Do maintainers accept a toolkit-level publish step for the three cases of §7, or should level-1
   publishing stay entirely outside cdktn?
2. Naming and shape of the cloud-neutral publisher interfaces: #380 and #339 define `IAssetPublisher`
   and sketch `IImagePublisher`; are separate "object storage" and "container image storage" interfaces
   intended, and should the toolkit-level publisher reuse their names?
3. Who owns container images: construct-level publishers at apply time, or the toolkit before plan?
4. Should the manifest fields of §2 live in cdktn's `manifest.json`, or should cdktn adopt the
   cloud-assembly format with a deployable artifact type?
5. Is the IoHost shape of `@aws-cdk/toolkit-lib` the right contract to mirror, or should cdktn define its
   own message set?
6. Where does this sit relative to the event sinks of RFC-08 (cdktn-planning#5) and the runtime services
   of RFC-06/RFC-07 (cdktn-planning#2)? Both put new run-time behaviour in the execution engine.
7. Do native cdktn apps need synth-time lookups at all, given Terraform data sources?

## Evidence and effort

Read in source: `@cdktn/cli-core` and `cdktn` core at `cfc7853bb`; `@aws-cdk/toolkit-lib`,
`@aws-cdk/cdk-assets-lib` and the cloud-assembly packages on the `seam/deployment-engine` branch of
`cdktn-io/aws-cdk-cli`; `bridge/src/` and `docs/cli.md` of `cdktn-io/cdktn-awscdk-backend` at
`4d5b16ab`; the embedding code of `aws-amplify/amplify-backend` and `aws/agentcore-cli` at the commits
linked below. Read in issues and pull requests: cdk-terrain#380, #339, #371, #433, #442, #617.

Inferred, not verified: that the existing engine merges cleanly with `TerraformCli`; that `Toolkit.synth`
with `failOnEmpty: false` returns a usable assembly for a bridge-synthesized app (the engine docs describe
the aws-cdk CLI path, not this one); that one IoHost can serve both libraries. Nothing was prototyped for
this RFC, and no effort estimate is given.

## Sources

- [open-constructs/cdk-terrain at `cfc7853bb`](https://github.com/open-constructs/cdk-terrain/tree/cfc7853bb0e98b2bd0143b660baf699fba838c2f) — `packages/@cdktn/cli-core`, `packages/cdktn`
- [cdk-terrain#380](https://github.com/open-constructs/cdk-terrain/issues/380), [#339](https://github.com/open-constructs/cdk-terrain/pull/339), [#371](https://github.com/open-constructs/cdk-terrain/pull/371), [#433](https://github.com/open-constructs/cdk-terrain/pull/433), [#442](https://github.com/open-constructs/cdk-terrain/pull/442), [#617](https://github.com/open-constructs/cdk-terrain/pull/617)
- [cdktn-io/aws-cdk-cli, branch `seam/deployment-engine`](https://github.com/cdktn-io/aws-cdk-cli/tree/seam/deployment-engine) — fork of [aws/aws-cdk-cli](https://github.com/aws/aws-cdk-cli)
- [cdktn-io/cdktn-awscdk-backend](https://github.com/cdktn-io/cdktn-awscdk-backend) — bridge and terraform engine
- cdktn-planning [#2](https://github.com/open-constructs/cdktn-planning/pull/2) (RFC-06, RFC-07) and [#5](https://github.com/open-constructs/cdktn-planning/pull/5) (RFC-08)

[amplify-factory]: https://github.com/aws-amplify/amplify-backend/blob/9dd1a62c9bce62990a656e450c05c5fa5e67ca2c/packages/backend-deployer/src/cdk_deployer_singleton_factory.ts#L67-L78
[amplify-deployer]: https://github.com/aws-amplify/amplify-backend/blob/9dd1a62c9bce62990a656e450c05c5fa5e67ca2c/packages/backend-deployer/src/cdk_deployer.ts#L252-L268
[agentcore-toolkit]: https://github.com/aws/agentcore-cli/blob/71bc7608f525b789ff31cc3837c13e5da0bd1cc1/src/core/project/backends/cdk/toolkit.ts#L218-L246
[backend-cli]: https://github.com/cdktn-io/cdktn-awscdk-backend/blob/4d5b16ab3fba5e3d920944eaba9b03e32fca543b/docs/cli.md
[backend-synth-missing]: https://github.com/cdktn-io/cdktn-awscdk-backend/blob/4d5b16ab3fba5e3d920944eaba9b03e32fca543b/bridge/src/synthesizer.ts#L354-L362
[backend-synth-assets]: https://github.com/cdktn-io/cdktn-awscdk-backend/blob/4d5b16ab3fba5e3d920944eaba9b03e32fca543b/bridge/src/synthesizer.ts#L259
[backend-synth-deployable]: https://github.com/cdktn-io/cdktn-awscdk-backend/blob/4d5b16ab3fba5e3d920944eaba9b03e32fca543b/bridge/src/synthesizer.ts#L164-L198
