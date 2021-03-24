**Windows vs. Mac:** _Controls below assume a Windows keyboard with `Alt` and `Ctrl` keys. On a Mac, `Option` should be substituted for `Alt`, and `Command` for `Ctrl`._ 

## Overview

The Segmentor interface contains three primary views: the **3D view**, **2D slice view**, and **Region table**. Mouse-based interactions with the 3D and 2D slice views depend upon the current **mode**, which can be selected from the **mode toolbar** above the 2D slice view. The **mode labels** in the 3D and 2D slice views indicate the current mode. Additional actions can be applied to the **current region** being edited via the **action toolbar** to the right of the mode toolbar. Various visualization settings can be controlled using the **view toolbar** to the right of the 2D slice view. These interface components are highlighted in the image below.

![interface](https://user-images.githubusercontent.com/289957/112371834-7253dd00-8cb5-11eb-8ff6-f6d021dcdfb8.png)

## Current region

Independent of the mode, the user can `middle-click` or `Ctrl + left-click` any region to select it as the **current region** for editing.

## Modes

The two primary modes are **navigation** mode and **edit** mode. In addition to using the mode toolbar, users can switch between these two modes using the `space bar`. Interactions and keyboard shortcuts for all modes are described in more detail below.

#### <img src="https://user-images.githubusercontent.com/289957/112348213-fef2a100-8c9d-11eb-98aa-37e868e0a8cf.png" width="20"> Navigation `(space bar)`
* Translate: `middle-click and drag`
* Zoom: `right-click and drag`
* Rotate: `left-click and drag`
* Rotate around view up vector: `Alt + left-click and drag`
* Rotate around view right vector: `Ctrl + left-click and drag`

#### <img src="https://user-images.githubusercontent.com/289957/112349510-2a29c000-8c9f-11eb-964b-2a867b77eb7e.png" width="20"> Edit `(space bar)`
* Paint (with current label): `left-click` or `left-click and drag`
* Overwrite (enables painting over other labels): `Alt + left-click` or `left-click and drag`
* Erase (voxels with current label) : `right-click` or `right-click and drag`

Brush size can be adjusted by pressing `Ctrl + left arrow key` or `Ctrl + right arrow key`, or via the **Settings** menu.

#### <img src="https://user-images.githubusercontent.com/289957/112349575-3a419f80-8c9f-11eb-909c-0e3acfdcedee.png" width="20"> Add `(a)`
* Add region: `left-click` in empty voxel (2D slice view only)

#### <img src="https://user-images.githubusercontent.com/289957/112349607-40d01700-8c9f-11eb-813a-e9a5299510ef.png" width="20"> Merge `(m)`
* Merge with current region: `Left-click` any region

#### <img src="https://user-images.githubusercontent.com/289957/112349643-49c0e880-8c9f-11eb-9774-0c6e8e7a8f84.png" width="20"> Grow/shrink `(g)`
* Grow current region: `left-click` outside current region (2D slice view only)
* Shrink current region: `left-click` inside current region (2D slice view only)

Growing and shrinking is based on the voxel intensity of the current cursor position.

#### <img src="https://user-images.githubusercontent.com/289957/112349707-55141400-8c9f-11eb-85bb-68b2cce8d893.png" width="20"> Visibility `(v)`
* Toggle region visibility: `left-click` any region

## Actions

Actions are editing operations applied to the current region.

#### <img src="https://user-images.githubusercontent.com/289957/112349781-678e4d80-8c9f-11eb-8664-b021000b9a95.png" width="20"> Fill `(l)`
Fill any holes in the region, applied to current z-slice only.

#### <img src="https://user-images.githubusercontent.com/289957/112349810-6d842e80-8c9f-11eb-8cd8-31ae0aa3f052.png" width="20"> Update `(u)`
Update region by creating new regions for any unconnected components (e.g. the result of manual splitting).

#### <img src="https://user-images.githubusercontent.com/289957/112349839-72e17900-8c9f-11eb-9b65-dd19bc1ddb9b.png" width="20"> Clean `(0)`
Clean region by removing any unconnected components and filling any holes in 3D.

#### <img src="https://user-images.githubusercontent.com/289957/112349874-7b39b400-8c9f-11eb-8463-5e33c39e6152.png" width="20"> Split `(/)`
Automatically split region into two parts. 

#### <img src="https://user-images.githubusercontent.com/289957/112349900-812f9500-8c9f-11eb-9b8b-cc2c2d6fe1f0.png" width="20"> Done `(d)`
Toggle 'done' status for region.

## View settings

### 2D

#### <img src="https://user-images.githubusercontent.com/289957/112350018-9e646380-8c9f-11eb-8eed-734dfc2aa6db.png" width="20"> Voxel overlay `(q)`
Toggle voxel overlay visualization in 2D slice view. Overlay opacity can be adjusted by pressing the `left arrow key` and `right arrow key`, or via the **Settings** menu.

#### <img src="https://user-images.githubusercontent.com/289957/112350050-a2908100-8c9f-11eb-8cf7-90d9f88e5b6c.png" width="20"> Outlines `(e)`
Toggle region outline visualization in 2D slice view.

#### <img src="https://user-images.githubusercontent.com/289957/112350124-a7553500-8c9f-11eb-9d8e-44820a2de85c.png" width="20"> Rescale full `(=)`
Adjust window/level settings to full range of current z-slice intensities.

#### <img src="https://user-images.githubusercontent.com/289957/112350195-aae8bc00-8c9f-11eb-8ae5-8dc1a918f0c5.png" width="20"> Rescale partial `(-)`
Adjust window/level settings to condensed range of current z-slice intensities, producing a higher contrast image.

#### <img src="https://user-images.githubusercontent.com/289957/112366315-09696680-8caf-11eb-8017-3852ba629a3d.png" width="20"> Auto rescale `([)`
Toggle automatically adjusting window/level settings (full or partial, whichever was most recently selected) to current z-slice intensities when z changes.

### 3D

#### <img src="https://user-images.githubusercontent.com/289957/112366335-138b6500-8caf-11eb-9f52-4590a0f102f6.png" width="20"> Smooth normals `(n)`
Toggle smooth normals in 3D view.

#### <img src="https://user-images.githubusercontent.com/289957/112366344-171eec00-8caf-11eb-8368-7ccfc8a0efab.png" width="20"> Smooth surface `(s)`
Toggle smooth surfaces in 3D view.

#### <img src="https://user-images.githubusercontent.com/289957/112366363-1dad6380-8caf-11eb-909f-b5f8b520ab15.png" width="20"> Show plane `(o)`
Toggle display of current slice plane representation in 3D view.

### Filter

#### <img src="https://user-images.githubusercontent.com/289957/112366397-24d47180-8caf-11eb-8bb4-9e5c9626d60d.png" width="20"> Filter regions `(b)`
Toggle filtering regions based on their **visibility**.

### Visibility

#### <img src="https://user-images.githubusercontent.com/289957/112366576-577e6a00-8caf-11eb-95ae-b5344ee104eb.png" width="20"> Clear visibility `(c)`
Turn off visibility for all regions (current region will still be shown).

#### <img src="https://user-images.githubusercontent.com/289957/112366598-5cdbb480-8caf-11eb-975c-038ac56c1553.png" width="20"> Show plane regions `(p)`
Turn on visibility for all regions that intersect the current slice plane.

#### <img src="https://user-images.githubusercontent.com/289957/112366603-606f3b80-8caf-11eb-99cc-8debdcbcd855.png" width="20"> Show neighbors `(k)`
Turn on visibility for all regions close to the current region.

### View

#### X Show x-slice `(x)`
Show the x-slice (yz plane) at the current position. Press in succession to 'flip' view.

#### Y Show y-slice `(y)`
Show the y-slice (xz plane) at the current position. Press in succession to 'flip' view.

#### Z Show z-slice `(z)`
Show the z-slice (xy plane) at the current position. Press in succession to 'flip' view.

#### <img src="https://user-images.githubusercontent.com/289957/112366625-6a913a00-8caf-11eb-9f10-3c1d10ea6df3.png" width="20"> Reset view (i)
Adjust zoom such that the full volume/slice is visible.

## Other controls

* Move clipping plane: `Ctrl + right-click and drag` or `up arrow` and `down arrow`
* Zoom to point: `f`
* Undo: `Ctrl + z`
* Redo: `Ctrl + y`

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