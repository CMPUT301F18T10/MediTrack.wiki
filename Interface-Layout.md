# This is the first Activity when the Software is launched.# 
![loginpage](https://user-images.githubusercontent.com/35233051/47251841-1c4d2200-d3f7-11e8-950c-69fa46dec683.png)   
A. Email input plaintext. The account logins use emails. Each account can be both a caretaker or a patient.  
B. Password input plaintext. The user may have a password for his account, it is a typical password box with masked characters.  
C. This button attempts to sign in using the info specified above. If successful, it will take the user to either his patients list or his problem list depending on whether they are logged in as a patient or caretaker.  
D. This button pulls the above sign in info and creates a new account with the email and password. It then brings the user to the profile page activity where they are required to fill in remaining details before completing registration. 

# This is the edit profile activity.  
The user is sent here when they press the edit profile button or register for an account  
![profact](https://user-images.githubusercontent.com/35233051/47251783-ec514f00-d3f5-11e8-8940-15584d3c8860.png)  
A. Plaintext of patient's username that the patient may edit, only viewable for caretaker  
B. Plaintext of patient's real name that the patient may edit, only viewable for caretaker  
C. Plaintext of patient's email that the patient may edit, only viewable for caretaker  
D. Plaintext of patient's phone number that the patient may edit, only viewable for caretaker  
E. Button to add a caretaker, opens a dialogue box to input a caretaker name. Only visible for patient.  
F. Listview that shows current caretakers. Clicking on a caretaker removes it.  
G. Button to add a body cutout image, allows user to search through pictures saved on his phone and upload them to the app. Only visible for patient.    
H. Listview of current body cutout images, shows the name of the file uploaded. Clicking on a filename removes it.  
I. Button to save the profile, will fail if any of the inputs are empty of invalid  

# This is the patients list activity for Caretakers.#
![mt2a](https://user-images.githubusercontent.com/35233051/47111852-ea2e9b00-d211-11e8-9cc6-4fe54e955364.png)  
A. The title is the name of the current logged in caretaker  
B. The listview contains all the caretaker's current patients. Clicking on an item in the listview takes the user to the patient's list of problems  
C. The floating add button takes the user to a listview of all patients on our server, of which the user may select one to add to the list  


# This is the list of problems for patients and caretakers.#
![problst](https://user-images.githubusercontent.com/35233051/47251990-0c830d00-d3fa-11e8-98e5-b7a2b000533f.png)

A. The title is the patient's real name.  
B. A listview which contains all the patient's current problems. Clicking on an item in the list view will take the user to a problem activity containing the listed problem.  
C. A delete button that is only visible for caretakers. Deletes this patient from his patient list and returns to previous activity.  
D. The profile button that takes the user to this patient's profile/contact information.  
E. The search button that takes the user to the search activity.  
F. The add problem button that is only visible for patients. Creates a new problem and takes the user to a new activity to view and edit that problem.  


# This is the problem for patients and caretakers. #
![mt4a](https://user-images.githubusercontent.com/35233051/47112175-ccae0100-d212-11e8-9104-65d370eb35de.png)  
A. The title of the problem. It can be edited by the patient but not the caretaker.  
B. The comment for the problem. It can be edited by the patient but not the caretaker.  
C. The listview contains records for the problem, with additional information of timestamp and record comment.  
D. The floating add button takes the patient user to an empty record which is added to the list. This button is hidden for caretakers
E. The floating add button removes this problem's data, including records, and removes it from the problems list. This button is hidden for caretakers.