# How to Add a new User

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
1. Go to 
[password generator](https://passwordsgenerator.net/)
2. Set password length to 7
3. Include numbers
4. Include lowercase characters
5. Exclude similar characters
6. Generate on your device (do NOT send across the internet)

Remember this password! We will be storing it in the aggregate_Users.csv, plantParameters.csv, and on the aggregate server.

### Updating the plantParameters.csv
* Open plantParameters.csv (located in media folder)
* Put under plantName column the location of the new plant (essentially the login username)
* Enter the new password generated, the number of filters (under nFilters), pH, and acidDosingChemical.

### Updating the aggregate_Users.csv
* Open aggregate_Users.csv
* Navigate to the "Usarios de las plantas" sheet on the bottom of the excel. 
* Add the new plant under "Planta" and add the new generated password under "Contrasena".
