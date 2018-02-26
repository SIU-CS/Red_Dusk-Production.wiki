# Sprint 1 Goal:
The goal of Sprint 1 is to get the basic framework of the GUI and server connections established. This includes tasks such as creating the various windows for editing scripts and receiving output to others such as account creation with password protection.

***

### Stories:
The stories that will be worked on, including the tasks and criteria for completion of each, are as follows:
* Story 1: [As a user, I want an editor window so I can edit code on the R-IDE website.](https://github.com/SIU-CS/Red_Dusk-Production/issues/11)
  * Tasks: 
     1. [Make homepage](https://github.com/SIU-CS/Red_Dusk-Production/issues/22)
     2. [Make window resizable](https://github.com/SIU-CS/Red_Dusk-Production/issues/23)
     3. [Make windows scrollable](https://github.com/SIU-CS/Red_Dusk-Production/issues/24)
     4. [Sends file to server](https://github.com/SIU-CS/Red_Dusk-Production/issues/25)
  * Completion Requirements:
     1. Display the text window
     2. Ability to scroll 
     3. Edit text in wondow
  * Story Rank:
     1. 42 MPH

* Story 2: [As a user, I want to be able to create a R-IDE project, so that I can add them to my R-IDE account for later use.](https://github.com/SIU-CS/Red_Dusk-Production/issues/2)
  * Tasks: 
     1. [Be able to save the file on the server](https://github.com/SIU-CS/Red_Dusk-Production/issues/26)
     2. [Be able to link project on server to account holder](https://github.com/SIU-CS/Red_Dusk-Production/issues/27)
     3. [Renaming functionality for files](https://github.com/SIU-CS/Red_Dusk-Production/issues/28)
  * Completion Requirements:
     1. File attached to account
     2. Name/Rename files
  * Story Rank:
     1. 30 MPH

* Story 3: [As a user, I want to be able to send my files to the server and request a compilation/interpretation so that I can get the results displayed in console](https://github.com/SIU-CS/Red_Dusk-Production/issues/9).
  * Tasks: 
     1. [Send R output file to client via website](https://github.com/SIU-CS/Red_Dusk-Production/issues/29)
  * Completion Requirements:
     1. User sends request to server from website
     2. Results are displayed in console
     3. Feedback is given to the request
  * Story Rank:
     1. 20 MPH

* Story 4: [As a user, I want to be able to save my current R-IDE project as a *.R file, so I can have a personal copy saved locally.](https://github.com/SIU-CS/Red_Dusk-Production/issues/3)
  * Tasks:
     1. [Interactable to save .R file](https://github.com/SIU-CS/Red_Dusk-Production/issues/30)
     2. [Popup menu to browse save location for file](https://github.com/SIU-CS/Red_Dusk-Production/issues/31)
     3. [Write the file to specified location as .R file](https://github.com/SIU-CS/Red_Dusk-Production/issues/32)
  * Completion Requirements:
     1. Saves text from current editor window as file
     2. File saved is a *.R extension
  * Story Rank:
     1. 20 MPH

* Story 5: [As a server, I want to be able to receive code input from the website, so that I can compile and execute the R script.](https://github.com/SIU-CS/Red_Dusk-Production/issues/10)
  * Tasks: 
     1. [Pick technology to act as R Interpreter/Compiler](https://github.com/SIU-CS/Red_Dusk-Production/issues/33)
     2. [Pick technology for the server](https://github.com/SIU-CS/Red_Dusk-Production/issues/34)
     3. [Ensure proper connections between code from web, server software, and interpreter](https://github.com/SIU-CS/Red_Dusk-Production/issues/35)
  * Completion Requirements:
     1. Able to receive a text file from the website
     2. Input and save results from R-compiler/interpreter 
     3. Concurrent client handler
     4. Return results to website as text
  * Story Rank:
     1. 80 MPH

* Story 6: [As a user, I want to be able to create an account, so that I can login to the R-IDE website.](https://github.com/SIU-CS/Red_Dusk-Production/issues/1)
  * Tasks: 
     1. [Setup database for login info](https://github.com/SIU-CS/Red_Dusk-Production/issues/36)
     2. [Hashing password and info](https://github.com/SIU-CS/Red_Dusk-Production/issues/37)
     3. [Forgot password link](https://github.com/SIU-CS/Red_Dusk-Production/issues/38)
  * Completion Requirements:
     1. Login window
     2. Create an Account window
     3. Encrypted password
     4. User data stored server-side
     5. Password recovery
  * Story Rank:
     1. 50 MPH

* Story 7: [As a user, I want a console window, so I can see results to the code I am writing.](https://github.com/SIU-CS/Red_Dusk-Production/issues/12)
  * Tasks: 
     1. [Create textbox and implement it on the webpage](https://github.com/SIU-CS/Red_Dusk-Production/issues/39)
     2. [Resizing window to fit screen](https://github.com/SIU-CS/Red_Dusk-Production/issues/40)
     3. [Ensure text is displaying in proper wrapped text format](https://github.com/SIU-CS/Red_Dusk-Production/issues/41)
  * Completion Requirements:
     1. Display results from server
     2. Scrollable
     3. Cannot be edited by the user
  * Story Rank:
     1. 42 MPH