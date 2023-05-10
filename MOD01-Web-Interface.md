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

# Changelog
| Version | Date       | Author     | Comment                                         |
| ------- | ---------- | ---------- | ----------------------------------------------- |
| 1.0     | 24.10.2022 | Maris Koch | Chapters 1-5                                    |
| 1.1     | 09.05.2023 | Maris Koch | Reworked Chapters 1-5                           |
| 1.2     | 09.05.2023 | Maris Koch | Added implementation details and updated images |
| 1.3     | 10.05.2023 | Maris Koch | Implemented Feedback by Mika Kuge               |

***

# 1 Scope
This module provides a graphical user interface (GUI), which is an intuitive illustration of content. It is the frontend of the nameplate generator guides the user through the workflow from entering the server address to downloading the desired nameplate.

# 2 Glossary
- **GUI** - graphical user interface
- **AAS** - asset administration shell
- **AASX** - file format to store an asset
- **[AASX server](https://github.com/admin-shell-io/aasx-server)** - server, that can store AAS assets and has a standardized API specified in the GitHub repository

# 3 Module Requirements
## 3.1 User View
The user experience is based on a three stage workflow. The user enters the nameplate generator on the start page. Here, the search bar is present to enter the aasx server address. Beyond that, formerly visited aasx server addresses will be provided as suggestions through the search bar. At the top of the page within the hamburger menu, a `Home` button is displayed, which always gives the user the possibility to return to the start page. The same effect can be reached by clicking on the nameplate generator logo in the header bar on the left side. A `About` button in the hamburger menu provides extra information around the application and the `GitHub` button leads to the GitHub repository of this project. After inserting the server address of the aasx server, the assets get loaded from it. Continuing from there, the user gets forwarded to the asset list. This list displays all assets that the server provides. They can be identified via the asset id. If the chosen server supports the V3 api, the product images are displayed if they exist in the asset. This is not the case for V1 servers, since the older api does not support this feature. The user has the ability to search through the asset list by using the search bar at the top of the page. Furthermore, the user can now choose one asset to be displayed in detail in the asset view. In this screen, the user gets offered information of the asset. This includes all submodels and their contained data. The nameplate submodel is displayed separately on the left side of the screen while all other submodels can be inspected on the right hand side of the screen.

Furthermore, the possibility to download the nameplate for the asset in `.png` or `.svg` format is given. This can be utilized by clicking either the `Download SVG` or the `Download PNG` button. Right above these buttons is a display of a nameplate preview.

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
### DNG.USER.001 User-friendly
The application should be user-friendly, thus, a user with no experience with the website shall be able to use it effortlessly. If the user knows the right server and product name, it shall take them one minute to get to the detail page of the asset they were trying to look at and 20 seconds to download a SVG or PNG version of the nameplate.

## 3.3 Module Context
This module has two defined interfaces to display the asset list and the asset view. This enables the web interface to operate together with different modules, as long as the Information are provided in the following format.

The web interface presents the data to the user. On entering the server address and initializing the fetch by clicking the search icon, the data from the aasx server is requested by MOD02. The response from the server is refined and returned to MOD01. The data format that MOD01 accepts is the following. From this data, the web interface generates the asset list and the asset view.
```
[
  {
    // asset1
  },
  {
    // asset2
  },
  {
    // asset3
  },
  {
    // ...
  }
]
```

The asset mentioned in the format above are defined as follows. The following data is an example asset. On all levels of the json, keys can be added or removed depending on the level of detail of the asset. The web interface dynamically adapts to new keys being present or keys missing. Some urls have been shortened for presentation purposes.

```json
{
  "idShort": "Norgren_ISOLine_PRA_802032_M_100",
  "id": "https://www.norgren.com/ids/aas/4DEF2ED8",
  "num": 2,
  "productImages": [
    "<urlToImage1>",
    "<urlToImage2>"
  ],
  "Nameplate": {
    "idShort": "Nameplate",
    "id": "www.example.com/ids/sm/7402_0231_5022_9880",
    "ManufacturerName": "Norgren GmbH",
    "ManufacturerProductFamily": "ISOLine",
    "ManufacturerProductDesignation": "ISOLine 15552 Zylinder, doppeltwirkend",
    "OrderCode": "PRA/802032/M/100",
    "Address": {
      "Department": "Kontakt zu Norgren",
      "Street": "Bruckstr. 93",
      "ZipCode": "46519",
      "City_Town": "Alpen",
      "State_County": "Nordrhein Westfalen",
      "VATNumber": "DE191308280",
      "AddressOfAdditionalLink": "www.norgren.com",
      "Phone": {
        "TelephoneNumber": "+49 (0) 2802 49 0"
      }
    }
  },
  "ArticleInformation": {
    "idShort": "ArticleInformation",
    "id": "www.example.com/ids/sm/0502_0231_5022_6247",
    "ProductGroup": "51-01-01-03",
    "GrossWeight": "0.865",
    "ProductDescription": "Filterregler, G3/8, 40µm, 0,3-10 bar, automatische Entleerung",
    "IdentifyingOrderNumber": "B84G-3GK-AP3-RME",
    "UnitOfContent": "1 pc",
    "Weight": "0.783"
  },
  "HandoverDocumentation": {
    "idShort": "HandoverDocumentation",
    "id": "www.example.com/ids/sm/7502_0231_5022_1765",
    "Document00_DatenblattDE": {
      "DocumentClassification": {
        "ClassID": "01-01"
      },
      "DocumentVersion": {
        "Language": "DE",
        "DocumentVersionID": "de 1.5.200.01",
        "Title": "Datenblatt",
        "SetDate": "2020-08",
        "OrganizationName": "Norgren",
        "OrganizationOfficialName": "Norgren GmbH",
        "FilePath": "<url>",
        "DigitalFile01": "/aasx/files/de_1_5_220_PRA_802000M_RA_802000M_RA_8000_RA_8000M_1_.pdf",
        "PreviewFile": "/aasx/files/PH_AC_PRA_802050_3_small.jpg"
      }
    },
    "Document01_DataSheetEN": {
      "DocumentClassification01": {
        "ClassificationSystem": "VDI2770:2020",
        "ClassId": "01-01",
        "ClassName": "Identification"
      },
      "DocumentVersion": {
        "Language01": "en",
        "DocumentVersionId": "en 1.5.200.01",
        "Title": "Datasheet",
        "SetDate": "2022-04",
        "OrganizationName": "Norgren",
        "OrganizationOfficialName": "Norgren GmbH",
        "FilePath": "<url>",
        "DigitalFile01": "/aasx/files/en_1_5_220_PRA_802000M_RA_802000M_RA_8000_RA8000M_1_.pdf",
        "PreviewFile01": "/aasx/files/PH_AC_PRA_802050_3_small.jpg"
      }
    }
  },
  "TechnicalData": {
    "idShort": "TechnicalData",
    "id": "www.example.com/ids/sm/0012_0231_5022_6496",
    "GeneralInformation": {
      "ManufacturerPartNumber": "PRA/802032/M/100",
      "ManufacturerName": "Norgren",
      "FilePath": "<url>",
      "ManufacturerLogo": "/aasx/files/Norgren_screen_RGB_colour.jpg",
      "ManufacturerOrderCode": "PRA/802032/M/100",
      "ProductImage01": "/aasx/files/PH_AC_PRA_802050_3_small.jpg"
    },
    "ProductClassifications": {
      "ProductClassificationItem01": {
        "ProductClassificationSystem": "ECLASS",
        "ClassificationSystemVersion": "12.0 (BASIC)",
        "ProductClassId": "51-01-01-03"
      }
    },
    "TechnicalProperties": {
      "Medium": "Gefilterte, geölte oder ungeölte Druckluft",
      "PortSize": "G1/8",
      "Operation": "doppeltwirkend",
      "OperatingPressure": "1 ... 12 bar",
      "OperatingTemperature": "-20 ... 80 °C",
      "CylinderDiameter": "32 mm",
      "PistonRodDiameter": "12 mm",
      "StrokeLength": "100 mm",
      "PerformanceShelfLife": "10 Jahre",
      "Range": "PRA/802000/M",
      "Series": "ISOLine"
    },
    "FurtherInformation": {
      "TextStatement": "Prototypische Umsetzung. Norgren übernimmt keine Haftung für die Richtigkeit der Informationen.",
      "ValidDate": "2022-05-09"
    }
  },
  "MCAD": {
    "idShort": "MCAD",
    "id": "www.example.com/ids/sm/3012_0231_5022_9686",
    "Document00_STEP": {
      "DocumentClassification01": {
        "ClassId": "02-02",
        "ClassificationSystem": "VDI2770:2020",
        "ClassName": "Zeichnungen, Pläne"
      },
      "DocumentClassification02": {
        "ClassificationSystem": "IDTA-MCAD:2022",
        "ClassName": "STEP format",
        "ClassId": "STEP"
      },
      "DocumentVersion": {
        "Language": "NEUTRAL",
        "DocumentVersionId": "",
        "Title": "3D STEP AP203 (*.stp)",
        "SubTitle": "",
        "Summary": "",
        "KeyWords": "",
        "SetDate": "2022-05-06",
        "OrganizationName": "Norgren",
        "OfficialNameOfTheOrganization": "Norgren GmbH",
        "FilePath": "<url>",
        "DigitalFile": "/aasx/files/PRA_802032_M_100_0_0_0_0_0_.stp",
        "PreviewFile": "/aasx/files/PH_AC_PRA_802050_3_small.jpg"
      }
    },
    "Document01_IGES": {
      "DocumentClassification01": {
        "ClassId": "02-02",
        "ClassificationSystem": "VDI2770:2020",
        "ClassName": "Zeichnungen, Pläne"
      },
      "DocumentClassification02": {
        "ClassificationSystem": "IDTA-MCAD:2022",
        "ClassName": "IGES format",
        "ClassId": "IGES"
      },
      "DocumentVersion": {
        "Language": "NEUTRAL",
        "DocumentVersionId": "",
        "Title": "3D IGES (*.igs)",
        "SubTitle": "",
        "Summary": "",
        "KeyWords": "",
        "SetDate": "2022-05-06",
        "OrganizationName": "Norgren",
        "OfficialNameOfTheOrganization": "Norgren GmbH",
        "FilePath": "<url>",
        "DigitalFile": "/aasx/files/PRA_802032_M_100_0_0_0_0_0_.igs",
        "PreviewFile": "/aasx/files/PH_AC_PRA_802050_3_small.jpg"
      }
    }
  }
}
```

# 4 Analysis
The focus of this module is to create an appealing and functional GUI which works with data from different modules. The entire process of fetching and refining data is moved to different modules. This increases the modularity of the application by keeping the web interface exchangeable, because it provides the visualization of the data separated from its processing. The web interface puts an emphasis on elegance in form of simplicity. The GUI is kept minimalistic to avoid confusion of the user. The inputs that user has to give are kept as low as possible. With these points, the user interface provides a positive user experience and supports the nameplate generator to create value for anyone using it.

# 5 Design
This three step workflow, start page - asset list - asset view, is depicted in the following images.

### Start page:
The start page is the entrypoint of the workflow for the Nameplate Generator. Here, the user can insert the server address of the aasx server he wants to fetch data from.

<img src="https://github.com/mk28/TINF21C_Team2_AAS_digital_nameplate/assets/95174106/a154a821-7e29-4be2-9fb2-0aab6388852e" alt="start page" width="800">

### Search bar suggestions
In the suggestions of the search bar, recently used servers are suggested for a quicker entry into the workflow and an improved user experience.

<img src="https://github.com/mk28/TINF21C_Team2_AAS_digital_nameplate/assets/95174106/fca4cada-3a60-403c-8975-226f55e12b1d" alt="search bar suggestions" width="800">

### Asset list:
In the asset list, the user can pick a asset to inspect.

<img src="https://github.com/mk28/TINF21C_Team2_AAS_digital_nameplate/assets/95174106/74c25785-d5fa-4911-a811-45abb5bd447c" alt="asset list" width="800">

### Asset view:
The asset view provides detailed information about the asset including all submodel information compressed into a set of accordions. Furthermore, a preview of the nameplate is shown together with the corresponding download buttons.

<img src="https://github.com/mk28/TINF21C_Team2_AAS_digital_nameplate/assets/95174106/88e99bbe-e160-48a2-896e-89fc65179428" alt="asset view" width="800">

### Example Nameplate:
This is an example of a nameplate generated by the Nameplate Generator. It provides all necessary information about the physical machine corresponding to the asset. It is conform to IEC 63365.

<img src="https://github.com/mk28/TINF21C_Team2_AAS_digital_nameplate/assets/95174106/bcd8de75-3520-40f5-be0a-f92715d9821d" alt="example nameplate" width="805">

## 5.1 Risk
The front end is based on the open source library [React](https://github.com/facebook/react). It has been created by Meta, formerly known as Facebook, and is published under the MIT license. This allows our team to use the library for our own purposes and to change it if needed. If Meta decided to change the license to a copyright, that would either cause license costs for the web interface or the GUI needs to be recode with a different library or framework, e.g. Angular. However, due to the great publicity of React and it having a serious open source competitor under the MIT license, [Angular](https://github.com/angular/angular) by Google, the risk of React changing its license to a copyright can be classified as low.

# 6 Implementation
MOD01 is written in plain React. It is separated internally into the following subcategories.
1. Home Screen
2. Asset List
3. Asset View
4. About Page
5. Navigation
6. Warnings

All subcategories are build in a responsive manner. This means, that the Nameplate Generator is build to work on any device from smartphone to desktop computer.

## Home Screen
The home screen is implemented as React functional component, which can be found at `APPLICATION/src/Homescreen/HomeView.js`. It is exported and is utilized in the `App.js` file, in which the application is composed using the different React components. The home screen makes use of another React functional component, the search bar. It is an important element of the homepage giving the user the possibility to retrieve data from a aasx server of his choice. This design was chosen to keep the search bar structurally separated and therefore keeping it exchangeable.

## Asset List
The asset list consists of three React components, two being functional and one being a class component. The implementation of the asset list frontend can be found under `APPLICATION/src/AssetList`. The asset list is composed of two components, the `AssetList.js` and the `AssetListElement.js`. The first file implements the component representing the asset list as a whole. This component makes use of the asset list element. Again, this keeps the asset list element within the list as a structure modular and exchangeable.

The list view is responsible to detect updates in the frontend due to user interaction and update the web interface accordingly.

## Asset View
The React components `AssetView.js` and `AssetData.js` together make up the asset view. The asset data constructs the accordions displayed in the asset view. These are integrated into the component `AssetView.js` which then can be used to display the data. The source code for this part of the web interface can be found at `APPLICATION/src/AboutPage`.

## About Page
The about page is implemented by one React functional component located at `APPLICATION/src/AboutPage`. If the user is routed to the about page, it will be rendered displaying information about the Nameplate Generator.

## Navigation
The source code for the navigation of the page can be found at `APPLICATION/src/Navigation`. The React component within `Navbar.js` creates the display of the navigation header. It is being utilized at the root of the application in `App.js` so that the navigation is always displayed on every page but is only implemented once. The concrete routing is defined in the `App.js` file. To enable the user to navigate back and forth throughout the workflow, the  forwards and backwards buttons provided by the browser are supported in their natural functionality.

## Warnings
The functional React component implemented in `APPLICATION/src/Warnings.js` is a universal warning display component. It finds use in e.g. the warning that is displayed when you retrieve data from a aasx server running the V1 api saying that images can not be loaded. Any warning text can be displayed at any given time through this functional component. In addition to that, it can also be used to display errors, e.g. if a server does not respond. The user gets feedback via a colored banner in the ui. This makes this component highly versatile and useful for future development.

# 7 Module Tests
## 7.1 Module Test Plan
## 7.2 Module Test Report


# 8 Summary
To sum up, the web interface is the module that provides the visual representation of the Nameplate Generator for the user. It focusses on providing pleasant yet efficient user experience by providing a simple three step workflow. This module focusses on keeping the visual representation separate from the data acquisition to keep the front end exchangeable and extendable. Hence, the web interface can work with any module providing the previously described data format.