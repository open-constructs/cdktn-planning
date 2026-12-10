# Proposal: `@cdktn/toolkit-lib`, a cloud-independent programmatic toolkit for CDK Terrain

> The number 20 is a placeholder, chosen to avoid colliding with RFCs that are still in open pull
> requests. It will be renumbered when this RFC is merged.

Status: **draft** · Code/architecture proposal. The evidence is source read directly; the capability
tables are in [`INVENTORY.md`](INVENTORY.md). Claims are marked **[src]** (read in source, with a
reference), **[docs]** (read in an issue, pull request or README) or **[inf]** (inferred). Nothing
was prototyped for this RFC, and effort is not estimated.

## Problem

The `cdktn` CLI synthesizes an app, then runs `terraform` or `tofu` for each stack in dependency order.
Everything it does is reachable only through the CLI's terminal front end, or through `@cdktn/cli-core`,
whose index says its interfaces are not stable [src] (CC `index.ts:3-4`). Three groups would gain from
the same work as a documented library:

1. **cdktn users on any cloud** who script deployments (CI steps, test harnesses, internal platforms)
   and today drive the binary and parse its output.
2. **Tools built on cdktn** that want synth, plan, approval and apply in-process, with their own UI,
   logging and approval policy. RFC-09 (cdktn-planning#7) already names a harness built on
   `CdktfProject` as its long-term direction [docs].
3. **Construct libraries for other clouds**, which may need run-time services such as an upload step
   without writing their own CLI. An Azure construct library already uploads staged assets with the
   Azure CLI during synth and asks for a supported hook to do so (cdk-terrain#613) [docs]. That RFC-07
   (cdktn-planning#2) would want such services is an inference from its "runtime services" line [inf].

The precedent is `@aws-cdk/toolkit-lib`: the AWS CDK CLI's actions as a TypeScript library with an
`IIoHost` for messages and approvals and a plugin host. Public AWS products embed it:

- Amplify Gen 2 builds its own `Toolkit` with an IoHost and SDK configuration [src][amplify-factory],
  and synthesizes through `fromAssemblyBuilder` with an in-memory context store [src][amplify-deployer].
- The AgentCore CLI builds a `Toolkit` and deploys an assembly from a directory through
  `fromAssemblyDirectory` [src][agentcore-toolkit].

`@aws-cdk/toolkit-lib` is tied to AWS and to CloudFormation (23 `@aws-sdk/*` packages, a CloudFormation
template diff, change sets) [src] (INVENTORY.md). cdktn targets every cloud with a Terraform provider,
so it cannot use that library as its base.

## What this RFC asks maintainers to accept

Three things, each with a consumer today:

1. **A shared terraform/tofu engine package**: plan to a saved plan file, read it as JSON, apply exactly
   that plan, outputs, interrupts. Consumers: the `cdktn` CLI; RFC-08's Tier B, which needs the same
   saved-plan `apply -json` change; the terraform engine of the aws-cdk bridge ([§6](#6-consumer-example-aws-cdk-apps-synthesized-to-terraform)).
2. **An IoHost with plan-JSON approval** in `@cdktn/cli-core`, replacing approval by prompt parsing and
   the `onUpdate` closures. Consumers: the CLI front end; RFC-08's event stream; RFC-09's `cdktn test`
   reporter.
3. **A documented library surface over `CdktfProject`** (the actions of [§3](#3-library-surface)), which
   is the "semver'd subset of `@cdktn/cli-core`" RFC-09 names as a prerequisite [docs].

Everything else in this document (manifest fields, extension points, an asset step) is a **candidate**,
to be added only when the named consumer exists, as the constitution's Principle I asks: "Abstractions
are earned through repetition (Rule of Three), not anticipated" [src] (`.specledger/memory/constitution.md:42`).

## Goals

- The stack-touching actions of the CLI available as a TypeScript library with a documented message
  contract; the CLI becomes a thin front end over it.
- No cloud SDK and no cloud concept in the library.
- No usage metrics and no error reporting from the library itself (see F7).
- One terraform/tofu engine that other hosts can also run.

## Non-goals

- CloudFormation concepts: change sets, rollback, hotswap, stack refactoring.
- Replacing the aws-cdk CLI for aws-cdk users, or arguing against a deployment-engine seam there. An
  aws-cdk user keeps `cdk`; a cdktn user uses `cdktn`. They can share the engine package.
- Project tooling (`init`, `convert`, `get`, `provider *`) in the library.
- Changing where cdktn publishes assets by default. That direction is set in cdk-terrain#380 ([§5](#5-assets-relation-to-cdk-terrain380-and-339)).
- A per-stack cloud environment or credentials model (an open question, not a field; see [§4](#4-manifest-candidate-fields)).
- Renaming `cdktf.json`, `CDKTF_*` variables or `CdktfProject`.

## Findings: where cdktn stands today

All references are to cdk-terrain at `cfc7853bb`; details in INVENTORY.md.

### F1 — A programmatic core already exists

`CdktfProject` implements synth, diff, deploy, destroy and output retrieval [src] (CC
`cdktf-project.ts:140-722`). Deploy and destroy handle several stacks in dependency order; `diff`
handles one (`getSingleStack`) [src] (CC `cdktf-project.ts:405-415`). Progress reaches the caller as a
union of update objects through `onUpdate`, and an approval update carries `approve`, `dismiss` and `stop`
closures [src] (CC `cdktf-project.ts:38-56`). The front end no longer uses Ink (cdk-terrain#264) [docs].

### F2 — Approval comes from terraform's prompt text, and deploy applies without a saved plan

The deploy state machine watches the output for "Do you want to perform these actions" and similar
strings [src] (CC `models/deploy-machine.ts:132-166`). `deploy` runs `apply` directly, with no plan
file [src] (CC `models/deploy-machine.ts:404-412`); `plan -out` is used only by `diff`, and not for stacks
with a `remote` backend or a `cloud` block [src] (CC `models/terraform-cli.ts:202-252`). For those stacks,
approval and Sentinel overrides given in the remote service's UI or API are also detected from text
[src]. A library caller cannot see the plan as data or apply a policy such as "ask only when permissions
broaden" [inf].

### F3 — Terraform runs inside the output directory

Each stack's `workingDirectory` is `stacks/<id>` in the output [src] (Core `manifest.ts:68`), and
`TerraformCli` runs every command there [src] (CC `models/terraform-cli.ts:103,146`). `.terraform/`, the
provider lock file and plan files live in the synthesized output. Default local state does not: a
`LocalBackend` without a `path` writes `terraform.<stack id>.tfstate` in the directory the app was
synthesized from [src] (Core `backends/local-backend.ts:18-26`). Hosts that synthesize to temporary or
shared directories would want the working files outside the output [inf].

### F4 — No context lookups

The CLI builds `CDKTF_CONTEXT_JSON` from the `context` key of `cdktf.json` and `targetVersions` [src]
(`commons/src/config.ts:464-473`); cli-core adds `cdktfRelativeModules` and `cdktn:bundlingStacks` [src]
(CC `synth-stack.ts:136-155`). There is no notion of a value the app could not compute: the manifest has
no field for missing context [src] (Core `manifest.ts:15-28`). For native cdktn apps Terraform data
sources cover most lookups at plan time [inf].

### F5 — No publish step; the asset pipeline shipped without one

Identity, staging, packaging and `IAssetBundler` landed in core (#371, #433, #442 in v0.25.0; #617,
#619, #620, #608, #609 in v0.25.1) [docs]. Docker bundling moved out of core into
`@cdktn/bundler-docker` in `cdktn-io/cdktn-bundlers` (released 0.1.0), next to `@cdktn/bundler-local`
[docs]. `StagedAsset` exists in core and is documented as ready to hand to an `IAssetPublisher` [src]
(Core `assets.ts:591`); no publisher interface and no upload code exists in core or the CLI [src].

### F6 — A neutral engine contract has been prototyped elsewhere

The public fork `cdktn-io/aws-cdk-cli` (branch `seam/deployment-engine`) adds to `@aws-cdk/toolkit-lib`
an `IDeploymentEngine` contract whose types are plain strings, booleans, records and functions [src] (TL
`api/deployment-engine/deployment-engine.ts:1-7`). A terraform/tofu engine for it, in
`cdktn-io/cdktn-awscdk-backend` (`engine/`), copies each stack into
`.cdk-engine/terraform/<account>/<region>/<stackName>/` under the project directory, runs
`plan -json -out`, reads `show -json`, classifies the plan for approval, applies the saved plan and reads
`output -json` [docs][backend-cli]. That is the change F2 calls for [inf].

### F7 — The core reports usage metrics and errors

`CdktfProject` calls `sendTelemetry` from `diff` and from its public `projectTelemetry` method, synth
sends usage and error events, and cli-core depends on `@sentry/node` and exports
`initializErrorReporting` [src] (CC `cdktf-project.ts:10,449,666-668`, `synth-stack.ts:310-331`,
`index.ts:15`). Reporting is on by default and turned off with `CHECKPOINT_DISABLE` [src]
(`commons/src/environment.ts:14`). A library extracted from this core would report from inside
embedders' processes unless that is changed.

### F8 — Some state is process-global

The binary is chosen through `process.env.TERRAFORM_BINARY_NAME`, which the CLI sets from
`targetVersions` at start (cdk-terrain#564), and child processes inherit `process.env` [src]
(`commons/src/terraform.ts:15-36`; CC `models/terraform-cli.ts:146,281`). A library hosting several
projects in one process needs the binary and environment per call [inf].

## Relation to RFCs in flight

**RFC-08, stack notifications (cdktn-planning#5)** [docs]. It changes cli-core in three ways:
- `INotificationSink` in cli-core, with `aws-sns`, `gcp-pubsub` and `azure-eventgrid` sinks built on the
  clouds' SDKs. As written this is incompatible with this RFC's goal of no cloud SDK in the library.
- A `StackEventBus` in cli-core, a second event channel next to the IoHost proposed here.
- Its Tier B moves deploy to `plan -out`, approval on the rendered plan, `apply -json <planfile>`: the
  same change as this RFC's first two items.

**RFC-09, terraform test (cdktn-planning#7)** [docs]. It changes cli-core and fixes contracts:
- `CdktfProject.test()` (mirroring `diff()`), `TerraformCli.test()` and `init({ backend: false })`; the
  `cdktn test` pipeline seeds the provider lock file into every stack directory and runs there.
- A documented, semver'd subset of cli-core (`CdktfProject`, `CdktfStack`, `SynthesizedStack`, outputs
  types) as a prerequisite of its long-term harness. This RFC's IoHost replaces the `onUpdate` closures
  that subset would freeze.
- A frozen contract `CDKTF_OUTDIR`, `manifest.json`, `stacks/<name>/cdk.tf.json`, with Terratest running
  in `<CDKTF_OUTDIR>/stacks/<stack>`. Moving terraform's working directory out of `stacks/<id>` (F3)
  touches that contract.

**RFC-06/RFC-07 (cdktn-planning#2)** [docs] put "runtime services" with CDKTN without defining them; no
conflict found. (RFC-06 is claimed by both cdktn-planning#2 and #8.)

**A sequencing this RFC could live with** [inf]:
1. The saved-plan change (plan file, `show -json`, approval on the plan, `apply` of that file) lands
   once, in the shared engine package. RFC-08 Tier B builds on it rather than doing it separately.
2. The IoHost lands before cli-core types are declared stable, so RFC-09's semver'd subset freezes the
   IoHost messages, not the `onUpdate` closures. RFC-09 Phase 2 (`test`) needs neither and can go first.
3. `stacks/<id>` stays the default place terraform runs, so RFC-09's contract holds. A workspace outside
   the output is opt-in, for hosts that synthesize to temporary directories.
4. Event sinks are consumers of IoHost messages (or of the event bus fed from them) and live in
   packages outside cli-core, one per cloud, so cli-core carries no cloud SDK.

## Design

### 1. Shared engine package

Merge the bridge's terraform engine and `TerraformCli` into one package behind an interface modelled
on the fork's `IDeploymentEngine` (capabilities, prepare, execute, discard, destroy, outputs) [src] (TL
`api/deployment-engine/deployment-engine.ts`). Behaviour:

- `plan -out <file>` then `show -json`; the IoHost approval request carries the parsed change; `apply`
  of exactly that file.
- Binary and environment per call (F8), defaulting to today's process-global values.
- Runs in `stacks/<id>` by default. An optional workspace outside the output, this RFC proposes
  `.cdktn/<engine>/<stack>/`, keyed differently from the bridge engine's
  `.cdk-engine/terraform/<account>/<region>/<stackName>/` [docs][backend-cli]. That engine documents that
  local-backend cross-stack references by relative path (`../<producer id>/terraform.tfstate`) break in
  workspaces [docs][backend-cli]; the same holds here [inf].
- **Stacks with a `remote` backend or a `cloud` block keep today's path in the first phase** (F2), with
  approval from the remote service. Whether saved plans cover them is an open question.
- OpenTofu plan encryption (cdk-terrain#611, open) would need the same key configuration for `show -json`
  [inf].

Package facts that are open questions, stated here: `TerraformCli` is MPL-2.0 under Node `>=22.23.4`
[src] (`@cdktn/cli-core/package.json`); the bridge engine is Apache-2.0 plain JavaScript under Node
`>=18` [src][engine-pkg]. Home, licence and Node floor of the merged package are undecided.

### 2. IoHost and approval

Adopt the structural shape of `@aws-cdk/toolkit-lib`'s `IIoHost`: `notify(message)` and
`requestResponse(request)` with a default response, levels, codes and spans [src] (TL
`api/io/io-host.ts:3-16`, `api/io/io-message.ts`), under a cdktn code namespace. Approval becomes a
request carrying `noOp`, the destructive changes (delete, replace, forget) and a permission
classification. The neutral classifier reports destructive changes from plan actions and treats anything
it cannot classify as `broadening`. The CLI front end becomes one IoHost implementation.

### 3. Library surface

Methods on a `Toolkit` class over `CdktfProject`, each taking a project and a stack selection:

| Action | Behaviour | Exists today |
| --- | --- | --- |
| `synth` | Run the app; read `manifest.json` | yes |
| `list` | Stacks and dependencies | yes (CLI) |
| `plan` (CLI `diff`) | Saved plan plus typed change model; several stacks | one stack (F1) |
| `deploy` | Per stack in order: plan, approval through the IoHost, apply that plan, outputs | without saved plan (F2) |
| `destroy` | Reverse order; the destroy plan in the approval request | yes |
| `output` | Current outputs | yes |
| `watch` | Synth plus deploy on file changes | yes (CLI) |
| `refresh` | Expose `--refresh-only` (`MutationOptions.refreshOnly`) as its own action | as an option |
| `test` | `CdktfProject.test()` as RFC-09 Phase 2 defines it | proposed in RFC-09 |

**Telemetry.** The library emits no usage metrics and has no Sentry dependency. Usage metrics, error
reporting and their opt-out (`CHECKPOINT_DISABLE`) stay in the `cdktn` front end, which can count IoHost
messages if it wants to. An embedder that wants reporting opts in by implementing it.

### 4. Manifest: candidate fields

Optional additions to cdktn's `manifest.json`, each added only with its consumer:

| Field | Consumer that would justify it |
| --- | --- |
| `missing` (top level): missing context entries `{ key, provider, props }`, the shape of the cloud-assembly schema's `MissingContext` | A synth-time lookup loop. Today only aws-cdk apps through the bridge need one (§6) |
| `assets` (per stack): path of a level-1 manifest of staged assets | The toolkit publish step of §5 |

Dropped from the earlier draft: an `engine` field. Binary constraints already come from `targetVersions`
in `cdktf.json`, written as `required_version` per stack (cdk-terrain#555) and used to pick the binary
(#564) [src] (`commons/src/config.ts:310,343-395`). The bridge engine reads the same data back from
the stack's settings files [docs][backend-cli].

**Lookups would need a cache.** aws-cdk keeps looked-up values in `cdk.context.json`. cdktn could keep
them in the `context` key of `cdktf.json` or in a separate file in the project directory (read from the
project directory as cdk-terrain#644 does for `cdktf.json`). This is an open question; existing names stay.

**Environment is an open question, not a field.** A Terraform stack can use several provider
configurations across accounts, regions or subscriptions, each with its own credentials. A per-stack
environment, as CloudFormation has, does not describe that. Lookups and publishers that need a target
would take it from their own inputs.

### 5. Assets: relation to cdk-terrain#380 and #339

The direction is agreed, not merely proposed. cdk-terrain#380 puts publishing in the construct tree at
apply time: `IAssetPublisher.publish(id, StagedAsset): AssetReference` emits ordinary Terraform
resources, with "no new CLI phase", and cloud publishers are sibling interfaces because jsii rejects a
sub-interface that narrows a return type (JSII5015) [docs]. A maintainer comment on #380 (2026-09-02)
agrees: "I agree with the phase model — build-at-synth / publish-at-apply is the right shape for
Terraform, and no new CLI phase keeps things simple." [docs] A maintainer comment on #339 (2026-07-19)
says "Terraform-managed publication is the intended model … At a later point in time both publication
methods can be used if needed." [docs] Another maintainer comment on #339 (2026-07-19) lists "No Asset
Publishing" and "No Bootstrap Stack" among the deliberate differences from AWS CDK [docs].

A toolkit publish step is in tension with that. If every asset is published by a Terraform resource, the
toolkit has nothing to publish, and a second way invites confusion. This RFC treats a toolkit step as the
"both publication methods … later" option left open on #339, and limits it to:

1. **Out-of-band publishing** ("level 1" in #380: cdktn keeps identity and writes a manifest of staged
   assets; something else publishes). An Azure construct library that uploads with the Azure CLI during
   synth (cdk-terrain#613) is a named case [docs].
2. **Assemblies that already carry an asset manifest**, such as aws-cdk apps through the bridge, whose
   assets must be in S3 or ECR before apply (§6).

Container images are **not** in scope: #380 leaves their phase open, and a maintainer comment on #380
(2026-09-02) asks that the image surface not "lock in a model (digest vs content-hash tag) before the
phase question for images is answered" [docs]. A toolkit push before plan would be such a decision.

The step would be called `IToolkitPublishStep`, not `IAssetPublisher`: #380's `IAssetPublisher` is a
construct-level interface that returns Terraform resources at synth; this one is a step the toolkit runs
before plan, over a manifest file, with side effects outside Terraform state. It would read #380's
`StagedAsset` vocabulary and level-1 manifest rather than define its own. No `bootstrap` action is
proposed, in line with "No Bootstrap Stack".

### 6. Consumer example: aws-cdk apps synthesized to Terraform

[`cdktn-io/cdktn-awscdk-backend`](https://github.com/cdktn-io/cdktn-awscdk-backend) lets an aws-cdk app
synthesize Terraform JSON through a synthesis-backend seam in a fork of `aws-cdk-lib`
([`cdktn-io/aws-cdk`, branch `seam/synthesis-backend`](https://github.com/cdktn-io/aws-cdk/tree/seam/synthesis-backend)).
It depends on cdk-terrain#648 (foreign token resolver) and #653 (`HostedSynthesis`, which writes
`manifest.json`), both open [docs]. Its output uses stock formats: missing context in `manifest.json`
`missing` [src][backend-synth-missing], a standard asset manifest [src][backend-synth-assets], and the
cdktn manifest under `cdk.out/terraform/` [docs][backend-cli]. Its own engine runs under the aws-cdk CLI
fork `cdktn-io/aws-cdk-cli` (`seam/deployment-engine`). With the shared engine package, the candidate
lookup loop and the toolkit publish step, `cdktn deploy` could also drive such an app [inf]. INVENTORY.md
lists what an AWS package could reuse from aws-cdk's published libraries.

### 7. jsii

Constitution Principle IV says "TypeScript is the single source of truth for all library APIs via JSII"
and "Language-specific limitations MUST be documented with workarounds" [src]
(`.specledger/memory/constitution.md:77,84`). `@cdktn/cli-core` is already not a jsii module [src], and
neither is `@aws-cdk/toolkit-lib` [src] (INVENTORY.md). This RFC keeps the toolkit TypeScript-only and
documents the workaround: users of Python, Java, C# and Go run the `cdktn` binary, whose behaviour the
library defines. The manifest stays language-neutral JSON.

If jsii were required: no generic message types (`IoMessage<T>`); string unions become enums and result
unions become classes; no top-level functions (jsii drops them silently, as noted in #380); no
`AbortSignal` or `AsyncIterable` in signatures; no redeclared interface members (JSII5015); every message
crosses the jsii process boundary. Asynchronous callbacks such as `requestResponse` implemented in host
languages were not examined.

## Candidate extension points

None is proposed for now. Each would be added when its consumer exists:

| Candidate | Sketch | Named consumer |
| --- | --- | --- |
| Toolkit publish step | `IToolkitPublishStep.publish(manifest, io)` before plan | #613 (Azure CLI upload); bridge asset manifests (§6) |
| Context lookups | `IContextProvider.getValue(props)` by provider id, over the `missing` field | bridge (§6); no native consumer named |
| Change classification | `IChangeClassifier.classify(resourceChange)` per provider | none beyond the neutral default yet; AWS tables for the bridge |
| Event sinks | IoHost consumers in per-cloud packages | RFC-08 |
| Assembly reader | Read another synthesized format as stacks | bridge (§6) |

Dropped from the earlier draft: a credentials provider (see the environment question in §4) and a
state-backend resolver (backends are constructs in cdktn, `TerraformStack.ensureBackendExists` [src],
and "No Bootstrap Stack" applies).

## Alternatives considered

| | (A) Extract from cli-core (proposed) | (B) Build on `@aws-cdk/toolkit-lib` with an engine seam | (C) Separate CLIs; share only small libraries |
| --- | --- | --- | --- |
| Starting point | `CdktfProject` (F1) and the bridge engine (F6) | The fork in `cdktn-io/aws-cdk-cli`: 78 files, +3,066/−86 lines including tests over upstream [src] | The engine package alone |
| Cloud independent | Yes | No: AWS credentials and environment resolution throughout [src] (TL `api/aws-auth/`, `api/environment/`) | n/a |
| Main risk | Scope growth | Fork drift; every user carries AWS dependencies | Front ends drift apart |
| Who benefits | cdktn users on every cloud; tools built on cdktn; aws-cdk users targeting Terraform | aws-cdk users who keep `cdk deploy` | aws-cdk users first |

(A) is proposed because cloud independence is the goal and most of (A) exists. Its first item is (C).

## Phases

1. **Engine package** with saved-plan apply and plan-JSON parsing; cloud/remote stacks on today's path.
   Shared with RFC-08 Tier B and the bridge engine.
2. **IoHost and approval** in cli-core; the front end becomes an IoHost; telemetry moves to the front end.
   RFC-09 Phase 2 may land before or after.
3. **Library surface** (§3), experimental until two consumers use it; then the semver'd subset RFC-09
   asks for.
4. **Candidates**, one at a time, each with its consumer.

## Risks

1. **The asset model.** A toolkit publish step may read as reversing the agreed apply-time direction.
   Mitigation: limit it to §5's two cases and ask before building.
2. **Three RFCs in the same code.** RFC-08, RFC-09 and this one all change cli-core's deploy path and
   types. Without the sequencing above, one will undo another.
3. **Re-layering cost.** Process-global state (binary name, environment, working-directory-relative
   paths), embedded telemetry, and open CLI defects the library would inherit: deploy and destroy
   rejecting at the parallelism limit (#500), different `--outputs-file` shapes for deploy and output
   (#525), bundlers run for every stack on `synth <stack>` (#583), EPIPE when stdout closes (#499, #645).
4. **Breadth.** `@aws-cdk/toolkit-lib`'s `Toolkit` is 2,145 lines with about 15 actions [src]. Mitigation:
   the action list of §3 and candidates only with consumers.

## Open questions

1. Do maintainers accept a toolkit publish step for §5's two cases, or should level-1 publishing stay
   entirely outside cdktn?
2. #380 proposes sibling per-destination interfaces (`IS3AssetPublisher`, `IBlobAssetPublisher`,
   `IImagePublisher`); no cloud-neutral "object storage" or "container image storage" interface is
   proposed anywhere we found. Should the toolkit step reuse #380's `StagedAsset` and level-1 manifest
   vocabulary, and under which name?
3. Container images: when #380 settles their phase, does any part belong to the toolkit?
4. Sequencing between RFC-08, RFC-09 and this RFC: who owns the saved-plan change; IoHost or
   `StackEventBus` as the event channel; where cloud sinks live; whether cli-core is stabilised before or
   after the IoHost.
5. Is `stacks/<id>` a supported place to run terraform from (Terratest, manual `cd`) permanently, with
   out-of-output workspaces only opt-in?
6. Do saved plans cover stacks with a `cloud` block (and not `remote`), and how should approval work for
   them?
7. Home, licence and Node floor of the merged engine package (cdk-terrain monorepo under MPL-2.0 and Node
   22, or a separate `cdktn-io` package).
8. Where looked-up context values are cached, and whether native cdktn apps need synth-time lookups at all.
9. How should a lookup or publisher name its target, given that a stack can span accounts and regions?
10. Is the IoHost shape of `@aws-cdk/toolkit-lib` the right contract to mirror?

## Evidence and effort

Read in source: `@cdktn/cli-core`, `@cdktn/commons` and `cdktn` core at `cfc7853bb`; the constitution in
this repository; `@aws-cdk/toolkit-lib`, `@aws-cdk/cdk-assets-lib` and the cloud-assembly packages on the
`seam/deployment-engine` branch of `cdktn-io/aws-cdk-cli`; `bridge/src/`, `engine/package.json` and
`docs/cli.md` of `cdktn-io/cdktn-awscdk-backend` at `4d5b16ab`; the embedding code of
`aws-amplify/amplify-backend` and `aws/agentcore-cli` at the linked commits. Read in issues and pull
requests: cdk-terrain#380, #339, #613, #648, #653, #555, #564, #611, #264; cdktn-planning#2, #5, #7;
`cdktn-io/cdktn-bundlers` releases.

Inferred, not verified: that the bridge engine merges cleanly with `TerraformCli`; that `Toolkit.synth`
with `failOnEmpty: false` returns a usable assembly for a bridge app; that relative module paths survive
copying a stack to a workspace; that one IoHost can serve both libraries. Nothing was prototyped, and no
effort estimate is given.

## Sources

- [open-constructs/cdk-terrain at `cfc7853bb`](https://github.com/open-constructs/cdk-terrain/tree/cfc7853bb0e98b2bd0143b660baf699fba838c2f)
- cdk-terrain [#380](https://github.com/open-constructs/cdk-terrain/issues/380), [#339](https://github.com/open-constructs/cdk-terrain/pull/339), [#613](https://github.com/open-constructs/cdk-terrain/issues/613), [#648](https://github.com/open-constructs/cdk-terrain/pull/648), [#653](https://github.com/open-constructs/cdk-terrain/pull/653), [#555](https://github.com/open-constructs/cdk-terrain/pull/555), [#564](https://github.com/open-constructs/cdk-terrain/pull/564), [#611](https://github.com/open-constructs/cdk-terrain/pull/611), [#264](https://github.com/open-constructs/cdk-terrain/pull/264), [#644](https://github.com/open-constructs/cdk-terrain/pull/644)
- [cdktn-io/cdktn-bundlers](https://github.com/cdktn-io/cdktn-bundlers)
- [cdktn-io/aws-cdk-cli, branch `seam/deployment-engine`](https://github.com/cdktn-io/aws-cdk-cli/tree/seam/deployment-engine), fork of [aws/aws-cdk-cli](https://github.com/aws/aws-cdk-cli)
- [cdktn-io/cdktn-awscdk-backend](https://github.com/cdktn-io/cdktn-awscdk-backend); [cdktn-io/aws-cdk, branch `seam/synthesis-backend`](https://github.com/cdktn-io/aws-cdk/tree/seam/synthesis-backend)
- cdktn-planning [#2](https://github.com/open-constructs/cdktn-planning/pull/2) (RFC-06, RFC-07), [#5](https://github.com/open-constructs/cdktn-planning/pull/5) (RFC-08), [#7](https://github.com/open-constructs/cdktn-planning/pull/7) (RFC-09), [#8](https://github.com/open-constructs/cdktn-planning/pull/8)

[amplify-factory]: https://github.com/aws-amplify/amplify-backend/blob/9dd1a62c9bce62990a656e450c05c5fa5e67ca2c/packages/backend-deployer/src/cdk_deployer_singleton_factory.ts#L67-L78
[amplify-deployer]: https://github.com/aws-amplify/amplify-backend/blob/9dd1a62c9bce62990a656e450c05c5fa5e67ca2c/packages/backend-deployer/src/cdk_deployer.ts#L252-L268
[agentcore-toolkit]: https://github.com/aws/agentcore-cli/blob/71bc7608f525b789ff31cc3837c13e5da0bd1cc1/src/core/project/backends/cdk/toolkit.ts#L218-L246
[backend-cli]: https://github.com/cdktn-io/cdktn-awscdk-backend/blob/4d5b16ab3fba5e3d920944eaba9b03e32fca543b/docs/cli.md
[backend-synth-missing]: https://github.com/cdktn-io/cdktn-awscdk-backend/blob/4d5b16ab3fba5e3d920944eaba9b03e32fca543b/bridge/src/synthesizer.ts#L354-L362
[backend-synth-assets]: https://github.com/cdktn-io/cdktn-awscdk-backend/blob/4d5b16ab3fba5e3d920944eaba9b03e32fca543b/bridge/src/synthesizer.ts#L259
[engine-pkg]: https://github.com/cdktn-io/cdktn-awscdk-backend/blob/4d5b16ab3fba5e3d920944eaba9b03e32fca543b/engine/package.json
