
<div align="center">

# 🔢 Learning NumPy

### Mastering Numerical Computing with Python

<p>
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/NumPy-Scientific%20Computing-013243?style=for-the-badge&logo=numpy&logoColor=white" />
  <img src="https://img.shields.io/badge/Status-Learning-orange?style=for-the-badge" />
</p>

**From Python arrays to the mathematics behind Machine Learning.**

[About](#-about) • [Learning Roadmap](#-learning-roadmap) • [Examples](#-code-examples) • [Installation](#-getting-started)

</div>

---

## 🧠 About

Welcome to **Learning NumPy** — my hands-on journey into numerical computing and scientific programming with Python.

This repository documents my learning, experiments, implementations, and practical understanding of NumPy.

The goal is not just to learn the syntax, but to understand how numerical computation works and how it builds the foundation for Data Science, Machine Learning, and Deep Learning.

> Learn the mathematics. Understand the computation. Build the intuition.

---

## 🎯 Learning Roadmap

| # | Topic | What I'm Learning |
|---|---|---|
| 01 | NumPy Fundamentals | Arrays, dimensions, data types |
| 02 | Array Creation | `array()`, `zeros()`, `ones()`, `arange()` |
| 03 | Array Operations | Indexing, slicing, reshaping |
| 04 | Mathematical Operations | Arithmetic, aggregation, statistics |
| 05 | Broadcasting | Vectorization and broadcasting rules |
| 06 | Linear Algebra | Dot product, matrix multiplication, inverse |
| 07 | Random Module | Random numbers, distributions, sampling |
| 08 | Advanced NumPy | Copy vs View, sorting, filtering, performance |

---

## 💻 Tech Stack

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" />
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white" />
  <img src="https://img.shields.io/badge/Google%20Colab-F9AB00?style=flat-square&logo=googlecolab&logoColor=black" />
  <img src="https://img.shields.io/badge/Git-GitHub-black?style=flat-square&logo=github" />
</p>

---

## ⚡ Code Examples

### 1. Creating NumPy Arrays

```python
import numpy as np

# One-dimensional array
arr = np.array([10, 20, 30, 40])

# Two-dimensional array
matrix = np.array([
    [1, 2, 3],
    [4, 5, 6]
])

print(arr)
print(matrix)
print(matrix.shape)
print(matrix.ndim)
```

### 2. Vectorized Operations

```python
import numpy as np

a = np.array([1, 2, 3, 4])
b = np.array([10, 20, 30, 40])

# Element-wise operations
print(a + b)
print(a * b)
print(a ** 2)
```

### 3. Broadcasting

```python
import numpy as np

matrix = np.array([
    [10, 20, 30],
    [40, 50, 60]
])

vector = np.array([1, 2, 3])

result = matrix + vector

print(result)
```

---

## 📂 Repository Structure

```text
Learning_Numpy/
│
├── 01_Fundamentals/
├── 02_Array_Creation/
├── 03_Indexing_Slicing/
├── 04_Array_Operations/
├── 05_Broadcasting/
├── 06_Linear_Algebra/
├── 07_Random_Module/
├── 08_Advanced_Numpy/
│
└── README.md
```

*The folder structure will evolve as I explore more concepts.*

---

## 🚀 Getting Started

Clone this repository:

```bash
git clone https://github.com/sujal910/Learning_Numpy.git
```

Move into the project:

```bash
cd Learning_Numpy
```

Install NumPy:

```bash
pip install numpy
```

Verify installation:

```python
import numpy as np

print(np.__version__)
```

---

## 📈 Learning Progress

- [ ] NumPy Fundamentals
- [ ] Array Creation
- [ ] Indexing and Slicing
- [ ] Mathematical Operations
- [ ] Broadcasting
- [ ] Linear Algebra
- [ ] Random Module
- [ ] Advanced NumPy

---

## 🌱 Why This Repository?

NumPy is more than a Python library. It is one of the fundamental building blocks of modern scientific computing.

Understanding NumPy deeply helps develop intuition for:

- Numerical computation
- Vectorization
- Matrix operations
- Linear algebra
- Machine Learning algorithms
- Data manipulation and optimization

This repository represents a continuous learning process — one concept, one experiment, and one implementation at a time.

---

<div align="center">

### 💡 Learn • Experiment • Understand • Implement

**Built with curiosity and Python.**

⭐ If you find this repository useful, consider giving it a star!

</div>
