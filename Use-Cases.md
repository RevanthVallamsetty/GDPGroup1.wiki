# **Use Case Diagram:**
Use case diagram is behavior diagrams which describe a set of actions (use cases) that system or application should or can perform in association with users of the system known as actors. Each use case describes the possible actions of the user and valuable result to the users.

## **Actors:**
* Students
* Faculty (Admin)
* system 

## **Use Cases:**
### Faculty:
* Faculty registration 
* Login 
* Schedule office hours 
* Updating office hours 
* View messages 
* Adding students
* scheduled appointments 
* Alert messages
* Logout


### Student:
* View office hours and alerts 
* Schedule appointment 
* Leave a message to faculty 
* Capturing pictures 

### System:
* Faculty's Google Calendar 


# Use Case Scenarios: #  


## Use case scenario 1:
**Use case name:**    Faculty Registration  
**Story:**            Faculty should create an account to access the system.   
**Primary Actor:**    Faculty  
**Level:**            User goal  
**Scope:**            System level  
**Normal sequences:** 
1. Once the faculty visit the website , he/she can able to see the welcome home page with faculty registration (FR 14) 
2. The faculty was able to create a new account. (FR 15)
3. The application opens registration form that includes Username, email address, password. (FR 16) 
4. Faculty enters details and submits.  
5. The faculty is authenticated based on username and a new account is created for if authentication is a success.(FR 17) 
                 
## Use case scenario 2: 
**Use case name:** Login  
**Story:**	Faculty provides username and password to login. The application authorizes and navigates to faculty dashboard on success.  
**Primary Actor:**	Faculty  
**Level:**	User goal  
**Scope:**	System  
**Normal sequence:**  	
1. Faculty should enter his/her unique user id. (FR 18) 
2. Faculty should enter his/her password.  (FR 18) 
3. On submit, the application should navigate to dashboard if login is a success.(FR 18) 
4. The system will display the home page once logged in. (FR 19) 

## Use case scenario 3: 
**Use case name:** Schedule Office hours  
**Story:**	Faculty should be able to schedule his office hours into the system.<br>
**Primary Actor:**	Faculty  
**Level:**	User goal  
**Scope:**	System  
**Normal sequence:**  	
1.  After login faculty selects schedule office hours that redirects to the schedule page.(FR 24)
2.  In the schedule, page faculty enters his/her office hours and submits.(FR 24, 27)
3.  submitted schedule should be saved to the database and reflected for the student.(FR 38)


## Use case scenario 4:  
**Use case name:** Updating Office hours  
**Story:**	Faculty should be able to update office hours if there is already an entry.<br>
**Primary Actor:**	Faculty  
**Level:**	User goal  
**Scope:**	System  
**Normal sequence:**  	
1.  After login faculty should be able to see scheduled office hours if he/she already created a schedule.(FR 24)
2.  Editing of the existing schedule should be enabled for the faculty. (FR 25, 26)
3.  Faculty saves the updated changes and these should be persisted in the database. (FR 38)
4.  The updated schedule should be reflected for the student.

## Use case scenario 5:  
**Use case name:** View messages  
**Story:**	faculty should be able to view messages left by his/her students.<br>
**Primary Actor:**	Faculty <br>
**Level:**	User goal  
**Scope:**	System  
**Normal sequence:**  	
1.  After login faculty should be able to click on view messages.(FR 31, 32)
2.  The faculty is navigated to view messages page.(FR 32)
3.  List of messages should be displayed to faculty and unread messages should have a different color.(FR 33)
4.  Messages read by faculty should be archived.(FR 33)

## Use case scenario 6:(enhancement)  
**Use case name:** Adding students  
**Story:**	Faculty should be able to add the respective students of the sections he/she teaches
**Primary Actor:**	Faculty  
**Level:**	User goal  
**Scope:**	System  
**Normal sequence:**  	
1.  After login faculty should be able to add students.
2.  Faculty should be able to pull the students based on the sections or add 919# of students either using CSV or excel.
3.  These 919# should be stored in the database.
4.  These are used to match students while booking appointments or leaving messages.

