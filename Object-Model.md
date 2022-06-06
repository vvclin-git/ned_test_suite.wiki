# Frames
  ## NetsFrame.py (Image Analysis Template Frame)  
  ![image](https://user-images.githubusercontent.com/15643572/172108409-71af21e4-ce72-46e6-bcd1-5ea5309ed817.png)
  **NetsFrame** serves as a template for implementing GUI of common image analysis process. It consists of image input and result output widgets.

  **Usage Notes:**

  * `NetsFrame.raw_im`: image for processing and analysis
  * `NetsFrame.preview_im`: image for preview in **ZoomCanvas** widget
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
  * The pre-processing of the input image can be achieved by overriding `NetsFrame.load_img()`.

# Widgets
  ## ChartParaTree.py
  
  ![image](https://user-images.githubusercontent.com/15643572/172126320-cf2f74c8-027d-44bd-9e52-15ecb3bcd92a.png)

  Customized tree view widget for parameter and output handling in test pattern generator component.

  **Usage Notes:**
  * The content and data validation are defined by the same JSON file format as **ParameterTab**

  ## ImgFileLoad.py
  A simple image file loader widget

  **Usage Notes:**
  * The image processing that executes after the image loading can be defined by `load_func` parameter.
  * Accepted image file formats: **png**, **jpg**, **bmp**
  * The image will be loaded using open CV's `imread` function with loading option of `cv2.IMREAD_UNCHANGED`

  ## MeshPreviewBox.py
  ## MeshProcessBox.py
  ## MsgBox.py
  ## ParameterTab.py
  ## PathBrowse.py
  ## PresetFileLoad.py
  ## ToggleBtn.py
  ## ZoomCanvas.py

# Analyzer & Test Pattern Generator
  ## NED_Chart.py
  ## NED_Analyzer.py