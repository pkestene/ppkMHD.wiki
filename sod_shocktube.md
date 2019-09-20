# SOD test case

Comparison between :

- exact solution (perfect gas EOS, gamma = 1.666)
- ppkMHD data (Spectral Difference schemes); data are extracted from paraview (using the plot over line filter)

The following plot has been made with the python script https://github.com/pkestene/sod-shocktube/blob/test-euler-pablo/exactRiemann.py

Final time is t=0.2

## SDM degree 4 rk3 100 cells

![test_sod_sdm_deg4_rk3_100pts](uploads/3162fce2fa512518974db219a937e390/test_sod_sdm_deg4_rk3_100pts.png)

## SDM degree 4 rk3 400 cells

![test_sod_sdm_deg4_rk3_400pts](uploads/586bc5aa106e7243fb848e43b86c079a/test_sod_sdm_deg4_rk3_400pts.png)