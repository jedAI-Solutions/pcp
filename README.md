# PCP — Personal Context Protocol

> PCP is an open standard for storing your personal "brain" under your own key and letting AI agents rent context instead of owning it.

## Abstract

Personal Context Protocol (PCP) defines a minimal, implementation‑agnostic standard for representing a person's private contextual data (notes, files, chats, entities, decisions) and granting AI agents **temporary, fine‑grained access** to that data.

PCP introduces:

- a layered **privacy model** ("onion" layers) and **life domains** ("sectors");
- a common metadata schema for content objects;
- an agent profile and access‑policy model;
- a structured way for agents to request **access elevation** and for users to explicitly approve or deny that at runtime.

PCP assumes end‑to‑end encryption and zero‑knowledge storage: providers host encrypted "brains", but only users hold the keys and decide which agents can see which slices of context. An optional identity/audit layer (e.g. DIDs + blockchain) can be used to anchor agent and user identities and to record access decisions immutably.

---

## Status

- Status: Draft
- Version: 0.1
- Author: Jevgenij Noskov
- License: MIT / Apache‑2.0

---

## Why PCP?

Today, powerful AI agents only work well if you give them your entire life: chats, documents, habits, projects, long‑term plans. In almost all setups, that data ends up owned by model providers or SaaS platforms.

PCP separates the **personal brain** (your long‑term context) from the models. Your data lives in an encrypted vault under your key, and agents can only **rent slices of context** through explicit, granular access rules (layers, sectors, policies, elevation requests).

This lets you use the best cloud models and autonomous agents without selling your soul to any single provider.

---

## 1. Purpose

The Personal Context Protocol (PCP) defines a minimal set of concepts and data structures for:

- storing a user's personal context (notes, files, chats, entities, decisions, links) in an encrypted **personal vault**;
- describing **privacy depth** and **life domains** for each object (layers & sectors);
- granting AI agents **temporary, fine‑grained access** to this context according to explicit rules;
- logging agent requests for **access elevation** and the user's responses;
- optionally anchoring identities and audit events in decentralized infrastructure.

PCP does **not** define:

- specific crypto primitives or storage engines;
- transport protocols (HTTP/gRPC/WebSocket, etc.);
- particular LLMs or agent frameworks.

---

## 2. Core Concepts

### 2.1. Layers (privacy depth)

PCP defines four privacy layers:

- `L0` — `PUBLIC`  
  External / almost‑public content.

- `L1` — `WORK`  
  Work/operational content: projects, clients, tasks, logistics.

- `L2` — `CONFIDENTIAL`  
  Sensitive work or personal content that should only be visible to a limited set of agents.

- `L3` — `CORE`  
  Deeply personal content: diary, health, relationships, inner thoughts.

Client UIs may display these with different labels or icons, but PCP uses the canonical codes `L0`–`L3`.

### 2.2. Sectors (life domains)

Sectors describe **what area of life** an object belongs to.

Initial (extensible) registry:

- `S_BIZ` — business / projects
- `S_FIN` — finance
- `S_REL` — relationships
- `S_HEALTH` — health
- `S_LEARN` — learning
- `S_CREAT` — creativity
- `S_ADMIN` — admin / household / logistics

Objects may be tagged with one or multiple sectors.

---

## 3. Object Record

Any content piece managed under PCP is described by an **Object Record**. The record contains metadata only; content itself is stored and encrypted separately.

### 3.1. Object Record

```jsonc
{
  "id": "obj_123",                  // unique within a vault
  "type": "note",                   // content type (see below)
  "layer": "L1",                    // L0 | L1 | L2 | L3
  "sectors": ["S_BIZ"],             // list of sector codes
  "created_by": "human:jvn",        // issuer: human:<id> or agent:<agent_id>
  "created_at": "2026-02-25T00:00:00Z",
  "updated_at": "2026-02-25T00:05:00Z",
  "relations": ["obj_45", "obj_67"],    // graph edges to other objects
  "access_policy_id": "policy_default_L1"
}
```

#### 3.1.1. `type`

Recommended base set:

- `note` — textual note
- `file` — file (PDF, docx, media, etc.)
- `chat` — chat/session fragment
- `decision` — explicit decision
- `task` — task / todo
- `entity` — entity (person, company, project, account, etc.)

Implementations may extend the set.

#### 3.1.2. Content

