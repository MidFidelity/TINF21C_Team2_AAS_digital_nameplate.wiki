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
| 1.0 | 25.10.2022 | Maris Koch | Chapters 1 |
| 1.1 | 26.10.2022 | Maris Koch | Chapter 2-5|

***

# 1 Scope
This module focuses on generating the nameplate for an asset chosen by the user. The generated nameplate is complying to the DIN standards for nameplates and QR-Codes. The nameplate includes all necessary information and can be downloaded in `.png` and `.svg` format. The download is available in the asset view for the chosen asset.

# 2 Glossary
- **AAS** - asset administration shell
- **AASX** - file format to store an asset
- **[AASX server](https://github.com/admin-shell-io/aasx-server)** - server, that can store AAS assets and has a standardized API specified in the GitHub repository

# 3 Module Requirements
## 3.1 User View
When the user enters the asset view for a chosen asset, the option to download the nameplate shall be visible. The realization of the download dialog is done in MOD01 and is part of the asset view. The user shall be able to choose whether the QR-Code on the nameplate shall contain the full information specified by the DIN norm or just the link forwarding the user to the asset information by the manufacturer. Choosing to only have the reference to the manufacturer can be useful when working with physically small devices, where a large QR-Code would have to be printed to small to be scanned reliably.
## 3.2 Requirements
### REQ6 QR-Code generator
There shall be a QR-Code on the nameplate. This QR-Code contains either information about the manufacturer, the product and safety of use or just a reference to the asset information by the manufacturer. Which information the QR-Code shall contain has to be chosen by the user.
### REQ7 Nameplate Generation
A nameplate shall be generated for the asset chosen by the user with the according QR-Code (full information or just link) and necessary information on it.

## 3.3 Module Context
When a user chooses an asset from the asset list, MOD02 requests the `nameplate` submodel of the asset from the aasx server, of which the address was inserted on the start page. MOD02 then refines the data and brings it into the desired format this module works with and of which the nameplate can be generated. The required return format by MOD02 for this module is:

**NOT COMPLETE AT THE MOMENT, WILL BE COMPLETED IN THE FUTURE**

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
This is an example with the asset `Bosch_PrecisionModulePSK` from the public aasx server `https://admin-shell-io.com/51411/`.

The download menu is realized in MOD01 as part of the asset view.

# 4 Analysis
The nameplate needs to meet the following requirements:
- manufacturer name and -address
- product name and -type
- serial- and batchnumber
- country of origin
- year of construction
- markings:
  - CE
  - AEC
  - CCC
  - Ex or IEC Ex (secondary only for explosive-proof devices)
  - calibration- and metrology
  - crossed out garbage can
  - UL, FM, CSA
  - FCC (for radio devices)
  - radioactivity
  - RCM
  - DNV-GL, LR, ABS (for ship equipment)
- for electrical equipment:
  - supply voltage, frequency range, power and input current
  - connection parts
  - possibly special notes on the power supply
- for explosive-proof devices:
  - guideline 2014/34/EU: device group, category, area of ​​application, type of protection, certificate identification number
  - IEC Ex: type of protection, device protection level, certificate identification number
  - North America: class, division, group, protection type
- pressure devices (guideline 2014/68/EU):
  - upper and lower limit values ​​for temperature and pressure
  - pressure volume/nominal diameter
  - test pressure with date, response pressure of the safety device
  - fluid group


# 5 Design
The nameplates are designed as specified in the DIN norms *(example from Druckmanuskript)*. The information contained is specified in paragraph 4.

## 5.1 Risk
The specifications of the nameplate are based on DIN norms that are still in review. The states of these norms, that this software is based on, can change on publication. Hence, some reworking might be required in the future, when the final versions are released. 

# 6 Implementation
The nameplate is generated in a `svg` HTML-element. The text and QR-code is written into it. That allows the nameplate to be directly generated as a scalable vector graphic.

The QR-code is generated with the JavaScript library [qrcodejs](https://github.com/davidshimjs/qrcodejs). This library creates a QR-code based on a given string. When the QR-code is scanned, that exact text is displayed on the scanning device. So a large portion of the information required to be on the nameplate will be stored in the QR-code. The string, which contains the information for the QR-code based on a chosen asset, is generated by MOD02. The QR-code uses correction level Q.  **Minor changes to the library were made to remove small white borders within the QR-code. This is allowed due to MIT license on the library.** The library puts out a `svg` HTML-element which contains the QR-code. This element will be used inside the final `svg` HTML-element.

The documentation of the `svg` HTML-element can be found [here](https://developer.mozilla.org/en-US/docs/Web/SVG). It shows, how the `svg` element with the QR-code is nested into the final `svg` element and how the text is written to it.

The download is managed by converting the `svg` content into an data-url. This is done by using a XMLSerializer, which serializes the `svg` to a string. **This string is then converted into base64 and appended to `data:image/svg+xml;base64,` to form a data-url**. This data-url can be downloaded as a `.svg` file using an `a` HTML-element.

The conversion to `.png` file format is done, by transferring the content of the `svg` HTML-element into a canvas. This canvas stores its content as a raster graphics. The canvas is transformed into a data-url which then can be download as a `.png` file.

# 7 Module Tests
## 7.1 Module Test Plan
## 7.2 Module Test Report


# 8 Summary


# 9 Appendix