## Use case scenario 7: 
**Use case name:** View office hours and alerts <br>
**Story:**	Student should be able to view office hours and any alerts.<br>
**Primary Actor:**	Student <br>
**Level:**	User goal  
**Scope:**	System  
**Normal sequence:**  	
1.  A student should be able to see office hours of the faculty.(FR 1, 2)
2.  Students should also be able to see the alert messages posted by faculty.(F 1,2 )
3.  A student should be able to do this without login.(FR 1,2)

## Use case scenario 8:
**Use case name:**  Schedule appointment <br>
**Story:**	Student should be able to schedule an appointment.<br>
**Primary Actor:**	Student <br>
**Level:**	User goal  
**Scope:**	System  
**Normal sequence:**  	
1.  A student should be able to schedule an appointment by providing his/her sID.(FR 3,6)
2.  The system should check for conflicts and notify the student if any. (FR 4,7,8)
3.  A mail should be sent to the instructor.(RF 28)

## Use case scenario 9: 
**Use case name:** Leave a message to faculty <br>
**Story:**	Student should be able to leave a message to the instructor in the form of text or video messages<br>
**Primary Actor:**	Student <br>
**Level:**	User goal  
**Scope:**	System  
**Normal sequence:**  	
1.  The student should be able to leave a message to the instructor by providing his/her  sid.(RF 9)<br>
2. Instead of sending the textual message students should able to send video messages to the instructor with his/her 919# number. (RF 10,11)<br>
3.  The message should display on faculty dashboard in messages section. (RF 28)

## Use case scenario 10: <br>
**Use case name:** Capturing pictures of the important papers <br>
**Story:** Student should be able to send the pictures of their important papers to the instructor <br>
**Primary Actor:** Student<br>
**Level:** User goal<br>
**Scope:** System<br>
**Normal sequence:**<br>
1. A traditional method like collecting the papers from the students and maintaining the records makes the instructor work even more difficult instead of maintaining the records manually the  student should able to capture a photo of the paper and send it to the instructor by providing his/ her 919 #.<br> (RF 12)
2. This message should be displayed on a faulty dashboard in the message section. (RF 28)

## Use case scenario 11: <br>
**Use case name:** Faculty views scheduled appointments<br>
**Story:** All the scheduled appointments by the students should be displayed on the  calendar of the instructor with time.<br>
**Primary Actor:** Instructor<br>
**Level:** User goal<br>
**Scope:** System<br>
**Normal sequence :**<br>
Whenever student books for an appointment and if it confirmed it should reflect on the instructor calendar with the time. 

## Use case scenario 12: <br>
**Use case name:** Alert Messages <br>
**Story:** faculty should able to notify the students with messages<br>
**Primary Actor:** Faculty <br>
**Level:** User goal <br>
**Scope:** System <br>
**Normal sequence:**<br>
If the faculty has important message , out of station or sick etc. , he/she should able to notify the student immediately on the notification board. 

## Use case scenario 13:  
**Use case name:** Logout <br>
**Story:**	Faculty clicks on Logout and his/her session is terminated.  
**Primary Actor:**	Faculty  
**Level:**	User goal  
**Scope:**	System  
**Normal sequence:**  	
1.	When Faculty login the user session starts.  
2.	When faculty clicks on logout the user session terminates and navigates back to login.  
3.	On logout click if there are any unsaved changes user should be prompted before ending the session.

## Use case scenario 14: <br>
**Use case name:** Faculty’s Google Calendar  <br> 
**Story:**  students’ scheduled appointments should be synchronized to the Google calendar of the advisor. <br>
**Primary Actor:** system <br>
**Level:** User goal <br>
**Scope:** System <br>
**Normal sequence :** <br>
Student should schedule their appointment by providing their name, email ID and #919. After scheduling, the appointment details of the student is synchronized to the Google calendar.  


# **Diagram:**
![](https://github.com/RevanthVallamsetty/GDPGroup1/blob/master/Office%20Hours.png)
