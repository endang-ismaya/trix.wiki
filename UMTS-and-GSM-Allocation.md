# UMTS & GSM Allocation

## UTMS and GSM Allocation are the user interface for:
- Showing how many sectors will be defined on UMTS and GSM
- Showing the sector with connection to RRU, AUG (Antenna Unit Group), SEF (Sector Equipment Group), BBU RiPort, Number of RF Branches
- Each Item in the Allocation will be applicable to each scripts (more detail below)

### UMTS view
<img src="https://user-images.githubusercontent.com/42441496/225665842-4cbb1827-3e5b-49b4-8a49-7cb7332e7bb6.png" alt="drawing" width="800"/>

### GSM View
<img src="https://user-images.githubusercontent.com/42441496/225668641-2559de55-42bc-4044-8978-d0ec1f65bcd5.png" alt="drawing" width="800"/>



## 03_TN Script
On the 03_TN Scripts, the "syncRiPortCandidate" refers to the "BB-RiPort", It will read from the GSM first, then to the UMTS. If both GSM and UTMS have the Same Port for "BB-RiPort" the tool will remove the duplicates.  
<img src="https://user-images.githubusercontent.com/42441496/225669750-d0b114b8-0487-4e7e-bc33-8ca157a74e3d.png" alt="drawing" width="800"/>



