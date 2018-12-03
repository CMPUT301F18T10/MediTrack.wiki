## Task Basics
**Use Case ID:01.01**

| Item          | Description   |
| ------------- |:-------------:|
| Use Case Name |<p align ="left"> AddProblem|
| Use Case ID     |<p align ="left"> 01.01      |
| Participating Actors |<p align ="left"> Patient, MediTrack   |
|Goal|<p align ="left">Add a new problem|
|Trigger|<p align ="left">User chooses to add a new problem|
|Precondition|<p align ="left">The problem that the user wishes to create does not exist|
|Postcondition|<p align ="left">The problem that the user wished to create exists|
|Basic Flow|<p align ="left">1. User chooses to add a new problem<br> 2. MediTrack prompts user to enter a title, date, and a brief description <br> 3. User fills title, date, and description<br> 4. MediTrack adds a new problem and notify the user of its success|
|Exceptions|<p align ="left">4. Not all fields are fileed<br>4.1 MediTrack informs the user that all fields are required to add a new problem<br>4.2 Returns to step 2 <br> 5. The problem with entered “title” exists <br> 5.1 MediTrack informs the user that it cannot add a problem with the title of an existing problem <br>5.2 Returns to step 2|
|Constraints|<p align ="left">1. The maximum length for a title must be at least 30 characters <br>2. The maximum length for a description must be at least 300 characters|
|Related Artifacts|<p align ="left">US 01.01.01<br>US 01.01.02<br>US 01.01.03<br>US 08.01.01
</p>


**Use Case ID:02.01**

| Item          | Description   |
| ------------- |:-------------:|
| Use Case Name |<p align ="left"> ViewProblems|
| Use Case ID     |<p align ="left"> 02.01      |
| Participating Actors |<p align ="left"> Patient, MediTrack   |
|Goal|<p align ="left">View a list of their problems|
|Trigger|<p align ="left">User logs in|
|Precondition|<p align ="left">User has internet access|
|Postcondition|<p align ="left">A list of problems displayed to the user|
|Basic Flow|<p align ="left">1. User logs in<br> 2. Meditrack displays the main page where a list of problems are shown.|
|Include|<p align ="left">UseCase_LogIn|
|Related Artifacts|<p align ="left">US 01.02.01|
</p>


**Use Case ID:01.03**

| Item          | Description   |
| ------------- |:-------------:|
| Use Case Name |<p align ="left"> EditProblem|
| Use Case ID     |<p align ="left"> 01.03      |
| Participating Actors |<p align ="left"> Patient, MediTrack   |
|Goal|<p align ="left">Edit an existing problem|
|Trigger|<p align ="left">User selects a problem for edit|
|Precondition|<p align ="left">The selected problem is not modified|
|Postcondition|<p align ="left">The selected problem is modified|
|Basic Flow|<p align ="left">1.User chooses a problem to modify<br> 2. MediTrack prompts user to edit its current title, date, and description <br> 3. User selectively modifies one or more fields of the problem<br> 4. MediTrack changes the existing title, date, and description to match user input|
|Exceptions|<p align ="left">4. Not all fields are filled <br>4.1  MediTrack informs the user that all fields are required to modify this problem<br>4.2 Returns to step 2 <br> 5. New title is not unique  <br> 5.1  MediTrack informs the user that title must be unique 4.2 Returns to step 2<br>5.2 Returns to step 2|
|Inclule|<p align="left">UseCase_ViewProblems|
|Related Artifacts|<p align ="left">US 01.03.01
</p>

**Use Case ID:01.03**

| Item          | Description   |
| ------------- |:-------------:|
| Use Case Name |<p align ="left"> DeleteProblem|
| Use Case ID     |<p align ="left"> 01.03      |
| Participating Actors |<p align ="left"> Patient, MediTrack   |
|Goal|<p align ="left">Delete an existing problem|
|Trigger|<p align ="left">User click the delete button for the problem|
|Precondition|<p align ="left">The selected problem exists|
|Postcondition|<p align ="left">The selected problem deleted|
|Basic Flow|<p align ="left">1User logs in<br> 2. User chooses a problem to see its details<br> 3. Meditrack shows the details of that problem<br> 4. User opts to delete the problem<br> 5. Meditrack deletes the problem|
|Inclule|<p align="left">UseCase_LogIn|
|Related Artifacts|<p align ="left">US 01.04.01|
</p>

