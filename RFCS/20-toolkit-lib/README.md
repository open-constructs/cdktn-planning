# toolkit-lib

> The number 20 is a placeholder, chosen to avoid colliding with RFCs that are
> still in open pull requests. It will be renumbered when this RFC is merged.

Proposal for `@cdktn/toolkit-lib`: a cloud-independent programmatic toolkit
for CDK Terrain. It would offer what the `cdktn` CLI does to stacks (synth,
list, plan, deploy, destroy, output, watch, test) as a documented TypeScript
library with an IoHost for messages and approvals. The precedent is
`@aws-cdk/toolkit-lib`, which AWS products such as Amplify Gen 2 and the
AgentCore CLI embed. Unlike that library, this one would know nothing about a
particular cloud or about CloudFormation.

This is a code/architecture proposal. Its evidence is source read directly in
`open-constructs/cdk-terrain`, `aws/aws-cdk-cli` (through the public fork
`cdktn-io/aws-cdk-cli`), `cdktn-io/cdktn-awscdk-backend` and two public
products that embed `@aws-cdk/toolkit-lib`. Nothing was prototyped, there is
no `data/` sweep, and effort is not estimated.

| File | Purpose |
| --- | --- |
| `PROPOSAL.md` | What maintainers are asked to accept, findings on today's cli-core, the relation to RFC-08 and RFC-09, design (engine package, IoHost, library surface, candidate manifest fields), the relation to the asset pipeline work (#380, #339), a consumer example, jsii stance, candidate extension points, alternatives, phases, risks and open questions |
| `INVENTORY.md` | Capability inventory of `@aws-cdk/toolkit-lib` and of today's `cdktn` CLI, each classed as cloud neutral, cloud specific but separable, or CloudFormation specific, with source references; what an AWS package could reuse |

## Key conclusions

- cdktn already has most of a programmatic core: `CdktfProject` in
  `@cdktn/cli-core`. The RFC asks for three things only: a shared
  terraform/tofu engine package with saved-plan apply, an IoHost with
  approval from plan JSON instead of terminal prompt parsing, and a documented
  library surface over `CdktfProject`.
- Those three overlap with RFC-08 (cdktn-planning#5) and RFC-09
  (cdktn-planning#7), which change the same code. The RFC states the conflicts
  and proposes a sequencing; the decisions are open questions.
- Manifest fields, lookups, a toolkit publish step and other extension points
  are candidates, each added only when a named consumer exists.
- A toolkit publish step runs against the agreed apply-time direction of
  #380. The RFC limits it to out-of-band publishing and to assemblies that
  already carry an asset manifest; container images stay out of scope.
- The library emits no telemetry, stays TypeScript-only (the `cdktn` binary
  is the workaround for other languages under constitution Principle IV), and
  shares its engine with the aws-cdk bridge, whose users keep the `cdk` CLI.
