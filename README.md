# Traffic Flow Simulation with Ramp Metering

This project simulates highway traffic flow using the Cell Transmission Model (CTM) and implements the ALINEA ramp metering strategy to control traffic congestion.

## Project Overview

The simulation models a highway divided into several sections (links), some of which have on-ramps. The project compares two main scenarios:

1.  **Uncontrolled:** On-ramp traffic enters the highway without any regulation, based purely on demand.
2.  **Controlled:** The ALINEA (Asservissement Linéaire d'Entrée Autoroutière) algorithm is used to manage the flow of traffic from on-ramps onto the mainline, based on downstream traffic density.

The goal is to demonstrate how ramp metering can help maintain a target traffic density on the highway, preventing congestion and improving overall traffic flow.

## Simulation Scenarios

The simulation is run under various traffic demand scenarios to test the effectiveness of the ALINEA controller:

*   **Standard Traffic Pattern:** A baseline scenario with a period of high demand followed by a period of lower demand.
*   **Persistent High Demand:** A scenario where on-ramp demand is consistently high.
*   **Fluctuating Demand:** A scenario with oscillatory on-ramp demand.

## Key Components

*   **`generate_traffic_demand()`:** Creates different traffic demand profiles for the on-ramps.
*   **`run_traffic_simulation()`:** Executes the CTM simulation for both uncontrolled and controlled cases.
*   **Plotting:** The results of the simulations are visualized using `matplotlib` to compare density, flow, and ramp flows for each scenario.

## How to Run

The entire simulation and analysis are contained within the `Project_martus_Charry_Asad.ipynb` Jupyter Notebook. To run the project, you will need Python with the following libraries:

*   `numpy`
*   `matplotlib`

Open the Jupyter Notebook and run the cells sequentially. The notebook will execute the simulations and generate plots to visualize the results.
