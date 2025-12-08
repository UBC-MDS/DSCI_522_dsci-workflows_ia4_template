# Building a Data Analysis pipeline tutorial
adapted from [Software Carpentry](http://software-carpentry.org/)

This example data analysis project analyzes the word count for all words in 4
novels. It reports the top 10 most occurring words in each book in a [report](doc/count_report.qmd).

---

## Recreate the computational environment

### 1. Clone repo

Clone this repo, and using the command line, navigate to the root of this project.

```bash
git clone <repo_name>
cd <folder_name>
```

### 2. Recreate the computational environment

#### Option 1: Use `conda-lock.yml`

Run the following commands to create the conda environment:

```
conda-lock install --name ia4 conda-lock.yml
```

#### Option 2: Use `environment.yml`

Create a conda environment using `environment.yml`

```bash
conda env create -n ia4 -f environment.yml
```

#### Option 3: Use `docker-compose.yml`



### 3. Activate environment and run analysis

1. Activate the conda environment:

```
conda activate ia4
```

2. Run the analysis:

```
bash runall.sh
```

---

## Exercise:

Your task is to add a "smarter" data analysis pipeline using GNU Make!
It should accomplish the same task as `bash runall.sh` when you type
`make all`.

It should reset the analysis the starting point 
(the state when you first copied this repo)
when you type `make clean`.

---

### Depenedencies
- GNU Make
- Quarto
- Python & Python libraries:
    - `click`
    - `matplotlib`
    - `pandas`
