# Alpha Clouds Renderer

![clouds_example](https://github.com/pettersilie/my_blender_helpers/blob/docu/docu_images/clouds_example.png?raw=true)

## Introduction

Normally clouds are generated with volumes, but volumes are pretty expensive to render concerning GPU/CPU. It is really cheaper to use images. Lots of images. See example above.
The Cloud Renderer Part of my helpers does generate transparent cloud images which can be used later by the Cloud Inserter part. I used this function to animate a camera fly through clouds. 

## What it does
The Cloud Renderer Scriptings are generating Metaballs randomly and then converting them to volume. The result can be rendered and saved somewhere on your hard drive. 
![metaballs](https://github.com/pettersilie/my_blender_helpers/blob/docu/docu_images/metaballs.jpg?raw=true)

will be rendered to:

![render_example](https://github.com/pettersilie/my_blender_helpers/blob/docu/docu_images/render_example.jpg?raw=true)

Before rendering the blend file will be set up. This means that all objects, materials, cameras, lights are deleted and a new camera is positioned. Also resolution and transparency is configured.



## Parameters


![Alphaclouds-Renderer-Panel](https://github.com/pettersilie/my_blender_helpers/blob/docu/docu_images/alpha_clouds_renderer_panel.jpg?raw=true)

Most parameters are used to influence the randomness while generating the clouds. The following parameters are available:

| Parameter | Description |
| --------- | ----------- |
| Camera Distance From / Camera Distance To | These two parameters do influence the camera distance to the generated cloud by random between the values. Unit is meters. |
| Metaballs X/Y/Z From/To | These field do specify in which 3D-Area the metaballs are placed randomly. Unit is meters |
| Metaballs Scale From/To | Define a scale range for random generator. |
| Metaballs Amount From/To | Low and high value of the amount of metaballs generated. This influences the density of the cloud. |
| Sun Power From/To | Every cloud gets a sunlight placed inside to make the cloud darker or lighter. Low and high value for the randomizer of the sun power. |
| ResolutionX/Y | Size of the image to be randered. No randomness here!|
| Amount of Clouds | How many clouds will be rendered to files? |
| "Render?" Toggle | True: Render the file to Output-Directory, False: Just generate the cloud without rendering. If false, you should set the amount of clouds to one |
| Output | The directory where all rendered clouds are saved in. | 
| Render Button | Starts the process of generating and rendering the clouds. Watch out, if you do generate clouds multiple times, files will be overwritten! | 



