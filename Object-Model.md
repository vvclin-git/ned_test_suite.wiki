# Naming Conventions
  * Variables with **_im** suffix are numpy array
  * Variables with **_img** suffix are `PIL.Image` objects (for `ZoomCanvas`)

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
  ## ChartParaTree.py
  
  ![image](https://user-images.githubusercontent.com/15643572/172126320-cf2f74c8-027d-44bd-9e52-15ecb3bcd92a.png)

  Customized tree view widget for parameter and output handling in test pattern generator component.

  **Usage Notes:**
  * The content and data validation are defined by the same JSON file format as **ParameterTab**

  ## ImgFileLoad.py
  A simple image file loader widget

  **Usage Notes:**
  * The instructions that execute after the image loading can be defined by `load_func` parameter.
  * Accepted image file formats: **png**, **jpg**, **bmp**
  * The image will be loaded using open CV's `imread` function with loading option of `cv2.IMREAD_UNCHANGED`

  ## MeshPreviewBox.py
  
  ![image](https://user-images.githubusercontent.com/15643572/172569305-76211e1e-811a-4c24-9341-1ad1c7249f2b.png)

  A viewer for the visualization of 2D numpy mesh, the preview image is formatted as RGB 8 bit

  ## MeshProcessBox.py  
  
  ![image](https://user-images.githubusercontent.com/15643572/172575904-b82a9e87-4f52-4138-80cc-1f95721bbb56.png)

  A widget for finding mesh value contour
  
  ## MsgBox.py
  ![image](https://user-images.githubusercontent.com/15643572/172581504-f728b4ac-3b45-4bc5-9e23-fc53058abbe9.png)

  Text output widget

  ## ParameterTab.py
  
  ![image](https://user-images.githubusercontent.com/15643572/172582399-8eef8f0a-2c40-4f99-9482-e80db04dddda.png)

  A table for parameter collection and entry

  **Usage Notes:**
  * For each table, the default values and corresponding data validations of the parameters are defined in a JSON file.


  ## PathBrowse.py
  ## PresetFileLoad.py
  ## ToggleBtn.py
  ## ZoomCanvas.py

# Analyzer & Test Pattern Generator
  ## NED_Chart.py
  ## NED_Analyzer.py