The Object Record does **not** include the content itself.

Content is addressed by `id` and stored as an encrypted blob. PCP only standardizes:

- where the object sits in the privacy "onion";
- which domains it belongs to;
- how it links to other objects;
- which policies govern access.

---

## 4. Agent Profile

An **Agent Profile** defines an AI agent's identity and its baseline permissions.

### 4.1. Agent Profile

```jsonc
{
  "agent_id": "agent_claude_planner",      // local id; may map to a DID (see §9)
  "name": "Claude Planner",
  "description": "Weekly and project planning assistant",
  "base_access": {
    "max_layer": "L1",                     // no deeper than L1 by default
    "allowed_sectors": ["S_BIZ", "S_ADMIN"],
    "allowed_types": ["note", "decision", "task"],
    "time_range": {
      "mode": "relative",                 // relative | absolute | all
      "last_days": 365
    }
  },
  "can_request_elevation": true,
  "elevation_limits": {
    "max_layer": "L2",                    // maximum layer the agent may ever request
    "allowed_sectors": ["S_FIN"],         // maximum sectors for elevation
    "requires_user_confirm": true
  },
  "write_capabilities": {
    "can_create": ["note", "task", "decision"],
    "max_layer": "L1"                     // no writes into L2/L3
  }
}
```

### 4.2. Semantics

- `base_access` — what the agent can see without extra approval.
- `can_request_elevation` + `elevation_limits` — if and how far the agent may ask to go beyond the baseline.
- `write_capabilities` — which object types and layers the agent may create/modify.

At runtime, the vault/client must enforce this together with per‑object Access Policies.

---

## 5. Access Policy

An **Access Policy** constrains which agents may see or use certain objects.

### 5.1. Access Policy

```jsonc
{
  "policy_id": "policy_default_L2",
  "max_layer_allowed": "L2",                 // objects under this policy are not visible beyond L2
  "allowed_sectors": ["S_BIZ", "S_FIN"],     // optional sector whitelist
  "allowed_agents": [
    "agent_claude_planner",
    "agent_finance"
  ],
  "blocked_agents": [],                      // optional blacklist
  "shareable": false,                        // false: never include in prompts to cloud LLMs
  "flags": {
    "local_only": true                       // true: must stay within local boundary
  }
}
```

Policies may be attached:

- by default to layers (e.g. all `L3` → `shareable=false`, `local_only=true`);
- to folders/projects;
- to individual objects.

---

## 6. Context Access Requests

Agents access context by sending **requests** to the vault/client (PCP layer). Transport is out of scope.

### 6.1. Context Read Request

```jsonc
{
  "type": "CONTEXT_READ",
  "agent_id": "agent_claude_planner",
  "session_id": "sess_abc",
  "criteria": {
    "layers": ["L0", "L1"],
    "sectors": ["S_BIZ"],
    "types": ["note", "decision"],
    "time_range": {
      "mode": "relative",
      "last_days": 90
    },
    "limit": 50
  }
}
```

The vault/client must:

- compute the agent's effective permissions (see §7),
- filter objects by:
  - Agent Profile (base + any elevation),
  - Access Policies,
- and return only allowed objects.

Example response:

```jsonc
{
  "type": "CONTEXT_READ_RESULT",
  "session_id": "sess_abc",
  "objects": [
    {
      "id": "obj_123",
      "type": "note",
      "layer": "L1",
      "sectors": ["S_BIZ"],
      "access_policy_id": "policy_default_L1"
    },
    {
      "id": "obj_456",
      "type": "decision",
      "layer": "L1",
      "sectors": ["S_BIZ", "S_FIN"],
      "access_policy_id": "policy_default_L1"
    }
  ]
}
```

### 6.2. Access Elevation Request

When baseline access is insufficient, the agent sends:

```jsonc
{
  "type": "ACCESS_ELEVATION_REQUEST",
  "agent_id": "agent_claude_planner",
  "session_id": "sess_abc",
  "requested_access": {
    "layers": ["L2"],
    "sectors": ["S_FIN"],
    "types": ["note", "decision"],
    "time_range": {
      "mode": "relative",
      "last_days": 180
    }
  },
  "reason": "Need income history and past pricing decisions to propose a realistic plan."
}
```

This must be surfaced to the user in human language.

User response:

