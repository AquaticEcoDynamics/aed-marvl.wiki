The configuration of the master module includes choosing the MARVL modules (by commenting/uncommenting out options), model state variables, model path, field data path, and general plotting features. A summary of master module configuration is provided in the table below and an example is provided after the table. 

NOTE: user can include multiple model outputs for time series and transect comparisons. 

## Configuration Summary
**Summary of master module configuration**

| **Field name**               | **Description**                                                                       | **Options**                                                                                                                   | **Comments**                                                                                                                                                            |
| ---------------------------- | ------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **modules**                  | select plotting function(s) by commenting/uncommenting out the options                |  'timeseries';...                                                                                                             | time-series plot, with option to add observation and performance matrix                                                                                                 |
|         |           |  'transect';  ...<br />'transect            | transect-view of water quality along a defined longitude                              |
|   |            |'transect_stackedArea'; ... | transect-view of water quality components, such as TN vs [PON+DON+NH4+NO3]            |
|    |                |'transect_exceedance'; ...  | transect-view of water quality against defined guildlines (thresholds)                |
|           |     |'sheet'; ...                | map-view of water quality, with options of 'movie (animation)' and time-averaging     |
|         |  | 'curtain'; ...              | curtian-view of water quality, with options of 'movie (animation)' and time-averaging |
|       |                |'site_profiling'; ...       | profiling of water quality at selected sites                                          |
|     |            | 'sediment_profiling'; ..    | profiling of sediment quality at selected sites (under development)                   |
| **varname**                  | define water quality variables for plotting                                           | column 1 is the AED variable name (see AED manual for names of the variables), column 2 is the user-defined names in the plot | further options available, including 'TNTP' (calculating TN:TP stoichoimetry ratio in time series), 'DINDIP' (DIN:DIP stoichiometry ratio) and 'PONDON' (PON:DON ratio) |
| **ncfile.name**              | define the path and name of model output file for plotting                            |                                                                                                                               | user can define multiple model output to be compared in one figure                                                                                                      |
| **ncfile.legend**            | define legend for model to show in plots                                              |                                                                                                                               | user to assign a legend for each model                                                                                                                                  |
| **ncfile.tag**               | define model type, optional                                                           | ‘TFV' (tuflow) by default, with option 'ROMS' to plot post-processed ROMS output                                              | no tag is required if is using TUFLOW-FV outputs                                                                                                                        |
| **add_fielddata**            | option to add field data on timeseries and transect plot                              | 1: add field data; 0: no field data                                                                                           |                                                                                                                                                                         |
| **fielddata_matfile**        | path of the field data in .mat format                                                 |                                                                                                                               | The field data must be pre-processed according to the AED format for variable names, site descriptions and data organization and saved in .mat format                   |
| **font**                     | font name for the plots                                                               | see font name options in matlab (by entering 'listfonts' in matlab window),'Times New Roman' by default                       |                                                                                                                                                                         |
| **fontsize**                 | Font size in main plot                                                                | 8 by default                                                                                                                  |                                                                                                                                                                         |
| **xlabelsize**               | font size for x axis label                                                            | 9 by default                                                                                                                  |                                                                                                                                                                         |
| **ylabelsize**               | font size for y axis label                                                            | 9 by default                                                                                                                  |                                                                                                                                                                         |
| **titlesize**                | font size for titles                                                                  | 10 by default                                                                                                                 |                                                                                                                                                                         |
| **legendsize**               | font size for legend                                                                  | 6 by default                                                                                                                  |                                                                                                                                                                         |
| **visible**                  | option to show figure while plotting                                                  | on' or 'off'                                                                                                                  |                                                                                                                                                                         |

## Configuration Example
**Example master module configuration:**

 ```
master.modules = {...
       'timeseries';...
       'transect';  ...
    %   'transect_stackedArea'; ...
    %   'transect_exceedance'; ...
    %   'sheet'; ...
    %   'curtain'; ...
    %   'site_profiling'; ...
    %   'sediment_profiling'; ...
    };

% state variable Configuration
%    column 1: AED names;
%    column 2: user-defined names
master.varname = {...
    'SAL','Salinity';...
    'TEMP','Temperature';...
    'WQ_OXY_OXY','DO';...
    'WQ_DIAG_PHY_TCHLA','TCHLA';...
    'WQ_DIAG_TOT_TN','TN';...
    'WQ_DIAG_TOT_TP','TP';...
    'WQ_NIT_AMM','NH_4';...
    'WQ_NIT_NIT','NO_3';...
    'WQ_PHS_FRP','PO_4';...
    'WQ_DIAG_TOT_TSS','TSS';...
    'WQ_DIAG_TOT_TOC','TOC';...
    'WQ_OGM_DOC','DOC';...
    'WQ_DIAG_TOT_TURBIDITY','Turbidity';...
    'DINDIP','DIN/DIP ratio';...
    'PONDON','PON/DON ratio';...
    'TNTP','TN/TP ratio';...
    };
master.add_human = 1; % option to use user-define names, if 0 use AED names

% Models
master.ncfile(1).name = 'W:/CDM2022/eWater2022-scenarios-VH-paper-warmup/output_basecase_005/eWater_basecase_005_all.nc';
master.ncfile(1).legend = 'Basecase';

% field data, stored in standard AED .mat standard format
master.add_fielddata = 1;
master.fielddata_matfile = '.\data\store\archive\cllmm.mat';
master.fielddata = 'cllmm';

% general plotting features
master.font = 'Times New Roman';
master.fontsize   = 8;
master.xlabelsize = 9;
master.ylabelsize = 9;
master.titlesize  = 10;
master.legendsize = 6;
master.visible = 'off'; % on or off
 ```