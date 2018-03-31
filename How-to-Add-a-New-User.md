## Things to be Familiar With
### plantParameters.csv
* Located in the post.odkForms github
* This is where the usernames, passwords, number of filters, pH, and acidDosing
data is located. The form reads data from this to format questions.

### aggregate_Users
* Located in the POST Google Drive.
* This excel contains two sheets: **aggregate_users.csv** and **Usarios de las plantas** 
* The **aggregate_users.csv** acts as the Users & Capabilities page
* The **Usarios de las plantas** acts as the official passwords page. This contains the definitive list of usernames and passwords that the operators use! This is linked to the POST website under "instalar post datos".

### COLLECT Form
* Located in the post.odkForms github
* This is the file that builds the form. There are three sheets: *survey*, *choices*, and *settings*.

  * The *survey* sheet contains the questions, the data types, and certain conditions for each question.
  * The *choices* sheet contains the multiple choice answers
  * The *setting* sheet has the version number and the language.
Learn more [here](http://xlsform.org/)  

## Steps to Adding a User:
### Create a Password for the New Plant
Name of the plant should be in camelCase
* Go to 
[password generator](https://passwordsgenerator.net/?length=7&symbols=0&numbers=1&lowercase=1&uppercase=0&similar=1&ambiguous=0&client=1&autoselect=0)
* Click "Generate Password". (Do not touch any of the conditions; we have already set them)
Remember this password! We will be storing it in the aggregate_Users.csv, plantParameters.csv, and on the aggregate server.

### Updating the plantParameters.csv
* Open plantParameters.csv (located in media folder)
* Put under plantName column the location of the new plant (essentially the login username)
* Enter the new password generated, the number of filters (under nFilters), pH, and acidDosingChemical.

### Updating the aggregate_Users.csv
* Open aggregate_Users.csv
* Navigate to the "Usarios de las plantas" sheet on the bottom of the excel. 
* Add the new plant under "Planta" and add the new generated password under "Contrasena".

### Change the Current Form Version

In order to upload the new plantParameters.csv onto the server, you also need
to upload the current (or new if that is the case) form. If you are uploading
a current form, you need to:
1. Open the file and navigate to the settings sheet.
2. Replace the current version number with a new one 
3. Use XLSform Offline to convert the form to an xml
* The format is: yearmonthday**versionnumber** ex: 20180321**05** 

*Make sure you increment the version number each time you change it.*

### Upload 

1. Log onto the development server
2. Go to the Form Management tab and select Add New Form
3. Upload your form xml file
4. In the Optional Media file(s), pick you plantParameters.csv and hit Upload!

#### Adding to the Server
1. After it successfully uploads, go to the SiteAdmin tab.
2. Scroll down to the Add Users box and type in the new usernames
3. Once that is done, enter the password for each of them by clicking change password
4. Click "Data Collector" for the new plant added.

#### Test it
Use your app and log in using a new user that you added. Make sure the form 
works and that everything is there. 

### Push onto the Development Branch
If you are sure that everything works, push the files you changed onto the development branch. 

### Merge onto the Master Branch
Use Github to merge the development branch onto the master branch by...
1. Go to the development branch
2. Click **New pull request**
3. Make sure it looks like

 base: master <- compare: development.

4. Type a title and description for the pull request
5. Click **Create pull request**


*Only merge onto the master branch if you are sure the form is functioning properly and has no errors!*

### Put on the Production Server
Similarly, upload the changed forms like how you did it for the development server

*WARNING: this will affect the form that the operators are currently using at this moment. If there is a problem with it, please contact your advisor immediately*