## Record Details
**Use Case ID:01.02**

| Item          | Description   |
| ------------- |:-------------:|
| Use Case Name |<p align ="left"> AddRecord|
| Use Case ID     |<p align ="left"> 01.02      |
| Participating Actors |<p align ="left"> User (patient), MediTrack   |
|Goal|<p align ="left">To add new record to a particular problem|
|Trigger|<p align ="left">User clicks 'plus' floating action button|
|Precondition|<p align ="left">User has a problem in the list of problems to add a record to|
|Postcondition|<p align ="left">The new record is added to the list of records for the selected problem with a timestamp|
|Basic Flow|<p align ="left">1. User chooses to add a new record to a problem.m<br> 2. MediTrack prompts user to enter a title, comment and a photo. <br> 3. User adds a title, a photo and a comment.<br> 4. Meditrack prompts user to add more photos, a body location and a geo-location to the record.<br> 5.User can add up-to 10 photos, a body location and a geo-location or choose not to enter either or all of these.<br> 6.MediTrack adds the new record to the record list of that problem.|
|Exceptions|<p align ="left">6. User does not fill the either the title or add a photograph<br> 6.1 MediTrack informs the user that a required field is left blank.|
|Constraints|<p align ="left">1.User can only attach up-to 10 photographs|
|Related Artifacts|<p align ="left">US 02.02.01<br>US 02.03.01<br>US 02.04.01<br>US 02.05.01<br>US 02.06.01<br>US 02.08.01
</p>

**Use Case ID: 02.01**

| Item          | Description   |
| ------------- |:-------------:|
| Use Case Name |<p align ="left"> ViewRecord|
| Use Case ID     |<p align ="left">  02.01      |
| Participating Actors |<p align ="left"> User(Patient/Care Provider), MediTrack|
|Goal|<p align ="left"> View an existing record|
|Trigger|<p align ="left">User selects a record to View by selecting a record from the record list of a problem|
|Precondition|<p align ="left"> A record exists in the record list to view|
|Postcondition|<p align ="left">The details of the selected record are visible|
|Basic Flow|<p align ="left">1. User chooses a record to view<br> 2. MediTrack displays all details of the selected record including its title, comments, photos in imageview, a button linked to the body location and geolocation of the problem each. <br> 3. User clicks on the imageview.<br> 4. A slideshow of all the photos of the record is displayed.<br> 5.User clicks on geolocation button.<br> 6.The geolocation of the record is displayed on a map.<br> 7. User clicks on body location button.<br> 8.Body location of the record is displayed on a body location cutout.|
|Exceptions|<p align ="left">5. There is no geolocation for the record<br> 5.1  MediTrack informs the user that there is no geolocation for the record.<br> 7.There is no body location for the record.<br> 7.1 MediTrack informs the user that there is no body location for the record|
|Constraints|<p align ="left">1.User can only attach up-to 10 photographs|
|Related Artifacts|<p align ="left">US 02.01.01<br>US 02.10.01<br>US 10.02.01<br>US 11.04.01|
</p>

**Use Case ID:07.03**

| Item          | Description   |
| ------------- |:-------------:|
| Use Case Name |<p align ="left"> Add a Caregiver Comment (record) to a Patient's Problem|
| Use Case ID     |<p align ="left"> 07.03      |
| Participating Actors |<p align ="left"> Caregiver, MediTrack  |
|Goal|<p align ="left">To add a new caregiver comment to the list of records for the problem|
|Trigger|<p align ="left"> User chooses to add a new caregiver comment|
|Precondition|<p align ="left">The user is logged in as caregiver and arrived at the record screen for the right problem for the right patient|
|Postcondition|<p align ="left">The patient is now added to the list of assigned patients for the caregiver|
|Basic Flow|<p align ="left">1. User selects the "+" floating button<br> 2.MediTrack prompts the user to enter the comment <br> 3. User enters the comment and selects add.<br> 4. MediTrack adds the new caregiver and informs the user of success|
|Include|<p align ="left">UC 07.02|
|Related Artifacts|<p align ="left">US 07.01.03|
</p>

