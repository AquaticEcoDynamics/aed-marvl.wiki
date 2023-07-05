
The curtain plotting module can also be configured to plot curtain views in pictures or movies of selected water quality variables along a defined polyline. The module also has options to add current vectors on the map.

## Summary of curtain module configuration

| **Field name**       | **Description**                           | **Options**                                                                          | **Comments**                           |
| -------------------- | ----------------------------------------- | ------------------------------------------------------------------------------------ | -------------------------------------- |
| **start_plot_ID**    | select which variable to start plotting   |                                                                                      | refer to the setting in master.varname |
| **end_plot_ID**      | select which variable to finish plotting  |                                                                                      | refer to the setting in master.varname |
| **meshtype**         | choose from ‘patch’ or ‘meshgrid’         | **‘patch’**: use original TFV mesh; <br />**‘meshgrid’**: interpolate TFV outputs into mesh grid; |                                        |
| **add_quiver**       | Option to include current vectors         | 1: include; 0: not include                                                           |                                        |
| **add_coastline**    | Option to include coastal line onto map   | 1: include; 0: not include                                                           |                                        |
| **polyline**         | File path of the polyline                 |                                                                                      |                                        |
| **Quality**          | define movie quality                      |                                                                                      | 100 by default                         |
| **FrameRate**        | define movie frame rate                   |                                                                                      | 6 by default                           |
| **resolution**       | define movie/figure resolution            |                                                                                      | [1024,768] by default                  |
| **colormap**         | define color map type                     | check matlab help for colormap options                                               |                                        |
| **save_image**       | option to save frames to images           | 1: save; 0: not save;                                                                |                                        |
| **datearray**        | define time period for move               |                                                                                      |                                        |
| **dateformat**       | define date format in movie               |                                                                                      |                                        |
| **plot_interval**    | define interval to plot                   |                                                                                      | refer to model output intervals        |
| **outputdirectory**  | define directory to save plots            |                                                                                      |                                        |
| **htmloutput**       | define directory to save HTML files       |                                                                                      |                                        |
| **clip_depth**       | define minimum depth to remove NaN values |                                                                                      | 0.05 by default                        |
| **istitled**         | option to add title                       | 1: add; 0: not add                                                                   | 1 by default                           |
| **isColorbar**       | option to add colorbar                    | 1: add; 0: not add                                                                   | 1 by default                           |
| **xlim**             | define limits in X axis                   |                                                                                      |                                        |
| **xticks**           | define ticks in X axis                    |                                                                                      |                                        |
| **xlabel**           | define label on X axis                    |                                                                                      |                                        |
| **isylabel**         | option to add y label                     | 1: add; 0: not add                                                                   | 1 by default                           |
| **islegend**         | option to add legend                      | 1: add; 0: not add                                                                   | 1 by default                           |
| **isYlim**           | option to define Y axis limits            | 1: add; 0: not add                                                                   | 0 by default                           |
| **isGridon**         | option to add grid on                     | 1: add; 0: not add                                                                   | 1 by default                           |
| **dimensions**       | define figure dimensions in centimeters   | [20 10] by default                                                                   |                                        |
| **cAxis.value**      | define limits of Y axis                   | empty [] by default, matlab will automatically adjust the y limit                    |                                        |
| **colorbarposition** | define position of color bar              |                                                                                      |                                        |



## Configuration Example

```matlab
curtain.start_plot_ID = 1;
curtain.end_plot_ID = 1;
curtain.polyline = 'W:/Jayden/plotting/Curtain_polyline_100m_QC.shp';
curtain.meshstype = 'meshgrid'; % choose 'patch' or 'meshgrid'
curtain.add_quiver = 1;  % 1/0: add/no current vector, work only for 'meshgrid' option

curtain.plottype = 'movie'; % choose 'movie' or 'figure';

if strcmpi(curtain.plottype,'movie')
    curtain.FileFormat='mp4'; % choose 'mp4' or 'avi'
    curtain.Quality   =100;   % movie quality
    curtain.FrameRate =6;     % frame rate
    curtain.resolution = [1024,768]; % frame rosolution
    curtain.colormap = 'jet'; % colormap options, see Matlab manual
    curtain.save_images = 1;  % option to save slide images
    curtain.datearray = [datenum(2021,07,01) datenum(2021,07,21)];
    curtain.dateformat = 'mm/yyyy';
    curtain.plot_interval = 6;
elseif strcmpi(curtain.plottype,'figure')
    curtain.datearray = [datenum(2021,07,01) datenum(2021,07,21)];
    curtain.resolution = [1024,768]; % frame rosolution
    curtain.colormap = 'jet'; % colormap options, see Matlab manual
else
    msg=['Error: type of ',curtain.plottype,' is not recognized'];
    error(msg);
end

curtain.outputdirectory = 'plotting/curtain/';

curtain.clip_depth = 0.05; % remove the shallow NaN cells

curtain.dimc = [0.9 0.9 0.9]; % dimmest (lightest) color
curtain.istitled = 1;
curtain.isColorbar = 1;
curtain.xlim = [0 45];% xlim in KM
curtain.xticks = [0:5:45];
curtain.xlabel = 'Distance from CS South (km)';
curtain.isAxison = 1;
curtain.dimensions = [20 10]; % Width & Height in cm
curtain.colorbarposition = [0.92 0.25 0.01 0.45];
curtain.cAxis(1).value = [28 35];

```

## Example outputs
Example curtain plot output for dissolved oxygen along a polyline of Cockburn Sound.

![Example](https://github.com/AquaticEcoDynamics/aed-marvl/blob/main/docs/materials/curtain-example.png)

