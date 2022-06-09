# Data Types
  * Variables with **_im** suffix are numpy array
  * Variables with **_img** suffix are `PIL.Image` objects (for `ZoomCanvas`)
  ## Classes
  ### Coords

  Coordinate object with handy helper functions

  `Coords(coords as ndarray)` Constructor, where coords is a numpy array storing a 2D coordinate list (Nx2, N=Number of Coordinates)

  `Coords.normalize()` Normalize the coordinate using the distance of the closest points as unit length

  `Coords.get_dim()` Return dimension along X and Y directions

  `Coords.get_pt_dist(pt as ndarray)` Return a distance list for a given point **pt**

  `Coords.get_centroid()` Return centroid coordinate of the coordinate list

  `Coords.shift_coords(shift as ndarray)` Shift all coordinates

  `Coords.get_neighbors(pt, coords, max_ratio)` Return the coordinates of the closest points for given pt and search radius

  `Coords.scale_coords(scale as ndarray)` Scale all coordinates, and the scale factor along both directions can be different.

  `Coords.restore_coords()` Restore the original coordinate list

  ### Grid

  Grid object that converts a coords into an ordered (indexed) one

  `Grid(coords, grid_dim)` Constructor, where the **grid_dim** defines the shape (row and column number) of the grid

  `Grid.sort(self, dist_angle, max_ratio)` Sort the coordinate so that it can be ordered

  `Grid.get_center_dim()` Return the grid pitch in both directions at the grid center

  `Grid.center_grid(std_grid as Grid)` Shift the grid so that it has the same center coordinate as **std_grid**

  `Grid.get_center_pt()` Return center coordinate of the grid    

