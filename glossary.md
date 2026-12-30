# Glossary

Dev0's structural vocabulary: the words for how a system is shaped, true of any project. Not a domain's ubiquitous language -- that lives in each context.

## Problem space

| Term | Meaning | Not |
| --- | --- | --- |
| Domain | The business the software serves: its sphere of knowledge and activity. | The software. Not a folder. |
| Subdomain | One part of the domain, classified core, supporting or generic. Holds one or more contexts, ideally one. Each context belongs to exactly one. | A bounded context. Not a folder. |
| Core | A subdomain that differentiates the business. Build it, with the most care. | Merely important. |
| Supporting | A subdomain the business needs but that does not differentiate it. Build it simply. | Core work done cheaply. |
| Generic | A subdomain every business has (identity, payments, email). Use the platform or buy it. | Something to build. |

## Solution space

| Term | Meaning | Not |
| --- | --- | --- |
| System | The whole software built for the domain. In a monorepo, the root workspace. Named for the product (e.g. Platform). | The domain. |
| Workspace | One package of the monorepo, of exactly one kind. | A team, a repository. |
| Kind | What a workspace is: system, context, channel, lib or tool. Declared in its architecture.md frontmatter; its folder agrees. | A technology layer. |
| Bounded context (context) | One workspace holding one domain model, whose terms mean one thing inside it. The default deployable unit. | A subdomain, an aggregate, a Lambda. |
| Channel | How users reach the system: the web portal, a mobile app. Composes contexts; owns no domain model. | A context. A microfrontend (those stay in their contexts). |
| Lib | Generic technical code with two or more callers. No domain concepts. | A shared kernel. A utils folder. |
| Published language | What a context lets others rely on: API descriptions and event schemas, in its `contracts/` folder. Owned by the context that publishes it. | A lib. The context's internal model. |
| Shared kernel | Domain model two contexts deliberately share. An architect's written exception. | A lib. |
| Tool | Developer-only workspace. Never ships. | A lib. |
| Aggregate | A consistency boundary inside a context's model: one transaction changes one aggregate. | A deployable. A workspace. |
| Ubiquitous language | The terms a context's code and its business people share, with one meaning inside that context. | A system-wide dictionary. |
| Upstream / downstream | Direction of influence between contexts on the context map. Declared in frontmatter. | Call direction. |
| Composes | The contexts a channel puts in front of users. Declared in a channel's frontmatter. | Depends on. |
| Context map | The system's contexts and channels and their relationships, in root's architecture.md. Agrees with every workspace's frontmatter. | A deployment diagram. |

## Delivery

| Term | Meaning | Not |
| --- | --- | --- |
| Root | The repository root, where the system workspace lives. A location. | A kind. |
| Foundation | Infrastructure two or more workspaces depend on, or the account itself needs. Provisioned by root. | Everything shared at runtime. |
| Build | Producing artefacts from source. `devops/build/`. | Transforming source in development. |
| Provision | Declaring what exists. `devops/provision/`. Rerunning with no change changes nothing. | Deploying. |
| Deploy | Runtime wiring and versions: publish, upload, point at. `devops/deploy/`. | Provisioning. |
| Migration | A numbered, idempotent imperative step that cannot be declared. Never edited once applied. `devops/migrations/`. | A checklist step. |
| Ledger | The per-environment record of which migrations have run. | A document. |
