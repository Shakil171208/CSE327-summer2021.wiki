## Use Case Details   
#### Title: Candidate Panel   

Actor: Candidate    
   
Scenario:    
   
1. Candidate has put his/her name, age, email id, and phone number to create his/her account.   
2. Candidate has put CV so that the admin can verify and accept him/her as a candidate.    
3. Candidate can add promises to compel the voters so that he/she can get elected.
4. Candidate can read/answer questions asked by the voters to clear any issue/confusion.   

Precondition:    

1. Candidates have devices that support internet service.    
2. Candidates have an internet connection.    
3. Candidates are familiar with web browsing and can interact with websites.    
4. Candidates have registered on the system.    
5. Candidates have to log into the system to add promises or read/answer questions.    

Postcondition:    

1. Successful: Candidate has opened & logged in to his/her account successfully.    
2. Unsuccessful: Due to a server problem candidate can’t log in to his/her account. A candidate may see an error message and the system is asking to try again.    

#### Title: Online Vote    

Actor: Voter    

Scenario:   

1. Voter will be given a hash password by the Election supervisor.   
2. Voters have to fill the Voter Identification Number (VIN), password, and hash password areas to log in to the system.         
3. Voter can choose his/her favorite candidate for voting.    

Exception:

1. Too many server requests are not controllable for the server.
2. Too many voters at the same time can cause server traffic.
3. Voter Input error.     

Precondition:    

1. Voters have devices that support internet service.        
2. Voters have an internet connection.        
3. Voters are familiar with web browsing and can interact with websites.        
4. Voters have logged on to the system.    

Postcondition:

1. Successful: The voter has logged in to the system successfully.        
2. Unsuccessful: Due to the overloaded server, voters can’t log in to the system. A voter may see an error message and the system is asking to try again.   

#### Title: Account update   

Actor: Admin   
   
Scenario:    
   
1. An administrator selects the add/delete candidate task from the administrator session options list.    
2. The administrator then selects the appropriate election to add/remove a candidate.    
3. The admin then selects if he/she wants to add or remove a candidate. 
4. If add is selected, the user is then asked to enter the name and personal information about the candidate. 
5. If delete is selected the admin is presented with a list of candidates to delete. The admin selects the desired candidate to be deleted and presses 
   'ok', otherwise pressing 'cancel' to not delete anybody.  
6. When completed the admin is asked if he/she would like to save the changes, If the admin answers "no", the changes are discarded, if the answer is 
   "yes" the changes are saved. 
7. The admin is then returned to the administrator session. 

Exception:    
 
1. Can not select multiple users at once and delete them or add them.   

Precondition:    
   
1. Admin has to has an internet connection.   
2. Admin has to have devices to operate these actions.   
3. Has to be logged in to act on this feature.   

Title: Generate ID and password
    
Actor: Admin    
    
Scenario: 

1. Voters forget their password or ID then they press change password.  
2. The Admin will generate a random password or ID and mail the user that code or ID.    
    
Precondition:   

1. Admin has to get notified that the user asking for a new code.   
2. Admin will generate code through the system and mail the user. Then the user will be able to log in.    
 
Post condition:    
   
1. User can not ask for this feature within 72 hours.    