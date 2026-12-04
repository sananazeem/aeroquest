# AeroQuest

AeroQuest is an aerospace engineering project repository containing CAD models, computational fluid dynamics (CFD) and finite element analysis (FEA) studies, performance graphs, technical reports, and design diagrams for an aircraft project.

## Project Structure

- **CAD Models**: SolidWorks part files (`.SLDPRT`, `.JPG`) including plane designs and payload dropping mechanisms.
- **Analysis & Simulation**: Visual outputs and data files for FEA mesh, von Mises stress, displacement, strain, pressure fields, velocity fields, turbulence kinetic energy, CFD convergence, and mesh quality.
- **Performance Data**: CSV data files (`Polar_Graph_0.csv`, `Polar_Graph_1.csv`) and performance graphs (Lift-to-Drag ratios, $C_L$ vs AoA, and flight performance logs).
- **Documentation**: Technical reports (`.pdf`) and engineering drawings.
- **Visual Assets**: Project photos and simulation screenshots (`.png`, `.jpeg`).

## Tech Stack

- **CAD / CAE**: SolidWorks (SLDPRT, drawings, FEA/CFD simulations)
- **Data & Documentation**: CSV (Polar graphs), PDF (Technical reports and drawings)

## Notes
- Generated or large artifacts such as transient simulation caches or intermediate mesh files are excluded via `.gitignore`.
## Visual Results & Plots

### Structural FEA
| FEA Mesh | Von Mises Stress |
| :---: | :---: |
| ![FEA Mesh](FEA%20mesh.PNG) | ![Von Mises Stress](Vonmisses.PNG) |

### Aerodynamic Polars
| Drag vs. Lift ($C_D$ vs. $C_L$) | Lift vs. Angle of Attack ($C_L$ vs. AoA) |
| :---: | :---: |
| ![Cd vs Cl](CdvsCl.png) | ![Cl vs AoA](Clvsaoa.png) |
