# StairPolyPlace Mechanism

We propose the StairPolyPlace mechanism, which integrates the staircase [[Geng and Viswanath, 2016](https://ieeexplore.ieee.org/abstract/document/7345591), [Geng et al., 2015](https://ieeexplore.ieee.org/abstract/document/7093132)] and PolyPlace [[Hladík and Tětek, 2025](https://doi.org/10.4230/LIPIcs.FORC.2025.2)] mechanisms using [the smooth indistinguishable framework](https://github.com/ay0408/SID). We also generalize the StairPolyPlace mechanism and revisit the differential privacy guarantee of the mechanisms using the smooth indistinguishable framework.

The proposed mechanisms match the staircase mechanism when $\beta$ is 0, thereby guaranteeing the optimal noise amount in that case.  

The results in the "Example" folder experimentally confirm that situations exist in which the proposed mechanisms outperform the PolyPlace mechanism when $\beta$ is small.

## Future Challenges

・Providing some "optimality" for the $\beta > 0$ case. At this point, the PolyPlace mechanism still achieves a smaller noise amount when $\beta$ is large. (That is, the StairPolyPlace and PolyPlace mechanisms have complementary advantages.) Therefore, we should continue to explore mechanisms that can reduce noise more effectively than these mechanisms when $\beta > 0$.

・Examining the possible extensions of the PolyPlace mechanism to the general $d$ case.

・Developing a family of refined and improved smooth indistinguishable distributions, which includes the PolyPlace distribution as well, while referring to the privacy guarantee provided in this study. Specifically, the distribution's gradient should be adjusted depending on $z$.

**・Gaining a more detailed understanding of the relationships among differentially private mechanisms.**

## Note

For details of our methods and discussion, please see our paper entitled "Integration of Staircase and PolyPlace Mechanisms using Smooth Indistinguishable Framework".

### Contact
Akito Yamamoto

Division of Medical Data Informatics, Human Genome Center,

the Institute of Medical Science, the University of Tokyo

a-ymmt@ims.u-tokyo.ac.jp
