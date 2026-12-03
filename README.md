# GNSS Orbits and Positioning

Project for the Principles of GNSS course at TU Delft. The project addresses satellite orbits, the design of a Galileo-like constellation and GNSS positioning (SPP, DGNSS, RTK, PPP), developed in Python and RTKLib as a Jupyter Notebook. The repository contains the notebook with the solutions of the course tasks.

---

## Overview

The goal of this project was to study how GNSS satellites orbit the Earth and how their signals are used to compute a receiver's position. The notebook propagates Keplerian orbits and their ground tracks, including the effect of the $J_2$ perturbation, designs a Galileo-like Walker Delta constellation (56°: 24/3/1) and maps where at least four satellites are visible.

It then processes real RINEX data from stations in the Netherlands and Belgium with RTKLib, comparing single point positioning (SPP) under different models and constellations through a Dilution of Precision (DOP) analysis and evaluating high-precision techniques: DGNSS and RTK on short and long baselines, integer ambiguity resolution and precise point positioning (PPP).

---

## Project Structure

- `Notebook/`: Contains the Jupyter Notebook.
  - `Notebook.ipynb`: Solves the four parts of the assignment: orbits and coordinate transformations, constellation design and availability, single point positioning with DOP analysis and high-precision positioning.

---

## How to Run

1. Create and activate a Python 3.10 environment with Jupyter Notebook or JupyterLab installed.
2. Install the dependencies: `numpy`, `pandas`, `matplotlib`, `astropy`, `poliastro`, `cartopy`, `shapely` and `requests`.
3. Open `Notebook/Notebook.ipynb` in Jupyter.
4. Execute the cells from top to bottom. The notebook downloads [RTKLib](https://www.rtklib.com) and the GNSS data it needs (RINEX observation and navigation files, precise orbits and clocks); on macOS it also compiles the RTKLib console application.

---

## Documentation

The methodology, results and answers to the assignment questions are documented directly within the notebook.

---

## Technologies

- Python
- Astropy
- poliastro
- Cartopy
- RTKLib
- Jupyter Notebook

---

## License

This project is released under the [MIT License](LICENSE).

---

## Notes

This project was developed as part of the Principles of GNSS course at TU Delft. The code and notebook are provided for educational purposes.

---

## Acknowledgements

The task descriptions and notebook template were provided by the course instructors (Serge Kaplev and Lotfi Massarweh); this repository adds the solutions.
