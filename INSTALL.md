# ⚙️ Installation & Environment Setup

This guide ensures all team members (**Olatunbosun, Badawi, Imene, Maryann**) are working with identical software versions to prevent errors in Machine Learning and Docking results.

## 🚀 Getting Started

### 1. Prerequisites
Ensure you have **Miniconda** (or Anaconda) installed on your system. 
* [Download Miniconda here](https://docs.anaconda.com/free/miniconda/)

### 2. Clone the Repository
Open your terminal or command prompt and run:
```bash
[git clone [https://github.com/](https://github.com/)[Your-Org]/FESIP-EDC-Computational-Toxicology-Project.git](https://github.com/OLATUNBOSUN-S-COMPUTATIONAL-SPACE/FESIP-EDC-Computational-Toxicology-Project.git)
cd FESIP-EDC-Computational-Toxicology-Project


## 💻 1. Environment & Dependencies
I utilize a dedicated Miniconda environment (`fesip_edc_tox`) to manage complex dependencies and ensure version stability across the "One Health" workflow.

### **Core Stack**
* **Python 3.12**: High-performance base for data science.
* **RDKit**: Primary engine for 2D/3D molecular manipulation.
* **DeepChem**: Framework for high-level featurization and ML integration.
* **NGLview**: Interactive 3D visualization of proteins and ligands.
* **AutoDock Vina**: Docking engine for calculating Binding Affinity ($kcal/mol$).
* **Meeko (v0.5+)**: Specialized for PDBQT preparation and Gasteiger charge assignment.

### **Additional Scientific Dependencies:**
* `biotite` & `biopython`: Advanced protein structure handling and sequence analysis.
* `pandas` & `numpy`: Heavy-duty data wrangling and matrix manipulation.
* `urllib`: Automated fetching of PDB structures from RCSB to maintain local data integrity.
* `ipywidgets`: Required for interactive 3D sliders and real-time visualization in Jupyter.

```bash
# Setup Command
conda create -n fesip_edc_tox python=3.12 -y
conda activate fesip_edc_tox
conda install -c conda-forge rdkit deepchem nglview biopython pandas numpy matplotlib ipywidgets -y
conda install -c conda-forge autodock-vina meeko -y

## 👥 Collaboration & Environment Sync
To ensure reproducible results across the One Health research group, please use the provided `environment.yml` file to sync your local setup.

### **How to Sync:**
1. Clone this repository.
2. Open your terminal in the project root.
3. Run: `conda env create -f environment.yml`
4. Activate: `conda activate fesip_edc_tox`

### **Updating the Sync File:**
If you install a new dependency (e.g., a new ML library), update the file for the team:
`conda env export --no-builds > environment.yml`