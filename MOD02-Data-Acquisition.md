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
| Version | Date       | Author     | Comment     |
| ------- | ---------- | ---------- | ----------- |
| 1.0     | 04.11.2022 | Maris Koch | Chapter 1   |
| 1.1     | 06.11.2022 | Maris Koch | Chapter 2-6 |

***

# 1 Scope
This module focuses on requesting the needed data from a chosen AASX server and refining it into a form, which the web interface and the nameplate generation can work with.

# 2 Glossary
- **AAS** - Asset Administration Shell
- **AASX** - file format to store an asset
- **[AASX server](https://github.com/admin-shell-io/aasx-server)** - server, that can store AAS assets and has a standardized API specified in the GitHub repository

# 3 Module Requirements
## 3.1 User View
The user does not see this module directly. Parts of the work of this module can be seen in the asset view. The data depicted for the chosen asset is based on the filtering of this module.
## 3.2 Requirements
### DNG.GUI.007 Error handling
The system has an error handling. When the server is down or does not exist, the user shall be notified. Furthermore, the module needs to adapt to new and missing keys in the asset to be prepared for future updates of the aas standards.

### DNG.PERF.001 Performance
The software should maintain a high performance in terms of how fast a website loads including the time fetching data from the server and displaying it. 

### DNG.REL.001 Reliability
The application needs to be reliable in terms of containing the right information. 

### DNG.MAIN.001 Maintainability
Each team member shall be able to read and understand the code as well as knowing how to make changes. Additionally, developers not belonging to the team shall be able to do so as well after reading the code for five hours.

### DNG.LIC.001
The product is an open source software thus a license for publishing it is required.


## 3.3 Module Context
When a server address is inserted into the search bar on the start page, the server address is forwarded to this module, where the data requesting and refining takes place. This module then requests all assets that this server can provide. The data is then returned to the web interface (MOD01), which then creates the asset list from it. This module provides one array which contains many assets.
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

```
{
  "idShort": "AAS_Type_CD55B20_50",
  "id": "www.example.com/ids/aas/7031_8082_3022_7912",
  "num": 8,
  "productImages": [
    "<url>"
  ],
  "Nameplate": {
    "idShort": "Nameplate",
    "id": "www.example.com/ids/sm/0000_4121_5022_2603",
    "ManufacturerName": "SMC",
    "ManufacturerProductDesignation": "Kompaktzylinder nach ISO 21287",
    "ManufacturerProductFamily": "C55",
    "OrderCode": "CD55B20-50",
    "SerialNumber": "",
    "YearOfConstruction": "2022",
    "Address": {
      "Department": "Kontakt zu SMC",
      "Street": "Boschring 13-15",
      "ZipCode": "63329",
      "City_Town": "Egelsbach",
      "State_County": "Deutschland",
      "VATNumber": "DE 0123456789",
      "AddressOfAdditionalLink": "info@smc.de",
      "Phone": {
        "TelephoneNumber": "+49 (0) 61 03 / 402 - 0",
        "TypeOfTelephone": ""
      }
    },
    "Markings": {
      "Marking00": {
        "MarkingName": "nach EU-Maschinen-Richtlinie",
        "FilePath": "<url>",
        "MarkingFile": "/aasx/Nameplate/CE_Marking_2016.png"
      },
      "Marking01": {
        "MarkingName": "nach EU-RoHS-Richtlinie",
        "FilePath": "<url>"
      },
      "Marking02": {
        "MarkingName": "nach EU-EMV-Richtlinie",
        "FilePath": "<url>",
        "MarkingFile": "/aasx/Nameplate/CE_Marking_2016.png"
      },
      "Marking03": {
        "MarkingName": "RCM Mark"
      },
      "Marking04": {
        "MarkingName": "c UL us - Listed (OL)"
      },
      "Marking05": {
        "MarkingName": "TÜV"
      }
    }
  },
  "ArticleInformation": {
    // more key-value pairs
  },
  "ContactInformation": {
    // more key-value pairs
  }
  // more submodels
}
```

# 4 Analysis
The Data Acquisition module needs to be the working part in between the web interface and the nameplate generation. Both other modules rely on the refined data that this module returns. The web interface needs the parsed json object for all available assets on the server to present the asset list and the extracted data from the *nameplate* submodel of a chosen asset to display the asset view. The nameplate generation needs the refined data from the *nameplate* submodel to generate the nameplate including the QR-code. Hence, robustness and reliability is very important. 

This module needs to provide an interface, that provides the necessary information in form of json object from a promise resolution for the web interface to display the asset list and asset view.

# 5 Design
This module was designed to do the data refining. Hence, MOD01 and MOD03 do not have any data retrieval from the aasx server selected by the user implemented. The other two modules focus only on the visual representation of the data in form of the web interface and the nameplate generation.

One of this modules priorities is to work with different api version. To determine the api version of the server the user has selected, an api probing is performed.

## 5.1 Risk
Due to the fact, that the standards are under continues advancement, a breaking change in the api could lead to some parts of this module to be rewritten. This should now lead to this module having to be coded from the bottom up again, since in the design phase the emphasis was laying on making this module dynamic. This means that it should be able to handle variations in the data returned e.g. new keys being added or current keys being removed.

# 6 Implementation
The JavaScript *fetch* API is used to do the requests to the AASX server inputted by the user on the home page.

All the available assets that a server provides are requested from `<serverAddress>/server/listaas`. This endpoint returns a list of strings like the following:
```json
{
  "aaslist": [
    "0 : Festo_3S7PM0CP4BD : [IRI] smart.festo.com/demo/aas/1/1/454576463545648365874 : /opt/aasx5001/data/01_Festo.aasx",
    "1 : Bosch_NexoPistolGripNutrunner : [IRI] http://boschrexroth.com/shells/0608842005/917004878 : /opt/aasx5001/data/02_Bosch.aasx",
    "2 : Bosch_R901509807_1201694127 : [IRI] https://boschrexroth.com/ids/aas?p=p652370&m=R90150807&s=1201694127 : /opt/aasx5001/data/03_Bosch.aasx",
    "3 : Bosch_CompactModuleBallRailSystem : [IRI] http://boschrexroth.com/shells/R036037000/1005625831090001 : /opt/aasx5001/data/04_Bosch.aasx",
    "4 : Bosch_CompactModuleToothedBeltDrive : [IRI] http://boschrexroth.com/shells/R036447000/1005625831070001 : /opt/aasx5001/data/05_Bosch.aasx",
    "5 : Bosch_PrecisionModulePSK : [IRI] http://boschrexroth.com/shells/R055732577/1012160102010001 : /opt/aasx5001/data/06_Bosch.aasx"
  ]
}
```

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

Furthermore, the Data Acquisition module refines the data from the *namepalte* submodel. This data is requested from `/aas/<modelName>/submodels/nameplate/complete`. This endpoint returns a json object that is then parsed through various if conditions. The resulting filtered json object is the following:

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

# 7 Module Tests
## 7.1 Module Test Plan
## 7.2 Module Test Report


# 8 Summary
