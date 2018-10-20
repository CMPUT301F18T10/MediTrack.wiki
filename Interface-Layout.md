# This is the first Activity when the Software is launched.# 
![mt1a](https://user-images.githubusercontent.com/35233051/47111851-ea2e9b00-d211-11e8-8e4f-2c8a00ea74d4.png)  
A. The account logins use emails. Each account can be both a caretaker or a patient  
B. This is a typical password input with obscured text  
C. If no account exists, an account with the entered email and password will be created. After login, if the user is a caretaker, they will be taken to a list of their patients. If the user is a patient, they will be taken to a list of their problems.  
D. If this radiobutton is checked, the user will login as a caretaker. If not, the user will log in as a patient by default  

# This is the edit profile activity.  
The user is sent here when they press the edit profile button or register for an account  
![profact](https://user-images.githubusercontent.com/35233051/47251783-ec514f00-d3f5-11e8-8940-15584d3c8860.png)
A. Plaintext of patient's username that the patient may edit, only viewable for caretaker  
B. Plaintext of patient's real name that the patient may edit, only viewable for caretaker  
C. Plaintext of patient's email that the patient may edit, only viewable for caretaker  
D. Plaintext of patient's phone number that the patient may edit, only viewable for caretaker  
E. Button to add a caretaker, opens a dialogue box to input a caretaker name  
F. Listview that shows current caretakers  
G. Button to add a body cutout image, allows user to search through pictures saved on his phone and upload them to the app  
H. Listview of current body cutout images, shows the name of the file uploaded
I. Button to save the profile, will fail if any of the inputs are empty of invalid

# This is the patients list activity for Caretakers.#
![mt2a](https://user-images.githubusercontent.com/35233051/47111852-ea2e9b00-d211-11e8-9cc6-4fe54e955364.png)  
A. The title is the name of the current logged in caretaker  
B. The listview contains all the caretaker's current patients. Clicking on an item in the listview takes the user to the patient's list of problems  
C. The floating add button takes the user to a listview of all patients on our server, of which the user may select one to add to the list  


# This is the list of problems for patients and caretakers.#
![mt3a](https://user-images.githubusercontent.com/35233051/47111853-eac73180-d211-11e8-9fc2-c9c9e2050525.png)  
A. The title is the patient's current name  
B. The listview contains the patient's current problems. Including problem name and comment.  
C. The floating add button takes the patient user to an empty problem and adds that problem to the list. This button is hidden for caretakers.  
D. The delete button allows the caretaker user to remove this patient from his list. This button is hidden for patients  


# This is the problem for patients and caretakers. #
![mt4a](https://user-images.githubusercontent.com/35233051/47112175-ccae0100-d212-11e8-9104-65d370eb35de.png)  
A. The title of the problem. It can be edited by the patient but not the caretaker.  
B. The comment for the problem. It can be edited by the patient but not the caretaker.  
C. The listview contains records for the problem, with additional information of timestamp and record comment.  
D. The floating add button takes the patient user to an empty record which is added to the list. This button is hidden for caretakers
E. The floating add button removes this problem's data, including records, and removes it from the problems list. This button is hidden for caretakers.