# Frames
  ## NetsFrame.py  
  ![image](https://user-images.githubusercontent.com/15643572/172108409-71af21e4-ce72-46e6-bcd1-5ea5309ed817.png)
  **NetsFrame** serves as a template for implementing GUI of common image analysis process. It consists of image input and result output widgets.

  **Usage Notes:**

  * `NetsFrame.raw_im`: image for processing and analysis
  * `NetsFrame.preview_im`: image for preview in **ZoomCanvas** widget, RGB format with 8 bit depth
  * `NetsFrame.Controller` provides the interlink between widgets and analyzer objects, so it should be initialized in the during the initialization.
  * Example of widget initialization:
   ```
   # NetsFrame Controller Initialization
   self.controller = Controller(self.msg_box, self.preset_file_load, self.img_file_load, self.output_path, self.preview_canvas)
    
   # ParameterTab Initialization
   linked_tabs = {'grid_extract_paras':self.grid_extract_settings, 'grid_sort_paras':self.grid_sort_settings}
   self.preset_file_load.init_linked_tabs(linked_tabs)
   self.preset_file_load.preset_path.set(PRESET_PATH)
   self.preset_file_load.load_preset()
    
   # Put initialized controller object into widget for the interlink between widgets
   self.preset_file_load.set_controller(self.controller)
   ```
  
# Widgets
  ## ParameterTab.py
  
  ![image](https://user-images.githubusercontent.com/15643572/172582399-8eef8f0a-2c40-4f99-9482-e80db04dddda.png)

  A table for parameter collection and entry

  **Usage Notes:**
  * For each table, the default values and data validations of the parameters are defined in by a dictionary with format like this:
  ```
  {'Parameter 1': {'value':'10x10', 'type':'value', 'regex':"r'^\\d+x\\d+$'", 'parser':"(int(val.split('x')[0]), int(val.split('x')[1]))", 'options':None},
   'Parameter 2': {'value':'5.5x5.5', 'type':'value', 'regex':"r'^\\d+.\\d+x\\d+.\\d+$'", 'parser':"(float(val.split('x')[0]), float(val.split('x')[1]))", 'options':None},
   'Parameter 3': {'value':'cv2.FILLED', 'type':'list', 'regex':"r'^cv2?[.]'", 'parser':'eval(val)', 'options':('cv2.FILLED', 'cv2.LINE_4', 'cv2.LINE_8', 'cv2.LINE_AA')},
   'Parameter 4': {'value':'e', 'type':'list', 'regex':None, 'parser':None, 'options':('e', 'f', 'g')},
   'Parameter 5': {'value':0.001, 'type':'value','regex':"r'^[-]*\d+[.]\d+$'", 'parser':'float(val)', 'options':None},
   'Parameter 6': {'value':1, 'type':'value','regex':"r'^[1-9]\d*$'", 'parser':'int(val)', 'options':None},
   'Parameter 7': {'value':-1, 'type':'value','regex':"r'^[-]*[1-9]\d*$'", 'parser':'int(val)', 'options':None}}
  ```

  * In most use cases in the project, the dictionary is stored as JSON with format looks like this:

  ```
  {
    "pupil_mesh_paras": {
        "Blur Kernel Size": {
            "value": 1,
            "type": "value",
            "regex":"r'^(0$|[1-9]\\d*$)'",
            "parser":"int(val)",
            "options": null
        },
        "Threshold Value": {
            "value": 0.0,
            "type": "value",
            "regex":"r'^([-]?(0|[1-9]\\d*)[.]\\d+)$'",
            "parser":"float(val)",
            "options": null
        },
        "Max Threshold Value": {
            "value": 65535.0,
            "type": "value",
            "regex":"r'^([-]?(0|[1-9]\\d*)[.]\\d+)$'",
            "parser":"float(val)",
            "options": null
        },
        "Contour Approx Epsilon": {
            "value": 0.0015,
            "type": "value",
            "regex":"r'^((0|[1-9]\\d*)[.]\\d+)$'",
            "parser":"float(val)",
            "options": null
        }
  }
  ```
  ## ChartParaTree.py
  
  ![image](https://user-images.githubusercontent.com/15643572/172126320-cf2f74c8-027d-44bd-9e52-15ecb3bcd92a.png)

  Customized tree view widget for parameter and output handling in test pattern generator component.

  **Usage Notes:**
  * The content and data validation are defined by the same JSON file format as **ParameterTab**

  ## ZoomCanvas.py

  A slightly modified version of [zoom_advanced2](https://github.com/foobar167/junkyard/blob/master/zoom_advanced2.py) (with auto-center)  

  ## ImgFileLoad.py

  A simple image file loader widget

  **Usage Notes:**
  * The instructions that execute after the image loading can be defined by `load_func` parameter.
  * Accepted image file formats: **png**, **jpg**, **bmp**
  * The image will be loaded using open CV's `imread` function with loading option of `cv2.IMREAD_UNCHANGED`

  ## MsgBox.py
  ![image](https://user-images.githubusercontent.com/15643572/172581504-f728b4ac-3b45-4bc5-9e23-fc53058abbe9.png)

  Text output widget
  
  ## PathBrowse.py
  
  ![image](https://user-images.githubusercontent.com/15643572/172746592-c6b64a2d-9251-4983-bbdf-002bf352173f.png)

  Path selection widget

  ## PresetFileLoad.py  
  
  ![image](https://user-images.githubusercontent.com/15643572/172746714-b583a652-9cec-4bf2-9478-e15440f991b8.png)
  
  The widget that can read the preset file and load it into the linked **ParameterTab** and **ChartParaTree** widgets.

  **Usage Notes:**
  * The widget needs initialization by linking the tabs: 
  ```
   # ParameterTab Initialization
   linked_tabs = {'grid_extract_paras':self.grid_extract_settings, 'grid_sort_paras':self.grid_sort_settings}
   self.preset_file_load.init_linked_tabs(linked_tabs)
   self.preset_file_load.preset_path.set(PRESET_PATH)
   self.preset_file_load.load_preset()
  ```

  ## ToggleBtn.py  

  A customized button widget servers as a toggle-able switch.

  ## MeshPreviewBox.py
  
  ![image](https://user-images.githubusercontent.com/15643572/172569305-76211e1e-811a-4c24-9341-1ad1c7249f2b.png)

  A viewer for the visualization of 2D numpy mesh, the preview image is formatted as RGB 8 bit

  ## MeshProcessBox.py  
  
  ![image](https://user-images.githubusercontent.com/15643572/172575904-b82a9e87-4f52-4138-80cc-1f95721bbb56.png)

  A widget for finding mesh value contour
    

# Analyzer & Test Pattern Generator
  ## NED_Chart.py

  Test pattern generators
  
  ### Pattern Generation Functions

  * `gen_reticle(chart_res, color, cross_size, marker_size, thickness)` 

Generates reticle for camera / display alignment
  * `gen_circle_grid(chart_res, grid_dim, marker_size, padding)` 

Generates circle grid for distortion analysis / correction
  * `gen_grille(chart_res, width, orient)` 

Generates grille contrast pattern for image quality evaluation
  * `gen_checkerboard(chart_res, grid_dim, begin_with, padding)` 

Generates checkerboard pattern for contrast / distortion analysis
  * `gen_se_MTF(chart_res, grid_dim, edge_angle, pattern_size, padding, line_type)` 

Generate slanted edge MTF pattern for MTF analysis

  **Usage Notes**
  * All pattern generation functions use numpy array as output data type  

  ## NED_Analyzer.py

  Image analysis library

  ### Image Analysis Objects

  * **Distortion_Eval** Distortion analysis with standard grid generator function
  * **Grille_Eval** Grille analysis
  * **SMTF_Eval** Slanted edge MTF analysis
  * **Draper_Eval** Eyebox evaluation using Draper's method
