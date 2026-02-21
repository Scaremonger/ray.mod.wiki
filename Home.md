Welcome to the BlitzMax Binding for Raylib Wiki.
This review is based on ray.mod dated 22 SEP 2025 and BlitzMax 0.156.3.58.

# Examples
| Example   | State             | 
|---|---|
| audio/*   | :exclamation: TBC | 
| core/*    | :exclamation: TBC |
| gui/*     | :lady_beetle: Buggy |
| models/*  | :exclamation: TBC |
| shaders/* | :exclamation: TBC |
| shapes/*  | :exclamation: TBC |
| text/*    | :exclamation: TBC |
| textures/*| :exclamation: TBC |

# Example Review
## :lady_beetle: gui/controls_test_suite.bmx
| State | Issue | Solution |
|---|---|---|
| :adhesive_bandage: Fix available | GetDroppedFiles() not found | Rename to LoadDroppedFiles() |
| :lady_beetle: Bug | GuiTextBoxMulti() not found | :exclamation: TBC |
| :lady_beetle: Bug | GuiColorPicker() not found | :exclamation: TBC |
| :lady_beetle: Bug | GuiSlider() Invalid var parameter | :exclamation: TBC |
| :lady_beetle: Bug | GuiSliderBar() Invalid var parameter | :exclamation: TBC |
| :lady_beetle: Bug | GuiColorBarAlpha() Missing Parameter | :exclamation: TBC |
| :lady_beetle: Bug | GuiTextInputBox() Missing Parameter | :exclamation: TBC |
| :lady_beetle: Bug | SegFault | :exclamation: TBC |

## :adhesive_bandage: gui/image_exporter.bmx
| State | Issue | Solution |
|---|---|---|
| :adhesive_bandage: Fix available | GetDroppedFiles() not found | Rename to LoadDroppedFiles() |

## :white_check_mark: gui/portable_window.bmx

## :lady_beetle: gui/scroll_panel.bmx
| State | Issue | Solution |
|---|---|---|
| :adhesive_bandage: Fix available | GuiCheckBox() Var must be a variable | See fix below |
| :adhesive_bandage: Fix available | GuiToggle()  Var must be a variable | See fix below |
| :lady_beetle: Bug | GuiSliderBar() Invalid var parameter | :exclamation: TBC |
| :warning: | Compiler Warnings | :exclamation: TBC |
| :lady_beetle: Bug | SegFault | :exclamation: TBC |

**Fixes**
* At the start of Function DrawStyleEditControls(), add a new local variable 
```
	Local active:int
```
* Change the call to GuiCheckbox() so it looks like this:
```
	active = GuiGetStyle(SCROLLBAR, ARROWS_VISIBLE)
	style = GuiCheckBox(New RRectangle(565, 280, 20, 20), "ARROWS_VISIBLE", active )
```
* Change the call to GuiToggle() so it looks like this:
```
	active = GuiGetStyle(LISTVIEW, SCROLLBAR_SIDE)
	style = GuiToggle(New RRectangle(560, 110, 200, 35), txt, active )
```
