---
title: "Free Software for Aeronautics"
url: /AeroSoft/
date: 2021-11-28T18:08:05+01:00
draft: false
categories:
- Software
tags:
- Aeronautic	
- Aerodynamic
- Propeller
- Software
---
This post presents some interresting tools for aeronautic studies.  
_Note: For several cases, I provide the binaries and documentation files. The main objective is not to spoil work issued by other people but to maitain the tools available even if the original website disappear. This is espacially true for "old" and non updated software.  
If you'are the original author and don't appreciate this pratice, please contact me._

## Propeller
### PROP_DESIGN
_website:_ https://propdesign.jimdofree.com/  
_file:_ [PROP_DESIGN](documents/PROP_DESIGN.zip) - for the last version available consult the official websiste.  
PROP_DESIGN is open source, public domain, aircraft propeller design software. Although intended for traditional aircraft propellers, PROP_DESIGN supports:  
- Axial Flow Fans
- Counter-rotating Propellers
- Electric Ducted Fans - EDFs
- Geared Turbofans - GTFs
- Open Rotors
- Propfans
- Turbofans (both Rotors and Stators)
- Ultra-High Bypass Engines - UHBs
- Unducted Fans - UDFs

### PropCalc
_website:_ http://www.drivecalc.de/PropCalc/
Freeware to computes propeller performances with a givern geometry. 

### CCBlade
_website:_ https://github.com/byuflowlab/CCBlade.jl  
CCBlade is a Julia software using the blade element momentum method for propellers and turbines.

### JBlade
_website:_ https://sites.google.com/site/joaomorgado23/Home
_file:_ [JBlade v17](documents/jblade/JBLADE_v17.rar) - for the last version available consult the official websiste.  
JBLADE is an open-source propeller design and analysis code written in the Qt® programming language. The code is based on David Marten’s QBLADE and André Deperrois’ XFLR5.  
The airfoil performance figures needed for the blades simulation come from QBLADE’s coupling with the open-source code XFOIL. This integration, which is also being improved, allows the fast design of custom airfoils and computation of their polars.

### CRotor
_website:_ http://www.esotec.org/sw/crotor.html  
_files:_ [CROTOR v755es1.3 linux & win32 + documentation](documents/CROTOR_v755es1.3.zip)  
CRotor is the continuity of Xrotor. It is opensource. 

### DFDC Ducted Fan Design Code v070-ES3.3
_website:_ http://www.esotec.org/sw/DFDC.html#download  
_file:_ [DFDC 070es33 linux & win32 + documentation](documents/DFDC_070es33.zip)  
This is a consolidated version of the DFDC v0.70. It remains an unfinished version but it is robust enough for usage.

### ESPROP
_website:_ http://www.esotec.org/sw/esprop.html  
_file:_ [ESPROP 08W win + documentation](documents/Esprop08w.zip)  
The system has two chief applications:
1. The propeller designer seeking to directly compare competing designs over a wide range of operating conditions.
2. The propeller manufacturer (or buyer) seeking to select the optimum existing blade for a specific application.  

ESPROP databases can be built from any blade geometry that has been loaded into XROTOR, over any range of operating parameters for which XROTOR will converge solutions.

### XRotor
_website:_ http://web.mit.edu/drela/Public/web/xrotor/  
_files:_  
- [XROTOR 7.55 linux / Fortran 77](documents/Xrotor7.55.tar.gz)  
- [XROTOR 7.55 documentation](documents/xrotor_doc.txt)  

XROTOR is an interactive program for the design and analysis of ducted and free-tip propellers and windmills.  
XROTOR is quite hold (last update 2011). But it remains a reference.
_Note: The source code for XROTOR itself is the same for Unix and Win32. The plot library directory (plotlib) has a separate win32 subdirectory. See all the README files for more info. Win32 Notes: Interaction with Win32 XROTOR is through a DOS-type text console window. Some of Microsoft's Win32 OS'es (Win95/98/ME) have limitations on # of lines in a console window and cannot fully display XROTOR menus or output. Win95/98/ME also have other shortcomings with regard to resource usage and stability although XROTOR runs under these OS'es. Windows NT, Win2000 and Windows XP are the recommended Win32 platforms._

### DFDC Ducted Fan Design Code - Whirlwind
_website:_ http://web.mit.edu/drela/Public/web/dfdc/  
_files:_  
- [DFDC v070 Linux & Win32 + documentation](documents/DFDC_v070.zip)
- [Whirlwind 9-30-2005](documents/Whirlwind_9-30-2005.zip)  
DFDC performs simulation for Ducted fan design, including bloackag/loss and thrust/pwer prediction.  The project is unfinished.  
DFDC is a command line tool. Whirlwind is an independent Win32 graphical front-end for the Ducted Fan Design Code (DFDC) software package that is "wrapped around" the DFDC DLL.  
Both are quite hold (last update 2005).

## Qprop
_website:_ http://web.mit.edu/drela/Public/web/qprop/  
_file:_ [QPROP 1.22 linux & win32 + documentation](documents/QProp1.22.zip)  
QPROP is an analysis program for predicting the performance of propeller-motor or windmill-generator combinations. QMIL is a companion propeller/windmill design program.

## Aerodynamic

### Flow5
_website:_ https://flow5.tech/  
This is the continuity of the XFLR5 project, unfortunately it is not an opensource project. It is a potential flow solver with built-in pre- and post processing functionalities. Its purpose is to make preliminary designs of wings, planes and sails reliable, fast and user-friendly.

### XFLR5
_website:_ http://www.xflr5.tech/xflr5.htm  
_file:_ [xflr5 6.53 win64](documents/xflr5_6.53_win64.zip) - for the last version available consult the official websiste.  
XFLR5 is an analysis tool for airfoils, wings and planes operating at low Reynolds Numbers. It includes:
- XFoil's Direct and Inverse analysis capabilities
- Wing design and analysis capabilities based on the Lifiting Line Theory, on the Vortex Lattice Method, and on a 3D Panel Method

### OpenVSP
_website:_ http://openvsp.org/  
_file:_ [OpenVSP 3.25 win64](documents/OpenVSP-3.25.0-win64-Python3.6.zip)  
OpenVSP is a parametric aircraft geometry tool. OpenVSP allows the user to create a 3D model of an aircraft defined by common engineering parameters. This model can be processed into formats suitable for engineering analysis.
The predecessors to OpenVSP have been developed by J.R. Gloudemans and others for NASA since the early 1990's. On January 10 2012, OpenVSP was released as an open source project under the NASA Open Source Agreement (NOSA) version 1.3.

## Other
### SUAVE
_website:_ https://suave.stanford.edu/  
SUAVE is a conceptual level aircraft design environment built with the ability to analyze and optimize both conventional and unconventional designs. This capability is achieved in part by allowing analysis information for aircraft to be drawn from multiple sources. Many other software tools for aircraft conceptual design rely on fixed empirical correlations and other handbook approximation. SUAVE instead provides a framework that can be used to design aircraft featuring advanced technologies by augmenting relevant correlations with physics-based methods.