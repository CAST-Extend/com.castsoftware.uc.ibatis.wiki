> Target audience: This document is to be used in the use of Extension made available by the Community of CAST Users "Please insert here the name of the Extension" by IT professionals experienced in operating CAST AIP platform for Application analysis.

> Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.

 # 1. Description

This extension analyzes iBatis, MyBatis and iBatis.NET. The Extension should be used in the following situation: iBatis is used to manage the communication to the database.
 ## 1.1 Version

The table below indicates the current version of the Extension and history of versions.

 * Version: 1.0.3
 * Date: 05/03/2017
 * Key Notes: Current Version

 ## 1.2 Use Cases

 * Technology: iBatis
 * Techno Type: JEE, .NET
 * KD: Yes
 * FP Count: Yes
 * Sizing: No
 * Quality: No

 # 2. Compatibility
 ## 2.1 CAST AIP Compatibility

The following table gives the list of CAST AIP configurations where the Extension has been implemented:

 * CAST AIP Release: 7.3.x Where X>=7.3.6
 * Has previously worked: Yes
 * In Version of Extension: 1.0.3

 ## 2.2 Other Technology Compatibility

No additional information is available

 ## 2.3 Recent Implementation

 * 8.0, 8.1, 8.2 at various customers for both JEE and .NET.

 # 3. Prerequisites & Installation
 ## 3.1 Prerequisites

The following table gives the complete list of technical prerequisites to be met before installing the Extension:

 * An installation of any compatible release of CAST AIP (see table above)

 ## 3.2 Installation Instructions
    
 * Download the extension from CAST Extension Downloader
   * The CAST Extension Downloader is provided along with the CAST Installation
 * Install with CAST Server Manager
   * Installing an extension with new CAST Schemas
     * Launch CAST Server Manager from windows start menu and connect to the CAST Storage Service or commercial RDBMS that is hosting your existing CAST schemas.
     * Click Schema Installation or Database Installation on the toolbar
     * Select either Application Analytics platform installation or Additional Analysis platform as per your requirements, then click Next.
     * If you have downloaded any extensions with the CAST Extension Downloader (i.e. you have extensions located in %PROGRAMDATA%\CAST\CAST\Extensions), you will see Select Extension to Install view
     * You now need to choose the Version you would like to install with CAST Server Manager. To do so use the drop down list in the Version column
     * Once extension is selected for installation, click the Next button to continue.
     * The CAST schema installation options will now be displayed.
     * Click to Proceed to start the installation.
     * On completion of the CAST schema installation process, your chosen extensions will also have been installed
   * Installing an extension with existing CAST schemas
     * Launch CAST Server Manager from the Windows Start menu and connect to the CAST Storage Service or commercial RDBMS that is hosting your existing CAST schemas.
     * Existing CAST schemas are listed in the CAST Server Manager window - if they have been installed as a "combined" installation (i.e. all at the same time) then they will be grouped together. Schemas that have been installed separately, will be listed separately.
     * You must install the extensions to all the schemas used by your target Application Simply right click the "combined group" schema and then select Manage Extensions, you will see Select Extension to Install view
     * You now need to choose the Version you would like to install with CAST Server Manager. To do so use the drop down list in the Version column
     * Once extension is selected for installation, click the Next button to continue
     * The CAST schema installation options will now be displayed
     * Click to Proceed to start the installation
     * On completion of the CAST schema installation process, your chosen extensions will also have been installed

 # 4. How to Use
 ## 4.1 Features and Environment

The extension will analyze the iBatis xml files and create corresponding objects defined in them along with links to and from the objects involved in the iBatis framework. Using the extension creates the links from the JEE and/or .NET code to the database. There's no specific configuration to put in place in CMS for this to happen.

 ## 4.2 Analysis Strategy

When the extension is installed, iBatis files will be processed by the JEE and .NET analyzers should they find any.

 ## 4.3 Extension of Technology Coverage, with UA/UI

Not Applicable

 ## 4.4 Documentation History

No additional information is available

 # 5. What Results Can be Expected

See Outputs

 ## 5.1 Outputs

**iBatis**<br>
![](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.ibatis/master/screenshots/iBatis.jpg)

***

**MyBatis**<br>
![](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.ibatis/master/screenshots/MyBatis.jpg)

***

**iBatis.NET**<br>
![](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.ibatis/master/screenshots/iBatis.NET.jpg)

 ## 5.2 Objects

See Outputs

 ## 5.3 Links

See Outputs

 ## 5.4 Quality Rules

No Quality Rules

 # 6. Known Limitations
 ## 6.1 Limitations

None

 ## 6.2 Possible Evolution

None

 # 7. Components Present in the Package

 * iBatisMetaModel.xml - Additional properties storing iBatis information
 * main.py, endApp.py - Python processing of the iBatis files

 # 8. Version of Documentation Used

Version 2.1 of "Extension - Template description page" is used for this document.