```jsonc
{
  "type": "ACCESS_ELEVATION_RESPONSE",
  "session_id": "sess_abc",
  "status": "ALLOW_PARTIAL",               // ALLOW | ALLOW_PARTIAL | DENY
  "granted_access": {
    "layers": ["L2"],
    "sectors": ["S_FIN"],
    "types": ["note", "decision"],
    "time_range": {
      "mode": "relative",
      "last_days": 60
    }
  }
}
```

The client/runtime then:

- updates the **effective access** for (`agent_id`, `session_id`);
- sets an expiry;
- logs the event (optionally also in a decentralized audit layer, see §9).

---

## 7. Runtime Access (effective permissions)

Implementations will usually maintain an internal **effective_access** object per agent/session, representing the intersection of:

- Agent Profile `base_access`;
- any granted elevation for this session;
- all relevant Access Policies.

Example internal representation:

```jsonc
{
  "agent_id": "agent_claude_planner",
  "session_id": "sess_abc",
  "effective_access": {
    "layers": ["L0", "L1", "L2"],
    "sectors": ["S_BIZ", "S_FIN"],
    "types": ["note", "decision", "task"],
    "time_range": {
      "mode": "relative",
      "last_days": 60
    }
  },
  "expires_at": "2026-02-25T01:00:00Z"
}
```

This object is not part of the PCP wire format; it's a recommended internal model.

---

## 8. Security & Encryption (high‑level)

PCP is designed to work with **zero‑knowledge, end‑to‑end encrypted vaults**:

- Content is encrypted client‑side;
- The vault server stores only encrypted blobs + PCP metadata (optionally also encrypted);
- The user controls the master keys (ideally via a hardware‑backed keystore or wallet);
- Agents never receive raw keys — they operate behind the boundary of a trusted client/runtime.

PCP does not specify:

- key derivation methods;
- crypto algorithms;
- authentication schemes.

Implementers should follow best practices from password managers and E2EE storage.

---

## 9. Optional Decentralized Identity & Blockchain Layer

PCP can be extended with an optional decentralized layer to:

- bind users and agents to **decentralized identifiers** (DIDs);
- issue **verifiable credentials** about agent capabilities/attestations;
- anchor access decisions and audit events on a blockchain or similar immutable log.

### 9.1. Mapping identities

- A `human:<id>` may be associated with a DID (e.g. `did:pkp:...`).
- An `agent_id` may also map to a DID, allowing third‑party agents to prove their identity and capabilities cryptographically.

This enables:

- users to verify that an agent is who it claims to be (not a rogue clone);
- vaults to enforce policies based on verified attributes (e.g., "only agents with VC:FinanceAssistant may request L2/S_FIN").

### 9.2. Audit anchoring

Elevation events and key access decisions can be optionally anchored as **hashes** or **Merkle roots** on a blockchain or append‑only log:

- on‑chain:
  - event hashes (e.g., hash of `ACCESS_ELEVATION_REQUEST` + `RESPONSE`),
  - references to DIDs of user and agent,
  - minimal metadata (timestamp, vault instance id);
- off‑chain:
  - full event payload,
  - full PCP objects and content.

This provides tamper‑evident audit trails ("this agent got L2/S_FIN for 60 days at time T, with user consent") and interoperability across vault providers that adhere to the same scheme.

PCP does not mandate a particular chain, DID method, or VC format. It only suggests that `agent_id` and `human:<id>` can be linked to DIDs, and that elevation events are natural candidates for immutable anchoring.

---

## 10. Non‑goals

PCP does not aim to:

- define UI/UX (only recommends how to map layers/sectors to human‑readable concepts);
- prescribe any LLM engines, agent frameworks, or orchestration stacks;
- dictate prompt‑building strategies or token‑budget heuristics.

---

## 11. Potential Extensions

Future revisions may include:

- a standardized registry of `type` and `sector` values with descriptions;
- recommended logging and audit schemas (including DID/VC claims);
- multi‑user / team context sharing semantics;
- an HTTP/JSON reference API for PCP operations.

---

## 12. Reference Implementations (WIP)

Planned / suggested:

- `pcp-js`: client/runtime library for PCP objects and access checks.
- `pcp-vault`: self‑hosted encrypted vault that speaks PCP.
- `pcp-gateway-openclaw`: example connector between PCP vault and an agent framework (e.g. OpenClaw).

---

## License

MIT / Apache‑2.0
