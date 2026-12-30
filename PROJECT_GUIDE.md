# Project guide

How I set up, name, license and retire the projects on this account. It is here so that contributors know what to expect,
and so that I decide these things once.

[Open Fieldwork](https://github.com/niyasnext/Open-Fieldwork) is the only published project so far. It is older than this
page and keeps its capitalized name; the rest applies to it as well.

## Where things go

| Kind                      | Repository                                  | Name                                 |
| ------------------------- | ------------------------------------------- | ------------------------------------ |
| Application               | One each                                    | The product's name: `open-fieldwork` |
| Developer tool            | One each                                    | What it does: `check-links`          |
| AI skills                 | One shared collection, one folder per skill | `skills`                             |
| Reusable CI and workflows | One shared collection                       | `workflows`                          |
| Template                  | One each, marked as a template repository   | `template-` and what it starts       |

The names in this table are examples and plans, not links to finished work.

Names are lowercase with hyphens. Something small starts in a collection. It gets its own repository when it needs its own
releases, its own dependencies or its own issue list, and the collection then links to it.

## AI skills

Skills follow the open [Agent Skills specification](https://agentskills.io/specification), so they are not tied to one
product:

```text
skills/
├── README.md              what is here, and how to install it
├── LICENSE
└── skills/
    └── skill-name/        the folder and the skill have the same name
        ├── SKILL.md       name, description, instructions
        ├── scripts/       optional: code the agent runs
        ├── references/    optional: detail it reads when needed
        └── assets/        optional: templates and data
```

Before a skill is published:

- The description says what it does **and** when to use it, because that is how an agent decides to load it.
- `SKILL.md` stays under 500 lines. Longer material goes to `references/`.
- It lists what its scripts read, write and send over the network. A skill acts with your permissions, so you should be
  able to check it before you install it.
- It was tried on real tasks, including one where it should **not** be used.
- It contains no secrets, customer data or private instructions.

## Before a repository is public

- [ ] A README that says what it is, who it is for, how to start, and what it cannot do yet
- [ ] A license file
- [ ] A one-sentence description and topics that people would search for
- [ ] A quick start that was followed once on a clean copy
- [ ] Automated checks that run on every pull request
- [ ] A private way to report security problems
- [ ] No secrets or personal data, in the files or in the history

Projects that take contributions also have a contributing guide, a code of conduct, issue forms and a changelog.

## Licenses

| What                                | Default                                                 | Why                                                         |
| ----------------------------------- | ------------------------------------------------------- | ----------------------------------------------------------- |
| Applications, tools and skills      | [Apache-2.0](https://spdx.org/licenses/Apache-2.0.html) | Permissive, with a clear patent grant                       |
| Templates and snippets to be copied | [MIT-0](https://spdx.org/licenses/MIT-0.html)           | No notice to carry along when you copy a file into your own |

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
