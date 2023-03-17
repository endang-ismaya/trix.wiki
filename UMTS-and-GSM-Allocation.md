## UTMS and GSM Allocation are the user interface for:
- Showing how many sectors will be defined on UMTS and GSM
- Showing the sector with connection to RRU, AUG (Antenna Unit Group), SEF (Sector Equipment Group), BBU RiPort, Number of RF Branches
- Each Item in the Allocation will be applicable to each scripts (more detail below)

### GSM View
<img src="https://user-images.githubusercontent.com/42441496/225668641-2559de55-42bc-4044-8978-d0ec1f65bcd5.png" alt="drawing" width="800"/>


### UMTS View
<img src="https://user-images.githubusercontent.com/42441496/225665842-4cbb1827-3e5b-49b4-8a49-7cb7332e7bb6.png" alt="drawing" width="800"/>

## 03_TN Script
On the 03_TN Scripts, the "syncRiPortCandidate" refers to the "BB-RiPort", It will read from the GSM first, then to the UMTS. If both GSM and UTMS have the Same Port for "BB-RiPort" the tool will remove the duplicates.  
![image](https://user-images.githubusercontent.com/42441496/225698832-dd5f462c-fcdf-4759-958f-d678612cdc60.png)

## 04_RN_GRAN Script
It only works for "GSM SECTOR ALLOCATION" and the "\<GsmSector\>" element is connected as per the below picture.
![image](https://user-images.githubusercontent.com/42441496/225697684-4bbbf7bf-cb32-4a4f-8ecd-8d7f9b440caa.png)


## SiteEquipment/RbsEquipment Script
It will create the numbers of RRUs based on the number of "RRU-ID", The GSM will count first then the UMTS.
![image](https://user-images.githubusercontent.com/42441496/225844220-a9b63266-470e-4500-8666-714183f9e1ec.png)

AntennaUnitGroup will also be based on AUG-ID GSM & UMTS  
RfBranch is created based on "RF-Branches" GSM & UMTS
![image](https://user-images.githubusercontent.com/42441496/225857853-22c53b5f-a88f-4471-9e76-eaf3bb3c88a0.png)

Rilink connection to the script is as below
![image](https://user-images.githubusercontent.com/42441496/225864676-e165a477-c382-4be1-9b31-cad30efdab60.png)

And below is the connection to the SectorEquipment
![image](https://user-images.githubusercontent.com/42441496/225877369-8d6fb02b-8f2e-4dad-9701-8c4b9507d4f0.png)

## rru_r.txt Script
![image](https://user-images.githubusercontent.com/42441496/225884833-470a9cc7-715b-4ae6-b873-9aa5419f099e.png)

