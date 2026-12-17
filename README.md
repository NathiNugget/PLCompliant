# PLCompliant

This project is for reading firmware versions on embedded PLCs in industrial environments aiding in enumeration of the OT-network. As such, the project may assist in NIS2-compliance. 
You need .NET Runtime 9 installed for the current release, however this changes in an upcoming release.  

## Upcoming release
A current inner-source release will be released in next month. It includes EtherNet/IP-enumeration as well as several changes to the network-stack of the app. 
<br>As such, scanning will potentially take a longer time, but brings higher stability to the app as well as being less stressful for the network being enumerated.

## Sponsors
The upcoming release is possible thanks to the following sponsors: 

[![Egede ApS](https://img.shields.io/badge/Egede-d80100?style=for-the-badge)](https://egede.co/)
[![FFV](https://img.shields.io/badge/FFV-86be58?style=for-the-badge)](https://ffv.dk/)
[![ICSRange](https://img.shields.io/badge/ICSRange-ed691b?style=for-the-badge)](https://www.icsrange.com/) <br>
<a href="https://egede.co/"><img src="PLCompliant/media/egede.png" height="100px"></a>
<a href="https://ffv.dk/"><img src="PLCompliant/media/ffv.png" height="100px"></a> <a href="https://www.icsrange.com/"><img src="PLCompliant/media/icsrange.png" height="100px" display="inline"></a><br>


## How the application looks 
This is how the application looks while running.
It has a single window and opens built-in Windows directory selector for choosing destination for scan-results. 
![GIF-view of running app](PLCompliant/media/output.gif)

## Debugging or cloning the project
If you want to test or debug the application, please clone the repository to %USERPROFILE%/source/repos on your Windows system (or just your user directory if cloning using Visual Studio's built in Git manager). If you want to properly run the application, unit tests or UI test automation, please program a Modicon M340 and set it to IP 192.168.123.100 as well as a Siemens S7-PLC with a 1200-series CPU and set it to IP 192.168.123.99.
To run unit tests and UI automation tests, download and run [Windows Application Driver (x64)](https://github.com/microsoft/WinAppDriver/releases) (dependency to drive the tests.) 

## Config of logging
If you want to have more or less verbose logging than the standard setting, "critical", please go configure `logging_level` inside `bin\Debug\net9.0-windows\config.xml` OR `bin\Release\net9.0-windows\config.xml`. <br> 
Please try out any of available options below: 
>* verbose
>* warning
>* error
>* all
>* critical (default)
>* off

## Downloading and running the application
If you'd rather just attempt running it for yourself, please download [release 1.1](https://github.com/NathiNugget/PLCompliant/releases/download/1.1/PLCompliant_v1.1.zip) and run either the Release or Debug build inside, the choice is yours :)  

### Debug-build
>Please run **PLCompliant-exe** inside `bin\Debug\net9.0-windows` if you want debug-flags.
### Release-build 
>Run **PLCompliant.exe** inside `bin\Release\net9.0-windows` if you want to run the official release build. 

## Docs
XML-based documentation inside Visual Studio is available.

