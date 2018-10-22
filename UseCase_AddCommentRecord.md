Use Case Name: AddCommentRecord

Participating Actors： User (Care Provider), MediTrack

Goal: to add a record comment to a problem 

Trigger: User selects a problem to add record comment to from the problem list of a patient

Precondition: A problem exists in the problem list to add record comment to

Postcondition: The record comment has been added to the problem

Basic Flow:                                                                                          
1.User chooses to add a record comment to a problem.                                                                                          
2.MediTrack prompts user to enter a comment.                                                                                          
3.User adds a comment.                                                                                          
4.A new record comment is added to the problem records.                                                                                          


Exceptions:                                                                                          
6. User does not fill the comment field                                                                                          
6.1 MediTrack informs the user that a required field is left blank.                                                                                          


Related Artifacts:                                                                                          
US 02.07.01