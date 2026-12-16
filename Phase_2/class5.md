# Class 5: YAML for DevOps — Writing GitHub Actions Workflows

---

## Table of Contents
1. [What is YAML?](#what-is-yaml)
2. [Where is YAML Used in DevOps?](#where-is-yaml-used-in-devops)
3. [YAML Golden Rules](#yaml-golden-rules)
4. [Key-Value Pairs (Variables)](#key-value-pairs-variables)
5. [Data Types](#data-types)
6. [Strings and Quotes](#strings-and-quotes)
7. [Comments](#comments)
8. [Lists (Arrays)](#lists-arrays)
9. [Objects (Maps / Dictionaries)](#objects-maps--dictionaries)
10. [Nesting: Lists of Objects and Objects of Lists](#nesting-lists-of-objects-and-objects-of-lists)
11. [Multi-line Strings](#multi-line-strings)
12. [Anchors and Aliases (Reuse)](#anchors-and-aliases-reuse)
13. [YAML vs JSON](#yaml-vs-json)
14. [YAML in GitHub Actions — Line by Line](#yaml-in-github-actions--line-by-line)
15. [Variables, Secrets and Expressions in GitHub Actions](#variables-secrets-and-expressions-in-github-actions)
16. [Matrix, Conditions and Job Dependencies](#matrix-conditions-and-job-dependencies)
17. [Lab: Build a Complete Workflow Step by Step](#lab-build-a-complete-workflow-step-by-step)
18. [Common YAML Mistakes](#common-yaml-mistakes)
19. [Incident: Workflow Not Running Because of a YAML Error](#incident-workflow-not-running-because-of-a-yaml-error)
20. [Quick Reference](#quick-reference)

---

## What is YAML?

**YAML** stands for **"YAML Ain't Markup Language"** (a joke name; it used to mean "Yet Another Markup Language").

It is a **human-friendly text format for writing data and configuration**. You describe *what you want*, and a tool (GitHub Actions, Docker, Kubernetes...) reads the file and does the work.

| Fact | Detail |
|------|--------|
| File extension | `.yml` or `.yaml` (both are the same) |
| Purpose | Configuration files and data |
| Structure is shown by | **Indentation (spaces)** — not brackets `{}` |
| Case sensitive? | ✅ Yes — `Name` and `name` are different keys |
| Can it run code? | ❌ No — YAML only **describes** things; the tool reads it and acts |

**Simple analogy:**
YAML is like a **filled-in form** or a **shopping list**. It doesn't cook the food — it just tells the cook (GitHub Actions) exactly what to make.

```yaml
# A YAML file about a student
name: Ali
age: 21
course: DevOps
skills:
  - Linux
  - Git
  - Docker
```

Even without learning YAML, you can read this. That is why DevOps tools love it.

---

## Where is YAML Used in DevOps?

Almost every modern DevOps tool uses YAML for its configuration:

| Tool | YAML file | What it describes |
|------|-----------|-------------------|
| **GitHub Actions** | `.github/workflows/ci.yml` | CI/CD pipelines (Class 4 + this class) |
| **Docker Compose** | `docker-compose.yml` / `compose.yaml` | Multiple containers that run together |
| **Kubernetes** | `deployment.yaml`, `service.yaml` | Pods, deployments, services |
| **Ansible** | `playbook.yml` | Server setup automation |
| **GitLab CI** | `.gitlab-ci.yml` | GitLab pipelines |
| **Azure Pipelines** | `azure-pipelines.yml` | Azure DevOps pipelines |
| **AWS CloudFormation** | `template.yaml` | AWS infrastructure as code |
| **Helm** | `values.yaml` | Kubernetes app settings |
| **Prometheus** | `prometheus.yml` | Monitoring config |

```
   Learn YAML once
         │
   ┌─────┼──────────┬──────────────┬─────────────┐
   ▼     ▼          ▼              ▼             ▼
 GitHub  Docker   Kubernetes    Ansible     CloudFormation
 Actions Compose
```

> 💡 YAML is a **core DevOps skill**. If you can read and write YAML confidently, every tool above becomes much easier.
> In this class we focus on **GitHub Actions**, but the same rules work everywhere.

---

## YAML Golden Rules

Remember these 6 rules and you'll avoid 90% of errors:

| # | Rule | Example |
|---|------|---------|
| 1 | Use **spaces**, never **tabs** | Tabs cause an error immediately |
| 2 | Indentation must be **consistent** (2 spaces is the standard) | `  name: x` |
| 3 | A **space after the colon** `:` is required | `name: Ali` ✅ `name:Ali` ❌ |
| 4 | A **space after the dash** `-` in lists | `- Linux` ✅ `-Linux` ❌ |
| 5 | Keys are **case sensitive** | `Name` ≠ `name` |
| 6 | Keys must be **unique** at the same level | Two `name:` keys in one block = problem |

```yaml
# ✅ Correct
student:
  name: Ali
  age: 21

# ❌ Wrong — "age" is indented with 3 spaces, not 2
student:
  name: Ali
   age: 21
```

> 💡 **VS Code tip:** at the bottom-right, make sure it says **"Spaces: 2"** for YAML files.
> Install the **"YAML" extension by Red Hat** — it underlines mistakes in red as you type.

---

## Key-Value Pairs (Variables)

The most basic thing in YAML is a **key-value pair**: `key: value`

```yaml
name: Ali            # key = name, value = Ali
city: Karachi
batch: 12
```

Think of it like a **variable** in Bash (`Phase_3`):

| Bash | YAML |
|------|------|
| `NAME="Ali"` | `name: Ali` |
| `echo $NAME` | The tool reads `name` and uses `Ali` |

**Rules for keys:**
- Usually lowercase, with `-` or `_` for spaces: `runs-on`, `node_version`
- No space between the key and the colon: `name:` ✅ `name :` ⚠️ (avoid)

**Real GitHub Actions example:**
```yaml
name: CI Pipeline        # The workflow's name shown in the Actions tab
```

---

## Data Types

YAML guesses the type of a value automatically:

| Type | Example | Notes |
|------|---------|-------|
| **String** (text) | `name: Ali` | Most values are strings |
| **Integer** (whole number) | `age: 21` | |
| **Float** (decimal) | `price: 99.5` | |
| **Boolean** (true/false) | `active: true` | `true` / `false` (lowercase is safest) |
| **Null** (nothing) | `middle_name: null` or `middle_name: ~` | Means "no value" |
| **Date** | `joined: 2026-12-16` | ISO format |

```yaml
name: Ali          # string
age: 21            # integer
gpa: 3.7           # float
is_enrolled: true  # boolean
nickname: null     # null
```

### Forcing a type with quotes

Sometimes YAML guesses wrong. Put **quotes** around it to force a **string**:

```yaml
version: 3.10       # ❌ becomes the number 3.1 (the 0 is lost!)
version: "3.10"     # ✅ string "3.10"

zip: 01234          # ⚠️ may be read as a number
zip: "01234"        # ✅ string

answer: yes         # ⚠️ older YAML tools read this as boolean true
answer: "yes"       # ✅ string "yes"
```

> ⚠️ **Real GitHub Actions trap:** `python-version: 3.10` installs **Python 3.1**, not 3.10!
> Always quote version numbers: `python-version: "3.10"`

---

## Strings and Quotes

You usually don't need quotes, but there are 3 styles:

| Style | Example | When to use |
|-------|---------|-------------|
| No quotes | `name: Ali Khan` | Normal simple text |
| Single quotes `' '` | `msg: 'Hello $USER'` | Text is taken **exactly as written** |
| Double quotes `" "` | `msg: "Line1\nLine2"` | Allows escape codes like `\n` (new line), `\t` (tab) |

**You MUST use quotes when the value:**
- Contains `: ` (colon + space) → `title: "Note: read this"`
- Starts with a special character: `*`, `&`, `!`, `@`, `` ` ``, `{`, `[`, `%`, `#`
- Should stay a string but looks like a number/boolean → `"3.10"`, `"yes"`, `"on"`

```yaml
title: "DevOps: Class 5"       # has ": " inside → quotes needed
pattern: "*.md"                # starts with * → quotes needed
cron: "0 9 * * 1"              # has * → quotes needed
```

> 💡 **Beginner rule:** if you're not sure, **add double quotes**. It is never wrong for a string.

---

## Comments

Anything after `#` is a **comment** — ignored by the tool, useful for humans.

```yaml
# This whole line is a comment
name: CI Pipeline   # comment at the end of a line

# runs-on: windows-latest   ← "commented out", so it is switched off
runs-on: ubuntu-latest
```

> 💡 YAML has **no multi-line comment**. Put `#` on every line.
> In VS Code, select lines and press **Ctrl + /** to comment/uncomment them all.

---

## Lists (Arrays)

A **list** is many values under one key. Each item starts with **`- `** (dash + space).

```yaml
fruits:
  - apple
  - banana
  - mango
```

Same list in **one line** (called "flow style", like JSON):
```yaml
fruits: [apple, banana, mango]
```

**Simple analogy:** A list is like a **shopping list** — items one after another, in order.

**GitHub Actions example — run on push to two branches:**
```yaml
on:
  push:
    branches:
      - main
      - develop
```
or the short way:
```yaml
on:
  push:
    branches: [main, develop]
```

> ⚠️ Every `-` in the same list must be at the **same indentation**.

---

## Objects (Maps / Dictionaries)

An **object** (also called **map** or **dictionary**) groups related key-value pairs under one parent key. You create it with **indentation**.

```yaml
student:          # parent key
  name: Ali       # child keys (indented 2 spaces)
  age: 21
  city: Karachi
```

Same object in **one line** (flow style):
```yaml
student: {name: Ali, age: 21, city: Karachi}
```

**Simple analogy:** An object is like a **student ID card** — one card, with many labelled fields on it.

```
 student ─┬─ name: Ali
          ├─ age: 21
          └─ city: Karachi
```

Objects can be **nested** (an object inside an object):
```yaml
server:
  name: web-01
  location:
    country: Pakistan
    city: Karachi
```

**GitHub Actions example** — `jobs` is an object, `build` is an object inside it:
```yaml
jobs:
  build:
    runs-on: ubuntu-latest
```

### List vs Object — the quick difference

| | List | Object |
|---|------|--------|
| Symbol | `- item` | `key: value` |
| Order matters? | ✅ Yes | Not really |
| Access by | Position (1st, 2nd...) | Name (key) |
| Real example | `branches`, `steps` | `jobs`, `env`, `with` |

---

## Nesting: Lists of Objects and Objects of Lists

Real config files mix lists and objects. This is the part beginners find hardest — take it slowly.

### List of objects

Each `-` starts a **new object**. The keys of that object line up under the first key.

```yaml
students:
  - name: Ali        # object 1 starts with "-"
    age: 21          # same object (lined up with "name")
  - name: Sara       # object 2
    age: 22
```

```
 students (list)
   ├─ [0] { name: Ali,  age: 21 }
   └─ [1] { name: Sara, age: 22 }
```

**This is exactly how `steps` work in GitHub Actions** — each step is an object in a list:
```yaml
steps:
  - name: Checkout code              # step 1
    uses: actions/checkout@v4

  - name: Say hello                  # step 2
    run: echo "Hello SMIT"
```

### Object containing lists

```yaml
team:
  developers:
    - Ali
    - Sara
  devops:
    - Ahmed
```

### Common indentation mistake

```yaml
# ❌ Wrong — "uses" is not lined up with "name", so YAML thinks it is something else
steps:
  - name: Checkout code
  uses: actions/checkout@v4

# ✅ Correct — "uses" lines up exactly with "name"
steps:
  - name: Checkout code
    uses: actions/checkout@v4
```

> 💡 **Trick:** the key after `- ` and the keys below it must start in the **same column**.

---

## Multi-line Strings

When you need many lines of text (like many shell commands), YAML gives you two symbols:

| Symbol | Name | What it does |
|--------|------|-------------|
| **`|`** | Literal block | **Keeps new lines** exactly as written |
| **`>`** | Folded block | **Joins lines into one line** with spaces |

```yaml
literal: |
  Line one
  Line two
# result: "Line one\nLine two\n"

folded: >
  This is a long sentence
  split across lines.
# result: "This is a long sentence split across lines.\n"
```

**GitHub Actions uses `|` all the time** to run many commands in one step:
```yaml
- name: Install and test
  run: |
    npm install
    npm run build
    npm test
```

Each line runs as a separate bash command — like a small Bash script (`Phase_3`).

> ⚠️ Lines inside the block must be indented **more** than the key (`run:`).

---

## Anchors and Aliases (Reuse)

Don't repeat yourself! YAML can **save a block** and **reuse** it.

| Symbol | Name | Meaning |
|--------|------|---------|
| `&name` | Anchor | "Save this block as `name`" |
| `*name` | Alias | "Paste the saved block here" |
| `<<: *name` | Merge | "Copy all keys from the saved block, then I can add/override" |

```yaml
defaults: &default_settings
  restart: always
  network: app-net

web:
  <<: *default_settings      # copies restart + network
  image: nginx

api:
  <<: *default_settings
  image: node:20
  restart: on-failure        # overrides the copied value
```

> 💡 This is popular in **Docker Compose** and **GitLab CI**.
> **GitHub Actions** supports anchors `&` and aliases `*` (added in 2025), but **not** the `<<:` merge key.
> Many teams still avoid them in workflows for readability — use them only when they really save repetition.

---

## YAML vs JSON

YAML and JSON store the **same data** — YAML is just easier for humans to read.

**YAML:**
```yaml
student:
  name: Ali
  age: 21
  skills:
    - Linux
    - Git
```

**Same data in JSON:**
```json
{
  "student": {
    "name": "Ali",
    "age": 21,
    "skills": ["Linux", "Git"]
  }
}
```

| | YAML | JSON |
|---|------|------|
| Structure | Indentation | `{ }` and `[ ]` |
| Quotes on keys | Not needed | Required |
| Comments | ✅ `#` | ❌ Not allowed |
| Readability | Very easy | OK |
| Used for | Config files (CI/CD, K8s) | APIs, AWS IAM policies (`AWS/`) |

> 💡 Every JSON file is also valid YAML! YAML is a "superset" of JSON.

---

## YAML in GitHub Actions — Line by Line

Let's read a real workflow and label every YAML type used:

```yaml
name: CI Pipeline                    # key: string

on:                                  # object (the triggers)
  push:
    branches: [main]                 # list (flow style)
  pull_request:
    branches: [main]
  workflow_dispatch:                 # manual "Run workflow" button (no value needed)

jobs:                                # object of jobs
  build:                             # job id (object)
    name: Build and Test             # string
    runs-on: ubuntu-latest           # string — which machine runs the job

    steps:                           # LIST of step objects
      - name: Checkout code          # step 1 (object in a list)
        uses: actions/checkout@v4    # use a ready-made action

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:                        # object — inputs for the action
          node-version: "20"         # quoted string

      - name: Install and test
        run: |                       # multi-line string
          npm install
          npm test
```

### The structure as a tree

```
workflow
├── name
├── on ─────────── push / pull_request / workflow_dispatch
└── jobs
    └── build
        ├── name
        ├── runs-on
        └── steps (list)
            ├── [0] name + uses
            ├── [1] name + uses + with
            └── [2] name + run
```

### Most-used GitHub Actions keys

| Key | YAML type | Meaning |
|-----|-----------|---------|
| `name` | string | Name of the workflow / job / step |
| `on` | object/list | What triggers the workflow |
| `jobs` | object | All jobs in the workflow |
| `runs-on` | string | Runner OS: `ubuntu-latest`, `windows-latest`, `macos-latest` |
| `steps` | list | Ordered steps of a job |
| `uses` | string | Use an action: `owner/repo@version` |
| `run` | string | Shell command(s) to run |
| `with` | object | Inputs for an action |
| `env` | object | Environment variables |
| `needs` | string/list | Wait for other jobs first |
| `if` | string | Run only when a condition is true |
| `strategy.matrix` | object of lists | Run the job many times with different values |

### Common triggers (`on:`)

```yaml
on:
  push:                          # on every push
    branches: [main]
    paths:                       # only when these files change
      - "src/**"
  pull_request:                  # when a PR is opened/updated
    branches: [main]
  schedule:                      # like cron (Phase_1) — time is in UTC
    - cron: "0 2 * * *"          # every day at 2:00 AM UTC
  workflow_dispatch:             # manual run button
```

---

## Variables, Secrets and Expressions in GitHub Actions

### 1. `env` — environment variables (written in the YAML)

`env` is an **object**. You can set it at 3 levels:

```yaml
env:                         # level 1: whole workflow
  APP_NAME: smit-app

jobs:
  build:
    runs-on: ubuntu-latest
    env:                     # level 2: this job only
      NODE_ENV: production
    steps:
      - name: Print variables
        env:                 # level 3: this step only
          GREETING: Hello
        run: echo "$GREETING from $APP_NAME in $NODE_ENV"
```

> The inner level wins if the same name is set twice (step > job > workflow).

### 2. Expressions `${{ }}`

Inside `${{ }}` GitHub calculates a value **before** the step runs.

| Expression | Gives you |
|-----------|-----------|
| `${{ env.APP_NAME }}` | An env variable |
| `${{ secrets.DOCKER_PASSWORD }}` | A secret |
| `${{ vars.REGION }}` | A repository variable (not secret) |
| `${{ github.actor }}` | Who triggered the run |
| `${{ github.ref_name }}` | Branch name, e.g. `main` |
| `${{ github.sha }}` | Commit ID |
| `${{ runner.os }}` | `Linux`, `Windows`, `macOS` |
| `${{ matrix.node }}` | The current matrix value |

```yaml
- name: Show info
  run: echo "Run by ${{ github.actor }} on branch ${{ github.ref_name }}"
```

### 3. Secrets — for passwords and tokens

**Never** write passwords in YAML — the file is in Git and everyone can see it!

**Add a secret:** Repo → **Settings** → **Secrets and variables** → **Actions** → **New repository secret**

```yaml
- name: Login to Docker Hub
  run: echo "${{ secrets.DOCKER_PASSWORD }}" | docker login -u "${{ secrets.DOCKER_USERNAME }}" --password-stdin
```

| | `env` | `vars` | `secrets` |
|---|-------|--------|-----------|
| Where defined | In the YAML file | Repo Settings | Repo Settings |
| Visible in logs | Yes | Yes | ❌ Hidden as `***` |
| Use for | Normal settings | Non-secret shared settings | Passwords, tokens, keys |

> ⚠️ Like AWS access keys (`AWS/`), a leaked secret must be **rotated immediately**.

---

## Matrix, Conditions and Job Dependencies

### Matrix — run one job with many values

`matrix` is an **object of lists**. GitHub runs the job once for every combination.

```yaml
jobs:
  test:
    runs-on: ${{ matrix.os }}
    strategy:
      matrix:
        os: [ubuntu-latest, windows-latest]
        node: ["18", "20"]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node }}
      - run: npm test
```

```
 2 OS × 2 Node versions = 4 jobs run in parallel
   ubuntu + 18   ubuntu + 20   windows + 18   windows + 20
```

### `if` — run only when a condition is true

```yaml
- name: Deploy
  if: github.ref == 'refs/heads/main'      # only on the main branch
  run: echo "Deploying..."

- name: Tell us it failed
  if: failure()                            # only if an earlier step failed
  run: echo "Something broke!"
```

### `needs` — job order

Jobs run **in parallel** by default. `needs` makes one job wait for another:

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - run: echo "building"

  test:
    needs: build                 # waits for build
    runs-on: ubuntu-latest
    steps:
      - run: echo "testing"

  deploy:
    needs: [build, test]         # list: waits for both
    runs-on: ubuntu-latest
    steps:
      - run: echo "deploying"
```

```
 build ──► test ──► deploy
```

---

## Lab: Build a Complete Workflow Step by Step

**Goal:** Create a workflow that uses every YAML feature from this class.

### Step 1 — Create the file
```bash
mkdir -p .github/workflows
touch .github/workflows/yaml-practice.yml
```

### Step 2 — Paste this workflow
```yaml
name: YAML Practice                       # string

on:                                       # object
  push:
    branches: [main]                      # list (flow style)
  workflow_dispatch:                      # manual button

env:                                      # object of variables
  COURSE: DevOps
  BATCH: "12"                             # quoted so it stays a string

jobs:
  hello:
    runs-on: ubuntu-latest
    steps:                                # list of objects
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Print variables
        run: |                            # multi-line string
          echo "Course: $COURSE"
          echo "Batch:  $BATCH"
          echo "Run by: ${{ github.actor }}"

  matrix-demo:
    needs: hello                          # runs after "hello"
    runs-on: ubuntu-latest
    strategy:
      matrix:
        tool: [git, docker, python3]      # list → 3 jobs
    steps:
      - name: Check ${{ matrix.tool }}
        run: ${{ matrix.tool }} --version

  main-only:
    needs: matrix-demo
    if: github.ref == 'refs/heads/main'   # condition
    runs-on: ubuntu-latest
    steps:
      - run: echo "This only runs on main ✅"
```

### Step 3 — Check the YAML before pushing
```bash
# Option 1: yamllint (a YAML checker)
sudo apt install yamllint -y
yamllint .github/workflows/yaml-practice.yml

# Option 2: Python (prints an error if the YAML is broken)
python3 -c "import yaml; yaml.safe_load(open('.github/workflows/yaml-practice.yml')); print('YAML OK')"
```

> yamllint may also show **warnings** like `missing document start "---"` or `truthy value should be one of [false, true]` (for `on:`).
> These are style warnings, not errors — GitHub Actions still accepts the file.

### Step 4 — Commit and push
```bash
git add .github/workflows/yaml-practice.yml
git commit -m "Add YAML practice workflow"
git push
```

### Step 5 — Watch it run
1. Open your repo on GitHub → **Actions** tab
2. Click **YAML Practice** → open the latest run
3. You should see: `hello` → 3 `matrix-demo` jobs → `main-only`
4. Click a job and expand a step to see its log

### Step 6 — Break it on purpose (learn the errors)
- Replace 2 spaces with a **tab** before `runs-on` → push → read the error
- Remove the space in `name:Checkout` → what happens?
- Change `BATCH: "12"` to `BATCH: 12` → does it still work? (yes — env values become text anyway)

---

## Common YAML Mistakes

| Mistake | Wrong | Right |
|---------|-------|-------|
| Tab instead of spaces | `⇥runs-on: ubuntu-latest` | `    runs-on: ubuntu-latest` |
| No space after colon | `name:Build` | `name: Build` |
| No space after dash | `-name: Build` | `- name: Build` |
| Wrong indentation in a step | `uses` not lined up with `name` | Line them up in the same column |
| Unquoted version | `python-version: 3.10` | `python-version: "3.10"` |
| Unquoted special chars | `cron: 0 2 * * *` | `cron: "0 2 * * *"` |
| Colon inside value | `title: Note: hi` | `title: "Note: hi"` |
| Duplicate key | Two `steps:` in one job | One `steps:` with all items |
| Wrong file location | `workflows/ci.yml` | `.github/workflows/ci.yml` |
| Wrong extension | `ci.yaml.txt` | `ci.yml` or `ci.yaml` |
| Password in the file | `password: abc123` | `${{ secrets.PASSWORD }}` |

---

## Incident: Workflow Not Running Because of a YAML Error

### The situation
You push a new workflow file. You open the **Actions** tab and see:

```
❌ Invalid workflow file: .github/workflows/ci.yml#L12
   You have an error in your yaml syntax on line 12
```

No jobs ran at all — the PR checks are stuck.

### The broken file
```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4
      - name: Setup Python
        uses: actions/setup-python@v5
        with:
         python-version: 3.10
      - name: Test
      run: pytest
```

### Step 1 — Read the error message
GitHub tells you the **line number**. Go to that line — the mistake is on it or on the line just above.

### Step 2 — Check the file locally
```bash
yamllint .github/workflows/ci.yml
```
The output looks something like this:
```
  10:10  error  wrong indentation: expected 10 but found 9  (indentation)
  12:7   error  syntax error: expected <block end>, but found '?'
```

### Step 3 — Find the 3 bugs

| Line | Problem | Fix |
|------|---------|-----|
| 10 | `python-version` has 9 spaces (not lined up) | Use 10 spaces (2 more than `with:`) |
| 10 | `3.10` becomes the number `3.1` | Quote it: `"3.10"` |
| 12 | `run` is not lined up with `name` | Indent it to match `name` |

### Step 4 — The fixed file
```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4
      - name: Setup Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.10"
      - name: Test
        run: pytest
```

### Step 5 — Push the fix
```bash
yamllint .github/workflows/ci.yml        # no output = no errors
git add .github/workflows/ci.yml
git commit -m "Fix YAML indentation in CI workflow"
git push
```

### Lessons learned
- ✅ Always check YAML **before** pushing (`yamllint` or the VS Code YAML extension)
- ✅ Read the **line number** in the error
- ✅ Quote version numbers
- ✅ Keys of the same step must start in the **same column**

---

## Quick Reference

### YAML Cheat Sheet

```yaml
# Comment
key: value                      # key-value pair (string)
number: 42                      # integer
decimal: 3.14                   # float
enabled: true                   # boolean
empty: null                     # null (or ~)
quoted: "3.10"                  # force string

list:                           # list (block style)
  - one
  - two
inline_list: [one, two]         # list (flow style)

object:                         # object / map
  key1: value1
  key2: value2
inline_object: {key1: value1}   # object (flow style)

list_of_objects:
  - name: Ali
    age: 21
  - name: Sara
    age: 22

keep_lines: |                   # multi-line, keeps new lines
  line 1
  line 2
fold_lines: >                   # multi-line, joined into one line
  long text
  continues here

base: &base                     # anchor (save)
  a: 1
copy:
  <<: *base                     # merge (reuse)
  b: 2
```

### GitHub Actions Skeleton

```yaml
name: My Workflow
on:
  push:
    branches: [main]
  pull_request:
  workflow_dispatch:
env:
  APP: my-app
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run commands
        run: |
          echo "Hello $APP"
```

### Useful Commands

| Command | What it does |
|---------|-------------|
| `yamllint file.yml` | Check YAML for errors and style |
| `python3 -c "import yaml; yaml.safe_load(open('file.yml'))"` | Quick "is this valid YAML?" test |
| `mkdir -p .github/workflows` | Create the workflows folder |

### Key Terms Glossary

| Term | Meaning |
|------|---------|
| YAML | Human-friendly format for config files |
| Key-value pair | `name: Ali` — a name and its value |
| Scalar | A single value (string, number, boolean, null) |
| List / Array / Sequence | Ordered items starting with `- ` |
| Object / Map / Dictionary | Group of key-value pairs under one key |
| Indentation | Spaces at the start of a line that show structure |
| Block style | Multi-line YAML using indentation |
| Flow style | One-line YAML using `[ ]` and `{ }` |
| Literal block `|` | Multi-line string that keeps new lines |
| Folded block `>` | Multi-line string joined into one line |
| Anchor `&` / Alias `*` | Save a block and reuse it |
| Workflow | A YAML file in `.github/workflows/` |
| Job | A group of steps that runs on one runner |
| Step | One command (`run`) or action (`uses`) |
| Expression `${{ }}` | A value GitHub calculates before running |
| Secret | A hidden value (password/token) stored in repo settings |
| Matrix | Run one job many times with different values |
| yamllint | A tool that checks YAML files |

---

*End of Class 5*
