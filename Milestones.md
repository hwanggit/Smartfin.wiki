# Milestone 1 - Thursday May 9th 2019

## Experiment 1: Buoy Calibrator Controlled Experiment 

### Description

The ride identification number for this experiment was 14888. This can be used to look up the “ride session” on the Smartfin website where you can download the data for your own analysis. Oceanographers at SIO let us use the CDIP buoy calibrator, and we got a really nice-looking sine wave for this experiment. 

Data was recorded at a sampling rate of 5 Hz, and the buoy calibrator was set to generate “waves” with a 6.25 second period, corresponding to a peak frequency at 0.16 Hz. The vertical displacement (or “wave height”) was set to be 1.8m.

![image1](https://github.com/hwanggit/Smartfin/blob/master/Presentation_Screenshots/image1.png)

### Spectral Analysis
+ (All included in cell 10): 
   + Step 1: Detrend the data 
   + Step 2: Take the FFT of acceleration 
   + Step 3: Shift the FFT of acceleration 
   + Step 4: Normalize the FFT of acceleration 
   + Step 5: Multiply the FFT of acceleration signal by 1/w^2 where w = 2*pi*f (f is the peak frequency that
we got from the FFT of acceleration, in this case it was approx 0.16)

![image2](https://github.com/hwanggit/Smartfin/blob/master/Presentation_Screenshots/image2.png)

Our algorithm produced the following results: a reported peak frequency of **0.159651669086** and a reported wave height of **1.74061502787**. Again, the actual expected value for peak frequency was 0.16 and for wave height was 1.8m. We calculate the percent error in the table below. 

![table1](https://github.com/hwanggit/Smartfin/blob/master/Presentation_Screenshots/table1.png)

### Double Integration Wave Train Analysis

We can use a method of doubly integrating our vertical acceleration data to obtain vertical displacement data. We can then use this data to determine significant wave height. Significant wave height is a statistical measurement for determining wave height from irregular waves; it is calculated as the mean of the largest one third, or 33%, of all waves. 

![image3](https://github.com/hwanggit/Smartfin/blob/master/Presentation_Screenshots/image3.png)

![table2](https://github.com/hwanggit/Smartfin/blob/master/Presentation_Screenshots/table2.png)

In this experiment, we see that our double integration wave analysis performs similarly to our spectral analysis when determining wave height. 

### Analysis of Results

When analyzing near-perfect waves, our methodology for determining wave height and period closely matches what we expected. These experiments demonstrate that our methodologies are basically correct (<5% error) for each of these statistics in this best-case scenario. However, real world ocean data does not look exactly like the near-perfect data that we tested in this experiment, as exemplified by the image below. 

![image4](https://github.com/hwanggit/Smartfin/blob/master/Presentation_Screenshots/image4.png)

Since ocean waves will always have irregular waves due to fundamental variability on the sea surface [CDIP], we will have to calculate wave characteristics using statistical terms. For significant wave height, we will take the mean of the largest ⅓ of waves recorded during the sampling period. CDIP normally calculates these characteristics over a short-term period, for example, for one hour or less. The majority of CDIP’s parameters are calculated over a 30 minute time period. 

## Experiment 2: Pool Displacement Controlled Experiment

### Description

The next test that we did was a controlled pool experiment in the UCSD Canyonview pool. This corresponds to ride ID number 14827 on the Smartfin website. Our experiment contained 3 sub-experiments, each with the Smartfin mounted onto a pole vertically. We simulated different wave heights by vertically displacing the Smartfin in the pool different distances and speeds. This was done to collect data in a controlled environment that more closely mirrored the type of data that we would expect to obtain from the ocean. We viewed the raw acceleration readings in a graph and then processed the data to get the resulting displacement as well as FFT. Notes for each of the sub-experiments are included below. 

> We collected data at a sampling rate of 30Hz for each experiment. 

1. The first controlled experiment that we did was creating a sinusoidal wave with a total vertical displacement of 1.8m (amplitude of 0.9m) and period of 6 seconds (corresponding to a frequency of 0.16Hz). 

2. The second controlled experiment that we did was creating a wave with a total vertical displacement of 1.5m (amplitude of 0.75m) and period of 4 seconds (corresponding to a frequency of 0.25Hz).

3. The third controlled experiment that we did was creating al wave with a total vertical displacement of 0.9m (amplitude of 0.45m) and period of 2 seconds (corresponding to a frequency of 0.5Hz).

![image5](https://github.com/hwanggit/Smartfin/blob/master/Presentation_Screenshots/image5.png)

### Double Integration Wave Train Analysis

After doubly integrating, detrending, and filtering the results of each integration step, we obtain the following graphs of Vertical displacement vs. Time for each of the sub-experiments. 

![image6](https://github.com/hwanggit/Smartfin/blob/master/Presentation_Screenshots/image6.png)

Again, we can view the wave heights that were produced in order to analyze our standard error in calculating the significant wave height using each of these methods. 

![table3](https://github.com/hwanggit/Smartfin/blob/master/Presentation_Screenshots/table3.png)

## Experiment 3: Real World Ocean Experiment

### Description

	In order to determine how our methodology would perform in an actual real world setting, we had a surfer float in the ocean on their surfboard. We then calculated the significant wave height from that data, and attempted to compare it against CDIP data taken from the same day. 