## User Profile
**Use Case ID:03.01**

| Item          | Description   |
| ------------- |:-------------:|
| Use Case Name |<p align ="left"> UserRegistration|
| Use Case ID     |<p align ="left"> 03.01     |
| Participating Actors |<p align ="left"> User (patient/care provider), MediTrack   |
|Goal|<p align ="left"> Register a new account|
|Trigger|<p align ="left">User chooses to sign up for a new account|
|Precondition|<p align ="left"> User account does not exist in “database”
|Postcondition|<p align ="left">User account exists in “database”|
|Basic Flow|<p align ="left">1. User chooses to sign up for an account<br> 2.MediTrack prompts user to enter userid, username, contaction information (email and phone number) and at least two body location photos(front and back).<br> 3. User fills fields and submits for registration<br>4. The body location images are stored locally in the device and in the database.<br>5.MediTrack adds the required account to its “database” and notify user for the success|
|Exceptions|<p align ="left">4. Submitted userid is less than 8 characters<br> 4.1 MediTrack clears the userid field and notify user that the userid needs to be at least 8 characters.<br> 4.2 Returns to step 2<br> 4. Submitted userid is not unique<br> 4.1 MediTrack clears the userid field and notify user that the userid is not unique<br> 4.2 Returns to step 2 <br> 4.One of the fields prompted by MediTrack is not filled<br> 4.1MediTrack notify user that all information must be filled<br> 4.2 Returns to step 2|
|Constraints|<p align ="left">There should be at least two body location pictures.|
|Related Artifacts|<p align ="left">US 03.01.01<br>US 03.01.02<br>US 03.01.03<br>US 11.01.01<br>US 11.03.01<br>US 11.09.01|
</p>

**Use Case ID:08.01**

| Item          | Description   |
| ------------- |:-------------:|
| Use Case Name |<p align ="left"> Log in|
| Use Case ID     |<p align ="left"> 08.01     |
| Participating Actors |<p align ="left"> Patient/Caregiver, MediTrack |
|Goal|<p align ="left">Log into the application|
|Trigger|<p align ="left">User chooses to log in|
|Precondition|<p align ="left">1.The user knows their username<br> 2.User isn't already logged into the application|
|Postcondition|<p align ="left">The user is now logged into the application|
|Basic Flow|<p align ="left">1. User launches the application<br> 2. User enters the username in the first dialog box <br> 3. User does not need a password.<br> 4. If the user is a caregiver, they select the caregiver radio button.<br> 5.The user selects sign in.<br>|
|Exceptions|<p align ="left">5. The user name is invalid<br> 5.1 MediTrack informs the username is not registered.<br> 5.2 Returns to step 2 <br> |
|Alternate Flow|<p align ="left">1. User launches the application in a new device<br> 2. User enters the username in the first dialog box <br> 3. User scans a security code generated during registration.<br> 4. If the user is a caregiver, they select the caregiver radio button.<br> 5.The user selects sign in.<br>|
|Related Artifacts|<p align ="left">US 03.04.01<br>US 03.05.01<br>US 03.07.01|
</p>

**Use Case ID:03.01**

| Item          | Description   |
| ------------- |:-------------:|
| Use Case Name |<p align ="left"> EditPatientInfo|
| Use Case ID     |<p align ="left"> 03.01      |
| Participating Actors |<p align ="left"> Patient, MediTrack  |
|Goal|<p align ="left">Edit the contact information (email address, phone number)|
|Trigger|<p align ="left">User clicks the ‘Edit’ button in the profile page|
|Precondition|<p align ="left">User signed in successfully|
|Postcondition|<p align ="left">The contact information is updated|
|Basic Flow|<p align ="left">1. MediTrack displays the profile<br> 2. User clicks the ‘Edit’ Button. <br> 3. MediTrack prompts user to edit its email address, and phone number or add or delete body location photos.<br> 4. User fills in the email address, and phone number in the correct format.<br>5. User adds new body location images or deletes one or more of the existing body location images <br>6.User clicks ‘Finish’ button.<br> 6.MediTrack updates the contact information.|
|Exceptions|<p align ="left">5. Not all required fields are filled<br> 5.1  MediTrack displays an error.<br> 5.2 System returns to step 3|
|Related Artifacts|<p align ="left">US 02.02.01<br>US 03.02.01<br>US 11.06.01<br>US 11.07.01|
</p>

