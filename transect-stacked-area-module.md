
The transect stacked area plotting module is a variant of the transect plotting module, and able to perform comparison of model predicted water quality components to the total observed concentration along a transect, such as comparing the modelled biomass of phytoplankton groups to the observed total chlorophyll-a concentrations.

## Summary of transect stacked area module configuration

| **Field name**      | **Description**                                 | **Options**                                                       | **Comments**                                                                                       |
| ------------------- | ----------------------------------------------- | ----------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| **thevars**         | variable names of components                    |                                                                   | refer to the setting in master.varname                                                             |
| **thelabels**       | labels of variables of components               |                                                                   | refer to the setting in master.varname                                                             |
| **thevars_conv**    | conversion factor of components                 |                                                                   | for example, 12/50 to convert phytoplankton biomass of mmol C/m2 to ug/L                           |
| **isHTML**          | option to add all plots into one HTML page      | 1: add to HTML; 0: no HTML                                        | 0 by default                                                                                       |
| **polygon_file**    | define the line GIS file for transect           |                                                                   |                                                                                                    |
| **outputdirectory** | define directory to save plots                  |                                                                   |                                                                                                    |
| **htmloutput**      | define directory to save HTML files             |                                                                   |                                                                                                    |
| **istitled**        | option to add title                             | 1: add; 0: not add                                                | 1 by default                                                                                       |
| **isylabel**        | option to add y label                           | 1: add; 0: not add                                                | 1 by default                                                                                       |
| **islegend**        | option to add legend                            | 1: add; 0: not add                                                | 1 by default                                                                                       |
| **isYlim**          | option to define Y axis limits                  | 1: add; 0: not add                                                | 0 by default                                                                                       |
| **isGridon**        | option to add grid on                           | 1: add; 0: not add                                                | 1 by default                                                                                       |
| **isSurf**          | option to choose surface or bottom layer        | 1: surface layer; 0: bottom layer                                 | 1 by default                                                                                       |
| **isSpherical**     | option to define the coordinate type            | 1: spherical; 0: Euler                                            | 0 by default                                                                                       |
| **add_obs-num**     | option to add number of observations            | 1: add; 0: not add                                                | 0 by default                                                                                       |
| **boxlegend**       | define field data box plot legend location      |                                                                   | 'southeast' by default                                                                             |
| **rangelegend**     | define model result legend location             |                                                                   | 'northwest' by default                                                                             |
| **dimensions**      | define figure dimensions in centimeters         | [20 10] by default                                                |                                                                                                    |
| **pdates.value**    | time period for transect plots                  |                                                                   | can define multiple periods                                                                        |
| **binfielddata**    | option to include nearby field data             | 1: include; 0: not include                                        | 1 by default                                                                                       |
| **binradius**       | define the radius of bins for field data search | number with unit of km                                            | 0.5 by default                                                                                     |
| **linedist**        | distance from model polyline to be considered   | number with unit of m                                             | 500 by default                                                                                     |
| **xlim**            | define limits in X axis                         |                                                                   |                                                                                                    |
| **xticks**          | define ticks in X axis                          |                                                                   |                                                                                                    |
| **xlabel**          | define label on X axis                          |                                                                   |                                                                                                    |
| **cAxis.value**     | define limits of Y axis                         | empty [] by default, matlab will automatically adjust the y limit |                                                                                                    |
| **filetype**        | define figure file type                         | 'png' or 'eps'                                                    | 'png' to save figures to PNG format only; 'eps' to save figures in both EPS and 300dpi JPG formats |


## Configuration Example

```matlab
transectSA.thevars = {...
    'WQ_PHY_GRN';...
    'WQ_PHY_DINO';...
    'WQ_PHY_DIATOM';...
    'WQ_PHY_CRYPT';...
    };
transectSA.thelabels = {...
    'Green Algae';...
    'Dino';...
    'Diatom';...
    'Crypt';...
    };
transectSA.thevars_conv = [50 50 50 50]/12;

transectSA.varname = {...
    'WQ_DIAG_PHY_TCHLA','TChla (\mug/L)';...
    };
%transectSA.add_human = 1;

transectSA.polygon_file = 'E:\database\AED-MARVl-v0.2\Examples\Cockburn\GIS\Curtain_polyline_100m_QC.shp';
% Add field data to figure
transectSA.plotvalidation = 1; % 1 or 0
transectSA.pred_lims = [0.05,0.25,0.5,0.75,0.95];

transectSA.isRange = 1;
transectSA.istitled = 1;
transectSA.isylabel = 1;
transectSA.islegend = 0;
transectSA.isYlim = 1;
transectSA.isHTML = 1;
transectSA.isSurf = 1; %plot surface (1) or bottom (0)
transectSA.isSpherical = 0;
transectSA.use_matfiles = 0;
transectSA.add_obs_num = 1;
%config.boxon = 1;

% ___
transectSA.outputdirectory = 'plotting/transectSA/RAW/';
transectSA.htmloutput = 'plotting/transectSA/HTML/';

% plotting configuration
transectSA.dimc = [0.9 0.9 0.9]; % dimmest (lightest) color
transectSA.boxlegend = 'southeast';
transectSA.rangelegend = 'northwest';
transectSA.dimensions = [20 10]; % Width & Height in cm

i=1;
transectSA.pdates(1).value = [datenum(2021,06,16) datenum(2021,07,01)];i=i+1;
transectSA.pdates(2).value = [datenum(2021,07,01) datenum(2021,07,15)];i=i+1;
transectSA.pdates(3).value = [datenum(2021,07,16) datenum(2021,08,01)];i=i+1;

transectSA.binfielddata = 1;
% radius distance to include field data. Used to bin data where number of
% sites is higher, but the frequency of sampling is low. The specified
% value will also make where on the line each polygon will be created. So
% if radius == 5, then there will be a search polygon found at r*2, so 0km, 10km, 20km etc. In windy rivers these polygons may overlap.
transectSA.binradius = 0.5;% in km;


%distance from model polyline to be consided.
%Field data further than specified distance won't be included.
%Even if found with search radius. This is to attempt to exclude data
%sampled outside of the domain.
transectSA.linedist = 1500;%  in m

transectSA.xlim = [0 45];% xlim in KM
transectSA.xticks = [0:5:45];
transectSA.xlabel = 'Distance from Southern CS (km)';

% ylim
transectSA.cAxis(1).value = [0 20];

```

## Example outputs
Example output of transect stacked area plot for phytoplankton biomass in the Coorong from 07/2017 to 01/2022.

![Example](https://github.com/AquaticEcoDynamics/aed-marvl/blob/main/docs/materials/transectSA-example.png)

