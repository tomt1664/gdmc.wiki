## 1. Overview

GraphDMC is an on-lattice Kinetic Monte Carlo/Dynamic Monte Carlo (KMC) code for simulating real-time point defect evolution in the graphite (and implicitly graphene) structure, written in Fortran. Point defects in this context are vacancies (atoms missing from the crystal lattice) and interstitials (extra atoms between the planes), not topological defects resulting from bond rotations such as Stone-Wales defects. 

The code employs the standard KMC or 'n-fold way' method which is an efficient method for simulating the dynamical evolution, and hence enabling detailed sampling, of complex processes consisting many individual transitions. In essence, the algorithm is used to decide which out of a number of different possible transitions, each with different rates, is followed to leave a particular state, as well as determining the time spent residing in that state. To do this it requires two random numbers as well as the average rates for each of the different possible transitions away from the initial state. Once a particular transition is chosen to move to a new state, a new list of rates for transitions away from the new state is determined and the process is repeated. One 'time step', or iteration, corresponds to one transition, and the real-time elapsed between transitions varies depending on the sum of the rates. 

The rate for any particular process at a finite temperature can be determined by the Arrhenius expression:

![](https://i.imgsafe.org/a970c4d.png)

Here, A is the pre-factor, or 'attempt frequency' which can be approximated as the Debye frequency, which for graphite is 1 x 10<sup>13</sup> Hz. Kb is the Boltzman constant and T is the equilibrium system temperature. The key parameter that will vary between different processes is the activation energy, or 'barrier', Ea. This is defined as the difference between the total system energy at the saddle-point of the transition and the minimum at the initial state. 

The rates for each possible type of transition must be known in advance and input by the user (via the pre-factor and activation energy for each type of jump or structural change). This is the key conceptual difference between an on-lattice KMC simulation and a total energy atomistic simulation. There are no explicit real-space atomic coordinates in an on-lattice KMC model, and no energies or forces are calculated. Instead, the system is represented symbolically, and the evolution of structure is followed from state to state based only on the rates for individual atomic transitions and the geometry of the crystal lattice. Any detail in the relaxation of the atomic structure is embodied implicitly in the rate (cf. activation energy), and given that the rates are accurate and all possible processes are accounted for and incorporated into the model, the method exactly follows the evolution of the system. For a detailed explanation of the algorithm, see the attached reviews: kmc1.pdf and kmc2.pdf. 

The definition of a transition in the context of crystal structure is a change in the configuration of atoms between two minima on the potential energy surface of the system via a transition state, or saddle-point. For point defects (vacancies and interstitials) a transition is defined as the movement of a single atom (or sometimes a pair of atoms) between well defined positions: in the case of vacancies these are the conventional lattice positions, in the case of interstitial atoms these are particular positions between the graphite planes that are not formally lattice points, but are well defined. The key features of a KMC model for the graphite system are: a framework to represent these point defects in the graphite crystal structure, a process to create rate lists based on a given configuration, and also a method change the configuration of defects based on the chosen transition. The basic logic of the operation of the model and code is illustrated in the following flow chart: 


<img src="https://i.imgsafe.org/0b61869.jpg" align="center" width="450">


## Point defect processes in graphite

The following is a short summary of the point defect transitions that can be modelled by the code. 

### Vacancy: 

A vacancy in graphite has a single well defined structure (there is a reconstruction that can reorientate via a small barrier of ~0.1 eV, but this will not contribute to diffusion processes). It can diffuse by one lattice position in a single transition that consists of one of three undercoordinated atom surrounding the vacancy moving into it (see Fig. 1). When vacancies coalesce in the same plane, the transition from the 3rd nearest neighbour position to the nearest neighbour position occurs in a single jump, which involves two atoms (see Fig. 2). 2nd nearest neighbour configurations are un-physical and if the code encounters this it will exit with an error.  


<img src="https://i.imgsafe.org/8bbede9.jpg" align="center" width="400">

Vacancy migration


<img src="https://i.imgsafe.org/67bb76d.jpg" align="center" width="400">

3rd nearest neighbour concerted transition

The three undercoordinated atoms that surround the vacancy can bond to undercoordinated atoms in adjacent layers (via an activation energy) in certain configurations which are shown in Fig. 3. Additionally, when two lattice atoms form a bond between the layers, one of the atoms forming the bond can move between the planes, effectively moving a vacancy between planes, as shown in Fig. 3. 


![](https://i.imgsafe.org/9442263.jpg)
Top: the 3 different interlayer di-vacancy configurations. The red square highlights the bonded atoms. Below: the corresponding interlayer vacancy transitions. 


### Interstitial

The self-interstitial in AB graphite can be in one of three non-equivalent structures: the spiro (which bonds across adjacent layers), the grafted (which bonds to one layer) and the split (where two atoms sit above and below a lattice site) – see Fig. 4.  The spiro forms two bonds to coincident a atoms in each layer, and two bonds to two (non-coincident) b atoms in each layer. For any given a site, the spiro can have one of 6 orientations (defined by the different b atoms the interstitial is bonded to), moving between them via a barrier. The spiro can move directly to a nearest neighbour a site in a single hop (depending on the orientation) or to a grafted state, either on the layer above or below, by breaking the two bonds to one of the layers. From the grafted state, the system can move to either a nearest neighbour grafted site or to a split state, either at the nearest a site or b site. 


![](https://i.imgsafe.org/e577b14.jpg)
a) Spiro interstitial configuration. b) Grafted interstitial configuration. c) Split interstitial configuration. 


### Annihilation

When a vacancy and interstitial come to within one lattice spacing of one another, they can annihilate one another (i.e. the interstitial moves into vacancy site) via a barrier.   