### Table of Contents
- [1 Scope](#1-scope)
- [2 Glossary](#2-glossary)
- [3 Module Requirements](#3-module-requirements)
  - [3.1 User View](#31-user-view)
  - [3.2 Requirements](#32-requirements)
  - [3.3 Module Context](#33-module-context)
- [4 Analysis](#4-analysis)
- [5 Design](#5-design)
  - [5.1 Risk](#51-risk)
- [6 Implementation](#6-implementation)
- [7 Module Tests](#7-module-tests)
  - [7.1 Module Test Plan](#71-module-test-plan)
  - [7.2 Module Test Report](#72-module-test-report)
- [8 Summary](#8-summary)
- [9 Appendix](#9-appendix)

# Changelog
| Version | Date | Author | Comment |
| ------- | ---- | ------ | ------- |
| 1.0 | 24.10.2022 | Maris Koch | First complete module documentation |

***

# 1 Scope
This module provides a graphical user interface (GUI), which is simple but effective. It is the frontend for the nameplate generator and guides the user through the workflow from entering the server address to downloadging the desired nameplate.

# 2 Glossary
**GUI** - graphical user interface


# 3 Module Requirements
## 3.1 User View
The user has the choice between dark- and light mode. The modes can be switched by clicking the moon-/sun icon in the navigation bar.

The user experience is based on a three stage workflow. The user enters the nameplate generator on the start page. After inserting the server address of the aasx server, of which the assets will be loaded, the user gets forwarded to the asset list. This list displays all assets that the server provides. The now has to choose one asset by clicking it. After having chosen an asset, the user gets forwarded to the specific asset information. In this screen, the user gets offered to download the nameplate in `.png` or `.svg` format.

This three step workflow is depicted in the following images. **These are UI-Sketches**

### Start page in light mode:
<div style="text-align:center"><img src="https://user-images.githubusercontent.com/95174106/197570879-e97b4680-198e-4874-957a-d6156b438b26.PNG" alt="start page in light mode" width="800"></div>


### Start page in dark mode:
<img src="https://user-images.githubusercontent.com/95174106/197570916-8ce5b276-8f54-4102-b8f5-74dc97fb17d3.PNG" alt="start page in dark mode" width="800">

### Asset list:
<img src="https://user-images.githubusercontent.com/95174106/197570896-7be0bc57-4cc3-46b3-aaef-53428d8a3dde.PNG" alt="asset list" width="800">

### Asset information with nameplate download:
<img src="https://user-images.githubusercontent.com/95174106/197570902-7be11bda-b934-404b-a8d0-357b4ffc3a1d.PNG" alt="asset information with nameplate download" width="800">


## 3.2 Requirements
The requirements for the web interface are the following.

### REQ1 Responsive and Compatible GUI
It is required that the nameplate generator can be used on a desktop computer, tablet or cellphone. When switching devices, the usability and comfort during usage should not be compromised in any way by the screen size. The Web interface needs to adapt dynamically to the conditions provided by the user.
### REQ2 Dark and Light Mode Menu

## 3.3 Module Context


# 4 Analysis


# 5 Design
## 5.1 Risk

# 6 Implementation


# 7 Module Tests
## 7.1 Module Test Plan
## 7.2 Module Test Report


# 8 Summary


# 9 Appendix