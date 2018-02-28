## Introduction

The code presented in this repository performs a molecular dynamics simulation.
In this simulation, two integrator algorithms can be choose, Euler or Velocity Verlet and the temperature is controlled using the Andersen thermostat. There is no pressure coupling. 

## How does it work?
The program needs the following inputs:
1. M: number of particles in a row. It is necessary to construct a box.
2. Density
3. Cutoff Ratio: for values higher than 0.5, a failure appears. Therefore, the given cutoff values must be lower or equal to 0.5.
4. Time Delta: diferential of time of the simulation. Necessary for the integrators.
5. Seed: used in the generation of random numbers.
6. Sigma: statistical parameter used to generate normal distributions.
7. Temp: temperature of the thermal bath.
8. Nsteps: number of steps of the simulation.
9. NStabilize: number of steps to stabilize the temperature of the system before running the simulations.
10. Sigma(LJ), E(LJ): the sigma and epsilon Lennard-Jones parameters.
11. M(LJ)
12. Andersen Prob: fixed probability used in the Andersen thermostat.
13. [Eul] or [Vel]: selection of the integrator. [Eul] is for the Euler algorithm and [Vel] is for the Velocity-Verlet algorithm.
14. dr size (g(r)): thickness of the areas studied to create the radial distribution function.

### Running the simulation
First of all, an initial state is created which consists in: a geometry, random initial velocities, a first matrix of forces. 
The initial geometry, a crystalline structure, is heated until it becames a gas or a liquid. Then, the temperature is stabilized to the one indicated in the parameters file.
Once the fluid is obtained and the system stabilized, the production of the molecular dynamic is runed. In each step, new positions and velocities will be calculated using the choosen integrator, and new forces using the Lennard-Jones potential. Also, in each step the radial distribution function is calculated.
At the end of the production, all the data obtained is used to perform analysis of the results.

## The code
The main program has been separated in diffent modules that contains all the subroutines necessary to run each part of the simulation.
The written modules are:
* **mtmod**: Includes a random number generator. The generation of random numbers is needed for the Andersen thermostat and for generating random initial velocities.
* **normaldist**: It creats an standard normal distribution with mean of 0 and standard deviation of 1.
* **pbcmod**: Contains the subroutines that are necessary to implement the periodic boundary conditions of the system.
* **rdfmod**: Calculates the radial distribution function.
* **LJ_forcemod**: Generates the matrix containing the forces that act in every atom and the potential energy.
* **eulermod**: Includes the Euler integrator algorithm.
* **velocity_verletmod**: Include the Velocity-Verlet integrator algorithm.
* **andersenmod**: Includes the thermostat.
* **gaussmod**: In order to check if the velocities obtained follow a normal distribution, this module generates a gaussian curve to make the comparisson with the obatained data.
* **geommod**: Generates a cubic simple crystalline structure as an initial geometry. This structure will be melted as to have a fluid.
* **initial_velocitymod**: Generates random but normally distributed velocities, around the value of sigma.
* **momentumod**:
* **repairmod**: used in the Lennard-Jones function to correct the values of the calculated potential energies.
* **statisticalsmod**: Calculates the standard deviation of the velocities.
* **stdmod**: Calculates the standard deviation.

When the program is initialized, a clock is called. The purpouse of it is to know the time it takes to run the whole simulation (initialization + equilibration + production).