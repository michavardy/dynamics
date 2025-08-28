# Setup
---
## Download Freecad
- Hyperlink: [freecad: link branch (click me to start)](https://github.com/realthunder/FreeCAD/releases)
- Select Stable Branch / Download
  - ![select stable](\images/img1.png)
- Copy package and install in root/programs file
- Extract zip
  - ![extract](\images/img2.png)
---
## Configure Freecad
  - [Reference](https://www.youtube.com/watch?v=6iU0g-X5Z1g)
### Open FreeCAD
  Path: 
  ```\programs\FreeCAD-asm3-Stable-Win64-Py3-Qt5-20220709\FreeCAD-asm3-Stable-Win64-Py3-Qt5-20220709\bin\FreeCADLink.exe``` 
![extract](\images/img3.png)
### Configure Preferences
- edit -> preferences
- general -> Main Window: Style sheet -> ProDark
- general -> Main Window: Overlay Style sheet -> Dark-Outline
- general -> Tree View: Document expansion mode -> Both
 
### Addons
- Tools -> AddOn Manager -> ModernUI -> Install
---
## Install Packages
- open up cmd terminal
- ![extract](\images/img4.png)
- find python enterpreter in freecad 
- shift right click on python and select copy as path
  ```\programs\FreeCAD-asm3-Stable-Win64-Py3-Qt5-20220709\FreeCAD-asm3-Stable-Win64-Py3-Qt5-20220709\bin\python.exe``` 
- ![extract](\images/img5.png)
- Paste into cmd terminal (don't press enter)
- type into cmd terminal
  ```<path-to-python-enterpreter> -m pip install mpmath ```
  ![extract](\images/img6.png)
- type into cmd terminal
    ```<path-to-python-enterpreter> -m pip install sympy ```
    ![extract](\images/img7.png)
---
## Download FreeCAD-MBDyn dynamics workbench
Hyperlink: [FreeCAD-MBDyn dynamics workbench](https://gitlab.com/josegegas/freecad-mbdyn-dynamics-workbench)
Download Zip
![extract](\images/img8.png)
Extract File
Copy Internal file freecad-mbdyn-dynamics-workbench-master into the mod folder
```FreeCAD-asm3-Stable-Win64-Py3-Qt5-20220709\FreeCAD-asm3-Stable-Win64-Py3-Qt5-20220709\Mod```
---
## Run Examples







    

