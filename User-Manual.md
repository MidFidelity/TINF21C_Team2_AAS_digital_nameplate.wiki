### Table of Contents
- [1 Introduction](#1-introduction)
  - [1.1 Overview](#11-overview)
  - [1.2 Glossary](#12-glossary)
- [2 Installation](#2-installation)
- [3 Graphical User Interface](#3-graphical-user-interface)
- [4 Copyright](#4-copyright)

# Changelog
| Version | Date | Author | Comment |
| ------- | ---- | ------ | ------- |
| 1.0 | 20.10.2022 | Maris Koch | Created User Manual |

***
# 1 Introduction
## 1.1 Overview
## 1.2 Glossary
- **AAS** - asset administration shell
- **AASX** - file format to store an asset
- **[AASX server]** - server, that can store AAS assets and has a standardized API specified in the GitHub repository
***
# 2 Installation
## 2.1 Software Requirements
To make a server-sided installation, the requirements are:
- a working server, able to serve a HTML file
- the latest release of the software

To access the nameplate generator as a user, the requirements are:
- a state of the art browser, e.g. Firefox or Edge

## 2.1 Installation Process
The nameplate generator is a single-page application with no backend. For installation, only the frontend needs to be served to the user. To install the nameplate generator on a server, download the latest release. Unpack the `.zip` file. The operating server needs to serve the `index.html` file on the desired route. If a user now accesses the website through its browser via the server address, the nameplate generator is served up and is ready to be used.

***
# 3 Graphical User Interface
## 3.1 Start Page
The start page is the entry point for the user. Here it will be introduced into the central control element for the beginning of the workflow, the search bar. In the search bar, the user has to enter the server address of the [AASX server](https://github.com/admin-shell-io/aasx-server) it wishes to get the available assets from. To start the process of fetching data, the user has to press `ENTER` or **click the search icon**. **If the server is not reachable, the user will be notified.** 

If the server is reachable the user will be forwarded to the asset list.

**Image of start page, highlight on search bar**

The dark-/light mode switch toggles the website between a dark- and a light design.

**Image of start page in dark mode and image of start page in light mode**

**The standard forward and backward arrows of the browser work to go back and forth.**

## 3.2 Asset List

After the user inserted an address for a reachable AASX server into the search bar and started the fetching, it will be forwarded to the asset list. The user will be presented a list of all the available assets on the given server. For each entry in the table, there will be the name of the asset displayed. At the top of the asset list is a search bar, which allows the user to search for a specific asset. When clicked on an asset, the user is forwarded to the asset information.

**With the backward arrow, the user gets back to the start page**

**Image of asset list from server admin-shell-io.com**

## 3.3 Asset Information

In the asset information view, the user is presented all the information for the chosen asset. **This includes all the information that will be displayed in the nameplate and further information stored in the asset.** In the asset information view, there is the possibility for the user to download the generated nameplate for the asset.

**Image of BoschPrecisionPSK from admin-shell-io.com - It is a complete asset**

## 3.4 Download Namepalte
There are two download buttons available in the asset view for the user. One downloads the namepalte for the opened asset in `*.svg` file format, the other one downloads the nameplate in `*.png` file format. The user has the possibility to decide, whether he wants the full information in the QR-Code or just the link, forwarding the user to the asset information by the manufacturer. Choosing the reduced information in the QR-Code is useful, when the physical machine of the asset is small and therefore needs a small nameplate.

**Example of download buttons**

***
# 4 Copyright
**MIT License**

Copyright &copy; 2022 Mika Kuge, Maris Koch, Erika Zhang, Adrian Khairi, Sophie Kirschner, Janin Ahlemeyer

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

The software is provided "as is", without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose and noninfringement. In no event shall the authors or copyright holders be liable for any claim, damages or other liability, whether in an action of contract, tort or otherwise, arising from, out of or in connection with the software or the use or other dealings in the software.

[AASX server]: https://github.com/admin-shell-io/aasx-server