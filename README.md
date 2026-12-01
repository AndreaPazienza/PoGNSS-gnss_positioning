# GNSS Orbits and Positioning

This repository contains a project developed for the Principles of GNSS course at Delft University of Technology, attended as part of the ATHENS programme. The project covers satellite orbits, the design of a Galileo-like constellation, and GNSS positioning with RTKLib, implemented in a Jupyter Notebook.

---

## Overview

The goal of this project was to study how GNSS satellites orbit the Earth and how their signals are used to compute a receiver's position. The notebook propagates Keplerian orbits and their ground tracks, including the effect of the $J_2$ perturbation, designs a Galileo-like Walker Delta constellation (56°: 24/3/1), and maps where at least four satellites are visible.  
It then processes real RINEX data from stations in the Netherlands and Belgium with RTKLib, comparing single point positioning (SPP) under different models and constellations with a Dilution of Precision (DOP) analysis, and high-precision techniques: DGNSS and RTK on short and long baselines, integer ambiguity resolution, and precise point positioning (PPP).

---

## Project Structure

- `Notebook/`: Contains the Jupyter Notebook.
  - `Notebook.ipynb`: Solves the four parts of the assignment: orbits and coordinate transformations, GNSS constellation design and availability, single point positioning with DOP analysis, and high-precision positioning (DGNSS, RTK, ambiguity resolution, and PPP).

---

## How to Run the Project

1. Create and activate a Python 3.10 environment with Jupyter Notebook or JupyterLab installed.
2. Install the required dependencies: `numpy`, `pandas`, `matplotlib`, `astropy`, `poliastro`, `cartopy`, `shapely`, and `requests`.
3. Open `Notebook/Notebook.ipynb` and execute the cells from top to bottom. The notebook downloads RTKLib and the GNSS data it needs (RINEX observation and navigation files, precise orbits and clocks); on macOS it also compiles the RTKLib console application.

---

## Documentation

The methodology, results, and answers to the assignment questions are documented directly within the Jupyter Notebook.

---

## Technologies

- Python
- Jupyter Notebook
- Astropy and poliastro
- Cartopy
- RTKLib
- RINEX

---

## License

This project is released under the MIT License.

---

## Notes

This project was developed as part of a university course in global navigation satellite systems. The code and notebook are provided for educational purposes.  
The notebook template and the task descriptions were provided by the course instructors (Serge Kaplev and Lotfi Massarweh); this repository adds the solutions to the tasks.
