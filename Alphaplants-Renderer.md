## Introduction

Thie Alphaplants renderer makes use of the included plugin "Sapling Tree Gen" by Andrew Hale. It takes passes the properties which are important for me to the plugin, generates the tree, sets up the camera and the blendfile e.g. resolution or transparency.

![](https://github.com/pettersilie/my_blender_helpers/blob/docu/docu_images/example_tree.jpg?raw=true)

## What it does
As mentioned above there are only a few properties used for the Sapling Tree Gen plugin in order to fit my needs.

Relevant for me are the amount of leaves, levels, scaling, root height, how far the leaves are hanging down and the random seed. "Sapling tree gen" is a powerful tool for generating plants/trees, but all named properties are fine for me.

![](https://github.com/pettersilie/my_blender_helpers/blob/docu/docu_images/example_tree_explained.jpg?raw=true)

## Parameters

![](https://github.com/pettersilie/my_blender_helpers/blob/docu/docu_images/alphaplants_renderer_properties.jpg?raw=true)

The following parameters are available:

| Parameter | Description |
| --------- | ----------- |
| RenderDir | Depending on the amount of images to be created, all images will be written to this folder. |
| LeavesDir | In order to create the leaves material I do use images with alpha leaves. This is the folder where all you alpha leaves do reside to be used as leaves texture. |
| Resolution X / Resolution Y | The size of the image to be rendered. |
| Random Seed From/To | Low and high value of the random seed passed to Sapling Tree Gen. |
| Random Leaves From/To | Low and high value for generating an amount of leaves randomly. |
| Random Levels From/To | Low and high random value for defining how often a branch splits up. |
| Trunk Height From/To | Low and high random value for defining how low the leaves will be hanging. 0 means very low, 1 means very high. |
| Scale From/To | Low and high random value for scaling a generated tree. |
| Trunk Ext From/To | Low and high value for extending the trunk (see image above). | 
| Amount of plants | How many images do you want to be generated. | 
| Rander Toggle | No: just generate a tree using given parameters, Yes: generate images and save them to RenderDir. | 
| Render Button | Start generating! | 