**Use Case ID: 03.03**

| Item          | Description   |
| ------------- |:-------------:|
| Use Case Name |<p align ="left"> ViewContactInfo|
| Use Case ID     |<p align ="left"> 03.03    |
| Participating Actors |<p align ="left"> User, MediTrack  |
|Goal|<p align ="left">View contact information|
|Trigger|<p align ="left"> User clicks username|
|Precondition|<p align ="left">User is able to view a username on screen|
|Postcondition|<p align ="left">None|
|Basic Flow|<p align ="left">1.User sees a username and clicks it. <br> 2. MediTrack shows contact information for that user to user|
|Related Artifacts|<p align ="left">US 03.03.01
</p>

## Searching

**Use Case ID:04.01**

| Item          | Description   |
| ------------- |:-------------:|
| Use Case Name |<p align ="left"> SearchProblem|
| Use Case ID     |<p align ="left"> 04.01   |
| Participating Actors |<p align ="left"> User (patient/care provider), MediTrack   |
|Goal|<p align ="left">Use keywords to search related problems|
|Trigger|<p align ="left"> User clicks ‘Search’ button|
|Precondition|<p align ="left">User enters at least one keyword|
|Postcondition|<p align ="left">Related problems displayed|
|Basic Flow|<p align ="left">1. MediTrack prompts the user to enter keywords<br> 2. User enters keywords. <br> 3. User selects at least one of checkboxes (‘Keywords’, ‘GeoLocation’, or ’BodyLocation’).<br> 4. User clicks ‘Search’ button.<br> 5.MediTrack displays related results/problems.|
|Exceptions|<p align ="left">4.  User doesn’t provide any keyword<br> 4.1  MediTrack displays an error .<br> 4.2 System returns to step 1 <br> 5. No matching problems <br> 5.1 MediTrack displays an error<br> 5.2 System returns to step 1|
|Constraints|<p align ="left">1.User can only attach up-to 10 photographs|
|Related Artifacts|<p align ="left">US 04.01.01<br>US 04.02.01<br>US 04.03.01|
</p>

## Patient Assigned
**Use Case ID:06.01**

| Item          | Description   |
| ------------- |:-------------:|
| Use Case Name |<p align ="left"> View list of assigned patients|
| Use Case ID     |<p align ="left"> 06.01      |
| Participating Actors |<p align ="left"> Caregiver, MediTrack   |
|Goal|<p align ="left">View a list of patients assigned to the current user|
|Trigger|<p align ="left">User chooses to view the list of patients|
|Precondition|<p align ="left">The user is logged in as caregiver|
|Postcondition|<p align ="left"> The list of patients is visible|
|Basic Flow|<p align ="left">1. User presses the sign in button<br> 2. MediTrack displays a scrollable list of assigned patients|
|Includes|<p align ="left"> UC 01.01|
|Related Artifacts|<p align ="left">US 06.01.01|
</p>


## Care Provider
**Use Case ID: 07.01**

| Item          | Description   |
| ------------- |:-------------:|
| Use Case Name |<p align ="left"> Add Patient|
| Use Case ID     |<p align ="left">  07.01      |
| Participating Actors |<p align ="left"> Caregiver, MediTrack  |
|Goal|<p align ="left">Add a new patient to list of assigned patients|
|Trigger|<p align ="left">User chooses to add a new patient|
|Precondition|<p align ="left">The user is logged in as caregiver and arrived at the patients list screen. The user knows the username of the patient they wish to assign.|
|Postcondition|<p align ="left">The patient is now added to the list of assigned patients for the caregiver.|
|Basic Flow|<p align ="left">1. User chooses to add a patient by selecting the "+" floating button on the list of patients screen<br> 2.User is prompted by MediTrack to enter the username of the patient. <br> 3. User enters the username<br> 4. MediTrack adds the new patient and informs the user of success|
|Exceptions|<p align ="left">3. No such username exists in the database<br> 3.1 MediTrack informs the user that no such patient exists.<br> 3.2 Returns to step 1 <br> 3. The patient username already exists in the caregivers assigned patients list. <br> 3.1 MediTrack informs the user that the patient already exists<br> 3.2 Returns to step 1|
|Alternate Flow|<p align ="left">1. User chooses to add a patient by selecting the "+" floating button on the list of patients screen<br> 2.User is prompted by MediTrack to scan the code. <br> 3. User scans the code shared by the patient.<br> 4. MediTrack adds the new patient and informs the user of success|
|Include|<p align ="left"> UC 01.01|
|Related Artifacts|<p align ="left">US 07.01.01<br>US 03.06.01|
</p>

