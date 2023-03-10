## 2023/03/10 @v1.1.0
- Fix Latitude for NB area which use "."
- Fix RiPort error on TN and SiteEquipment Script

## 2023/03/10 @v1.0.9
- Update Error Message for:
  - RBS Name is empty
  - Either 2G CIQ or 3G Ciq path is not valid
  - HSPA filepath is not valid
  - RNC Data in HSPA is Empty
  - RBS Name is not found in HSPA File

## 2023/03/06 @v1.0.8
### Pre-requisite for using v108
- add [tnd_info.json](https://filedn.eu/lKDljpPY4mHBX5lCraEuI6m/trix/tnd_info.json) into C:\irs\trix\general
- overwrite [sitebasic.json](https://filedn.eu/lKDljpPY4mHBX5lCraEuI6m/trix/sitebasic.json) on C:\irs\trix\ix_rogers_modernization_21.Q1
- overwrite [nodeinfo.json](https://filedn.eu/lKDljpPY4mHBX5lCraEuI6m/trix/nodeinfo.json) on C:\irs\trix\ix_rogers_modernization_21.Q1

![image](https://user-images.githubusercontent.com/42441496/223092229-4dff65da-1765-4cc5-b233-60ce1022e2a1.png)
![image](https://user-images.githubusercontent.com/42441496/223092412-dffb35e8-bf99-4d95-8d81-0b51a338bfb0.png)


What's changed
- Using the table below for UMTS-GSM case  
![image](https://user-images.githubusercontent.com/42441496/223091178-b9b510c6-13ad-48a5-85df-0a45dfca338a.png)

- Add warning if there is no NTP IP in the PWO file, the IP is getting from C:\irs\trix\general\tnd_info.json
![image](https://user-images.githubusercontent.com/42441496/223091631-d6a8f3a0-824c-484b-82ec-039359650ff3.png)




## 2023/03/02 @v1.0.6
### Before you start the v106 tool, you need to overwrite/update the "04_rn_gran.json" with the update file (right-click and save link as) [04_rn_gran.json](https://filedn.eu/lKDljpPY4mHBX5lCraEuI6m/trix/04_rn_gran.json) to the profile folder! to fix the SectorEquipment Number on RN_GRAN_SCRIPT
![image](https://user-images.githubusercontent.com/42441496/222383564-620cb8ed-6d0c-4886-8b8e-63196b427b10.png)

What's changed:
- Fix Sector reading from UMTS CIQ
- Add leading "0" for NodeBSectorCarrier::BeamDirection to 3 digit
- Add notification if ABIS or IUB IP is not available (empty) in the PWO file and make a "RED" background color for the IP that is using "DUMMY IP/DATA"
 
![image](https://user-images.githubusercontent.com/42441496/222385514-d32fe00e-b56c-408d-90fb-c84d0f7feb34.png)

<img src="https://user-images.githubusercontent.com/42441496/222385565-0b0a6402-1ff5-4cf7-9168-d0b04eedcb11.png" alt="drawing" width="800"/>

## 2023/02/23 @v1.0.5
- UI Adjustment
- Fix Error when Version Check Server is down

## 2023/02/15 @v1.0.2
- Add Checking Sector when GSM Only / CIQ UMTS is not provided through GSM CIQ
- Add logic for RN_GRAN and RN_WRAN file  
  if GSM CIQ is not provided then the RN_GRAN file is not created  
  if UMTS CIQ is not provided then the RN_WRAN file is not created  

## 2023/02/14 v1.0.1
- Adding UI Height for Full HD Resolution

## 2023/02/14 v1.0.0
- First Release