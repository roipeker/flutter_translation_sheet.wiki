## Setup google credentials for your project:
### ... step by step

If the [linked tutorial](https://medium.com/@a.marenkov/how-to-get-credentials-for-google-sheets-456b7e88c430) is outdated, follow this steps:

---

### step 1:
Go to [https://console.developers.google.com/](https://console.developers.google.com/)
![step 1](https://user-images.githubusercontent.com/33768711/127055185-403f8897-b374-418b-9c9b-288666e0885d.png?raw=true "Go to https://console.developers.google.com")


### step 2:
Click the project selector:
![step 2](https://user-images.githubusercontent.com/33768711/127055427-89a55109-c16a-414c-996f-07b74e3e96a2.png?raw=true "Open the projects")

### step 3:
Click an existing project, or click **NEW PROJECT**:
![step 3](https://user-images.githubusercontent.com/33768711/127055430-3a9601d8-7493-4427-9ca5-7566ab28760c.png?raw=true "Create new project")

### step 4:
Give it a name, click **CREATE**:
![step 4](https://user-images.githubusercontent.com/33768711/127055440-1d104a69-9ac1-48da-93c2-7828624c804c.png?raw=true "Create new project")


### step 5:
Wait a few seconds until the project is created, make sure the new project is the current selected one. Then click **ENABLE APIS AND SERVICES**:
![step 5](https://user-images.githubusercontent.com/33768711/127055755-8e7f5ae4-33de-42d1-b359-7a36cbd1c8c7.png?raw=true "Click enable APIs and Services")


Now let's enable Google Drive and Google Sheets.

### step 6:
Search for _"drive"_ ...
![step 6](https://user-images.githubusercontent.com/33768711/127055767-80cb4379-d442-44bf-bec8-bb3e3c9363e9.png?raw=true "Search for google drive")


### step 7:
Click on the "Google Drive API" item
![step 7](https://user-images.githubusercontent.com/33768711/127055772-ca8b1e2c-f8b7-4d40-8971-08e75ed603b1.png?raw=true "Click google drive item")

### step 8:
Click on **ENABLE**:
![step 8](https://user-images.githubusercontent.com/33768711/127055777-17ca8a0c-cd2e-4dd2-a2b0-53122f62529a.png?raw=true "Enable google drive library")


Do the same for Google Sheets now

### step 9:
Search for _"sheet"_ ...
![step 9](https://user-images.githubusercontent.com/33768711/127055879-034e6e64-77c8-4ff1-b92d-dc755529383c.png?raw=true "Search google sheet library")

### step 10:
Click on **ENABLE**:
![step 10](https://user-images.githubusercontent.com/33768711/127055882-2d85979f-5807-42f2-9c8e-850e0cc305ac.png?raw=true "Enable google sheet library")

### step 11:
Click on the hamburger menu:
![step 11](https://user-images.githubusercontent.com/33768711/127055886-0fdb9dda-ae62-4ee6-b7fa-6cd7565d8e7e.png?raw=true "Open Menu")


### step 12:
Inside the menu, open **APIs & Services ›**, and click **Credentials**:
![step 12](https://user-images.githubusercontent.com/33768711/127055890-2d8d8f4f-3389-4219-a847-b20e797bbe1f.png?raw=true "Click Credentials")

## step 13:
Inside **Credentials** section, click on **+ CREATE CREDENTIALS**:
![step 13](https://user-images.githubusercontent.com/33768711/127055896-5e7e529c-d37e-4784-b7c8-7b95c9560681.png?raw=true "Click Create Credentials")

### step 14:
Select the **Service account** from the dropdown:
![step 14](https://user-images.githubusercontent.com/33768711/127056090-ab06ca2d-d8b3-472b-b883-1bef8c419f93.png?raw=true "Select Service Account")

### step 15:
Inside **Service account details**, you just need to provide some account name.
step (1): 
I will use _"fts-flutter"_, then click **CREATE AND CONTINUE**:
![step 15](https://user-images.githubusercontent.com/33768711/127056103-09c3ad02-1dc6-45d5-9409-7bcc2e05c6da.png?raw=true "Add account name")

### step 16:
step (2): 
No need to do anything else, click **CONTINUE**
![step 16](https://user-images.githubusercontent.com/33768711/127056105-dd379ee9-aacf-4143-aa19-55007c9ed2bc.png?raw=true "Click Continue")

### step 17:
step (3): 
No need to do anything else, click **DONE**
![step 17](https://user-images.githubusercontent.com/33768711/127056109-04e4a24a-8e73-4ea5-848e-b475093713bd.png?raw=true "Click Done")

### step 18:
You will see the new item, under the Service Accounts section, click the pen icon to **Edit service account**:
![step 18](https://user-images.githubusercontent.com/33768711/127056112-8246c0d1-89fa-42f9-9c1b-18b3bfbc4a4e.png?raw=true "Click Edit")

### step 19:
On the tab bar, click on **KEYS**:
![step 19](https://user-images.githubusercontent.com/33768711/127056253-d8e46908-4e8c-4751-8769-dce25f90c1a1.png?raw=true "Click KEYS")


### step 20:
On the **Keys** section, click on the **ADD KEY ▼** dropdown, and **Create new key**:
![step 20](https://user-images.githubusercontent.com/33768711/127056257-c756a546-2888-4f20-9e91-556b8f841921.png?raw=true "Click Create new key")


### step 21:
Select "Key type" > **🔘 JSON** and click **CREATE**
![step 21](https://user-images.githubusercontent.com/33768711/127056260-5aa1d5d9-b88a-4530-94e2-37be33645c66.png?raw=true "Select JSON and click Create")

### step 22:
Congratulations! 
You finally have your service credentials to use on any *fts* project. 
![step 22](https://user-images.githubusercontent.com/33768711/127056265-59aed932-9dbd-4e58-926b-92563bd53756.png?raw=true "credentials downloaded.")


### Final thoughts:
Ideally, rename the file to **credentials.json** and put it in some global folder in your computer. You can reuse it on many FTS projects, placing the absolute path to it.