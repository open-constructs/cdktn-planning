# toolkit-lib

> The number 20 is a placeholder, chosen to avoid colliding with RFCs that are
> still in open pull requests. It will be renumbered when this RFC is merged.

Proposal for `@cdktn/toolkit-lib`: a cloud-independent programmatic toolkit
for CDK Terrain. It would offer what the `cdktn` CLI does (synth, list, plan,
deploy, destroy, output, watch) as a TypeScript library with an IoHost for
messages and approvals and with extension points that cloud packages
implement. The precedent is `@aws-cdk/toolkit-lib`, which AWS products such as
Amplify Gen 2 and the AgentCore CLI embed. Unlike that library, this one would
know nothing about a particular cloud or about CloudFormation.

This is a code/architecture proposal. Its evidence is source read directly in
`open-constructs/cdk-terrain`, `aws/aws-cdk-cli` (through the public fork
`cdktn-io/aws-cdk-cli`), `cdktn-io/cdktn-awscdk-backend` and two public
products that embed `@aws-cdk/toolkit-lib`. Nothing was prototyped, there is
no `data/` sweep, and effort is not estimated.

| File | Purpose |
| --- | --- |
| `PROPOSAL.md` | Motivation, goals and non-goals, where cdktn stands today, the proposed library (actions, IoHost, manifest fields, five extension points), the AWS plug-in, the relation to the asset pipeline work (#380, #339), jsii stance, alternatives, phases, risks and open questions |
| `INVENTORY.md` | Capability inventory of `@aws-cdk/toolkit-lib` and of today's `cdktn` CLI, each capability classed as cloud neutral, cloud specific but separable, or CloudFormation specific, with source references |

## Key conclusions

- cdktn already has most of a programmatic core: `CdktfProject` in
  `@cdktn/cli-core`. What it lacks is an IoHost-style message contract,
  approval from plan JSON instead of terminal prompt parsing, a workspace
  outside the output directory, context lookups and an out-of-band asset step.
- Cloud specifics fit behind five extension points: context lookup providers,
  out-of-band asset publishers, credentials, change classification and state
  backends. An AWS package can fill them with aws-cdk's own published
  libraries (`@aws-cdk/toolkit-lib` for lookups, `@aws-cdk/cdk-assets-lib` for
  asset manifests).
- One shared terraform/tofu engine package can serve both `cdktn` and the
  deployment-engine seam prototyped in a fork of the aws-cdk CLI. An aws-cdk
  user keeps `cdk`, a cdktn user uses `cdktn`.
- A toolkit publish step sits in tension with the apply-time publishing chosen
  in #380. This RFC limits it to cases #380 leaves open and asks maintainers
  to confirm that.
- The library need not be jsii; the manifest it reads should be
  language-neutral.
