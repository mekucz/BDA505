# Newcomer Guide: BDA505

## What this repository is

This is a small course-work style repository centered on one large Jupyter notebook for learning shell-based data exploration and wrangling.

- `README.md`: minimal repository description.
- `01_week_01_sos_Kemal.ipynb`: the core learning artifact (432 cells) with walkthroughs, exercises, and command examples.

## General structure

```
BDA505/
├── README.md
├── 01_week_01_sos_Kemal.ipynb
└── docs/
    └── NEWCOMER_GUIDE.md
```

### Notebook organization (high level)

The notebook is sectioned into practical modules:

1. **Data exploration at the shell**
   - Linux and shell basics
   - command discovery (`whatis`, `man`, `tldr`)
   - filesystem exploration (`ls`, `cat`, `wc`)
   - redirection and pipes
   - environment variables
2. **IMDB dataset exploration**
   - working with compressed TSV files
   - line/column counting and filtering
   - extracting fields, unique values, and multi-step filtering pipelines
3. **Data wrangling with shell and R**
   - split/melt style transformations
   - trimming headers and preparing data
4. **Extra Unix utilities + bonus homework**

## Important things to know before editing/running

1. **Primary runtime is SoS Notebook**
   - The notebook metadata uses the **SoS** kernel (`kernelspec.name = "sos"`), not plain Python.
   - SoS enables mixing shell and R/Python style workflows in one notebook.

2. **This is command-heavy, environment-dependent content**
   - Many cells assume Unix tools exist (`bash`, `screen`, `tldr`, `zcat`, `wc`, etc.).
   - Some cells rely on local paths like `~/data` and IMDB files; expect setup needs before all cells run cleanly.

3. **Educational progression matters**
   - The notebook appears designed as an in-order tutorial. Reordering cells may break context variables and files introduced earlier.

4. **Repository is currently notebook-first**
   - There is no packaged Python module, tests directory, or CI config yet.
   - Future maintainability likely improves by extracting reusable scripts from notebook cells.

## Suggested learning path for a newcomer

1. Read `README.md` for purpose/context.
2. Open the notebook and skim section headings first.
3. Execute only the first shell-basics section end-to-end.
4. Validate your environment (commands available, data paths present).
5. Continue into IMDB exercises after you can run basic shell examples.
6. Then inspect the R wrangling section and reproduce one full mini-pipeline.

## Good “next improvements” for the codebase

1. **Add environment setup docs**
   - Include dependencies for SoS + common shell tools.
2. **Add reproducible data bootstrap**
   - Script to fetch/place IMDB files into expected directories.
3. **Split reusable logic into scripts**
   - Move long shell pipelines into versioned `.sh` files.
4. **Add lightweight checks**
   - For example, a shell script that verifies expected tools and paths.
5. **Add notebook execution guidance**
   - Which sections are mandatory vs optional, and expected runtime.

## Quick orientation checklist

- [ ] I can start Jupyter with SoS kernel available.
- [ ] I can run `whatis`, `man`, and `ls` successfully.
- [ ] I know where `~/data` is and whether IMDB files exist there.
- [ ] I can run one complete data filtering pipeline from the notebook.

