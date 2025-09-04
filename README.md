# Sequence Alignment with Biopython

This repository contains a Jupyter Notebook that demonstrates how to perform **sequence alignment** using the Biopython library. 
The notebook explains both **pairwise sequence alignment** and **multiple sequence alignment**, along with visualization and interpretation of the results.

## 📘 Contents
- Introduction to sequence alignment
- Pairwise sequence alignment with Biopython
- Multiple sequence alignment (MSA)
- Scoring matrices (BLOSUM, PAM)
- Alignment visualization
- Biological interpretation

## 🚀 Getting Started

### Prerequisites
Make sure you have the following installed:
- Python 3.8+
- Jupyter Notebook or JupyterLab
- Required Python packages (see `requirements.txt`)

### Installation

Clone the repository:
```bash
git clone https://github.com/your-username/sequence_alignment.git
cd sequence_alignment
```

Create a virtual environment (optional but recommended):
```bash
python -m venv bioenv
source bioenv/bin/activate   # On Linux/Mac
bioenv\Scripts\activate      # On Windows
```

Install dependencies:
```bash
pip install -r requirements.txt
```

### Running the Notebook
Start Jupyter Notebook and open the `.ipynb` file:
```bash
jupyter notebook Sequence_alignment.ipynb
```

## 🔬 Code Explanation

### 1. Pairwise Sequence Alignment
Biopython provides the `pairwise2` module for global and local alignments.

```python
from Bio import pairwise2
from Bio.pairwise2 import format_alignment

seq1 = "ACCGT"
seq2 = "ACG"

alignments = pairwise2.align.globalxx(seq1, seq2)

for alignment in alignments:
    print(format_alignment(*alignment))
```

**Explanation:**
- `globalxx` performs global alignment with match score = 1, mismatch = 0.  
- `alignments` stores all optimal alignments.  
- `format_alignment` nicely formats the aligned sequences with scores.  

### 2. Using Scoring Matrices
Biopython supports BLOSUM/PAM for protein alignments:

```python
from Bio import pairwise2
from Bio.SubsMat import MatrixInfo as matlist

matrix = matlist.blosum62
alignments = pairwise2.align.globaldx("PLEASANTLY", "MEANLY", matrix)

for alignment in alignments:
    print(format_alignment(*alignment))
```

**Explanation:**
- `blosum62` is a substitution matrix commonly used for protein alignments.  
- `globaldx` uses a scoring dictionary (like BLOSUM62) instead of fixed values.  

### 3. Multiple Sequence Alignment (MSA)
For MSA, Biopython acts as an interface to external tools like ClustalW or MUSCLE.

```python
from Bio.Align.Applications import ClustalwCommandline

cline = ClustalwCommandline("clustalw2", infile="example.fasta")
stdout, stderr = cline()
```

**Explanation:**
- Biopython wraps external alignment programs.  
- The FASTA file must contain sequences for alignment.  
- Output includes `.aln` and `.dnd` files for alignment and phylogeny.  

## 📂 Repository Structure
```
sequence_alignment/
│
├── Sequence_alignment.ipynb   # Main notebook
├── requirements.txt           # Dependencies
└── README.md                  # Project documentation
```

## 📖 References
- [Biopython Documentation](https://biopython.org/wiki/Documentation)
- [NCBI Sequence Alignment Tools](https://www.ncbi.nlm.nih.gov/tools/sequence-align/)
- Cock, P.J.A. et al. (2009) Biopython: freely available Python tools for computational molecular biology and bioinformatics. *Bioinformatics*, 25(11), 1422–1423.

## ✨ Acknowledgments
This notebook is for educational purposes, demonstrating how to perform pairwise and multiple sequence alignments using Biopython.

