## How to use
To start the toaster_visualizer ros node, run the following command on terminal -

```shell
> rosrun toaster_visualizer
```

To visualize you need to launch rviz as well:

```shell
> rosrun rviz rviz
```

## Description
To understand the situation and visualize the internal processes, a visualization module is rendering the names and 3d models at the position of the entities and the areas with their names.
This visualization simplifies the debugging process and allows a faster setup of the framework parameters. This module is designed to create a simple 3d representation of toaster's physical elements in RVIZ.

## Implementation details
 explains the implementation of this module. To use rviz with TOASTER, follow the configuration instructions at \url{https://github.com/Greg8978/toaster/blob/master/toaster_visualizer/doc/toaster_visualizer_doc.pdf}.

## Inputs
It uses the position of the entities published by the data gathering component and the areas published by the area manager component Toaster\_visualizer use informations taken form toaster\_msgs published on specifics ros topics to create markerArray.
toaster\_msgs concerned: AreaList, ObjectList, HumanList
topics concerned: /area\_manager/areaList, /pdg/objList, /pdg/humanList