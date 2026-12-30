# Bounded Workspaces <!-- omit in toc -->

_One bounded context, one workspace, one context window._

A Bounded Workspaces repo is a monorepo with one workspace per bounded context. Each workspace holds everything that belongs to one part of the business: its code, tests, infrastructure, documentation, decisions and vocabulary. This essay explains why I think that is the right shape for a repository now that coding agents work in it beside us, what the rules are, and what they cost. The terms are defined in the [glossary](./glossary.md).

## Table of Contents <!-- omit in toc -->

- [1. Folders remember the wrong things](#1-folders-remember-the-wrong-things)
- [2. The idea](#2-the-idea)
- [3. An example](#3-an-example)
- [4. Why this matters more now](#4-why-this-matters-more-now)
- [5. The rules](#5-the-rules)
  - [5.1. One workspace per bounded context](#51-one-workspace-per-bounded-context)
  - [5.2. Five kinds of workspace, and no others](#52-five-kinds-of-workspace-and-no-others)
  - [5.3. Every workspace describes itself](#53-every-workspace-describes-itself)
  - [5.4. Contexts meet at a contract](#54-contexts-meet-at-a-contract)
  - [5.5. Builds and tests follow the boundaries](#55-builds-and-tests-follow-the-boundaries)
  - [5.6. A lib needs two callers](#56-a-lib-needs-two-callers)
  - [5.7. Infrastructure lives with what it changes with](#57-infrastructure-lives-with-what-it-changes-with)
  - [5.8. Decisions live with what they bind](#58-decisions-live-with-what-they-bind)
- [6. How an agent finds its way](#6-how-an-agent-finds-its-way)
- [7. "Infrastructure belongs in its own repository"](#7-infrastructure-belongs-in-its-own-repository)
- [8. What this borrows](#8-what-this-borrows)
- [9. What it costs](#9-what-it-costs)
- [10. Where to start](#10-where-to-start)
- [11. What would change my mind](#11-what-would-change-my-mind)

## 1. Folders remember the wrong things

Open almost any repository that has been alive for a few years and its top-level folders will tell you how it was built. There is a folder for the front end, one for the functions, one for infrastructure, one for shared code and one for docs. Each made sense on the day it was added. Together they describe the technology and the order in which it arrived.

What they don't describe is the business, and the business is where nearly every change begins. Nobody asks for a change to the infrastructure folder. They ask for passengers to be able to move a booking to a later sailing, and that one request lands in five folders. Somebody has to know which five.

For a long time that somebody was a person who had been around for a while. They carried the map in their head, and we called it experience. It was always a fragile arrangement, and coding agents have made it an expensive one. An agent arrives new every single time. It has no memory of why the queue definitions live three folders away from the code that reads them. It will search, read a great deal that has nothing to do with the task, and then make a confident guess.

## 2. The idea

Domain-driven design has had a name for the right boundary for more than twenty years: the **bounded context**, the area within which one model holds and each word has one meaning. Package managers have given us the right container, the **workspace**: a folder with its own manifest, inside a repository that is still versioned as one.

A Bounded Workspaces repo puts the two together and takes the result seriously:

> One workspace per bounded context. Everything that changes because of that context lives inside it.

The folder tree then becomes the context map. You can list one directory and see what the business does.

## 3. An example

Halyard Ferries is a company I made up. It runs passenger and vehicle ferries between a handful of islands. Its software grew up around Harbourmaster, a monolith that is being replaced a piece at a time.

Listen to its staff for a morning and you will hear the word _sailing_ constantly. It never means quite the same thing:

- To the **schedulers**, a sailing is a planned departure that needs a vessel, a berth and a crew.
- To the **ticket office**, it is a number of seats and metres of car deck left to sell.
- To the **loading crew**, it is a queue of vehicles that must be aboard before the ramp lifts.

One shared `Sailing` class would have to satisfy all three. It would collect every field anyone needed, and a change for the ticket office could break the loading crew. These are three models, so they are three bounded contexts, and they get three workspaces:

```text
halyard/                        the whole system
├── AGENTS.md                   how to work anywhere in this repository
├── architecture.md             the system, and how its contexts relate
├── devops/                     shared scripts and foundation infrastructure
├── docs/                       documents and decisions that cover more than one workspace
├── tests/                      end-to-end, across contexts
└── workspaces/
    ├── contexts/               the business, one folder per bounded context
    │   ├── sailings/           planned departures
    │   ├── bookings/           what passengers have bought
    │   ├── boarding/           getting vehicles and people aboard
    │   ├── maintenance/        keeping vessels fit to sail
    │   ├── crewing/            who works on which sailing
    │   ├── identity/           who is signed in
    │   └── harbourmaster/      the old monolith, shrinking
    ├── channels/               how people reach the system
    │   ├── website/
    │   └── kiosk/
    ├── libs/                   generic code with two or more callers
    │   ├── logger/
    │   └── ui/                 buttons, colours and type
    └── tools/                  for developers only, never shipped
        ├── local-cloud/        runs the cloud services on a laptop
        └── workspace-template/ the starting point for a new workspace
```

Every context looks the same inside:

```text
workspaces/contexts/bookings/
├── AGENTS.md               how to work here
├── architecture.md         what this is, and what its words mean
├── package.json
├── devops/
│   ├── build/              produce the artefacts
│   ├── provision/          declare what exists
│   ├── deploy/             put a version onto it
│   └── migrations/         numbered one-off steps that can't be declared
├── docs/
│   └── adr/                decisions that bind only this context
├── contracts/              what other contexts may rely on
├── src/                    everything else, private to this context
└── tests/
```

Now look at the request to move a booking to a later sailing:

| What changes | Sorted by technology | Bounded Workspaces |
| :-- | :-- | :-- |
| The API | `functions/booking-api/` | `contexts/bookings/src/api/` |
| The screen | `frontend/pages/booking/` | `contexts/bookings/src/screens/` |
| The queue | `infrastructure/queues/` | `contexts/bookings/devops/provision/` |
| The refund rule | `docs/decisions/` | `contexts/bookings/docs/adr/` |
| The tests | `tests/booking/` | `contexts/bookings/tests/` |

Five folders become one. The API and the screens run in different places, and `devops/deploy/` knows where. They share a folder because they change together. When Harbourmaster is finally switched off, what is left of it goes with one folder too.

## 4. Why this matters more now

The case for organising code around the business is old, and it was good before anyone had a coding agent. Three things have changed how much it matters.

**Attention became a budget.** An agent has a limited context window, and everything it reads competes for room there. When related things are scattered, the agent has to load the scatter. When a context is one folder, the folder is a good first guess at what the agent needs. The two uses of the word "context" are a coincidence, but a useful one: draw the first boundary well and it helps with the second.

**Ambiguity became dangerous at speed.** A person who meets two meanings of _sailing_ gets confused and asks. An agent tends to pick one and carry on, and it can carry on through forty files before lunch. A workspace in which the word has only one meaning removes the choice.

**The written design became the working instruction.** An agent can't follow a decision that was made in a meeting. If a boundary matters, it has to be somewhere the agent will read, and close to the code it governs.

I should be plain about what I am claiming. This follows from how these tools load and use context, and from my own experience. I don't have a controlled study to show you. No layout guarantees that a task will fit in one context window. It improves the odds.

## 5. The rules

### 5.1. One workspace per bounded context

Never one per aggregate, and never one per function.

A **subdomain** is part of the problem, and a **bounded context** is part of the solution. Each context should belong to exactly one subdomain. Vaughn Vernon treats a one-to-one match between the two as the ideal ([_Domain-Driven Design Distilled_](https://www.oreilly.com/library/view/domain-driven-design-distilled/9780134434964/ch03.html), chapter 3, pages 49–50). A subdomain can still hold several contexts, when its words mean different things in different parts of it.

The reverse is a warning. A context that spans several subdomains is usually a legacy system that ignored the boundaries, as Harbourmaster does by serving both ticketing and crewing. If it isn't, the boundaries need another look.

Subdomains don't get folders. They are redrawn more often than code should move, and where a subdomain holds a single context, its folder would add a level and nothing else. Each context records its subdomain as data instead, and the root `architecture.md` lists the subdomains and says which are core, supporting or generic.

The context is also the default unit of deployment. It may produce several artefacts, but they are built and released together. Vaughn Vernon [recommends the same starting point](https://www.infoq.com/news/2016/07/microservices-ddd-vernon) for services: one service, one bounded context, one deployable unit.

Small things start small. A supporting area with no model of its own is a module inside the context it serves. It earns a workspace when its language diverges, or when it needs its own release schedule or scaling. Splitting a context across workspaces, or merging two into one, is an exception, and exceptions are written down.

### 5.2. Five kinds of workspace, and no others

| Kind | What it is | At Halyard |
| :-- | :-- | :-- |
| **System** | The whole, at the repository root: shared foundation, context map, house rules | `halyard/` |
| **Context** | One business model, with everything that belongs to it | `bookings` |
| **Channel** | A way for users to reach the system. It composes contexts and owns no model | `website`, `kiosk` |
| **Lib** | Generic technical code with two or more callers and no business concepts | `logger`, `ui` |
| **Tool** | Something only developers run. It never ships | `local-cloud` |

Channel is the kind people tend to miss. A website feels like part of the business because it is the part you can see. But the website doesn't decide whether a booking can be moved. It gives the bookings context somewhere to show its screens. Give the channel its own kind and business rules have no excuse to settle there.

How do the screens get there? The simplest way is by address. Bookings builds and deploys its own pages, and the website sends everything under `/bookings` to them. The website owns the frame: the header, the navigation and the sign-in link. Bookings owns what appears inside it. A new screen ships with the context, and the website isn't released at all. A page that combines several contexts, such as a trip summary with live sailing times, belongs to the channel, because composing is the channel's job.

Some channels need to be a single app, and then the context publishes components for the channel to import, through its [contract](#54-contexts-meet-at-a-contract) like anything else it shares. That works, but every screen change now waits for the channel's release. Either way, buttons, colours and type are generic, so they belong in a lib.

### 5.3. Every workspace describes itself

[Dev0](./README.md) separates two roles. The **architect** owns the boundaries and decides what is and isn't being built. **Doers**, whether people or agents, build within those boundaries, and ask when the design leaves a question open. The arrangement only works if the architecture is defined well enough to build from. A doer given a vague design has two choices, to keep asking or to start guessing, and agents are inclined to guess.

So the architecture needs a fixed place, right beside the work it governs. Two files sit at the root of every workspace, and they answer different questions.

`architecture.md` is the architect's side of the bargain. It says **what this is**: its purpose, its vocabulary, its design and the decisions that bind it. Here is a shortened one for bookings:

```markdown
---
kind: context
name: Bookings
purpose: What a passenger has bought, and what they may change.
subdomain: ticketing
upstream: [harbourmaster, identity, sailings]
downstream: [boarding]
---

# Bookings

## Context

(C4 context diagram: what bookings deals with)

## Containers

(C4 container diagram: what bookings is made of)

## Vocabulary

| Term    | Meaning here                                     | Not                                                                         |
| ------- | ------------------------------------------------ | --------------------------------------------------------------------------- |
| Sailing | Seats and deck space left to sell on a departure | The vessel, berth and crew plan (sailings), or the loading queue (boarding) |
| Booking | Places held for a passenger on one sailing       | Proof that they boarded (boarding)                                          |

## Design

A booking moves to another sailing in one step: the new places are held before the old ones are released.

## Decisions

| ADR                                | Decision                                           |
| ---------------------------------- | -------------------------------------------------- |
| [0012](./docs/adr/0012-refunds.md) | Moving to a cheaper sailing refunds the difference |
```

The example is shortened, but the real file shouldn't be. `architecture.md` is meant to be **comprehensive**: a doer should be able to build from it without guessing. That includes diagrams, drawn in Mermaid so that people can see them and agents can read them. I use the [C4 model](https://c4model.com/), which zooms in one level at a time. The root file holds the widest view, the system context. Each bounded context's file holds a context diagram of its own and, usually, a container diagram of what runs inside it.

This is the one at the root of Halyard:

```mermaid
flowchart TB
  passenger(["<b>Passenger</b><br/>[Person]<br/>Books and takes a ferry"])
  staff(["<b>Ferry staff</b><br/>[Person]<br/>Plan sailings, sell tickets,<br/>load vehicles"])
  halyard["<b>Halyard</b><br/>[Software system]<br/>Schedules, sells and loads<br/>every sailing"]
  payments["<b>Payment provider</b><br/>[External system]<br/>Takes payments and refunds"]
  messages["<b>Messaging provider</b><br/>[External system]<br/>Sends email and texts"]
  harbour["<b>Harbour authority</b><br/>[External system]<br/>Allocates berths"]

  passenger -->|"books and changes trips"| halyard
  staff -->|"run the service"| halyard
  halyard -->|"charges and refunds"| payments
  halyard -->|"sends confirmations"| messages
  halyard -->|"requests berths"| harbour

  classDef person fill:#08427b,stroke:#052e56,color:#ffffff
  classDef focus fill:#1168bd,stroke:#0b4884,color:#ffffff
  classDef external fill:#6b7280,stroke:#4b5563,color:#ffffff
  class passenger,staff person
  class halyard focus
  class payments,messages,harbour external
```

Back in the bookings file, the front matter is for machines as well as people. It places the workspace on the context map, and its field names are borrowed where possible from the [Bounded Context Canvas](https://github.com/ddd-crew/bounded-context-canvas).

The vocabulary table has a column most glossaries leave out: **Not**. That is where one context acknowledges its neighbours. It is also the part most likely to stop an agent from borrowing the wrong meaning.

`AGENTS.md` says **how to work here**: commands, limits and local rules. The one for bookings is short:

```markdown
# Working in Bookings

Read `./architecture.md` before changing anything.

## Commands

- `npm test` runs this workspace's tests.
- `npm run build` writes the artefacts to `dist/`.

## Limits

- Stay inside this workspace. If a change needs another context, stop and ask.
- To use another context, read its `contracts/`, never its `src/`.
- Never edit a migration that has been applied. Add a new one.

## Local rules

- Hold prices in cents, as whole numbers.
```

It points to `architecture.md` and never repeats it. If you wonder which file something belongs in, ask whether it describes the thing or the work: what a sailing means goes in the first, and how to run the tests goes in the second.

### 5.4. Contexts meet at a contract

Sooner or later one context needs something from another. Boarding has to know who is booked on the 9:40. If the only way to find out is to read the code in bookings, that is what people and agents will do, and the boundary is gone.

So a context publishes what others may rely on in a `contracts/` folder beside its `src/`: descriptions of its API and schemas for its events. DDD calls this a **published language**. Everything else is private. Bookings can rewrite its internals on a Tuesday afternoon and boarding never needs to know, as long as the contract holds. Changing the contract is a different kind of change, and it involves the neighbours.

Boarding translates what it reads into its own words at the edge, so a sailing still means a loading queue once it is inside.

### 5.5. Builds and tests follow the boundaries

The boundaries tell the build how much to run. A change inside bookings' `src/` needs only the bookings tests, and your package manager can already run a single workspace. A change to its `contracts/` needs the tests of every context listed under `downstream` as well. A change to a lib reaches whoever uses it, and a change to the root's shared scripts reaches everyone. If the boundaries are good, most changes are the first kind, so most builds stay small.

Tests divide along the same lines. The root `tests/` folder is the home of end-to-end tests, which use the system much as a person would and cross contexts as they go: a passenger moves a booking on the website, and the loading crew sees them on the new sailing. Everything else stays with the workspace it tests, including both sides of a contract. Bookings checks that what it sends matches the schema, and boarding checks that it can read what the schema allows. With that covered, the end-to-end tests can be few, which is just as well, because they are the slowest you have.

### 5.6. A lib needs two callers

Code with one caller lives with its caller. It becomes a lib when a second one turns up, and not before. A lib is named for what it does, so there is no `utils`.

A lib never holds business concepts. If two contexts really must share part of a model, that is what DDD calls a shared kernel, and it is an exception to be recorded, not a folder to be filled.

### 5.7. Infrastructure lives with what it changes with

Ask why a resource exists. If the answer is one context, its definition belongs to that context. If two or more workspaces depend on it, or the cloud account itself needs it, it is foundation and belongs at the root.

At Halyard the network, the database cluster and the DNS zones are foundation. The queue that holds booking changes belongs to bookings. A context may use what the root provides, but never another context's infrastructure. If it needs something from a neighbour, that is a relationship on the context map and it should look like one.

The same split applies to the scripts. The root owns **how** a function is deployed or a site is built, and each context owns **what** is deployed and with which settings. A context's `devops/deploy/` is mostly a short list of values and a call to the root's script. When the runtime needs an upgrade, it happens once, not once per context.

### 5.8. Decisions live with what they bind

An architecture decision record goes in the narrowest workspace that contains everything it affects. The refund rule lives in `bookings`. The logging format lives at the root. There is one number sequence across the repository, so a record keeps its number if it moves. The price is that two branches can claim the same number, in which case whichever merges second takes the next one. I plan to build a small sequence linter to catch duplicates.

## 6. How an agent finds its way

The rules above add up to a reading order in which each step points only to the next:

| Step | What is read | When |
| :-- | :-- | :-- |
| 1 | Root `AGENTS.md` | Always, at the start |
| 2 | The workspace's `AGENTS.md` | On opening a file in that workspace |
| 3 | The workspace's `architecture.md` | Before changing anything |
| 4 | Root `architecture.md`, individual ADRs, `docs/` | Only when the work calls for it |

The first two steps rely on behaviour agents already have. The [AGENTS.md convention](https://agents.md/) supports nested files, with the closest one taking precedence. Claude Code [loads a subdirectory's file](https://code.claude.com/docs/en/memory) when it reads something there. The details differ between agents and change often, so check yours. In Claude Code, for example, a `CLAUDE.md` in or above the working directory stops `AGENTS.md` from being read by default.

An agent moving a booking to a later sailing reads two short instruction files and one design. It never sees how engines are maintained. Neither does the developer who joined on Monday, and I suspect they will be just as grateful.

## 7. "Infrastructure belongs in its own repository"

This is the objection I expect most often, and there is good sense behind it. A network changes rarely and breaks everything when it goes wrong. It shouldn't be casually edited beside code that ships ten times a day.

But that is an argument about **lifecycle and blast radius**, not about repositories. It applies to the foundation, and the foundation is kept apart, at the root, where it can have its own reviewers. It doesn't apply to a queue that exists for one feature in one context. Put that in another repository and every change to the feature becomes two pull requests that must land in the right order.

If a separate platform team turns up one day, the foundation is already in one place and can move out.

## 8. What this borrows

Very little here is new, and I would be suspicious of it if it were.

- **Domain-driven design** supplies the boundary, the vocabulary and the context map.
- **[Self-contained systems](https://scs-architecture.org/)** share the instinct to split by domain and share little. They describe how to divide a system into applications. This describes how to lay out a repository.
- **The C4 model** supplies the levels at which the architecture is drawn. Here each level gets a place in the tree.
- **The Bounded Context Canvas** covers what a context should say about itself. Here that description lives beside the code.
- **[Nx](https://nx.dev/blog/nx-24-1-release)** enforces boundaries between projects using tags, which this convention doesn't do by itself. A [well-known way to combine Nx with DDD](https://www.angulararchitects.io/?p=21379) gives each domain a folder of several libraries, split by layer. Bounded Workspaces keeps the context whole.

What I am proposing is the combination: a small set of rules that agree with each other, and a name to make them easier to talk about. It is a convention, not a tool or a framework. It needs no dependency beyond the workspace support your package manager already has.

## 9. What it costs

- **Moving is disruptive.** Paths change, open branches conflict and build scripts break. Move one context at a time and finish each before starting the next. A half-moved repository is worse than either layout.
- **There is some repetition.** Every context has its own manifest and settings. A template helps on the first day, and shared scripts at the root help on all the others. They are also a shared dependency: a change to one reaches every context, so treat it with the care you would give the foundation.
- **You have to know your boundaries.** Draw them badly and this layout makes the mistake more visible, and more work to undo. When unsure, ask the people who do the work what their words mean.
- **Conventions drift.** A folder can't stop anyone from importing a neighbour's internals, and review won't catch every case, least of all when agents are writing much of the code. Three checks in the build cover most of it:

  1. No workspace imports from another context except through its `contracts/`.
  2. Every such import is declared as `upstream` in the front matter.
  3. Every `upstream` has a matching `downstream` on the other side.

  A small script can do all three, because the front matter is already machine-readable. I plan to build a linter that does, with the check for duplicate ADR numbers beside them. If you use Nx, its [conformance rules](https://nx.dev/blog/nx-24-1-release) are another place to put them. A small team can start on review alone. I wouldn't stay there for long.

It is also not for everything. A small application with one model has one bounded context, so it needs one folder and none of this. If separate teams need separate access and release controls, separate repositories may serve them better.

## 10. Where to start

1. **Write down the contexts you have**, using the words people use at work. Look for one word with two meanings.
2. **Add the two files at the root.** `architecture.md` gets the system context diagram and the context map, and `AGENTS.md` gets the house rules. This is useful even if you go no further.
3. **Move one context, completely.** Choose one that is changing anyway, and take its infrastructure, docs and decisions along with its code. Have it publish its contract as part of the move, because the others will need something to depend on.
4. **Empty the shared folder.** Send every single-caller lib home.
5. **Stop and look.** If the next few changes stayed inside the new workspace, carry on.

## 11. What would change my mind

A convention should say how you would know it was wrong. I would reconsider this one if:

- most changes routinely cross several contexts, even after the boundaries have been redrawn
- agents came to handle a scattered repository as well as a well-ordered one, though I would still want the order for the people
- the repeated setup cost more over a year than the scattered changes it replaced

Until then the test is simple. Pick a change the business has asked for and count the folders you have to open. If the answer is usually one, the repository is telling you about the business. If it is usually five, it is telling you about its past.

[← Back to Dev0](./README.md)
