author | date | tags
--- | --- | ---
PE | 2022-09-16 | cubi, internal, convention, rule, policy, standard

# Naming and style conventions

The following guidelines can be broken if really necessary, and discussed if perceived as unnecessary or misguided.

For Python and closely related code (such as Snakemake modules),
the CUBI follows the respective [PEP8 style guide](https://peps.python.org/pep-0008/).
Realizing this requirement is usually possible via code-formatting tools such
as `black` and `snakefmt`, but it is advisable to recognize badly formatted code
when you see it. The following excerpt from the PEP8 style guide also provides
a reasonable view on the subject:

    [...] code is read much more often than it is written. [...]

    A style guide is about consistency. Consistency with this style guide is important. Consistency within a project is more important. Consistency within one module or function is the most important.

    However, know when to be inconsistent – sometimes style guide recommendations just aren’t applicable. When in doubt, use your best judgment. Look at other examples and decide what looks best. And don’t hesitate to ask!

    In particular: do not break backwards compatibility just to comply with this PEP!

## Naming repositories

The CUBI maintains three types of code repositories (TODO: see dev guidelines for details):

1. workflows
2. projects
3. other

**Naming workflow repositories**: `workflow-[system]-[short-desc-name]`
  1. `[system]`: the respective (eco-)system the workflow is designed for, e.g.,
  snakemake, nextflow, common workflow language (CWL), workflow definition language etc.
      - snakemake: `smk`
      - nextflow: `nxf`
      - common workflow language: `cwl`
      - workflow definition language: `wdl`
      - **reminder**: the `system` part must be put in the `pyproject.toml` file
        under the section `[cubi.workflow.template]` with the key `system = "system"`
        (spelled out, i.e., `smk` turns into `snakemake` etc.).
  2. `[short-desc-name]`: a short descriptive name using only the characters `a-z` and `-` (minus).
      Numbers `0-9` may be used if necessary and reasonable.
      - **reminder**: the `short-desc-name` part of the name must be put in the `pyproject.toml`
        file under section `[cubi.workflow]` with the key `name = "short-desc-name"`.
  3. example: `workflow-smk-longread-variant-calling`


**Naming project repositories**: `project-[type]-[short-desc-name]`
  1. `[type]`: the type of the project (production, development etc.)
      - TODO: categories to be defined
      - **reminder**: the `type` part must be put in the `pyproject.toml` file
        under the section `[cubi.project]` with the key `type = "type"`
        (spelled out, i.e., `abbr` turns into `abbreviation` etc.).
  2. `[short-desc-name]`: a short descriptive name using only the characters `a-z0-9` and `-` (minus).
      - TODO: add year/month at the beginning such as `202209`? Seems like a waste of space/chars.
      - TODO: use grant names as additional types for the respective projects?
      - Obviously, the short name of the project should not duplicate the short name of the
      executed pipeline, but be a reference to the project context.
      - **reminder**: the `short-desc-name` part of the name must be put in the `pyproject.toml`
        file under section `[cubi.project]` with the key `name = "short-desc-name"`.
  3. example: `project-TYPE-xyz-cohort`


**Naming other repositores**: use your best judgement or ask your colleagues for feedback


## Naming branches in repositories

Following current tendencies, the following naming conventions should be used in repositories:
  1. base (release) branch: `main`
  2. central merge (development) branch: `dev`
  3. feature development branch: limited to characters `a-z0-9` and `-` (minus).
      - recommended: `feat-[short-desc-name]`
  4. branch to fix an issue: `issueNN-[short-desc-name]` where `NN` is the issue number
     (usually on github). Same character set restrictions as for feature branches.


## Naming files (normalizing file names)

File names should be formed using only these characters:

  - `A-Z`: uppercase should be limited to names or IDs (such as sample names)
  - `a-z`: as-is
  - `0-9`: as-is
  - `-`: minus, preferably used as "within-context" separator
      - example: context is specifying a date, i.e. `2022-09-16`
  - `_`: underscore, preferably used as "between-context" separator
      - example: `SAMPLE1_dataA` and `SAMPLE1_dataB`, i.e. context one is
        the sample ID, and context two is the data type.
  - `.`: dot, preferably used to indicate file format changes
      - example: `.vcf` to `.vcf.gz` to `vcf.gz.tbi`

It is probably a universal truth that there is no single file naming scheme "to rule them all".
Hence, think before (re-)naming files, but accept that you cannot find a perfect solution (note that
it says "preferably" in the above guidelines).

Final remark: using whitespace or special characters in ordinary file names means that you have
 reached the antipode of perfection.