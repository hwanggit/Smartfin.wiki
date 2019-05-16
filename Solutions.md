# Method for Wave Direction (Howard Wang)
> _"The method I came up with to calculate and determine the direction of waves in the general surf region can be described simply as a physical analysis of the overall movement of the Smartfin, currently using buoy calibrated data for controlled behaviour. Basically, the movement of the Smartfin emulates the movement of the waves."_ - Howard Wang

# Method 1 (Controlled)
![asdf](https://github.com/hwanggit/Smartfin/blob/master/WaveDirection/waveDir.ipynb)

# Method 2 (Currently Not feasible)

### Figure 1: Visual concept of multiple Smartfins

![smartfins](https://github.com/hwanggit/Smartfin/blob/master/Presentation_Screenshots/Screen%20Shot%202019-05-09%20at%2011.46.17%20AM.png)

As displayed in the diagram, the method for determining peak wave direction is to pool all the data from each of these Smartfins so that we can conduct a cumulative spectral analysis. This means instead of generating a frequency graph for a single ride, we will generate multiple graphs that represents the data for all the Smartfins, and then analyze the frequency transitions between close-by Smartfins. 

### Figure 2: Density-Frequency spectrum for each Smartfin

![smartfins](https://github.com/hwanggit/Smartfin/blob/master/Presentation_Screenshots/Screen%20Shot%202019-05-09%20at%2011.27.33%20AM.png)

As the graph suggests, the only difference between this frequency graph and the one used to determine wave height is the parameter wave density, which is essentially the average acceleration per unit of frequency. It represents the energy density per wave unit. Overall, we can compare each frequency graph side-by-side to see how the wave behaves when it starts from one Smartfin and reaches the next. Using this data, we can generalize the directional propagation and behaviour of the waves in the region covered by all the Smartfins. The projected result of my method can be visualized below:

### Figure 3: Projected result of multiple tests

![smartfins](https://github.com/hwanggit/Smartfin/blob/master/Presentation_Screenshots/Screen%20Shot%202019-05-09%20at%2011.36.58%20AM.png)

## Pros and Cons

1. Currently, the most popular methods to determine wave direction involve using Buoys, which don't give sufficient data in terms of determining wave direction in a small region. Since buoys are spaced out hundred of meters apart and way offshore, it is almost impossible to determine proximal wave direction without the help of Smartfins. 

2. One way to generate a directional spectrum is to measure the same parameter - such as pressure - at a series of nearby locations using pressor sensors. I considered this, but realized that we didn't have the resources to conduct such an experiment. 

3. The other way to produce a directional spectrum is by measuring different parameters at the same point. This is the approach used in directional buoys, which measure pitch and roll in addition to vertical heave. However, even this could easily be achieved using an array of Smartfins. It would essentially accomplish the same task as the directional buoys, and it would be much easier to gather wave data for smaller regions.

4. Using spectral analysis and frequency graphs, this method reuses the one for determining wave height, and is much simpler to execute. 

5. The only disadvantage I can forsee is the level of noise and inaccuracy presented by Smartfins and the potential for human error, for example when a surfer decides to paddle upstream, or push their surfboard deeper underwater into a wave. 