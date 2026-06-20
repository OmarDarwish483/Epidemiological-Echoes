# 🌍 Epidemiological Echoes: Simulating Pathogen Spread on Global Flight Networks

**A network-based SIR model that animates how infectious diseases propagate across synthetic global airport networks—bridging epidemiology, graph theory, and data visualization.**

![Python](https://img.shields.io/badge/Python-3.8+-blue?style=flat&logo=python)
![NetworkX](https://img.shields.io/badge/NetworkX-2.6+-green?style=flat&logo=networkx)
![Matplotlib](https://img.shields.io/badge/Matplotlib-3.5+-orange?style=flat&logo=matplotlib)
![NumPy](https://img.shields.io/badge/NumPy-1.21+-purple?style=flat&logo=numpy)
[![Jupyter Notebook](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=flat&logo=jupyter)](https://jupyter.org/)

---

## 📖 Overview

### **Goal**
This notebook simulates the spread of a pathogen (e.g., a virus) across a synthetic global flight network using a **Network-based SIR (Susceptible-Infected-Recovered) model**. Instead of assuming random mixing, the model respects the topology of real-world transportation networks—where infection spreads only along direct flight routes.

### **Problem Being Solved**
Traditional epidemiological models (like compartmental SIR) assume homogeneous mixing, which fails to capture the **spatial and structural heterogeneity** of global travel. This notebook addresses that gap by:
- Modeling airports as nodes in a graph.
- Simulating infection spread along flight routes (edges).
- Visualizing the contagion in an animated map.

### **Approach**
1. **Synthetic Network Generation**: Create a realistic global airport network with geographic coordinates and population sizes.
2. **Network SIR Model**: Implement a discrete-time simulation where infected nodes can only infect their direct neighbors (connected airports).
3. **Animation & Visualization**: Use `matplotlib.animation` to create a dynamic map showing the spread of infection over time.

---

## 🗂️ Notebook Structure

| Section | Description |
|--------|-------------|
| **1. Environment Setup & Imports** | Imports essential libraries (`networkx`, `matplotlib`, `numpy`) and configures plot settings. |
| **2. Generating a Synthetic Global Airport Network** | Creates a synthetic graph of 100 airports with realistic geographic coordinates and flight connections. |
| **3. The Network SIR Model** | Defines the core simulation logic: infection, recovery, and state transitions on the graph. |
| **4. Running and Animating the Simulation** | Initializes the simulation (infecting "Patient Zero"), runs the model, and generates an animated map of the outbreak. |

---

## 🔬 Key Techniques & Libraries

| **Library/Method** | **Purpose** |
|--------------------|-------------|
| `networkx` | Construct and manipulate the flight network graph. |
| `matplotlib` + `animation` | Create and animate the spread of infection on a geographic plot. |
| `numpy` | Generate random geographic coordinates and handle numerical operations. |
| `random` | Simulate probabilistic infection/recovery events. |
| **Graph Theory** | Model airports as nodes and flights as edges; simulate diffusion on a network. |
| **SIR Model** | Discrete-time compartmental model adapted for network topology. |
| **Geographic Visualization** | Plot airports on a 2D map using longitude/latitude coordinates. |

---

## 🚀 How to Run

### **Prerequisites**
- Python 3.8+
- Jupyter Notebook or JupyterLab

### **Step-by-Step Instructions**

1. **Clone the Repository** (or download the notebook):
   ```bash
   git clone https://github.com/your-repo/epidemiological-echoes.git
   cd epidemiological-echoes
   ```

2. **Set Up a Virtual Environment (Recommended)**:
   ```bash
   python -m venv venv
   source venv/bin/activate  # Linux/Mac
   venv\Scripts\activate     # Windows
   ```

3. **Install Dependencies**:
   ```bash
   pip install -r requirements.txt
   ```
   Or install manually:
   ```bash
   pip install networkx matplotlib numpy jupyter
   ```

4. **Launch Jupyter Notebook**:
   ```bash
   jupyter notebook 05_Epidemiological_Echoes.ipynb
   ```

5. **Run All Cells**:
   - Execute the notebook sequentially to generate the animated simulation.
   - The final output will be an embedded animation showing the pathogen spread.

---

## 📊 Results / Insights

### **Key Outputs**
- **Animated Map**: A dynamic visualization where:
  - **Blue nodes** = Susceptible airports.
  - **Red nodes** = Infected airports.
  - **Gray nodes** = Recovered airports.
- **Network Metrics**: The notebook prints the number of airports (`100`) and flight routes (varies per run, ~500–1000).

### **Observed Patterns**
1. **Spatial Clustering**: Infections tend to cluster around the initial outbreak (Patient Zero) before spreading to distant hubs.
2. **Long-Haul Spread**: Random long-distance flights enable "jumps" of the pathogen to remote regions.
3. **Recovery Dynamics**: Nodes transition from `I` → `R` over time, limiting further spread.

### **Example Screenshot (Conceptual)**
![Simulation Animation](https://via.placeholder.com/600x400/000000/FFFFFF?text=Animated+Pathogen+Spread+Map)
*(Note: Replace with an actual GIF if available.)*

---

## 💡 Possible Extensions

| **Idea** | **Description** |
|----------|----------------|
| **Real-World Data Integration** | Replace the synthetic network with real airport/flight data (e.g., OpenFlights dataset). |
| **Heterogeneous Parameters** | Vary infection/recovery rates by airport population or region. |
| **Vaccination Model** | Add a `V` (Vaccinated) compartment to simulate immunization campaigns. |
| **Interactive Controls** | Use `ipywidgets` to let users adjust parameters (e.g., infection rate) in real time. |
| **SEIR Model** | Extend to include an `Exposed` (E) state for latent infections. |
| **Stochasticity Analysis** | Run Monte Carlo simulations to quantify uncertainty in outbreak size. |
| **Policy Interventions** | Simulate travel restrictions or airport closures to study their impact. |
| **3D Visualization** | Use `plotly` or `mayavi` to add altitude or time as a third dimension. |

---

## 📊 Contributors

### Omar Hany Darwish

- **GitHub**: [OmarHanyDarwish](https://github.com/OmarDarwish483)
- **LinkedIn**: [Omar Hany Darwish](https://www.linkedin.com/in/omardrwish/)
- **Email**: darwishomar158@gmail.com