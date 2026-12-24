# iPad Air 1 iPadOS 14
Experimental iPadOS 14 Port for iPad Air 1

Made by Hassan Mougib and Meta AI

# What is this?
iPad Air 1 (A7 chip) was stuck on iOS 12.5.8 forever.


This project tries to bring iPadOS 14 to iPad Air 1.


Target: iPadOS 14.0


Original: iOS 12.5.8

# Device
- Model: iPad Air 1
  
- Model number: A1474

  
- Chip: Apple A7

  
- RAM: 1GB

# Source Versions
- iOS 12.5.8 - iPad Air 1 - We will take the SEP + Battery and Button Drivers from it
  
- iPadOS 14.0 - iPad Mini 4 - We will take the Kernel from it
  
- iPadOS 14.0 - iPad Air 2 - We will take the rest of the Drivers from it


# Setup
- Create main folder: Project
  
- Inside it, create 7 folders:
  
    - 1_Original_IPSW
      
    - 2_Kernel
 
      
    - 3_SEP
 
      
    - 4_Drivers
 
      
    - 5_Custom_IPSW
 
      
    - 6_Logs
 
      
    - 7_builds


- Download 3 IPSW files and put them in 1_Original_IPSW

  
- Download Flash Tool + extraction tools ipsw and img4

  
- Download Text Editor

# Extract the Kernel
- Rename the IPSW to `.zip` and extract it
  
- Extract the Kernel of iPadOS 14.0 and put it in 2_Kernel

  
- Extract the Kernel of iOS 12.5.8 for comparison

# Modify the Kernel
- Open Kernel files with Text Editor
  
- Take iPadOS 14.0 Kernel and edit it:

  
- Remove A8 chip support and add A7 chip support

  
- Edit the Device Tree to accept the old device

  
- Edit RAM From 2 to 1

  
- Save it in 2_Kernel / Kernel_Modified

# SEP
- Take SEP of iOS 12.5.8 as it is, we won't touch it
  
- Put it in 3_SEP

# Drivers
- Take Display, Touch and Wi-Fi Drivers from iPadOS 14.0

- Take Battery and Button Drivers from iOS 12.5.8

  
- Open them with Text Editor if they need editing

  
- Put them in 4_Drivers

# Build the IPSW
- Copy IPSW of iPadOS 14.0 from 1_Original_IPSW and extract it inside Build

- Copy the Modified Kernel from 2_Kernel / Kernel_Modified and replace the old Kernel inside Build


- Copy Drivers from 4_Drivers and replace the old Drivers inside Build

  
- Copy SEP from 3_SEP and replace the SEP inside Build


- Select all files inside Build > Compress > Rename to `.ipsw`


- Put the final file `Custom_14.0.ipsw` in 5_Custom_IPSW

# Tools
- Legacy iOS Kit
  
- Meta AI

- iPad Air 1

# Status

Experimental - Not tested yet - iPad not available

# Creator & Contributors
- Hassan Mougib - 13 Years Old Developer And Creator
    
- Yiğit Ocak - Contributor

- Meta AI - AI Assistant

## Support This Project

If you find this project helpful and want to support ongoing development, you can send a contribution via InstaPay:


 InstaPay Mobile Number: +20 1116647488 


Thank you for your support


# Warning

This is experimental and NOT tested on a real device yet. Flashing a modified IPSW can brick your iPad permanently 


Do not try this unless you understand the risk
