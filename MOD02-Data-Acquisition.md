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
| 1.0 | 04.11.2022 | Maris Koch | Chapter 1 |
| 1.1 | 06.11.2022 | Maris Koch | Chapter 2-6 |

***

# 1 Scope
This module focuses on requesting the needed data from a chosen AASX server and refining it into a form, which the web interface and the nameplate generation can work with.

# 2 Glossary
- **AAS** - Asset Administration Shell
- **AASX** - file format to store an asset
- **[AASX server](https://github.com/admin-shell-io/aasx-server)** - server, that can store AAS assets and has a standardized API specified in the GitHub repository

# 3 Module Requirements
## 3.1 User View
The user does not see much of this module. It works in the back end. Grasps of the work of this module can be seen in the asset view. The data depicted for the chosen asset is based on the filtering of this module on the raw data returned by the AASX server.
## 3.2 Requirements
### REQ4 Search Functionality
When the user enters a server address for an AASX server on the start page, this module requests all the necessary data to depict the asset list and the asset view. It is important, that this module can work with any ASSX server. No addresses or similar data must be hardcoded.
### REQ6 QR-code Generator
This module must provide a function, that puts all necessary information for the QR-code in one string. This string is used in MOD03 where the QR-code is actually generated.
### NREQ3 Reliability
This module must work with any AASX server. No matter what assets are served, the functions of this module must work without crashing.
### NREQ2 Performance
This module must not make use of an extensive amount of requests to a server. The requests should be kept at a minimum, since they require most time in the computation process.
## 3.3 Module Context
When a server address is inserted into the search bar on the start page, the server address is forwarded to this module, where the data requesting and refining takes place. This module then requests all assets that this server can provide. They are returned in a string format. This string is then casted into a json object using regular expressions. The resulting json objects is listed here:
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

This object is then returned to the web interface (MOD01), which then creates the asset list from it.

When a user chooses an asset to look at, the name of the asset is given to this module, which then requests the data of the `nameplate` submodel. Out of this data, this module then filters all the information that need to go onto the nameplate and puts it into a json object, which is listed below. From this object, the web interface also creates the asset view.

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

# 4 Analysis
The Data Acquisition module needs to be the working part in between the web interface and the nameplate generation. Both other modules rely on the refined data that this module returns. The web interface needs the parsed json object for all available assets on the server to present the asset list and the extracted data from the *nameplate* submodel of a chosen asset to display the asset view. The nameplate generation needs the refined data from the *nameplate* submodel to generate the nameplate including the QR-code. Hence, robustness and reliability is very important. 

This module needs to provide a function, that provides the necessary information in form of json object from a promise resolution for the web interface to display the asset list.

This module needs to provide a function, that provides the necesssary information in form of a json object from a promise resolution for the web interface to display the asset view and for the nameplate generator to generate a nameplate from that refined information.

# 5 Design
To make this module work as uncomplicated as possible with the other modules, a design with a minimal amount of functions called from other modules was chosen.

Functions:
- function to get a json object which contains all information to generate asset list
- function to get a json object which contains all information to generate asset view
- function to get json object which contains information to go on nameplate
- function to generate STring for QR-code generation

## 5.1 Risk
At the current point in time, the data extraction from the *namepalte* submodel is not fully implemented. The extraction for the different cases described in the nameplate generation yields challenges.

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

This list is parsed using the regular expression `\d*? : (.*?) : \[IRI\] (.*?) : (.*?)$` into the following json:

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


# 9 Appendix