**Use Case ID:07.02**

| Item          | Description   |
| ------------- |:-------------:|
| Use Case Name |<p align ="left"> Browse List of Problems for an Assigned Patient|
| Use Case ID     |<p align ="left"> 07.02      |
| Participating Actors |<p align ="left"> Caregiver, MediTrack  |
|Goal|<p align ="left">The user can see all the problems added by the specified patient|
|Trigger|<p align ="left">User chooses to view the list of problems for a patient|
|Precondition|<p align ="left">The user is logged in as caregiver and arrived at the patients list screen. The user knows the username of the patient they wish to view problems for.|
|Postcondition|<p align ="left"> A scrollable list of the patient's problems are displayed.|
|Basic Flow|<p align ="left">1. The user scrolls through the list and finds the desired patient<br> 2. MediTrack displays all assigned patients.<br> 3. The user selects the desired patient by selecting the list element.<br> 4. MediTrack displays the problems list screen.<br> 5.If user chooses to view the records in the problem they can select the problem.<br> 5.1 MediTrack displays the record screen for that problem.|
|Include|<p align ="left">UC 01.01<br> UC 06.01|
|Related Artifacts|<p align ="left">US 07.01.021
</p>

**Use Case ID:07.03**

| Item          | Description   |
| ------------- |:-------------:|
| Use Case Name |<p align ="left"> Add a Caregiver Comment (record) to a Patient's Problem|
| Use Case ID     |<p align ="left"> 07.03      |
| Participating Actors |<p align ="left"> Caregiver, MediTrack   |
|Goal|<p align ="left">To add a new caregiver comment to the list of records for the problem|
|Trigger|<p align ="left"> User chooses to add a new caregiver comment|
|Precondition|<p align ="left">The user is logged in as caregiver and arrived at the record screen for the right problem for the right patient|
|Postcondition|<p align ="left">The patient is now added to the list of assigned patients for the caregiver.|
|Basic Flow|<p align ="left">1. User selects the "+" floating button<br> 2. MediTrack prompts the user to enter the comment. <br> 3. User enters the comment and selects add.<br> 4. MediTrack adds the new caregiver and informs the user of success|
|Include|<p align="left"> UC 07.02 
|Related Artifacts|<p align ="left">US 07.01.03
</p>

## Offline behavior
No dedicated use case.  (Covered by other test cases.)


## Photographs
**Use Case ID:09.01**

| Item          | Description   |
| ------------- |:-------------:|
| Use Case Name |<p align ="left"> AttachPhotographs|
| Use Case ID     |<p align ="left"> 09.01      |
| Participating Actors |<p align ="left">  User (patient/care provider),Sys admin, MediTrack|
|Goal|<p align ="left">Attach photographs as further viewable details to a record of patient|
|Trigger|<p align ="left">User clicks ‘Browse’ button|
|Precondition|<p align ="left">User had taken a picture for a record|
|Postcondition|<p align ="left">The uploaded photograph had been attached to a record.|
|Basic Flow|<p align ="left">1. MediTrack prompts the user to attach one or more photographs to a record of the user.<br> 2. User selects photographs from albums. <br> 3. User uploads selected photographs.<br> 4. MediTrack attacths uploaded photographs with a record.|
|Exceptions|<p align ="left">4. User attach inappropriate photographs of a body part to a record.<br> 5  Attached the photograph exists in the user’s record.<br> 5.1 MediTrack informs the user that it cannot be attacted.<br> 5.2 Retern to Step 2|
|Constraints|<p align ="left">1.User attachs more than 10 photographs<br> 2. The attached photograph exceeds 65536 bytes in size.|
|Related Artifacts|<p align ="left">US 09.01.01<br>US 09.01.02<br>US 09.02.01<br>US 09.02.01|
</p>


