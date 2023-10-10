## 2023/10/10 @v2.2.2
- Json Update
New SW approved on modernization sites:

On "ix_QC_850_21.Q1" profile UPDATED.

sitebasic.json:
Beginning of administrativeState deleted. With new mdoernization SW (RadioNode CXP9024418/15 R74F19 23.Q2) this part of the script does not run in BBU.
On project folder sitebasic beginning of administrativeState is deleted.

03_tn.json:
NGS "administrativeState" setted as LOCKED. BBU is not enabled on lab without NGS "administrativeState" being locked.

nodeinfo.json:
With new SW (ENM1/2/3) "upgradePackageName" updated as "RadioNode CXP9024418/15 R74F19 23.Q2"

node_identifier.json:
    "node_identifier" updated taken from ENMs
        "ENM1": "3897-061-849" - UPDATED
        "ENM2": "3897-061-849" - UPDATED
        "ENM3": "3897-061-849" - UPDATED
        "NETCO": "21.Q3-R32A14" - NO INFORMATION with new SW
        "TEAMNET": "21.Q4-R38A30" - NO INFORMATION with new SW

## 2023/09/27 @v2.2.2
- Update EUtranCellFDD::rachRootSequence suffix


## 2023/07/28 @v2.2.1
- Remove Testing for CellDef
- Fix calculation for latitude and longitude
- Fix getting URA/ UMTS URA header
- Fix getting IUB name from rbsId/Sitename

## 2023/07/20 @v2.1.9
- New Tool: CellDef Single added for TESTING

## 2023/07/19 @v2.1.8
- New Tool: CellDef BULK added for TESTING

## 2023/07/07 @v2.1.7
- Microcells
  - Update MC_MME_Manual_Def_Gonderme.mos with logic and use template

## 2023/07/05 @v2.1.4
- Microcells
  - Remove Tag "Testing Purposed"
  - Add MC_MME_Manual_Def_Gonderme.mos (constant for now)
  - Combine Template with "Modernization Tool"

## 2023/07/04 @v2.1.3
- Microcells
  - Fix Error Messages when eNodeB in the template is not available in the CIQ

## 2023/07/04 @v2.1.2
- Microcells
  - Update the "Generate By" naming on Script_Updated.mos

## 2023/06/29 @v2.1.0 & 2.1.1
- Microcells
  - Add multiple RND CIQs Input Feature
  - Error Features when eNBName in the template has no data in CIQ
  - Add 2nd_Scripts/Script_Updated.mos
  - 2nd_Scripts/Synchronization_RadioEquipmentClock.mos

## 2023/06/23 @v2.0.9
- Add MicroCells Feature for TESTING
![image](https://github.com/endang-ismaya/trix/assets/42441496/b87cfe4a-1da5-481c-8014-a87bf4dcef51)


## 2023/06/08 @v2.0.8
- Fix Error for GSM Only looking for RNC Name on HSPA_DATA
- Red Highlight when RNC Name is Empty
![image](https://github.com/endang-ismaya/trix/assets/42441496/907babc0-ac70-4ad9-8917-e37163ebd489)


## 2023/06/08 @v2.0.7
- Remove "REGION" Selection
- Remove TRIX_Template Column
  - HSPA_DATA
    - Location
    - Node Type
    - RNC Name
    - BSC Name
  - GSM_DATA
    - band
  - UMTS_DATA
    - rbsid  

> HSPA_DATA
![image](https://github.com/endang-ismaya/trix/assets/42441496/f057928e-7a10-4428-bda7-07fbab890084)

> GSM_DATA  
![image](https://github.com/endang-ismaya/trix/assets/42441496/90b8ba71-b86d-48f3-8cd2-00b9cb24de3a)

> UMTS_DATA  
![image](https://github.com/endang-ismaya/trix/assets/42441496/6d9d7946-180e-43fd-b291-fd812fe14da2)


## 2023/06/07 @v2.0.6
- Fix NodePort not taken from HSPA_DATA column "Port Speed"
- Fix configuredMaxTxPower not taken from GSM_DATA column "configuredMaxTxPower"
- Remove ENM, arfcnMin, and arfcnMax Columns on GSM_DATA, below is the new GSM_DATA
![image](https://github.com/endang-ismaya/trix/assets/42441496/859eaaf7-12ea-4442-9fd3-26a6ae05c140)
- Remove the Speed (Mbps) column on HSPA_DATA  
![image](https://github.com/endang-ismaya/trix/assets/42441496/6d8eecfb-bec6-44fc-aed1-ddbcc594935f)



## 2023/06/06 @v2.0.5
- Adding .zip files to the result folder  
![image](https://github.com/endang-ismaya/trix/assets/42441496/c7ca2604-2015-4dae-82d7-077e19a75f48)

- Update GSM1900/850 condition in the tool
    - 03 TN Script
        - maxHsRate
            - 1900: 470  
            - 850: 10000

        - maxActivateThr
            - 1900: 65535
            - 850: 1

    - 05 WRAN
        - OperatingBand
            - 850: 5
            - 1900: 2

        - powerSharingMaxTransmissionPower
            - 850: 478
            - 1900: 530

## 2023/06/05 @v2.0.4
- Update geoDatum, the value now taken from TRIX_Template UMTS_DATA's sheet

## 2023/06/01 @v2.0.0
- Start using TRIX_Template, remove CIQ and HSPA as input reference
![image](https://github.com/endang-ismaya/trix/assets/42441496/68670d05-2107-482c-a1a8-1a8d8953389c)


## 2023/04/05 @v1.1.6
- Get RNC NAME (based on rbsId) from UMTS CIQ Sheet 'EUL'
- If there is no information on sheet 'EUL', RNC, ENM, and DnPrefix will be 'UNDEFINED', and all text boxes will be in RED
![image](https://user-images.githubusercontent.com/42441496/229990682-4db19020-3ab3-4ab4-8a2b-ffcf353052a7.png)



## 2023/03/31 @v1.1.5
- Add AuPort Allocation on UMTS Allocation  
![image](https://user-images.githubusercontent.com/42441496/229075724-daf316d2-d01c-4ed8-a6d9-92cc6029095c.png)


## 2023/03/27 @v1.1.4
- Add Logic for several case longitude and latitude cases (mix CIQ values)
- Add logic for the "Comments" column in CIQ for Port A, B, C, and D only - found a case on UMTS1900 Indoor
![image](https://user-images.githubusercontent.com/42441496/227881071-edbca527-8cd7-45e3-8d6f-8cf328036fd3.png)


## 2023/03/13 @v1.1.3
- Please be informed that you need to update the 04_rn_gran.json first for all profile
- Add UMTS and GSM Allocation for Port Customization
- Detail of UMTS/GSM Allocation: https://github.com/endang-ismaya/trix/wiki/UMTS-and-GSM-Allocation

## 2023/03/10 @v1.1.0
- Fix Latitude for NB area which uses "."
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