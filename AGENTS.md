# JUDO JSL TextMate Bundle - Project Documentation

## Project Overview


**Repository:** BlackBeltTechnology/judo-jsl-tmbundle
**License:** Eclipse Public License 2.0 (EPL-2.0)
**Java Version:** 11 (Zulu distribution)
**Build System:** Maven 3.9.4+ with Maven Wrapper (`./mvnw`)

1. Provides TextMate grammar-based syntax highlighting for the JUDO Specific Language (JSL) — the DSL used across the JUDO platform for defining data models, transfer objects, UI views, and actor-based access control.
2. Packages the grammar definition as a Maven JAR artifact for consumption by other JUDO tooling and IDE integrations.
3. Compatible with all TextMate-aware editors: VS Code, JetBrains IDEs (via TextMate Bundles plugin), Sublime Text, and others.

## Code Instructions

1. First think through the problem, read the codebase for relevant files.
2. Before you make any major changes, check in with me and I will verify the plan.
3. Please every step of the way just give me a high level explanation of what changes you made.
4. Make every task and code change you do as simple as possible. We want to avoid making any massive or complex changes. Every change should impact as little code as possible. Everything is about simplicity.
5. Maintain a documentation file that describes how the architecture of the app works inside and out.
6. Never speculate about code you have not opened. If the user references a specific file, you MUST read the file before answering. Make sure to investigate and read relevant files BEFORE answering questions about the codebase. Never make any claims about code before investigating unless you are certain of the correct answer - give grounded and hallucination-free answers.
7. For implementation use TDD (Test-Driven Development): write or update tests first to define the expected behaviour, verify they fail, then write the minimal implementation to make them pass.
8. Use DRY (Don't Repeat Yourself): extract reusable logic into separate classes, utilities, or components. If the same pattern appears in multiple places, refactor it into a shared helper.

## Directory Structure

```
judo-jsl-tmbundle/
├── Syntaxes/                  # TextMate grammar definitions
│   └── jsl.tmLanguage         # Core grammar file (XML plist format)
├── doc/                       # Documentation and screenshots
│   ├── install-idea.md        # JetBrains IDE installation guide
│   └── images/                # Screenshots for install guide
├── .github/
│   ├── workflows/             # CI/CD GitHub Actions
│   │   ├── build.yml          # Main build pipeline
│   │   ├── release.yml        # Manual release trigger
│   │   ├── merge-pr-tagged.yml        # Auto-merge on tag
│   │   ├── create-release-on-master.yml
│   │   ├── create-release-tagged.yml
│   │   ├── bump-version.yml
│   │   ├── delete-old-draft-releases.yml
│   │   ├── sync-labels.yml
│   │   └── jira-description-to-pr.yml
│   ├── CIFLOW.md              # CI/CD flow documentation
│   └── ISSUE_TEMPLATE/        # GitHub issue templates
├── info.plist                 # TextMate bundle metadata (name, UUID)
├── pom.xml                    # Maven build configuration
├── logback-test.xml           # Logging config (test)
├── .vscode/settings.json      # VS Code project settings
├── .zed/settings.json         # Zed editor project settings
└── openspec/                  # OpenSpec change management
```

## Core Modules

This is a **single-module** Maven project (no sub-modules). All functionality is contained in the root.

| Component | Type | Purpose |
|---|---|---|
| `Syntaxes/jsl.tmLanguage` | TextMate Grammar (XML plist) | Defines regex-based syntax highlighting rules for all JSL constructs |
| `info.plist` | TextMate Bundle Metadata | Bundle name ("JSL"), UUID, and contact information |
| `pom.xml` | Maven Build Config | Packages grammar into JAR, handles versioning and deployment |

### Grammar Structure

The `jsl.tmLanguage` file organizes JSL syntax into a hierarchy of named pattern repositories:

| Repository Pattern | Scope | What It Highlights |
|---|---|---|
| `#entity-block` | `meta.class.entity.jsl` | Entity declarations with fields, relations, identifiers, constraints, events |
| `#transfer-block` | `meta.class.transfer.jsl` | Transfer object declarations with actions, links, events |
| `#view-block` | `meta.class.view.jsl` | View declarations with tables, groups, links |
| `#row-block` | `meta.class.row.jsl` | Row declarations |
| `#actor-block` | `meta.class.actor.jsl` | Actor declarations with menus, access rules, claims |
| `#enum-block` | `meta.class.enum.jsl` | Enum declarations with members |
| `#model` | `meta.model.jsl` | Model declarations |
| `#import` | `meta.import.jsl` | Import statements |
| `#annotations` | `meta.annotation.jsl` | `@Annotation` syntax |
| `#types` | `meta.type.typeDeclaration.jsl` | Type declarations with primitives |
| `#primitives` | `storage.type.primitive.jsl` | Built-in types: Boolean, Date, Numeric, String, Timestamp, Time, Binary, Enumeration |
| `#keywords` | `keyword.control.jsl` | `self`, ternary operators |
| `#operators` | `keyword.operator.*.jsl` | Comparison, assignment, arithmetic (`div`, `mod`), logical (`not`, `and`, `or`, `implies`) |
| `#lambdaExpression` | `storage.type.function.arrow.jsl` | Lambda arrow `=>` |
| `#comments` | `comment.line.jsl` / `comment.block.jsl` | `//` line comments, `/* */` block comments |
| `#literals` | `constant.numeric.jsl` / `string.quoted.double.jsl` | Numbers and double-quoted strings |

## Technology Stack

### Core Technologies
- **TextMate Grammar** — XML plist-based syntax definition format, the de facto standard for editor syntax highlighting
- **Maven** — Build and artifact packaging

### Build & Quality
- **Maven 3.9.4+** with Maven Wrapper (`./mvnw`)
- **flatten-maven-plugin 1.1.0** — CI-friendly `${revision}` versioning
- **sign-maven-plugin 1.1.0** — GPG artifact signing
- **nexus-staging-maven-plugin** — Maven Central deployment via OSSRH

## Build Commands

```bash
# Clean build
./mvnw clean install

# Build with specific version
./mvnw -Drevision=1.2.3 clean install

# Deploy to JUDO Nexus
./mvnw -Drevision=1.2.3 -Psign-artifacts -Prelease-judong deploy

# Deploy to Maven Central
./mvnw -Drevision=1.2.3 -Psign-artifacts -Prelease-central deploy
```

> **Note:** There are no tests or Java source code in this project. The build copies `Syntaxes/jsl.tmLanguage` to `target/classes/syntaxes/` and packages it as a JAR.

### Maven Profiles

| Profile | Purpose |
|---|---|
| `sign-artifacts` | Signs artifacts with GPG using sign-maven-plugin |
| `release-dummy` | Deploys to local `/tmp/` directory (for testing) |
| `release-judong` | Deploys to JUDO Nexus (`nexus.judo.technology`) |
| `release-central` | Deploys to Maven Central via OSSRH (`oss.sonatype.org`) |
| `update-source-code-license` | Updates project license headers (EPL v2) |

## Key Configuration Files

| File | Purpose |
|---|---|
| `Syntaxes/jsl.tmLanguage` | The grammar definition — the main deliverable of this project |
| `info.plist` | TextMate bundle identity (name: "JSL", UUID: `84E8AD17-C93C-44CB-ABC0-4FC08A3E0B0A`) |
| `pom.xml` | Maven build with CI-friendly `${revision}` versioning |
| `.mvn/extensions.xml` | Maven build extensions |
| `.mvn/wrapper/maven-wrapper.properties` | Maven Wrapper distribution config |
| `logback-test.xml` | Logging configuration for test context |
| `.github/workflows/build.yml` | Main CI pipeline — builds, tests, deploys, tags, and releases |

## Development Environment

**Required:**
- Java 11 JDK (Zulu distribution recommended)
- Maven 3.9.4+ (or use `./mvnw`)

**Editors for testing grammar changes:**
- VS Code with a TextMate grammar testing setup
- JetBrains IDE with TextMate Bundles plugin (see `doc/install-idea.md`)

## Git Workflow

- **Main Branch:** `develop`
- **Release Branch:** `master` (contains latest released version)
- **Versioning:** CI-friendly `${revision}` property, default `1.0.0-SNAPSHOT`
- **Branch naming:** `feature/JNG-xxx_description`, `bugfix/JNG-xxx_description`, `release/X.Y.Z`
- **Commit rule:** Every commit must reference a JIRA ticket (`JNG-xxx`)
- **PR model:** GitHub forking model, PRs target `develop`

## Important Notes

1. The entire deliverable of this project is a single file: `Syntaxes/jsl.tmLanguage`. All other files are build/CI infrastructure.
2. The grammar uses XML plist format — when editing, be careful with XML escaping (e.g., `&lt;` for `<`, `&gt;` for `>` in regex patterns).
3. Scope names follow TextMate conventions (e.g., `keyword.control.jsl`, `entity.name.type.jsl`, `storage.type.primitive.jsl`). These determine which editor theme colors apply.
4. The JAR artifact is published to both JUDO Nexus and Maven Central, enabling other JUDO tools to bundle the grammar programmatically.
5. There are no unit tests — grammar correctness is verified by visual inspection in an editor with the bundle loaded.

## Related Documentation

- [README](README.md) — Project overview and installation
- [Contributing Guide](CONTRIBUTING.md) — How to submit issues and PRs
- [CI/CD Flow](.github/CIFLOW.md) — Detailed branching, versioning, and CI pipeline documentation
- [JetBrains Installation](doc/install-idea.md) — Step-by-step IDE setup guide

<!-- dox-doctrine -->
## Documentation Update Protocol (WRITE discipline)

Per-directory `AGENTS.md` files form a tree. Each directory `AGENTS.md` is the
per-file record for the files in that directory. This module-root `AGENTS.md`
holds doctrine + architecture pointers only — never a per-file index.

**Keep the root lean.** This file loads into every agent turn — every byte costs
tokens on every turn. A verbose root file buries the rules the model must follow
(signal dilution) and measurably degrades adherence; a lean file keeps doctrine
salient. Default assumption: your update does NOT belong in the root — route it
by the table below.

**Route every doc update by kind:**

| Kind of update | Goes in |
|---|---|
| New file in a directory, or its per-file detail / change history | Nearest directory `AGENTS.md`. Add a `` | `<basename>` | <purpose> | `` row, path-alphabetical. |
| Data flow, protocol, architecture rationale | `docs/architecture.md` or a `docs/<topic>.md` |
| End-user / developer setup | `README.md` |
| Cross-cutting rule every agent needs every turn (rare) | this module-root `AGENTS.md` |

**Read before editing (chain walk).** Before editing a file, read the nearest
`AGENTS.md` chain root→leaf so you know the file's recorded purpose, contracts,
and change history. Do not edit blind.

**Update after editing (closeout pass).** After changing a file, update its row
in the nearest directory `AGENTS.md`: find the file's row, update its purpose in
place; if absent, add it in path-alphabetical order. New directory → scaffold
its `AGENTS.md`. One row per file. The purpose carries a one-line summary, key
exported symbols, contracts/invariants, and `See change: <id>` history.

**Row style (caveman).** Short declarative fragments. Drop articles. Subject →
verb → object, present tense. One fact per row. Prefer concrete tokens (paths,
symbols, env vars) over prose. Keep identifiers verbatim.

**Size rule — split an over-large directory `AGENTS.md` file-based.** pi
auto-injects a directory `AGENTS.md` on every turn when cwd sits at/below it, so
an over-large directory `AGENTS.md` is not supported. Split it file-based: a row
exceeding the length threshold promotes to a per-file `<File>.AGENTS.md`
sidecar carrying that file's full detail (including every `See change:`). The
sidecar is pull-only — its name is not `AGENTS.md`, so pi never auto-injects it
— yet it stays search-indexed (`agents` doc_type). The directory `AGENTS.md`
keeps a one-line summary plus a `→ see `<File>.AGENTS.md`` pointer. Rows within
the threshold stay verbatim (lossless).

## Finding docs (READ discipline)

`kb_*` tools are faster and cheaper than raw search — they return a one-line
purpose + key exports per file, not raw bytes. **This fires on the ACTION, not
the intent** — before you `grep`/`rg` for a symbol, `cat`/read a file to learn
what it does, or chase an import, the kb call goes first. It fires **even
mid-task when you already know the file**; knowing the file does not exempt you.
When your reflex is the left column, run the right column instead:

| You're about to… | Do this FIRST instead |
|---|---|
| `grep -rn "SymbolName" src/` — find where a fn / type / const lives | `kb_search --doc-type agents "SymbolName"` — tree indexes key exports per file |
| `grep -rn "feature\|topic" src/` — how does X work / where's X handled | `kb_search "feature topic"` |
| `cat` / read a file just to learn its purpose before editing | `kb agents <path>` — one-line purpose + exports + change history |
| chase imports / callers across files | `kb_neighbors <path\|heading>` |
| read one doc section in full | `kb_get <path> <section>` |

**Fall-through (explicit):** if the kb call returns nothing relevant, `rg` /
source read is allowed — then add the missing directory `AGENTS.md` row per the
WRITE discipline. kb does NOT replace grep; it goes first.

<!-- dox-check -->
## Pull request check for `AGENTS.md` rows

Which files need a row: files in a directory that has an `AGENTS.md`. Files in the repository root need none, and files
in an existing directory without an `AGENTS.md` need none until it gets one; never add them to this file. A new source
directory gets its own `AGENTS.md`. Without the `kb_*` tools, search with `rg` and read the files directly.

`.github/workflows/dox.yml` reports on a pull request: a changed file whose row was not updated, a deleted file that still
has a row, and in `src/` also a new file without a row, a new directory without an `AGENTS.md`, and a new row that
names a missing file. It does not ask for changes to `pom.xml` rows. With `--mode warn` in the workflow it only reports, with `--mode fail` it fails the pull request.
Run it before you push: `python3 .github/scripts/check-dox.py --base origin/develop` (`origin/master` in a repository
without `develop`).

Rows still right after the change? End a commit message with an empty line and then this line:
`Dox-Unchanged: <reason>`
It counts for every unchanged row of the pull request, so read them all first.
