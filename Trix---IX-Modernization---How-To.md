## Main Form
<img src="https://user-images.githubusercontent.com/42441496/218741485-f710baa8-4230-4b8f-90df-d466d7706a24.png" alt="drawing" width="800"/>

## Mandatory
Below is the mandatory input:
- RBS NAME
- HSPA FILE
- PROFILE
- ENM 
- CIQ UMTS or CIQ GSM (Both or at least one of CIQ is available (UMTS Only or GSM Only))

## Get Info
- After all requirements input is full-filled, click the "Get Info" button to fetch some important data to form.  
<img src="https://user-images.githubusercontent.com/42441496/218742726-1acef860-9c51-4d4a-bbe2-e6559ebc3e87.png" alt="drawing" width="800"/>  

--
- If RBS Name is available on the HSPA File, and CIQ the successful message will be shown as below:  
<img src="https://user-images.githubusercontent.com/42441496/218749248-114612c4-6e8f-4243-93de-4f9c33386684.png" alt="drawing" width="800"/>  

--
- If you have the LKF File, you can put the name on the LKF Input, but if you don't you can leave it blank. (for RbsSummary.xml file)
- As this version (v.1.0.0) the sector is reading from the UMTS CIQ, so if the configuration is GSM Only we can put it manually until the next update can read the sector number from GSM CIQ
- The dnPrefix is the combination of RNC and BSC, if you have another configuration, feel free to modify it directly
<img src="https://user-images.githubusercontent.com/42441496/218746857-b5fc116a-5d61-4b2d-925f-628a28005bb9.png" alt="drawing" width="800"/>


--
- BSC must be filled if the configuration has GSM otherwise we make it blank. It is for creating or not creating the RN_GRAN file
- RNC must be filled if the configuration has UMTS otherwise we can make it blank. It is for creating or not creating the RN_WRAN file
<img src="https://user-images.githubusercontent.com/42441496/218746693-40826f6e-76aa-4929-9ceb-22bd00e5889b.png" alt="drawing" width="800"/>

--
- Next, If all the data is correct, we can continue to generate the script by clicking the "Generate Scripts"
- Successful message will be shown as below (All files created as "OK")
<img src="https://user-images.githubusercontent.com/42441496/218749047-084db8dc-8872-483f-b544-5325efe91faa.png" alt="drawing" width="800"/>

--
- The tool will open directly to the created project's folder
- The Times shows how long the tool running.
<img src="https://user-images.githubusercontent.com/42441496/218750128-56af5013-0953-42aa-a43c-c3fc07d8098c.png" alt="drawing" width="800"/>

