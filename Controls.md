**Windows vs. Mac:** _Controls below assume a Windows keyboard with `Alt` and `Ctrl` keys. On a Mac, `Option` should be substituted for `Alt`, and `Command` for `Ctrl`._ 

## Overview

The Segmentor interface contains three primary views: the _3D view_, _2D slice view_, and _Region table_. Mouse-based interactions with the 3D and 2D slice views depend upon the current _mode_, which can be selected from the _mode toolbar_ above the 2D slice view. The _mode labels_ in the 3D and 2D slice views indicate the current mode. Additional actions can be applied to the _current region_ being edited via the _action toolbar_ to the right of the mode toolbar. Various visualization settings can be controlled using the _view toolbar_ to the right of the 2D slice view. Keyboard shortcut commands are also available for many controls. These interface components are highlighted in the image below.

![interface](https://user-images.githubusercontent.com/289957/112334462-d19ff600-8c91-11eb-80bc-f3ab3aa2f584.png)

## Modes:



![navigation icon](https://user-images.githubusercontent.com/289957/112348213-fef2a100-8c9d-11eb-98aa-37e868e0a8cf.png) Switch between **Navigation** and **Edit** modes by pressing the space bar, or with the `Mode` (N or E) GUI control.

<img src="https://user-images.githubusercontent.com/289957/112348213-fef2a100-8c9d-11eb-98aa-37e868e0a8cf.png" width="30">

### Navigation mode:

* Translate: `Middle-click and drag`
* Zoom: `Right-click and drag`
* Rotate: `Left-click and drag`
* Rotate around view up vector: `Alt + left-click and drag`
* Rotate around view right vector: `Ctrl + left-click and drag`

### Edit mode:

* Paint (with current label): `Left-click or left-click and drag`
* Overwrite (enables painting over other labels): `Alt + left-click or left-click and drag`
* Erase (voxels with current label) : `Right-click or right-click and drag`

### Both modes:

#### General 

* Select current label: `Middle-click or Ctrl + left-click` on segmentation region
* Move clipping plane: `Ctrl + right-click and drag` or `up arrow` and `down arrow`
* Zoom to point: `f`
* Undo: `Ctrl + z`
* Redo: `Ctrl + y`
* Show x/y/z slice: `x`/`y`/`z`
****
* Add new region: `a`
* Update current region (applies new labels if a region has been manually split): `u`
* Merge with current region (applied to region under the cursor): `m`
* Split current region: `2-9` (for number of split regions)
* Region grow or shrink (based on voxel intensity of current cursor position): `g` (2D slice view only)
****
* Toggle region visiblity filtering: `b`
* Reset visibility: `c`
* Set visibility to current plane: `p`
* Set visibility to current region neighbors: `k`
****
* Adjust brush radius: `Ctrl + right arrow` or `Ctrl + left arrow`
****
* Mark region under cursor as 'done': `d`

#### 2D Visualization:

* Window/level: `Shift + left-click and drag` (2D slice view only)
* Set window/level to full intensity range of current slice: `=`
* Set window/level to partial intensity range of current slice (higher contrast): `-`
****
* Toggle voxel overlay: `q`
* Toggle region outline: `e`
****
* Adjust overlay opacity: `right arrow` or `left arrow`

#### 3D Visualization

* Toggle surface smoothing: `s`
* Toggle surface normals: `n`
* Toggle slice plane visualization: `o`
****
* Adjust region opacity: `Shift + right arrow` or `Shift + left arrow`
****
* Toggle 2D/3D view: `t`
* Show 2D and 3D view: `r`

## Region Table:

* Mouse-over cells in the *Id*, *Color*, or *Size* columns to highlight that region in the 3D view
* Click cells in the *Id* column to select and fly to that region
* Click cells in the *Color* column to select the color for that region
* Regions edited by the user are indicated in the *Refining* column
* Click the check box in the *Done* column to indicate regions for which editing is complete, which will render them as grey in the 3D and 2D slice views
* Click the button in the *Remove* column to remove that region