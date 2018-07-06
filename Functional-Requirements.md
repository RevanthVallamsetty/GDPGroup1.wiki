## **System requirements:**
| FR S.No | Description | Use case |
|------|---------------------|-----|
||**# User Functional Requirements:**||
|1<a id="FR1"></a>| The system MUST display their availability status indicator all the time|[4](https://github.com/RevanthVallamsetty/GDPGroup1/wiki/Use-Cases#use-case-scenario-4),[7](https://github.com/RevanthVallamsetty/GDPGroup1/wiki/Use-Cases#use-case-scenario-7)|
|2| The system MUST display professors schedule up to date.|[7](https://github.com/RevanthVallamsetty/GDPGroup1/wiki/Use-Cases#use-case-scenario-7)|
|3| The system MUST provide an option to book an appointment at a particular time and date|[8](https://github.com/RevanthVallamsetty/GDPGroup1/wiki/Use-Cases#use-case-scenario-8)|
|4| The system MUST take a picture of the student while booking to avoid masquerading as another student|[8](https://github.com/RevanthVallamsetty/GDPGroup1/wiki/Use-Cases#use-case-scenario-8)|
|5| The system MAY provide countdown before taking a picture.|[10](https://github.com/RevanthVallamsetty/GDPGroup1/wiki/Use-Cases#use-case-scenario-10)|
|6| The system MUST validate the entered SId|[8](https://github.com/RevanthVallamsetty/GDPGroup1/wiki/Use-Cases#use-case-scenario-8)|
|7| The system MUST NOT book 2 appointments at the same time.|[8](https://github.com/RevanthVallamsetty/GDPGroup1/wiki/Use-Cases#use-case-scenario-8)|
|8| The system MUST show the slot as unavailable once an appointment is made at that time|[8](https://github.com/RevanthVallamsetty/GDPGroup1/wiki/Use-Cases#use-case-scenario-8)|
|9| The system MUST provide an option to leave a message|[9](https://github.com/RevanthVallamsetty/GDPGroup1/wiki/Use-Cases#use-case-scenario-9)|
|10|The system MUST have an option for a video call with professor|[9](https://github.com/RevanthVallamsetty/GDPGroup1/wiki/Use-Cases#use-case-scenario-9)|
|11|The system MUST have an option for a voice call with professor|[9](https://github.com/RevanthVallamsetty/GDPGroup1/wiki/Use-Cases#use-case-scenario-9)|
|12|The system MUST save a photo including the timestamp that students take it with their paper while submissions|[10](https://github.com/RevanthVallamsetty/GDPGroup1/wiki/Use-Cases#use-case-scenario-10)|
|13|The system SHOULD allow the student to retake a picture if it isn't clear |[10](https://github.com/RevanthVallamsetty/GDPGroup1/wiki/Use-Cases#use-case-scenario-10)|
||||
|| **# Admin Functional Requirements:**||
|14| The system MUST display user, the welcome page or splash screen once a user visits the application.|[1](https://github.com/RevanthVallamsetty/GDPGroup1/wiki/Use-Cases#use-case-scenario-1)|
|15|The system MUST allow the user to sign up|[1](https://github.com/RevanthVallamsetty/GDPGroup1/wiki/Use-Cases#use-case-scenario-1)|
|16|The system MUST require users SId, username, password while sign up.|[1](https://github.com/RevanthVallamsetty/GDPGroup1/wiki/Use-Cases#use-case-scenario-1)|
|17|The system MUST provide security by password protection ie. ( by using his username and password )|[1](https://github.com/RevanthVallamsetty/GDPGroup1/wiki/Use-Cases#use-case-scenario-1)|
|18|The system MUST allow existing users to log in with username and password.|[2](https://github.com/RevanthVallamsetty/GDPGroup1/wiki/Use-Cases#use-case-scenario-2),[13](https://github.com/RevanthVallamsetty/GDPGroup1/wiki/Use-Cases#use-case-scenario-13)|
|19|The system MUST display the home page to the admin, once logged in.|[2](https://github.com/RevanthVallamsetty/GDPGroup1/wiki/Use-Cases#use-case-scenario-2)|
|20|The system MUST allow the admin to logout from the application.|[13](https://github.com/RevanthVallamsetty/GDPGroup1/wiki/Use-Cases#use-case-scenario-13)|
|21|The system MUST prompt the user about the unfinished task before logging out.|[13](https://github.com/RevanthVallamsetty/GDPGroup1/wiki/Use-Cases#use-case-scenario-13)|
|22| The system MUST display a message when logout is done successfully.|[13](https://github.com/RevanthVallamsetty/GDPGroup1/wiki/Use-Cases#use-case-scenario-13)|
|23|The system MUST display the login page when the logout is done successfully.|[13](https://github.com/RevanthVallamsetty/GDPGroup1/wiki/Use-Cases#use-case-scenario-13)|
|24|The system MUST allow admin to create the schedule|[3](https://github.com/RevanthVallamsetty/GDPGroup1/wiki/Use-Cases#use-case-scenario-3)|
|25|The system MUST allow admin to make changes in already existing schedule|[4](https://github.com/RevanthVallamsetty/GDPGroup1/wiki/Use-Cases#use-case-scenario-4)|
|26|The system MAY allow trusted other people update their schedule via giving authorization|[4](https://github.com/RevanthVallamsetty/GDPGroup1/wiki/Use-Cases#use-case-scenario-4)|
|27|The system MUST save the weeks schedule of professor with time and day.|[3](https://github.com/RevanthVallamsetty/GDPGroup1/wiki/Use-Cases#use-case-scenario-3)| 
|28|The system MUST notify admin after an appointment is made.|[8](https://github.com/RevanthVallamsetty/GDPGroup1/wiki/Use-Cases#use-case-scenario-8),[9](https://github.com/RevanthVallamsetty/GDPGroup1/wiki/Use-Cases#use-case-scenario-9),[10](https://github.com/RevanthVallamsetty/GDPGroup1/wiki/Use-Cases#use-case-scenario-10),[11](https://github.com/RevanthVallamsetty/GDPGroup1/wiki/Use-Cases#use-case-scenario-11)|
|29|The system SHOULD provide with the number of appointments made that day or week|[11](https://github.com/RevanthVallamsetty/GDPGroup1/wiki/Use-Cases#use-case-scenario-11)|
|30| The system MUST sync the appointments and class timings to user regular calendar|[8](https://github.com/RevanthVallamsetty/GDPGroup1/wiki/Use-Cases#use-case-scenario-8),[11](https://github.com/RevanthVallamsetty/GDPGroup1/wiki/Use-Cases#use-case-scenario-11)|
|31|The system MUST notify when a new message is left.|[5](https://github.com/RevanthVallamsetty/GDPGroup1/wiki/Use-Cases#use-case-scenario-5),[12](https://github.com/RevanthVallamsetty/GDPGroup1/wiki/Use-Cases#use-case-scenario-12)|
|32|The system MUST show admin messages.|[5](https://github.com/RevanthVallamsetty/GDPGroup1/wiki/Use-Cases#use-case-scenario-5)|
|33|The system MAY provide a clear difference between read and unread messages.|[5](https://github.com/RevanthVallamsetty/GDPGroup1/wiki/Use-Cases#use-case-scenario-5)|
|34|The system MUST provide all the pictures taken for submissions in order of time.|[10](https://github.com/RevanthVallamsetty/GDPGroup1/wiki/Use-Cases#use-case-scenario-10)|
|35|The system SHOULD provide a basic or previous template for messages|[4](https://github.com/RevanthVallamsetty/GDPGroup1/wiki/Use-Cases#use-case-scenario-4)| 
|36|The system SHOULD provide a basic or previous template for notes.|[4](https://github.com/RevanthVallamsetty/GDPGroup1/wiki/Use-Cases#use-case-scenario-4)|
|37|The system MAY provide suggestions while typing SID.|[9](https://github.com/RevanthVallamsetty/GDPGroup1/wiki/Use-Cases#use-case-scenario-9)|
|38| The system SHOULD let admin add students into the database.|[3](https://github.com/RevanthVallamsetty/GDPGroup1/wiki/Use-Cases#use-case-scenario-3),[4](https://github.com/RevanthVallamsetty/GDPGroup1/wiki/Use-Cases#use-case-scenario-4),[6](https://github.com/RevanthVallamsetty/GDPGroup1/wiki/Use-Cases#use-case-scenario-6)|




 

