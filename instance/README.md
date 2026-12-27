# The architecture of the bash-365 repositories

> What this fork of [bamr87/arch](https://github.com/bamr87/arch) adds: a design of every public repository of the organization, and the landscape around them.

| | |
| --- | --- |
| [`models/fleet.arch.yml`](models/fleet.arch.yml) | The landscape: the repositories, who uses them, and what they take from each other and from outside. As a document: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) |
| `models/*.arch.yml` | One design for each repository. The studio opens these |
| `docs/<repository>/` | The same as a document, with diagrams and decisions. Generated, never edited |

| Repository | Design | Document |
| --- | --- | --- |
| [.github](https://github.com/bash-365/.github) | [hub](models/hub.arch.yml) | [Read](docs/hub/ARCHITECTURE.md) |
| [1984-bookstore](https://github.com/bash-365/1984-bookstore) | [1984-bookstore](models/1984-bookstore.arch.yml) | [Read](docs/1984-bookstore/ARCHITECTURE.md) |
| [bash-365-apex](https://github.com/bash-365/bash-365-apex) | [bash-365-apex](models/bash-365-apex.arch.yml) | [Read](docs/bash-365-apex/ARCHITECTURE.md) |
| [bash-365.com](https://github.com/bash-365/bash-365.com) | [bash-365-com](models/bash-365-com.arch.yml) | [Read](docs/bash-365-com/ARCHITECTURE.md) |
| [bashos](https://github.com/bash-365/bashos) | [bashos](models/bashos.arch.yml) | [Read](docs/bashos/ARCHITECTURE.md) |
| [csv-vscoode](https://github.com/bash-365/csv-vscoode) | [csv-vscoode](models/csv-vscoode.arch.yml) | [Read](docs/csv-vscoode/ARCHITECTURE.md) |
| [djangoerp](https://github.com/bash-365/djangoerp) | [djangoerp](models/djangoerp.arch.yml) | [Read](docs/djangoerp/ARCHITECTURE.md) |
| [infra](https://github.com/bash-365/infra) | [infra](models/infra.arch.yml) | [Read](docs/infra/ARCHITECTURE.md) |
| [label-studio](https://github.com/bash-365/label-studio) | [label-studio](models/label-studio.arch.yml) | [Read](docs/label-studio/ARCHITECTURE.md) |
| [posthog-xe](https://github.com/bash-365/posthog-xe) | [posthog-xe](models/posthog-xe.arch.yml) | [Read](docs/posthog-xe/ARCHITECTURE.md) |

## Work with it

```bash
tools/check.sh setup                 # once
tools/instance.sh refresh            # read the repositories again, and say what differs from the designs
backend/.venv/bin/archstudio serve   # the studio with these designs, on http://127.0.0.1:8121
tools/instance.sh docs               # after a change to a design
tools/instance.sh check              # what CI checks
```

An agent that works in one of the repositories gets its design, documents and decisions with `archstudio mcp --repo . --landscape <this checkout>/instance/models/fleet.arch.yml`.

`posthog-xe` and `infra` are in the landscape by hand, because the registry in `bash-365/.github` doesn't list them yet. The two views of the landscape name what they show, so add a new repository to them too.

Change only this folder here. A change to arch itself goes to [bamr87/arch](https://github.com/bamr87/arch), and comes back with **Sync fork**. [The guide](../docs/guide.md#set-it-up-for-another-owner) has the rest.
