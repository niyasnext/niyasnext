# Project guide

I build open-source applications, AI skills, developer tools and templates. This page says how they are organized, named,
licensed and versioned, so that you know what to expect before you use one or contribute to it.

## Where things go

- **An application** has its own repository, named after the product.
- **A developer tool** has its own repository, named for what it does, in the style of `check-links`.
- **AI skills** go into one shared collection, with a folder for each skill.
- **Reusable workflows** for CI and automation go into one shared collection.
- **A template** has its own repository, marked as a template on GitHub. Its name starts with `template-`.

New names are lowercase with hyphens. A repository that already has another name keeps it, so that links go on working.

Something small starts in a collection. It moves to its own repository when it needs its own releases, dependencies or
issue list, and the collection then links to it.

## AI skills

Skills follow the open [Agent Skills specification](https://agentskills.io/specification), so they are not tied to one
product. Each one is a folder with the same name as the skill:

```text
skill-name/
├── SKILL.md      what it does, and how
├── scripts/      code the agent runs
├── references/   further reading
└── assets/       templates and data
```

Only `SKILL.md` is required. Before a skill is published:

- The description says what it does **and** when to use it, because that is how an agent decides to load it.
- `SKILL.md` stays under 500 lines. Longer material goes to `references/`.
- It lists what its scripts read, write and send over the network. A skill acts with your permissions, so you should be
  able to check it before you install it.
- It was tried on real tasks, including one where it should **not** be used.
- It contains no secrets, customer data or private instructions.

## Before a repository is public

- [ ] A README that says what it is, who it is for, how to start, and what it cannot do yet
- [ ] A license file
- [ ] A one-sentence description, and topics that people would search for
- [ ] A quick start that was followed once on a clean copy
- [ ] Automated checks that run on every pull request
- [ ] A private way to report security problems
- [ ] No secrets or personal data, in the files or in the history

Projects that take contributions also have a contributing guide, a code of conduct, issue forms and a changelog.

## Licenses

- **Applications, tools and skills** use [Apache-2.0](https://spdx.org/licenses/Apache-2.0.html) by default. It is
  permissive and has a clear patent grant.
- **Templates and snippets** use [MIT-0](https://spdx.org/licenses/MIT-0.html) by default, so there is no notice to carry
  along when you copy a file into your own project.

The `LICENSE` file in each repository is what counts. Contributions are accepted under the same license, with a sign-off
([DCO](https://developercertificate.org)) and without a contributor license agreement.

## Status and versions

Each README says near the top which of these applies:

| Status           | What you can expect                                                    |
| ---------------- | ---------------------------------------------------------------------- |
| **Experimental** | It may change completely or disappear. Do not depend on it             |
| **Active**       | Developed and supported as the README describes                        |
| **Maintenance**  | Finished. It gets fixes, but no new features                           |
| **Archived**     | Read-only. The README says why, and names an alternative if I know one |

Releases follow [Semantic Versioning](https://semver.org), with a changelog that says what you have to do when you
upgrade. Before 1.0, a minor version may contain breaking changes.

## AI-assisted contributions

They are welcome under one condition: a person has read, tested and understood every line, and signs it off.
