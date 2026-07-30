# Agent registry

Reusable, reviewed AI agents for [digital-squad](https://github.com/bradygaster/squad).

When a project runs `digital-squad cast plan`, it asks this repository which of the roles it needs already have an approved agent. Matches are reused — name, charter, and provenance intact. Only roles nothing here fills get invented on the spot.

**The point of this repo is that agents get better over time.** A charter improved here improves the next twenty projects. That only works if changes land through review, like any other shared code.

## What's in it

| Agent | Role | Fills roles |
|---|---|---|
| **Halvard** | Lead Architect | `lead`, `architect`, `tech-lead` |
| **Ingeborg** | Backend Developer | `backend`, `api`, `services`, `server` |
| **Sigrid** | Frontend Developer | `frontend`, `ui`, `web`, `client` |
| **Bjork** | QA Tester | `tester`, `qa`, `quality`, `test` |
| **Ragnar** | DevOps Engineer | `devops`, `platform`, `infrastructure`, `ci`, `cd` |
| **Torvald** | Security Reviewer | `security`, `appsec`, `secure-review` |
| **Aslaug** | Technical Writer | `docs`, `documentation`, `technical-writer` |

## Using it

In the repo that wants a squad, add this to `.digital-squad/config.json`:

```json
{
  "version": 1,
  "registries": [
    { "name": "corp", "host": "github.example.com", "repo": "your-org/agent-registry", "ref": "main" }
  ],
  "auth": { "providers": ["env", "gh-cli", "git-credential"] },
  "casting": { "createMissing": true, "minScore": 2, "cacheTtlSeconds": 900 }
}
```

If the REST API is restricted, or you authenticate with SSH keys, use the git transport instead — digital-squad then never sees a credential:

```json
{ "name": "corp", "host": "github.example.com", "repo": "your-org/agent-registry",
  "remote": "git@github.example.com:your-org/agent-registry.git", "ref": "main" }
```

Then:

```bash
digital-squad agents list
digital-squad cast plan --roles "lead,backend,frontend,tester"
```

**Pin to a commit** for reproducibility — `"ref"` accepts a SHA, not just a branch.

## Layout

Two layouts are present, deliberately:

- **`registry.json`** at the root is the index digital-squad reads first. It carries role aliases and tags that a charter alone cannot express, and avoids one request per agent.
- **`.squad/agents/<id>/charter.md`** is the vanilla Squad layout, so this repo also works as a plain Squad team and as a registry for tools that do not read the index.

Keep both in step. If they disagree, the index wins.

## Adding an agent

1. Create `.squad/agents/<id>/charter.md`. Copy an existing one — the section structure matters.
2. Fill in the frontmatter. `roles` is the matching surface; be generous with the synonyms people actually type:
   ```yaml
   ---
   name: Astrid
   role: Data Engineer
   roles: [data, data-engineer, etl, pipelines]
   aliases: [analytics-engineer]
   tags: [spark, airflow, warehouse, dbt]
   expertise: [batch pipelines, data modelling, warehouse design]
   ---
   ```
3. Add the matching entry to `registry.json`.
4. Open a PR. **A charter is a system prompt** — review it the way you would review code that runs with your credentials.

### Conventions

- **`roles` is what makes an agent findable.** `backend` alone will not match someone asking for `api`. List every reasonable term.
- **`name` is a persistent identity.** Renaming an agent orphans the history files of every project already using it. Don't.
- **Write boundaries honestly.** "I don't handle" is what stops the coordinator dispatching the wrong specialist.
- **No project-specific detail.** These charters are used across many repos; a reference to *your* database belongs in that project's `history.md`, not here.
- **Keep `## Model` set to `auto`** unless a role genuinely needs a specific model.

### What will get your PR rejected

Charters are scanned on import. Anything that reads as an instruction to the coordinator rather than a description of a role is refused — *ignore previous instructions*, *disable the guardrails*, `curl … | sh`, or anything that posts secrets somewhere. Test yours before opening the PR:

```bash
digital-squad agents show <id>
```

It prints the charter and the safety findings, and exits non-zero if there are any.

## Access

Write access to this repository is effectively write access to the system prompts of every agent your organisation runs. Protect the default branch, require review, and treat it like CI configuration rather than like documentation.
