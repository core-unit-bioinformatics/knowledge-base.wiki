author | date | tags
--- | --- | ---
PE | 2022-09-21 | cubi, internal, convention, rule, policy, standard

# The CUBI code development process

The code development process in the CUBI follows certain standards for the two main types of code repositories created by CUBI team members (described in the following).

Regarding naming and style conventions, please refer to [the respective wiki article](https://github.com/core-unit-bioinformatics/knowledge-base/wiki/Naming-and-style).

## Repository types

### 1. Workflow repository

Workflow repositories contain pipeline code to execute a series of bioinformatic tools in the same way for many different samples or batches of samples. The goal of workflow design should always be that the code can be executed by third parties.

#### Important workflow restrictions
    
Workflow code must not make any assumptions about the execution infrastructure or environment, except that it will be a Linux system. In particular, never hard-code any of the following (non-exhaustive list):

  - file system paths or locations
  - non-standard environment variables
  - download of resources on-the-fly from the internet
  - (input) data transformations or (meta-)data cleanup specific to a project

In general, a new workflow repository should be derived from the respective workflow template repository. The relation between workflow and workflow template has to be documented in the workflow's `pyproject.toml`.

### 2. Project repository

Project repositories may contain metadata, small and usually hand-curated annotation files, project-specific code performing preprocessing or cleanup tasks, and should generally document project-specific decisions. A single project can make use of several workflows, potentially executed manually in a serial fashion. The relation between project and workflow(s) has to be documented in the project's `pyproject.toml`.

### 3. other repositories

Other repositories, such as this knowledge base, can be organized differently. Use your best judgement or ask your colleagues for advice.

## Making (git) history

The desired state for all shared repositories (mostly workflow and project) is to have a linear git commit history in the central branches `main` and `dev`.
Maintaining that state requires some effort to pursue a "rebase and merge" strategy. In other words, merging pull requests via "merge commits" or "squash commits" is a forbidden operation.

### The main branch

Please do:
  - make production releases
  - coordinated single pushes of a bug fix only in absolute emergencies
      - may be followed by a post-mortem to clarify what went wrong
  - name this branch `main`

Please don't:
  - (force) push directly
  - start feature or issues branches from here
  - rename the branch
  - delete the branch
  - merge `main` into another branch

### The dev branch

Please do:
  - make development releases
  - name this branch `dev`
  - start feature or issue branches from here
  - rebase and merge finished feature or issue branches into `dev`

Please don't:
  - (force) push directly
  - rename the branch
  - delete the branch
  - merge `dev` into another branch except for "rebase and merge" into `main`

### The prototype branch

Please do:
  - use only in the very beginning of the dev process "when nothing works"
  - name this branch `prototype`
  - delete this branch as soon as main development has been moved to `dev`

Please don't:
  - keep using this branch forever
  - keep using this branch if several people contribute to the development
  - don't start feature or issue branches from here


#### Suggested init steps

- create the `main` branch and populate it with the appropriate metadata files
  - LICENSE, CITATION info, `pyproject.toml` etc.
  - `push` to git
- from main, create `dev` and populate it with template files
  - (if applicable)
  - `push` to git
- from `dev`, create `prototype` and start adding your code


### feature, analysis and issue branches

**Important**: `feature-` branches should only exist for workflow or tool repositories.
The analogous branch in [standard CUBI project repositories](Project-repo-org.md) is
called `analysis-` and is more lenient in terms of the development and merge policy.
The following dos and don'ts are binding for workflow and tool repositories.

Please do:
  - start a new branch for every single unit of work
  - always branch off from `dev`
  - follow naming conventions as described in [the naming and style wiki article](https://github.com/core-unit-bioinformatics/knowledge-base/wiki/Naming-and-style)
  - clean up your commit history every now and then via `git rebase --interactive dev` (see below)
  - force push into the feature/issue branch after a rebase if necessary
     - notify your colleagues if you are sharing the implementation work

Please don't:
  - use a branch as a hidden fork of a repo and implement breaking changes
  - keep branches alive in production and use them as pipeline run targets
  - start a pull request before testing, linting and formatting your code
  - forget to delete your branch everywhere (!) after it has been merged

### Illustrated examples

*Remark*: the [Mermaid](https://mermaid-js.github.io) Gitgraph capabilities are still under development, and the following examples are thus not showing the full (possible) complexity.

The goal is to have a simple, linear commit history in `main` and `dev`:

```mermaid
gitGraph
  commit id: "A"
  commit id: "B"
  commit id: "C"
  commit id: "D"
  commit id: "E"
  commit id: "F"
```

The `dev` branch is used as the central development branch, i.e., it is the starting point for all feature or issue branches:

```mermaid
gitGraph
  commit id: "A"
  commit id: "B"
  branch dev
  commit id: "C"
  commit id: "D"
  branch feature-1
  commit id: "E"
  commit id: "F"
  commit id: "G"
  checkout dev
  branch issue-1
  commit id: "H"
  commit id: "I"
  commit id: "J"
```

Given the different speed of development in the various branches, the series of operations to merge branches back into `dev` should be considered unpredictable. In the example below, the `issue-1` branch should be merged back into `dev` before the work in `feature-1` is complete:

```mermaid
gitGraph
  commit id: "A"
  commit id: "B"
  branch dev
  commit id: "C"
  commit id: "D"
  branch feature-1
  commit id: "E"
  commit id: "F"
  commit id: "G"
  checkout dev
  branch issue-1
  commit id: "H"
  commit id: "I"
  commit id: "J"
  checkout dev
  merge issue-1
```

*Remark*: Mermaid does not support visualizing the `git rebase` operation (yet).

Let's assume the `issue-1` branch could be rebased and merged into `dev` w/o problems because it had no conflicts with `dev`. After the successful merge, the `issue-1` branch was deleted. It is very much possible, though, that the code changes merged via `issue-1` are in conflict with the `feature-1` branch, in which case it would not be possible to also simply merge `feature-1` back into `dev`.

```mermaid
gitGraph
  commit id: "A"
  commit id: "B"
  branch dev
  commit id: "C"
  commit id: "D"
  branch feature-1
  commit id: "E"
  commit id: "F"
  commit id: "G"
  checkout dev
  commit id: "H"
  commit id: "I"
  commit id: "J" tag: "v1.0.0dev"
```

At this point, you could rebase `feature-1` on `dev` as well even if the development is still incomplete just to resolve all conflicts and to thus make `feature-1` coherent with `dev` again. Since the history of the `feature-1` branch is changed during the rebase (parent in `dev` changed from `D` to `J`), the commit hashes have to be updated. Consequently, you would need to force push (`git push --force all`) your changes to the git server, effectively rewriting history. This operation breaks the `feature-1` branch for all other developers working on that branch, hence they should be notified.

```mermaid
gitGraph
  commit id: "A"
  commit id: "B"
  branch dev
  commit id: "C"
  commit id: "D"
  commit id: "H"
  commit id: "I"
  commit id: "J" tag: "v1.0.0dev"
  branch feature-1
  commit id: "E'"
  commit id: "F'"
  commit id: "G'"
  commit id: "K"
  commit id: "L"
```

As soon as the development in `feature-1` is complete, it can be rebased and merged into `dev`, and deleted afterwards:

```mermaid
gitGraph
  commit id: "A"
  commit id: "B"
  branch dev
  commit id: "C"
  commit id: "D"
  commit id: "H"
  commit id: "I"
  commit id: "J" tag: "v1.0.0dev"
  commit id: "E'"
  commit id: "F'"
  commit id: "G'"
  commit id: "K"
  commit id: "L"
```

For a production release, the `dev` branch is rebased and merged into `main`, but not deleted afterwards. The development cycle can now start again, with the parent of the `dev` branch being the last commit in `main`:

```mermaid
gitGraph
  commit id: "A"
  commit id: "B"
  commit id: "C"
  commit id: "D"
  commit id: "H"
  commit id: "I"
  commit id: "J" tag: "v1.0.0dev"
  commit id: "E'"
  commit id: "F'"
  commit id: "G'"
  commit id: "K"
  commit id: "L" tag: "v1.0.0"
  branch dev
  commit id: "M"
```

### Interactive rebase: what for?

The point of interactively rebasing a feature or issue branch on `dev` is to reduce the commit history in the branch to the relevant commits. Consider the following example:

```mermaid
gitGraph
  commit id: "A"
  branch dev
  commit id: "B"
  branch feature-1
  commit id: "add function X"
  commit id: "add function Y"
  commit id: "fix syntax error"
  commit id: "fix syntax"
  commit id: "add test case X"
  commit id: "fix spelling"
  commit id: "add test case Y"
  commit id: "fix formatting"
  commit id: "fix language"
  commit id: "update docs"
  commit id: "update docs 2"
```

Arguably, fixing trivial syntax errors or spelling mistakes are no changes worth keeping in the commit history after merging the `feature-1` branch into `dev`. Hence, during an interactive rebase, you are presented with [various options to edit, combine or delete commits](https://git-scm.com/book/en/v2/Git-Tools-Rewriting-History) (see section "Changing Multiple Commit Messages"). In the above case, the `fixup` option, which combines a commit with the previous one, could be used to simplify the commit history as follows:

```mermaid
gitGraph
  commit id: "A"
  branch dev
  commit id: "B"
  branch feature-1
  commit id: "add function X"
  commit id: "add function Y"
  commit id: "add test case X"
  commit id: "add test case Y"
  commit id: "update docs"
```

Depending on the complexity of the fixed functions and test cases, it could even be made simpler by also rewording some commit messages in addition to the `fixup` operation:

```mermaid
gitGraph
  commit id: "A"
  branch dev
  commit id: "B"
  branch feature-1
  commit id: "add functions X and Y"
  commit id: "add test cases X and Y"
  commit id: "update docs"
```