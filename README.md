# NumPy & Pandas: Notes and Projects

A structured collection of my learning notes, hands-on practice, and data analysis projects using **Python, NumPy, and Pandas**.

This repository documents my journey of learning Python's core data science libraries, understanding their practical applications, and applying them to real-world datasets through exploratory data analysis and feature extraction.

## Table of Contents

- [Repository Overview](#repository-overview)
- [Repository Structure](#repository-structure)
- [Learning Notes](#learning-notes)
  - [1. NumPy](#1-numpy)
  - [2. Pandas](#2-pandas)
- [Projects](#projects)
  - [1. Anime Feature Extraction](#1-anime-feature-extraction)
  - [2. Countries Data Analysis](#2-countries-data-analysis)
- [Technologies & Tools](#technologies--tools)
- [Getting Started](#getting-started)
- [Learning Objectives](#learning-objectives)
- [Future Scope](#future-scope)

## Repository Overview

This repository is organised into two main sections:

- **Learning Notes:** Concepts, syntax, examples, and practical implementations of NumPy and Pandas.
- **Projects:** Hands-on applications of data manipulation, analysis, and feature extraction using real-world datasets.

## Repository Structure

```text
Numpy-and-Pandas-Learning/
│
├── numpy/
│   └── numpy_basics.ipynb
│
├── pandas/
│   └── pandas_basics.ipynb
│
├── projects/
│   ├── anime-feature-extraction/
│   │   ├── anime_feature_extraction.ipynb
│   │   └── anime.csv
│   │
│   └── countries-analysis/
│       ├── countries_analysis.ipynb
│       └── Countries.csv
│
├── .gitignore
└── README.md
```

## Learning Notes

### 1. NumPy

**Notebook:** [`numpy_basics.ipynb`](numpy/numpy_basics.ipynb)

Exploring NumPy, a fundamental Python library for numerical computing and working with multidimensional arrays.

Topics covered include:
- NumPy array creation and array generation functions.
- Random number generation functions.
- Array attributes (`shape`, `dtype`) and dimensions.
- Array methods and basic statistical operations (`min`, `max`, `sum`, `mean`, `std`, `argmax`, `argmin`).
- Reshaping and resizing arrays.
- Indexing and slicing of vectors and matrices, including boolean indexing.
- Arithmetic and matrix operations (`@`, `np.dot()`, transpose).
- Deep and shallow copies.
- Array stacking (vertical, horizontal, column) and splitting.
- Practice exercises.

### 2. Pandas

**Notebook:** [`pandas_basics.ipynb`](pandas/pandas_basics.ipynb)

Learning Pandas for working with structured datasets, data manipulation, and analysis.

Topics covered include:
- Series and DataFrames.
- Creating and inspecting DataFrames (`info()`, `describe()`).
- Selecting, creating, and removing columns (`drop`, `inplace`).
- Row and subset selection using `loc` and `iloc`.
- Conditional selection and filtering.
- Handling missing data (`isna`, `dropna`, `thresh`, `fillna`).
- Merging, joining, and concatenating DataFrames (`merge`, `join`, `concat`).
- GroupBy and aggregation operations.
- Pivot tables and cross-tabs (`pivot_table`, `crosstab`).
- Basic DataFrame operations and applying functions (`lambda`).

## Projects

Practical applications of the concepts covered in the learning notebooks.

### 1. Anime Feature Extraction

**Folder:** [`anime-feature-extraction`](projects/anime-feature-extraction/)

An exploratory project focused on extracting and working with relevant features from an anime dataset using Pandas and NumPy.

**Files:**
- [`anime_feature_extraction.ipynb`](projects/anime-feature-extraction/anime_feature_extraction.ipynb) – Project notebook.
- [`anime.csv`](projects/anime-feature-extraction/anime.csv) – Dataset used for the analysis.

**Focus areas:**
- Loading and inspecting the dataset.
- Extracting structured features (episodes and airing time) from text columns using custom functions and `.apply()`.
- Cleaning extracted string values and converting data types.
- Querying the dataset for maximum scores and episode counts.

### 2. Countries Data Analysis

**Folder:** [`countries-analysis`](projects/countries-analysis/)

A hands-on data analysis project using a countries dataset to practise working with structured information through Pandas and NumPy.

**Files:**
- [`countries_analysis.ipynb`](projects/countries-analysis/countries_analysis.ipynb) – Project notebook.
- [`Countries.csv`](projects/countries-analysis/Countries.csv) – Dataset used for the analysis.

**Focus areas:**
- Loading and exploring the dataset.
- Filtering and selecting rows based on conditions and rankings.
- Working with categorical and numerical columns (such as population, regions, capitals, political leaders, and democratic scores).
- Using custom functions to count text patterns within country names.
- Answering exploratory questions directly from the data.

## Technologies & Tools

| Technology | Purpose |
|---|---|
| Python | Programming language |
| NumPy | Numerical computing and array operations |
| Pandas | Data manipulation and analysis |
| Jupyter Notebook | Interactive notebook environment |
| Google Colab | Cloud-based notebook execution |
| Git & GitHub | Version control and project management |

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/sakshambompilwar3/Numpy-and-Pandas-Learning.git
```

### 2. Navigate to the project

```bash
cd Numpy-and-Pandas-Learning
```

### 3. Install dependencies

```bash
pip install numpy pandas jupyter
```

### 4. Run the notebooks

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Alternatively, open the `.ipynb` files directly in Google Colab or VS Code.

## Learning Objectives

Through this repository, I aim to:

- Build a strong foundation in Python libraries used in data science.
- Understand numerical computing and structured data manipulation.
- Develop practical data analysis skills.
- Learn to extract, transform, and analyse meaningful information from datasets.
- Build a foundation for progressing towards Machine Learning and other data-driven applications.

## Future Scope

This repository will continue to evolve as I learn and explore more concepts.

Planned additions may include:
- Advanced NumPy and Pandas concepts.
- More exploratory data analysis projects.
- Data visualisation using Matplotlib and Seaborn.
- Data preprocessing and feature engineering.
- Projects involving larger and more complex datasets.

---

**Note:** This is an ongoing learning repository. The notebooks and projects are part of my continuous exploration of Python, data analysis, and data science.
