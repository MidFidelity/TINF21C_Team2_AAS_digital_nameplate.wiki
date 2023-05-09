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
| 1.0 | 24.10.2022 | Maris Koch | Chapters 1-5 |

***

# 1 Scope
This module provides a graphical user interface (GUI), which is an intuitiv illustration of content. It is the frontend of the nameplate generator and guides the user through the workflow from entering the server address to downloading the desired nameplate.

# 2 Glossary
- **GUI** - graphical user interface
- **AAS** - asset administration shell
- **AASX** - file format to store an asset
- **[AASX server](https://github.com/admin-shell-io/aasx-server)** - server, that can store AAS assets and has a standardized API specified in the GitHub repository


# 3 Module Requirements
## 3.1 User View
The user experience is based on a three stage workflow. The user enters the nameplate generator on the start page. Here, the search bar is present to enter the aasx server address. Beyond that, formerly visited aasx server addresses will be provided as suggestions for the search bar. At the top of the page, a `Home` button is displayed, which always gives the user the possibility to return to the start page, a `About` button providing extra information around the application and a `GitHub` button, which leads to the GitHub repository. After inserting the server address of the aasx server, the assets get loaded from it. Continuing from there, the user gets forwarded to the asset list. This list displays all assets that the server provides. The user has the ability to search through the asset list by using the search bar at the top of the page. Furthermore, the user can now choose one asset to be displayed in detail in the asset view. In this screen, the user gets offered information saved in the asset by the manufacturer and the possibility to download the nameplate for the asset in `.png` or `.svg` format.

## 3.2 Requirements
### DNG.GUI.001 Responsive and Compatible GUI
The interface is built on a responsive web design thus it can be accessed on phone and laptop and the view shall adjust according to the user’s device. It shall be compatible with multiple browsers.
### DNG.GUI.002 Download buttons for SVG and PNG format
The nameplates are downloaded onto the user’s device. A SVG or PNG version of the exact nameplate displayed on the page shall be downloaded. The format depends on which button is pressed.
### DNG.GUI.003 Search functionality
The search functions allow the user to search for a certain asset or server. It requires a search bar where the user can type in the server or product name with the assistance of autocomplete. When clicking the search button, the right asset on server shall be displayed for the user.
### DNG.GUI.004 Navigation buttons
When clicking the back button the user shall be led to the page, he previously viewed, while being directed to the following page when clicking the forward button.
### DNG.GUI.007 Error Handling
The system has an error handling. When the server is down or does not exist, the user shall be notified.



## 3.3 Module Context
This module has two defined interfaces to display the asset list and the asset information. This enables the web interface to operate together with different modules, as long as the Information are provided in the following format.

The web interface presents the data to the user. On entering the server address and initializing the fetch by clicking the search icon, the data from the aasx server is requested by MOD02. The response is an array of strings. This data is refined by MOD03 by parsing it into JSON using regular expressions. The required return format for the web interface by MOD03 for the display is:
```json
{
  "aaslist": [
    {
      "name": "<name1>",
      "iri": "<iri1>",
      "url": "<url1>"
    },
    {
      "name": "<name2>",
      "iri": "<iri2>",
      "url": "<url2>"
    }
  ]
}
```
From this data, the web interface generates the asset list. **In every list entry, the asset name is listed**. When clicking on an asset to enter the asset information view, the web interface sets off data fetching for the chosen asset. It transfers the name of the asset and the server address to MOD02, which fetches the asset from the server. The `Nameplate` submodel ist then passed to MOD03, which extracts the relevant information out of the asset that shall be displayed. The data is returned in JSON. The following return format by MOD03 is required for correct display by the web interface:
```json
{
  "assetName": "Bosch_PrecisionModulePSK",
  "manufacturerName": "Bosch Rexroth AG",
  "physicalAddress": {
    "countryCode": "DE",
    "cityTown": "Lohr am Main",
    "zipCode": "97816",
    "street": "Zum Eisengießer 1"
  },
  "serialNumber": "1012160102010001",
  "batchNumber": "00000",
  "manufacturerProductDesignation": "Precision Module PSK",
  "productCountryOfOrigin": "US",
  "yearOfConstruction": "2019",
  "fullNameplate": {

  }
}
```
_This is an example with the asset `Bosch_PrecisionModulePSK` from the public aasx server `https://admin-shell-io.com/51411/`._

# 4 Analysis
The focus of this module is to create an appealing and functional GUI which works with data from different modules. The entire process of fetching and refining data is moved to different modules. This increases the modularity of the application by keeping the web interface exchangeable, because it provides the visualization of the data separated from its processing. The web interface puts an emphasis on elegance in form of simplicity. The GUI is kept minimalistic to avoid confusion of the user. The inputs that user has to give are kept as low as possible. With these points, elegance and minimalism, the user interface provides a positive user experience and supports the nameplate generator to create added value for anyone using it.

# 5 Design
The user has the choice between dark- and light mode. The modes can be switched by clicking the moon-/sun icon in the navigation bar.

This three step workflow, start page - asset list - asset view, is depicted in the following images. **These are UI-Sketches. Final UI images will follow.**

### Start page in light mode:
<img src="https://user-images.githubusercontent.com/95174106/197570879-e97b4680-198e-4874-957a-d6156b438b26.PNG" alt="start page in light mode" width="800">

### Start page in dark mode:
<img src="https://user-images.githubusercontent.com/95174106/197570916-8ce5b276-8f54-4102-b8f5-74dc97fb17d3.PNG" alt="start page in dark mode" width="800">

### Asset list (light mode):
<img src="https://user-images.githubusercontent.com/95174106/197570896-7be0bc57-4cc3-46b3-aaef-53428d8a3dde.PNG" alt="asset list" width="800">

### Asset information with nameplate download (light mode):
<img src="https://user-images.githubusercontent.com/95174106/197570902-7be11bda-b934-404b-a8d0-357b4ffc3a1d.PNG" alt="asset information with nameplate download" width="800">

## 5.1 Risk
The front end is based on the opensource library [React](https://github.com/facebook/react). It has been created by Meta, formerly known as Facebook, and is published under the MIT license. This allows our team to use the library for our own purposes and to change it if needed. If Meta decided to change the license to a copyright, that would either cause license costs for the web interface or the GUI needs to be recode with a different library or framework, e.g. Angular. However, due to the great publicity of React and it having a serious opensource competitor under the MIT license, [Angular](https://github.com/angular/angular) by Google, the risk of React changing its license to a copyright can be classified as low.

# 6 Implementation


# 7 Module Tests
## 7.1 Module Test Plan
## 7.2 Module Test Report


# 8 Summary


# 9 Appendix