## Geolocation and Maps
**Use Case ID:10.01**

| Item          | Description   |
| ------------- |:-------------:|
| Use Case Name |<p align ="left"> AddGeoLocation|
| Use Case ID     |<p align ="left"> 01.02      |
| Participating Actors |<p align ="left"> User (patient), MediTrack  |
|Goal|<p align ="left">To add a Geo Location to a particular record|
|Trigger|<p align ="left">User clicks 'add GPS' button|
|Precondition|<p align ="left">User has a record in the list of records to add a Geo location to|
|Postcondition|<p align ="left">The Geo Location is added to the selected record|
|Basic Flow|<p align ="left">1. UUser chooses to add a geo location to a record.<br> 2. User clicks the 'add GPS' button. <br> 3. UUser selects a point on the map to add as the Geo Location.<br> 4. The selected point is added as the Geo location for the record<br>|
|Constraints|<p align ="left">1.User can only attach one Geo Location for a record|
|Related Artifacts|<p align ="left">US 10.01.01|
</p>

**Use Case ID:10.01**

| Item          | Description   |
| ------------- |:-------------:|
| Use Case Name |<p align ="left"> ViewMap|
| Use Case ID     |<p align ="left"> 10.01     |
| Participating Actors |<p align ="left"> User (patient/care provider), MediTrack   |
|Goal|<p align ="left">To view all the Geo Locations for a patient on a map|
|Trigger|<p align ="left"> User selects 'maps' in the menu in the problem list activity of a patient|
|Precondition|<p align ="left">User has at least one patient in the patient list to select from|
|Postcondition|<p align ="left">All the locations from all the records of that patient are displayed on a map|
|Basic Flow|<p align ="left">1. User selects 'maps' in the menu in the problem list activity of a patient.<br> 2. All the locations from all the records of that patient are displayed on a map to the user.|
|Exceptions|<p align ="left">2. There is no location stored in any record for that patient<br> 2.1 MAn empty map is displayed..|
|Related Artifacts|<p align ="left">US 10.03.01|
</p>

**Use Case ID: 12.01**

| Item          | Description   |
| ------------- |:-------------:|
| Use Case Name |<p align ="left"> RecordsMapView|
| Use Case ID     |<p align ="left">  12.01      |
| Participating Actors |<p align ="left"> User (patient/care provider),MediTrack   |
|Goal|<p align ="left">View records regarding its geo-locations on the map.|
|Trigger|<p align ="left">User clicks ‘VIEW IN MAP’ button|
|Precondition|<p align ="left">User had created records|
|Postcondition|<p align ="left">Records appears on the google map|
|Basic Flow|<p align ="left">1.MediTrack prompts the user to view records.<br> 2. User clicks the view button.<br> 3. MediTrack informs these records on an interactive map.|
|Constraints|<p align ="left">1.All records must contains geo-locations.|
|Related Artifacts|<p align ="left">US Wow factor|
</p>


## Body-locations
**Use Case ID: 11.01**

| Item          | Description   |
| ------------- |:-------------:|
| Use Case Name |<p align ="left"> AddBodyLocation|
| Use Case ID     |<p align ="left">  11.01     |
| Participating Actors |<p align ="left">  User (patient), MediTrack   |
|Goal|<p align ="left">To add a Body Location to a particular record|
|Trigger|<p align ="left">User clicks 'add Body Location' button|
|Precondition|<p align ="left"> User has a record in the list of records to add a Body location to|
|Postcondition|<p align ="left"> The Body Location is added to the selected record|
|Basic Flow|<p align ="left">1. User chooses to add a body location to a record.<br> 2. User clicks the 'add Body Location' button <br> 3.User selects a point on the body-location photo to add as the body Location or selects a body location from the existing body locations.<br> 4. If User selects a new point, user labels the selected point as a particular part of the body.<br> 5.The selected point is saved as the labelled part and is added as the body location for the record|
|Related Artifacts|<p align ="left">US 11.02.01<br>US 11.05.01<br>US 11.08.01|










  
 