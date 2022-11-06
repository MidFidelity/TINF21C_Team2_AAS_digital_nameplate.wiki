### Table of Contents
- [1 Introduction](#1-introduction)
  - [1.1 Overview](#11-overview)
  - [1.2 Glossary](#12-glossary)
- [2 Installation](#2-installation)
  - [2.1 Software Requirements](#21-software-requirements)
  - [2.2 Installation Process](#22-installation-process) 
- [3 Graphical User Interface](#3-graphical-user-interface)
  - [3.1 Home Page](#31-home-page)
  - [3.2 Asset List](#32-asset-list)
  - [3.3 Asset Information](#33-asset-information)
  - [3.4 Download Nameplate](#34-download-nameplate)
- [4 Copyright](#4-copyright)

# Changelog
| Version | Date | Author | Comment |
| ------- | ---- | ------ | ------- |
| 1.0 | 20.10.2022 | Maris Koch | Created User Manual |
| 1.1 | 21.10.2022 | Maris Koch | First complete user manual with UI-Sketches |
| 1.2 | 06.11.2022 | Maris Koch | Reworked User Manual with feedback from Adrian Khairi and Erika Zhang |

***
# 1 Introduction
## 1.1 Overview
This project is a nameplate generator for assets of the Asset Administration Shell, also known as “AAS”. The application is able to create graphical illustrations based on the properties provided by the AAS including the ability to generate QR codes according to the DIN standards. Furthermore, a user-friendly frontend application is designed and implemented utilizing React. This includes a start page where the user can enter a server address. After selecting the server, the user is directed to a user interface (UI) listing all the assets available on the server. Additionally, the interface displays the data regarding the asset chosen by the user in an organized and clear structure. A nameplate for the chosen asset can be downloaded in either SVG or PNG format.

## 1.2 Glossary
- **AAS** - Asset Administration Shell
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

## 2.2 Installation Process
The nameplate generator is a single-page application with no backend. For installation, only the frontend needs to be served to the user. To install the nameplate generator on a server, download the latest release. Unpack the *.zip* file. The operating server needs to serve the *index.html* file on the desired route to the user. If a user now accesses the website through its browser, the nameplate generator is served up and is ready to be used.

***
# 3 Graphical User Interface
## 3.1 Home Page
The start page is the entry point for the user. Here the user will be introduced to the central control element for the beginning of the workflow, the search bar. In the search bar, the user has to enter the server address of the [AASX server](https://github.com/admin-shell-io/aasx-server) from which the available assets shall be requested. To start the process of fetching data, the user has to press *enter* or click the search icon. The sun- and moon icon toggle the website between a dark- and a light design. The *About* lettering shows information about what the nameplate generator is. The *Github* lettering yields a link to the GitHub repository of the nameplate generator. If the given server is reachable, the user will be forwarded to the asset list.

If the server is not reachable, the user will be notified.

Take into consideration that the backward arrow is not safe to remain in the design. It might be removed in favour of the standard forward- and backward arrows of the browser.

<img src="https://user-images.githubusercontent.com/95174106/197189412-41f3dd05-b8f4-48a2-9691-7a2e141556a0.PNG" alt="home page in light mode" width="800">

*Home Page in light mode*

<img src="https://user-images.githubusercontent.com/95174106/197189816-5c6e0958-46f1-4261-a85a-e26e293be1c8.PNG" alt="home page in dark mode" width="800">

*Home Page in dark mode*

## 3.2 Asset List

After the user inserted an address for a reachable AASX server into the search bar and started the fetching, it will be forwarded to the asset list. The user will be presented a list of all the available assets on the given server. For each entry in the table, there will be the name of the asset displayed. At the top of the asset list is a search bar, which allows the user to search for a specific asset on that server. The *Server Address* field is for orientation and shows the user which server he is currently fetching the assets from. When clicked on an asset, the user is forwarded to the asset information.

With the backward arrow, the user gets back to the start page.

<img src="https://user-images.githubusercontent.com/95174106/197192041-ce22b48a-e987-4e2d-8501-04d2a1e852fb.PNG" alt="asset list in light mode" width="800">

*Asset List in light mode*

## 3.3 Asset Information

In the asset information view, the user is presented all the information for the chosen asset. This includes all the information that will be included in the nameplate and further information stored in the asset. In the asset information view, there is the possibility for the user to download the generated nameplate for the asset.

<img src="https://user-images.githubusercontent.com/95174106/197192190-cdfb8787-0f44-40a0-809f-dd67da28d201.PNG" alt="asset information in light mode" width="800">

*Asset Information in light mode*

## 3.4 Download Nameplate
There are two download buttons available in the asset view for the user. One downloads the nameplate for the chosen asset in *.svg* file format, the other downloads the nameplate in *.png* file format. The user has the possibility to decide, whether he wants the full information in the QR-Code or just the link, forwarding the user to the asset information by the manufacturer. Choosing the reduced information in the QR-Code is useful, when the physical machine of the asset is small and therefore needs a small nameplate.

![Downloadexample](https://user-images.githubusercontent.com/95174106/197192513-049e6185-fcf1-488f-9e90-68f907dcca89.PNG)

*Example download dialog for nameplates*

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