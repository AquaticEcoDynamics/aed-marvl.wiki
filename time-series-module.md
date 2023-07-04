## overview

The time-series plotting module is one of the core modules of MARVL. In a basic model performance assessment, the model outputs at the same location and same time of field observations are extracted and the results are compared with the observations to calculate the model skills. However, it is often seen in water quality study that multiple sites (from regular monitoring or occasional surveys) exist in an interested model domain and it is critical for the model to capture the spatial variation rather than just one site. This is especially important for areas with quick and steep bathymetry change, where both the field observations and model present strong spatiotemporal variations. Therefore, this module is designed to be able to show observations from one or multiple sites within a certain area, in comparison to the median and percentiles of model results within the same area. The users can define the size of interested area in GIS polygon files to cover just one site or a larger area with multiple sites. 

The module also includes standard and advanced statistic methods to evaluate model performance scores. There are seven statistic methods available in the time-series module for assessing the model performance skills (Table 2.2.1). The readers are referred to these nice publications of Bennett et al. (2013) and Hipsey et al., (2020) for the detailed overview and discussion of these assessment methods.  Users can define which method(s) to be included in performance assessment via the configuration of the ‘skills’ field in the module. 

The module provides two options for comparing the observations and model prediction when multiple sites exist at the same time in a define polygon. These options can be configured in the ‘scoremethod’ field of the module, which include:

* Median: when this option is activated, the median value of all observations is compared to the median value of model predictions. E.g. <br />
          $O_i = O_{50}$ <br />
          $P_i = P_{50}$ <br />
  where $O_{50}$ and $P_{50}$ are the 50th percentile of observation and model prediction at the time of ith observation, respectively.

* Range: when this option is activated, the median value of all observations is compared to the range of model prediction in the define polygon. For example, if the user define the model range to be ‘timeseries.pred_lims = [0.05,0.25,0.5,0.75,0.95]’, then the range is taken as the 5th and 95th of model prediction, and the model prediction is considered satisfying if the median observation sit within the range. Otherwise the nearest prediction of the range to the median prediction is used. E.g. <br />
   $P_i = O_i$         if $P_{95}>=O_i>=P_5$ <br />
   $P_i = P_{95}$      if $O_i>P_{95}$ <br />
   $P_i = P_5$         if $P_5>O_i$  <br />

  where $P_5$ and $P_{95}$ are the 5th and 95th percentile of model prediction at the time of ith observation, respectively.


## Summary of model performance skills in the time series module
| **Model skills** | **Description**                                         |
| ---------------- | ------------------------------------------------------- |
| **R**            | correlation coefficient                                 |
| **BIAS**         | bias of model prediction relative to observations       |
| **MAE**          | mean absolute error                                     |
| **NMAE**         | normalized mean absolute error to mean observation      |
| **RMS**          | root-mean square error                                  |
| **NRMS**         | normalized root-mean square error to mean observation   |
| **MEF**          | model efficiency, also called Nash-Sutcliffe efficiency |
