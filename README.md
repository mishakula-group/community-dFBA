# Dynamic Flux Balance Analysis (dFBA) of a Microbial Community
**Mathematical modeling of methane assimilation by Methylococcus capsulatus in the presence of perchlorates**

## Project overview
This project presents a mathematical model of a microbial community consisting of the methanotrophic bacterium *Methylococcus capsulatus* and the perchlorate-reducing bacterium *Dechloromonas agitata*.

The model aims to investigate methane assimilation by *M. capsulatus* in the presence of perchlorates and to explore the metabolic interactions between the two microorganisms.

The computational framework combines:
- Kinetic models describing microbial growth and extracellular metabolite dynamics;
- Genome-scale metabolic models (GEMs) of both microorganisms;
- Dynamic Flux Balance Analysis (dFBA) for evaluating metabolic flux distributions under time-dependent environmental conditions.

## Model description
### Microbial community
The model describes two microorganisms with complementary metabolic functions:
- ***Methylococcus capsulatus*** — a methanotroph that utilizes methane, oxygen, and ammonium for growth and produces metabolic by-products, including acetate.
- ***Dechloromonas agitata*** — a perchlorate-reducing bacterium that utilizes acetate as an organic carbon source and perchlorate as an electron acceptor, producing O₂.

The microorganisms are coupled through a shared extracellular acetate pool. The acetate concentration is determined by the balance between its production by *M. capsulatus* and its consumption by *D. agitata*.

Methane and ammonium serve as substrates for *M. capsulatus*, whereas perchlorate is utilized by *D. agitata*. Direct exchange of these components between the microorganisms is not assumed.

### Kinetic model
The kinetic component is represented by a system of ordinary differential equations (ODEs) describing:
- Microbial biomass dynamics;
- Extracellular substrate and product concentrations;
- Gas–liquid mass transfer of methane (CH₄), oxygen (O₂), and carbon dioxide (CO₂);
- Acetate production and consumption by the two microorganisms.

The gas–liquid mass transfer module connects the gas and liquid phases and determines the availability of gaseous substrates in the liquid medium.

### Dynamic Flux Balance Analysis
The kinetic model is integrated with genome-scale metabolic models using a sequential dFBA approach.

The computational procedure consists of two main stages:
1. **ODE simulation**. The coupled kinetic system is solved over the entire simulation period, providing time-dependent profiles of biomass concentrations, extracellular metabolites, and kinetic exchange rates.
2. **FBA calculations**. Selected time points are extracted from the ODE solution. The corresponding specific substrate uptake and metabolite production rates are used to define constraints on the exchange reactions of the GEMs. FBA problems are then solved independently for each microorganism.

The resulting metabolic flux distributions characterize the metabolic state of each microorganism under the environmental conditions predicted by the kinetic model.

The implementation uses sequential ODE and FBA calculations without feedback. Metabolic fluxes obtained from FBA are not used to update extracellular concentrations or recalculate the ODE solution.

## Repository structure
The following files are required to run the model:
```text
project/
│
├── model.ipynb              # Main computational notebook
├── M_capsulatus.xml         # GEM of Methylococcus capsulatus
└── D_agitata.xml            # GEM of Dechloromonas agitata
```

The actual filenames may differ depending on the repository version.

All three files must be located in the same directory.

## Requirements
The model is implemented in **Python** using **Jupyter Notebook** (IPYNB).

The following Python libraries are required:
- **COBRApy** — genome-scale metabolic modeling and FBA calculations;
- **NumPy** — numerical computations;
- **SciPy** — numerical integration of ODEs;
- **Pandas** — data handling;
- **Matplotlib** — data visualization.

The exact package versions and additional dependencies should be specified according to the computational environment used to develop the notebook.

## Installation and execution
### Step 1. Prepare the project directory
Download or clone the repository and make sure that the main Jupyter Notebook and both XML metabolic model files are located in the same directory.

### Step 2. Install dependencies
Install the required Python packages:
```text
pip install numpy scipy pandas matplotlib cobra jupyter
```

### Step 3. Launch Jupyter Notebook
Navigate to the project directory and run:
```text
jupyter notebook
```

Alternatively, use JupyterLab:
```text
jupyter lab
```

### Step 4. Run the model
1. Open model.ipynb in Jupyter Notebook or JupyterLab.
2. Make sure both XML files are accessible from the notebook directory.
3. Execute all notebook cells sequentially using Run All.

The notebook performs the kinetic simulation, extracts the selected time points, applies the corresponding constraints to the metabolic models, and solves the FBA problems.

## Model outputs
The notebook generates numerical results and graphical representations of the simulation, including:
- Microbial biomass dynamics;
- Gas-phase and dissolved substrate concentrations;
- Extracellular metabolite dynamics;
- Time-dependent kinetic exchange rates;
- Metabolic flux distributions obtained from the GEMs.

The specific outputs depend on the selected simulation settings and visualization cells.
