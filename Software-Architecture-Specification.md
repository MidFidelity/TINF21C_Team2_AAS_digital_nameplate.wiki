## Version Control

|Version|Date|Author|Comment|
|-----|-----------|------------|---------------------|
|1.0|01.10.2022|Mika Kuge|Initialize and create a first draft of the SAS|
|1.1|13.10.2022|Mika Kuge|Refinement based on Adrian Khairi’s review|
|1.2|17.10.2022|Mika Kuge|Refinement based on Erika Zhang’s review|
|1.3|22.10.2022|Mika Kuge|Adding diagrams|
|1.4|23.10.2022|Mika Kuge|Refinement based on Adrian Khairi’s - and Erika Zhang’s review|
|1.5|03.11.2022|Mika Kuge|Refinement based on customer review|
|2.0|09.05.2022|Mika Kuge|Added missing information|

## Table of contents
1. [Introduction](#intro)
2. [Scope](#scope)
3. [System Overview](#so)
    - 3.1 [System Environment](#sye)
    - 3.2 [Software Environment](#soe)
    - 3.3 [Quality Attributes](#qa)
        * 3.3.1 [Maintainability](#ma)
        * 3.3.2 [Performance](#pe)
        * 3.3.3 [Compatibility](#co)
        * 3.3.4 [Reliability](#re)
4. [Architecture](#ar)
    - 4.1 [Architectural Concept](#arc)
    - 4.2 [Architectural Model](#am)
5. [System design](#sd)
6. [Product Perspective](#pp)
    - 6.1 [User Interfaces](#ui)
    - 6.2 [Hardware Interface](#hi)
    - 6.3 [Software Interfaces](#si)
    - 6.4 [Communication Interface](#ci)
7. [Subsystem specification](#ss)
    - 7.1 [MOD01 Web interface](#71-mod01-web-interface-)
    - 7.2 [MOD02 Data Acquisition](#72-mod02-data-acquisition-)
    - 7.3 [MOD03 Nameplate generation](#73-mod03-nameplate-generation-)
8. [Technical Concept](#tc)
    - 8.1 [Single-page application](#spa)
    - 8.2 [Component-based development](#cbd)
    - 8.3 [Deployment](#d)
    - 8.4 [Data validation](#dv)
    - 8.5 [Exception handling](#eh)
    - 8.6 [Asynchronous communication](#asc)
9. [References](#ref)

## 1 Introduction <a name="intro"></a>

The purpose of this document is to provide a detailed description of the software architecture for the digital nameplate generator by focusing on four key quality attributes: Maintainability, performance, compatibility and reliability. These attributes were selected from the ISO/IEC 25010 quality model based on their importance in the design and development of the application

## 2 Scope <a name="scope"></a>

The digital nameplate generator creates nameplates for assets managed in an Asset Administration Shell, also known as “AAS”. Assets eligible for a nameplate, contain a section of data that describes the most important aspects of the asset including but not limited to information about the manufacturer, serial number, year of production and product markings. An AAS Server can be accessed via a REST-API to obtain the stored data.\
A web application shall be created that can fetch data using the REST-API and generate a digital nameplate according to the DIN standard . This application shall consist of a backend that fetches the data and creates the digital nameplate. In addition to that a user-friendly frontend, which displays the generated nameplate as well as all nameplate data that was received from the server, shall be developed. This way a user has the possibility to confirm that their asset contains correct and complete data. Furthermore, the user can download the generated nameplate in the SVG or PNG format. The application shall be tested to confirm reliability, maintainability, performance and compatibility.

## 3 System Overview <a name="so"></a>

## 3.1 System Environment <a name="sye"></a>

The generator shall be implemented as a web application, therefore a web browser capable of running JavaScript is necessary. The browser acts as the execution environment for the website that can be served by a Hypertext Transfer Protocol (Secure), also known as HTTP(S), server. A connection to an AAS Server is also needed, as the generator itself does not contain any asset information but fetches it via the REST-API provided by a separate AAS-Server.

## 3.2 Software Environment <a name="soe"></a>

The frontend shall be developed using the React framework v18.2.0, which is an open-source JavaScript library for building user interfaces (UI). In the release process, the proprietary code for the framework will be translated into HTML, JavaScript and CSS. This ensures that the code can be read by a web browser without the need for special installations for the user. For the translation, node.js is used, which is an open-source JavaScript runtime environment. 
The backend shall use the HTML5 fetch API to get all the necessary data from the server. The data format used to transfer and further process the data is JSON.

## 3.3 Quality Attributes <a name="qa"></a>

![image](https://user-images.githubusercontent.com/96543571/200065988-093f5547-bb61-4ef3-bbbe-8630680f0a55.png)

*Figure 3.1 Software Product Quality Model*


## 3.3.1 Maintainability <a name="ma"></a>

This attribute describes how efficiently the software can be modified for its improvement or adaptation.

**Modularity**: How well the system is broken into discrete compartments to reduce complexity and ensure minimal impacts on other components, when changing one. This aspect can be facilitated by disintegrating the main objective into smaller subgoals, thus separating the system into subsystems.

**Modifiability**: Describes the degree to which a product or system can be effectively and efficiently modified without causing defects or decreasing the product quality. By creating modules, the code for the subsystems shall be a separate entity. Additionally, the code shall be divided into multiple components and classes hence changing one component or class shall have a minimal effect on other classes and components.

**Testability**: Describes how well test criteria can be established and applied to determine whether they were met.

## 3.3.2 Performance <a name="pe"></a>

Moving on to the next characteristic which represents the product’s performance relative to the amount of resources applied under predefined conditions.

**Time behaviour**: The latency, meaning the time spent responding to an event, for instance the average page load time that should be well below seven seconds.

## 3.3.3 Compatibility <a name="co"></a>

The quality goal compatibility describes the degree to which the system can exchange information with the AAS-Server and the interaction with different execution environments and hardware. Meaning the web application should run on multiple browsers and devices, for instance, laptop and smartphone.

**Interoperability**: Defines the degree of two or more systems exchanging information and using said information, e.g. generating nameplates and QR-codes based on the asset data acquired through the REST-API from the AAS-server.

## 3.3.4 Reliability <a name="re"></a>
 
Moreover, the criterion reliability defines the ability of the system to continue operating under predefined conditions for a specified period of time.

**Maturity**: It describes how well the software meets standards and requirements during regular operation.

**Availability**: This characteristic outlines whether the user can access the application that should be available at any given time.

## 4 Architecture <a name="ar"></a>

## 4.1 Architectural Concept <a name="arc"></a>

![image](https://user-images.githubusercontent.com/96543571/200066072-99d46eae-5673-4766-ae3e-36448aee6ef6.png)

*Figure 4.1: Client Model Deployment Diagram*

One main objective of the project is to create a front-end application utilizing the JavaScript library React. The UI will be built using Hypertext Markup Language (HTML), JavaScript (JS) and Cascading Style Sheets (CSS).
The web browser of the client shall act as an execution environment and load the application through HTTP(S) from a web server. Asset data will be requested from an AAS-Server using the REST-API provided by the server. All requests will be sent from the browser running the web application.

## 4.2 Architectural Model <a name="am"></a>

![image](https://user-images.githubusercontent.com/96543571/200066125-40f5017b-46d9-45b8-8cdc-4183700ea99b.png)

*Figure 4.2:  Layered Architecture Diagram*


The layered architecture diagram illustrates the logical architecture which describe the technical processes based on the system objectives and the user’s requirements.
The presentation layer is responsible for any interaction between the user and the software. Thus, it is in charge of displaying information as well as acquiring the user’s input and presenting the outcome of processes of further layers. The business layer contains objects that execute the business processes. It is the result of the project’s objectives. To get the information needed by the business layer, the persistence layer containing the AAS-Server requests and the data refinement, must access the Database layer containing the AAS-Server.

## 5 System design <a name="sd"></a>

The following model 5.1 illustrates the technical architecture which outlines the implementation of the logical architecture. It provides a reference model for the implementation of the system in terms of components, classes and data storage. The figure is a class diagram of the UI’s system design. The diagram depicts the classes the system shall contain as well as their connections to each other. Components that only serve a design function are omitted from this diagram to not clutter it. Additionally, all the classes illustrated in the UI box are for the implementation of the frontend while the classes portrayed outside of it belong to the back end and are responsible for the fetching of the data. Below the figure, a table containing the class name, a short description of its function is provided to further explain the diagram as well as displaying the organization of the source code by linking it to its storage location. Since it is only a protoytpe, some of the components haven't been implemented yet and are therefore marked with not yet implemented (NYI).

![image](https://user-images.githubusercontent.com/96543571/200066175-f46ee8fe-ff03-4f6c-9bd3-157c5dcb7db9.png)

*Figure 5.1: UI class diagram*

|Class name|Description|Covered Requirements and Use Cases|Source Code location|
|-----|--------------------|------------------------|---------------------|
|App|The Root of the frontend. It shall contain all further elements of the frontend. Additionally, it shall contain the current state of the application|DNG.USER.001 User-friendly|[App.js](https://github.com/mk28/TINF21C_Team2_AAS_digital_nameplate/blob/main/APPLICATION/src/App.js)|
|NavBar|The navigation bar shall contain the back button, the home and about button and lastly, a link to the GitHub project. The navigation bar shall accompany the user on every page.|DNG.USER.001 User-friendly|[Navbar.js](https://github.com/mk28/TINF21C_Team2_AAS_digital_nameplate/blob/main/APPLICATION/src/Navigation/Navbar.js)|
|Router|The router shall enable changing the content of the website according to the location in the URL bar of the browser||React internal|
|AboutView|This shall contain more information related to the project such as the license information.|DNG.LIC.001 License|[AboutView](https://github.com/mk28/TINF21C_Team2_AAS_digital_nameplate/blob/main/APPLICATION/src/AboutPage/AboutView.js)|
|HomeView|The home view shall contain the start page of the application. It shall be shown as a user opens the website.|UC01 Select a Server|[HomeView.js](https://github.com/mk28/TINF21C_Team2_AAS_digital_nameplate/blob/main/APPLICATION/src/Homescreen/HomeView.js)|
|ListView|The list view shall contain the asset list and a search bar to search for an asset by name.|<p>UC02 Browse the Server</p> <p>UC03 Select and view an asset</p>|[ListView.js](https://github.com/mk28/TINF21C_Team2_AAS_digital_nameplate/blob/main/APPLICATION/src/AssetList/ListView.js)|
|AssetView|After selecting an asset, the user shall be led to the asset view, which displays all the necessary data about the chosen asset.|<p>UC03 Select and view an asset</p> <p>UC04 Download in SVG format</p> <p>UC05 Download in PNG format</p> <p>DNG.GUI.002 Download menu for SVG and PNG format</p>|[AssetView.js](https://github.com/mk28/TINF21C_Team2_AAS_digital_nameplate/blob/main/APPLICATION/src/AssetView/AssetView.js)|
|SearchBar|<p>The search bar shall acquire and pass the user input to the backend. It shall have an autocomplete function.</p><p>The server search bar shall display a list of previously visited servers.</p>|<p>DNG.GUI.003 Search functionality</p> <p>UC01 Select a Server</p>|[Searchbar](https://github.com/mk28/TINF21C_Team2_AAS_digital_nameplate/blob/main/APPLICATION/src/Searchbar.js)|
|AssetList|This dynamically generated list shall contain all the assets of the chosen server.|<p>UC02 Browse the Server</p> <p>UC03 Select and view an asset</p>|[AssetList.js](https://github.com/mk28/TINF21C_Team2_AAS_digital_nameplate/blob/main/APPLICATION/src/AssetList/AssetList.js)|
|AssetImage|This shall contain a photo of the selected asset, given that the server contains such an image.|UC03 Select and view an asset|[AssetData.js](https://github.com/mk28/TINF21C_Team2_AAS_digital_nameplate/blob/main/APPLICATION/src/AssetView/AssetData.js)|
|AssetData|This object shall display all data of the chosen asset in text form. It shall also signal if crucial data is missing.|<p>UC03 Select and view an asset</p> <p>DNG.REL.001 Reliability</p>|[AssetData.js](https://github.com/mk28/TINF21C_Team2_AAS_digital_nameplate/blob/main/APPLICATION/src/AssetView/AssetData.js)|
|AssetListElement|This shall contain the name of one asset in the AssetList.|UC03 Select and view an asset|[AssetListElement.js](https://github.com/mk28/TINF21C_Team2_AAS_digital_nameplate/blob/main/APPLICATION/src/AssetList/AssetListElement.js)|
|AAS-Server Request|This class shall implement methods to get data from the AAS-Server via the HTML5 fetch-API.|<p>UC01 Select a Server</p> <p>UC02 Browse the Server</p> <p>UC03 Select and view an asset</p>|[DataExtractor.js](https://github.com/mk28/TINF21C_Team2_AAS_digital_nameplate/blob/main/APPLICATION/src/DataRetrival/DataExtractor.js)|
|DataRefinement|The data from the server response shall be refined, filtered, checked for missing crucial data and brought into a standard internal format.|DNG.REL.001 Reliability|[DataRefinery.js](https://github.com/mk28/TINF21C_Team2_AAS_digital_nameplate/blob/main/APPLICATION/src/DataRetrival/DataRefinery.js)|
|NameplateGenerator|This class shall generate the nameplate for a chosen asset.|DNG.GUI.006 Nameplate generator|[NameplateGenerator](https://github.com/mk28/TINF21C_Team2_AAS_digital_nameplate/blob/main/APPLICATION/src/NameplateGeneration/NameplateGenerator.js)
|QRCodeGenerator|This class shall generate the QR-code needed for generating the nameplate.|DNG.GUI.005 QR-code generator|[NameplateGenerator](https://github.com/mk28/TINF21C_Team2_AAS_digital_nameplate/blob/main/APPLICATION/src/NameplateGeneration/NameplateGenerator.js)|

## 6 Product Perspective <a name="pp"></a>

## 6.1 User Interface <a name="ui"></a>

A graphical user interface (GUI) consisting of a home, table and detail page need to be designed and created. It shall be coherent, e.g., using terminology effortlessly understood by the intended users or rather the target group as well as consisting of a dynamic design meaning it shall adapt to different screen sizes, e.g. smart phone and laptop. The user shall easily recognize sections of the GUI with the assistance of visual cues such as arrows, bold fonts and highlighting.
The interface has to be consistent, e.g., the buttons and formulations have to be the same throughout the pages. Additionally, the interface shall be compatible to multiple browsers, e.g., Chrome, Firefox and Edge.

## 6.2 Hardware Interface <a name="hi"></a>

Since the application runs using the internet, it requires the aptitude to connect to it. Additionally, it shall support most devices by running on smart phone as well as computers.

## 6.3 Software Interface <a name="si"></a>

The system shall use React v18.2.0 and request the data using HTML5 fetch API. The single page front-end application shall be built using HTML, JS and CSS. Source and destination format of data include JSON.

## 6.4 Communication Interface <a name="ci"></a>

The communication architecture abides the client-server model thus employing a REST-compliant web service. The system shall use the HTTP(S) for communication over the internet.

## 7 Subsystem specification <a name="ss"></a>

The three main modules are web interface, data acquisition and nameplate generation. Since there shall be a more detailed version of the module documentation in the GitHub Wiki, this chapter shall only shortly describe the modules. The modules are outlined using a subsystem specification ID, the requirements that are covered by the module as well as the service and interfaces. Additionally, it will contain external data, storage location and module documentation with a link to the GitHub Wiki, which will be added later on.

## 7.1 MOD01 Web interface <a name="MOD01"></a>

|Subsystem specification ID|MOD01|
|-------------|--------------------|
|System requirements covered|<p>DNG.GUI.001</p> <p>DNG.GUI.002</p> <p>DNG.GUI.003 </p> <p>DNG.USER.001</p> <p>DNG.GUI.004 </p> <p>DNG.GUI.007</p>|
|Service|<p>The web interface contains the dark and light mode button that enables the user to toggle between a dark and light color theme. A back button which the user can use to navigate to the previous view. Additionally, it contains a home and an about button. Thus, the user can directly be forwarded to the start page and about page.</p><p>Further Buttons and input fields allow the user to interact with the page according to the current state of the page</p>|
|Interfaces|UI, hardware, software, communication|
|External data|none|
|Storage location|[src](https://github.com/mk28/TINF21C_Team2_AAS_digital_nameplate/tree/main/APPLICATION/src)|
|Module documentation|[MOD01 Web Interface](https://github.com/mk28/TINF21C_Team2_AAS_digital_nameplate/wiki/MOD01-Web-Interface)|

## 7.2 MOD02 Data Acquisition <a name="MOD02"></a>

|Subsystem specification ID|MOD02|
|-------------|--------------------|
|System requirements covered|<p>DNG.GUI.003</p> <p>DNG.GUI.005</p> <p>DNG.REL.001</p> <p>DNG.PERF.001</p>|
|Service|The application must request all asset data form an AAS-Server using its REST-API interface. The different datasets needed for the website to work are implemented in this module. On request the server sends more data than necessary to generate a digital nameplate. Therefore, the raw data from the server must be filtered and checked for completeness and errors to allow further processing in the generation of the nameplate and display of the data.|
|Interfaces|UI, hardware, software|
|External data|<p>Asset list</p> <p>Asset data</p>|
|Storage location|[DataRetrival](https://github.com/mk28/TINF21C_Team2_AAS_digital_nameplate/tree/main/APPLICATION/src/DataRetrival)|
|Module documentation|[MOD02 Data Acquisition](https://github.com/mk28/TINF21C_Team2_AAS_digital_nameplate/wiki/MOD02-Data-Acquisition)|

## 7.3 MOD03 Nameplate generation <a name="MOD03"></a>

|Subsystem specification ID|MOD03|
|-------------|--------------------|
|System requirements covered|<p>DNG.GUI.005</p> <p>DNG.GUI.006</p>|
|Service|It generates a nameplate corresponding to the DIN standard . It contains general Information, warning signs, certificates and a QR-code.|
|Interfaces|UI, hardware|
|External data|Asset data|
|Storage location|[NameplateGeneration](https://github.com/mk28/TINF21C_Team2_AAS_digital_nameplate/tree/main/APPLICATION/src/NameplateGeneration)|
|Module documentation|[MOD03 Nameplate Generation](https://github.com/mk28/TINF21C_Team2_AAS_digital_nameplate/wiki/MOD03-Nameplate-Generation)|

## 8 Technical Concept <a name="tc"></a>

## 8.1 Single-page application <a name="spa"></a>

The web application shall only contain one HTML page. The content of the page is updated according to the current state of the site and user input. This way the website does not have to be reloaded on input or state change. Data from the server will be loaded into the view as soon as it is available.

## 8.2 Component-based development <a name="cbd"></a>

React is a component-based JavaScript framework. This enables the creation of simple components that later form a complex UI. This concept ensures a high maintainability since the components are separated and barely affect each other, thus changes to one component can be made without causing errors to occur in another one. Furthermore, it increases efficiency through the reduction of repetitive code as the components are reusable.
 
## 8.3 Deployment <a name="d"></a>

The compiled project shall be hosted on a http(s) server, it does not require an extraordinary infrastructure except providing HTML, CSS and JS to the user.

## 8.4 Data validation <a name="dv"></a>

The data is refined by structuring and filtering it. If a nameplate is generated while information is missing the user is notified about an incomplete nameplate.

## 8.5 Exception handling <a name="eh"></a>

To prevent errors by user input, user input is validated before it is processed. If an error occurs i.e., because the AAS-Server does not respond or the requested data contains errors, the user will be notified about the problem and if possible given hints on how to fix the problem.

## 8.6 Asynchronous communication <a name="asc"></a>

The web browser shall load the information and generate the QR-code and nameplate asynchronously. This increases perceived performance, the website does not become unresponsive on loading data and the user can view the data while the QR-code and the nameplate are still being generated.

## 9 References <a name="ref"></a>

[1] 	ISO25000, „ISO/IEC 25010,“ [Online]. Available: https://iso25000.com/index.php/en/iso-25000-standards/iso-25010. [ Accessed on 01.10.2022].\
[2] 	DIN, „DIN VDE V 0170-100 VDE V 0170-100:2021-02 Digitales Typenschild - Teil 100: Digitale Produktkennzeichnung,“ 02. 2021. [Online]. Available: https://www.vde-verlag.de/normen/0100615/din-vde-v-0170-100-vde-v-0170-100-2021-02.html. [ Accessed on 01.10.2022].\
[3] 	W3Schools, „What is React?,“ [Online]. Available: https://www.w3schools.com/whatis/whatis_react.asp. [Accessed on  28.09.2022].





