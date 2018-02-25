### Use Case 1. 
Name: **LOGIN**

Participating actors: User

Goal: Successfully login to account.

Triggers: App is launched

Precondition:
* User is present to login 
* App successfully launches

Postcondition: User successfully logged in.

Basic flow:
1. System launches
2. System prompts user to enter username 
3. User enters username
4. System prompts user to enter password
5. User enters password
6. System prompts user to login
7. User logs in
8. System authenticates the user’s account

Exception:

7. Information requirements when logging in is incorrect
(i.e. missing information or not recognized).

7.1 System display an error.

7.2 System returns to step 2 or system prompts user to create an account.

<br />

Qualities: NONE

Relevant Artifacts: NONE

**Test Case:**
1. [LoginTest](https://github.com/CMPUT301W18T10/Y2K/blob/master/Syn-Tax/app/src/androidTest/java/com/example/syn_tax/TestLogin.java)



***

### Use Case 2. 
Name: **CREATE ACCOUNT**

Participating actors: User

Goal: Successfully create an account for user

Triggers: User requests to create an account

Precondition: Create account option is present on login page

Postcondition: User successfully creates an account

Basic flow:
1. The system prompts the user to enter first and last name, 
2. User enters their first and last name
3. System prompts user to enter username
4. User enters username
5. System prompts user to enter phone number
6. User enters phone number
7. System prompts user to enter password
8. User enters password
9. System prompts user to login
10. User then logins in.

Exception:

4.   Username is not unique.

4.1  System displays an error.

4.2  System returns to step 3.
 
<br />

10. Information requirements when creating an account is incorrect. 
(i.e. missing information)

10.1 System displays an error.

10.2 System returns to step 1.

<br />

Qualities: NONE

Relevant Artifacts: US 03.01.01, US 03.02.01

**Test Case:**
1. [CreateAccountTest](https://github.com/CMPUT301W18T10/Y2K/blob/master/Syn-Tax/app/src/androidTest/java/com/example/syn_tax/TestCreateAccount.java)



***
### Use Case 3. 
Name: **SELECT HOME PAGE OPTIONS**

Participating actors: User

Goal: View homepage options and view their account information

Triggers: User login or create account occurs

Precondition: User is successfully logged in.

Postcondition: User selects one of the homepage options.

Basic flow:
1. System displays the homepage options.
2. System prompts user to either Find a code or post a code
3. User then selects find a code

Exception:

1.   User contact information is not shown on the homepage.
 
1.1  System displays an error.

<br />

3.   User selects a homepage option and nothing occurs

3.1  System displays an error.

<br />

Qualities: NONE

Relevant Artifacts: US 03.03.01

**Test Case:**
1. [HomepageOptionsTest](https://github.com/CMPUT301W18T10/Y2K/blob/master/Syn-Tax/app/src/androidTest/java/com/example/syn_tax/TestHomepage.java)



***
### Use Case 4. 
Name: **VIEW USER PROFILE**

Participating actors: User

Goal: Show user profile with their account content 

Triggers: User selects on profile menu button.

Precondition: User must have an account

Postcondition: User is shown their account information.

Basic flow:
1. System displays the user’s account information
2. User then views their account information

Exception: 

1.   User is missing information on their user account.

1.1  System displays an error.

<br />

Qualities: NONE

Relevant Artifacts: US 03.03.01

**Test Case:**
1. [ViewUserProfileTest](https://github.com/CMPUT301W18T10/Y2K/blob/master/Syn-Tax/app/src/androidTest/java/com/example/syn_tax/TestUserProfile.java)


***
### Use Case 5. 
Name: **EDIT USER PROFILE**

Participating actors: User

Goal: Show user profile with the updated account content 

Triggers: User selects an available field to edit.

Precondition: User must have an account

Postcondition: User is shown their updated account information.

Basic flow:
1. System allows user to view their information
2. User then views their account information
3. System allows user to edit their contact information
4. User edits their contact information
5. System displays the user’s updated account information

Exception:

1.   User is missing information on their user account.

1.1  System displays an error.

<br />

4.   User is not able to edit their contact information.

4.1  System displays an error.

<br />

Qualities: NONE

Relevant Artifacts: US 03.02.01 US 03.03.01

**Test Case:**
1. [EditUserProfileTest](https://github.com/CMPUT301W18T10/Y2K/blob/master/Syn-Tax/app/src/androidTest/java/com/example/syn_tax/TestEditUserProfile.java)



***
### Use Case 6. 
Name: **VIEW TASK PAGE**

Participating actors: User

Goal: Allow the user to view their task. 

Triggers: User selects on Task menu button.

Precondition: Homepage successfully loaded or User profile successfully loaded

Postcondition: User is shown their tasks successfully.

Basic flow: 
1. System displays the tasks to the user
2. User then views their tasks

Exception: 

1.   User’s Tasks do not show correctly.

1.1  System displays an error.

<br />

Qualities: NONE

Relevant Artifacts: US 02.01.01, US 01.02.01

**Test Case:**
1. [TaskPageTest](https://github.com/CMPUT301W18T10/Y2K/blob/master/Syn-Tax/app/src/androidTest/java/com/example/syn_tax/TestViewTask.java)




***
### Use Case 7. 
Name: **SELECT TASK**

Participating actors: User

Goal: Allow the user to select from their task. 

Triggers: User selects on Task menu button.

Precondition: Homepage successfully loaded or User profile successfully loaded

Postcondition: User is shown their tasks successfully, with tasks that have at least one bid shown first from the top down.

Basic flow:
1. System prompts user to view their tasks.
2. User then views their tasks. 
3. System allows user to select from their tasks.
4. User selects on a certain task
5. System displays the options available to the user. 
6. User selects an option. 
7. System then carries out option selected by the user

Exception: 

2.   User’s Tasks do not show correctly.

2.1  System displays an error.

<br />

4.   User selects a task option and nothing happens.

4.1  System displays an error.

<br />

Qualities: NONE

Relevant Artifacts: US 02.01.01, US 01.02.01, US 05.04.01

**Test Case:**
1. [SelectTaskTest](https://github.com/CMPUT301W18T10/Y2K/blob/master/Syn-Tax/app/src/androidTest/java/com/example/syn_tax/TestSelectTask.java)




***
### Use Case 8. 
Name: **ADD TASK**

Participating actors: UserR

Goal: Successfully add new task

Triggers: UserR selects the add task button on the Task Page or on the Home Page

Precondition: UserR requested to add a task.

Postcondition: The UserR adds their new task.

Basic flow:
1. System prompts UserR to enter the required and optional information for their new task. 
2. UserR then enters information.
3. System prompts UserR to add the task .
4. UserR add's the task.
5. System add's task.
6. Task status is set to “requested”.

<br />

Exception:

4.   Information requirements in adding a task is missing and/or Task title is longer than 30 characters and/or Task description is more than 300 characters.

4.1  System displays an error.

4.2  System returns to step 1.

<br />

4.   Click on the add task button and nothing occurs or  Click on the add task button something unexpected occurs (i.e. takes you to the user profile).

4.1  System displays an error.

<br />

5.   Task is not added successfully.

5.1  System displays an error.

<br />

Qualities: NONE

Relevant Artifacts: US 01.01.01, US 01.01.02, US 01.01.03, US 02.02.01, US 08.01.01

**Test Case:**
1. [AddTaskTest](https://github.com/CMPUT301W18T10/Y2K/blob/master/Syn-Tax/app/src/androidTest/java/com/example/syn_tax/AddTaskTest.java)



***
### Use Case 9. 
Name: **DELETE TASKS**

Participating actors: UserR

Goal: Successfully delete existing task

Triggers: UserR selects the delete button on the View Task Page

Precondition: There is an existing task.

Postcondition: UserR deletes an existing task.

Basic flow:
1. UserR selects an existing task. 
2. System displays the details of the existing task in the View Task page.
3. UserR selects the delete button.
4. System displays a confirmation pop-up
5. UserR selects “Yes”
6. Task is deleted.

Exception:

1.   There are no existing tasks.

1.1  System displays an error.

<br />

6.   Task is not removed successfully.

6.1  System displays an error.

<br />

Qualities: NONE

Relevant Artifacts: US 01.04.01

**Test Case:**
1. [TaskTestRequested](https://github.com/CMPUT301W18T10/Y2K/blob/master/Syn-Tax/app/src/androidTest/java/com/example/syn_tax/TestTaskR.java)


***
### Use Case 10. 
Name: **VIEW REQUESTED TASKS**

Participating actors: UserR

Goal: Allow the UserR to view task information

Triggers: UserR selects on tasks from the requested task list

Precondition: Tasks page successfully loaded and UserR can select on tasks

Postcondition: UserR is shown task information.

Basic flow: 
1. System displays the tasks to the user, with its task provider username, title, status, and accepted bid.
2. UserR then views their tasks
3. UserR then selects on location
4. System Views location on a map

Exception:

1.   UserR’s Tasks do not show correctly.

1.1  System displays an error.

<br />

3.   UserR cannot select location on task description

3.1  System displays an error.

<br />

Qualities: NONE

Relevant Artifacts: US 02.01.01, US 05.05.01, US 06.02.01, US 09.02.01, US 10.02.01, US 10.03.01

**Test Case:**
1. [TaskTestRequested](https://github.com/CMPUT301W18T10/Y2K/blob/master/Syn-Tax/app/src/androidTest/java/com/example/syn_tax/TestTaskR.java)



***
### Use Case 11. 
Name: **EDIT REQUESTED TASKS**

Participating actors: UserR

Goal: Allow the UserR to edit task information

Triggers: UserR selects on tasks from the requested task list.

Precondition: Tasks page successfully loaded, UserR can select on tasks, and the task has not been bidded on yet

Postcondition: UserR’s is shown task information.

Basic flow:
1. System displays the tasks to the UserR
2. UserR then views their tasks
3. UserR then edits the task information
4. System then saves UserR's changes.

Exception:

1.   UserR’s Tasks do not show correctly.

1.1  System displays an error.

<br />

3.   UserR cannot select location on task description.

3.1  System displays an error.

<br />

4.   System does not save UserR's Changes

4.1  Sytem displays an error message

Qualities: NONE

Relevant Artifacts: US 01.03.01, US 08.01.01

**Test Case:**
1. [TaskTestRequested](https://github.com/CMPUT301W18T10/Y2K/blob/master/Syn-Tax/app/src/androidTest/java/com/example/syn_tax/TestTaskR.java)



***
### Use Case 12. 
Name: **VIEW PROVIDED TASKS**

Participating actors: UserP

Goal: Allow the UserP to view task information

Triggers: UserP selects on tasks under Tasks provided

Precondition: Tasks page successfully loaded and UserP can select on tasks

Postcondition: UserP’s is shown task information

Basic flow:
1. System displays task description to the UserP
2. UserP then views their tasks with task requester username, title, status, lowest bid so far, and my bid.
3. UserP selects location
4. System Views location on maps


Exception:

1.   UserP’s Tasks information does not load correctly.

1.1  System displays an error.

<br />

3.   UserP is selects location and nothing occurs.

3.1  System displays an error.

<br />

Qualities: NONE

Relevant Artifacts: US 02.01.01, US 05.02.01, US 06.01.01

**Test Case:**
1. [TaskTestProvided](https://github.com/CMPUT301W18T10/Y2K/blob/master/Syn-Tax/app/src/androidTest/java/com/example/syn_tax/TestViewTaskp.java)


***
### Use Case 13. 
Name: **CHANGE STATUS TO BIDDED**

Participating actors: UserP

Goal: Update status of a Task

Triggers: UserP makes a bid on a task 

Precondition: Search page has tasks to bid on and task status is “requested”

Postcondition: Status of a task is updated.

Basic flow: 
1. System prompts UserP to bid on a task
2. UserP selects on the bid option
3. System displays the tasks to UserP
4. UserP then views the tasks 
5. System prompts UserP to enter a bid amount
6. UserP then enters a bid amount
7. System then changes status of the task from “requested” to “bidded”

Exception: 

6.   UserP enters an incorrect bid amount (Ex. “$-12”).

6.1  System displays an error.

6.2  System returns to step 1.

<br />

7.   System does not update status to “bided”.

7.1  System displays an error.

<br />

Qualities: NONE

Relevant Artifacts: US 05.01.01, US 02.02.01

**Test Case:**
1. [TaskStatusTest](https://github.com/CMPUT301W18T10/Y2K/blob/master/Syn-Tax/app/src/androidTest/java/com/example/syn_tax/TestTaskStatus.java)



***
### Use Case 14. 
Name: **CHANGE STATUS TO ASSIGNED**

Participating actors: UserR

Goal: Update Status of a task

Triggers: UserR accepts a bid for one of their tasks.

Precondition: Bids on the task must exist. (Task status is “bidded”)

Postcondition: UserR’s task status is updated.

Basic flow:
1. System prompts UserR to accept a bid or decline a bid
2. UserR then accepts bid
3. System then removes all other bids except the selected bid
4. System then updates status to “assigned”

Exception:

3.   UserR selects on accept bid and other bids are not removed.

3.1  System displays an error.

<br />

4. UserR selects on accept bid and status does not update to assigned.

4.1 System displays an error.

<br />

Qualities: NONE

Relevant Artifacts: US 05.06.01, US 02.02.01

**Test Case:**
1. [TaskStatusTest](https://github.com/CMPUT301W18T10/Y2K/blob/master/Syn-Tax/app/src/androidTest/java/com/example/syn_tax/TestTaskStatus.java)



***
### Use Case 15. 
Name: **CHANGE STATUS TO DONE**

Participating actors: UserR

Goal: Update Status of a task

Triggers: UserR task is completed.

Precondition: UserR’s task status is “assigned”.

Postcondition: UserR’s task status is updated.

Basic flow:
1. System prompts UserR to edit task details
2. UserR then edits tasks detail
3. System prompts UserR to change status
4. UserR changes status to “done”
5. System then updates status

Exception: 

5.   UserR changes status to “done” but no update to status occurs.

5.1  System displays an error.

<br />

Qualities: NONE

Relevant Artifacts: US 07.01.01, US 02.02.01

**Test Case:**
1. [TaskStatusTest](https://github.com/CMPUT301W18T10/Y2K/blob/master/Syn-Tax/app/src/androidTest/java/com/example/syn_tax/TestTaskStatus.java)



***
### Use Case 16. 
Name: **CHANGE STATUS TO REQUESTED**

Participating actors: UserR

Goal: Update Status of a task

Triggers: UserR task is not completed.

Precondition: UserR’s task status is “assigned”.

Postcondition: UserR’s task status is updated.

Basic flow:
1. System prompts UserR to edit task details
2. UserR then edits tasks detail
3. System prompts UserR to change status
4. UserR changes status to “requested” 
5. System then updates status 

Exception: 

5.   UserR changes status to “requested” but no update to status occurs.

5.1  System displays an error.

<br />

Qualities: NONE

Relevant Artifacts: US 07.02.01

**Test Case:**
1. [TaskStatusTest](https://github.com/CMPUT301W18T10/Y2K/blob/master/Syn-Tax/app/src/androidTest/java/com/example/syn_tax/TestTaskStatus.java)



***
### Use Case 17. 
Name: **ACCEPT BID**

Participating actors: UserR

Goal: Accept a bid for a task

Triggers: UserR selects accept bid 

Precondition: View Requested Tasks loaded successfully

Postcondition: UserR accepts a bid for a task

Basic flow: 
1. System prompts UserR to accept a bid
2. UserR then accepts bid
3. System then removes all other bids except the selected bid

Exception: 

2.   UserR cannot accept a bid.

2.1  System displays an error.

<br />

Qualities: NONE

Relevant Artifacts: US 05.06.01

**Test Case:**
1. [TaskBidTest](https://github.com/CMPUT301W18T10/Y2K/blob/master/Syn-Tax/app/src/androidTest/java/com/example/syn_tax/TestBid.java)


***
### Use Case 18. 
Name: **DECLINE BIDS**

Participating actors: UserR

Goal: Update Status of a task

Triggers: UserR declines a bid for one of their tasks.

Precondition: View Requested Tasks loaded successfully, allowing UserR to decline a bid

Postcondition: UserR task status is updated.

Basic flow:
1. System prompts user to decline a bid
2. UserR then declines bid
3. System then removes the declined bid

Exception: 

2.   UserR selects decline bid and bid is not removed from list of bids.

2.1  System displays an error.

<br />

Qualities: NONE

Relevant Artifacts: US 05.07.01

**Test Case:**
1. [TaskBidTest](https://github.com/CMPUT301W18T10/Y2K/blob/master/Syn-Tax/app/src/androidTest/java/com/example/syn_tax/TestBid.java)


***
### Use Case 19. 
Name: **CLEAR OTHER BIDS**

Participating actors: UserR

Goal: Delete other bids for a certain task

Triggers: UserR accepts a bid for a task

Precondition: UserR accepted a bid 

Postcondition: Other bids are deleted after UserR accepts a bid.

Basic flow:
1. System prompts UserR to accept a bid
2. UserR then accepts bid
3. System then removes all other bids except the selected bid

Exception: 

3.   Other bids are not removed when UserR selects on accept bid.

3.1  System displays an error.

<br />

Qualities: NONE

Relevant Artifacts: US 05.06.01

**Test Case:**
1. [TaskBidTest](https://github.com/CMPUT301W18T10/Y2K/blob/master/Syn-Tax/app/src/androidTest/java/com/example/syn_tax/TestBid.java)



***
### Use Case 20. 
Name: **SEARCH**

Participating actors: UserP

Goal: Allow UserP to search for tasks.

Triggers: UserP selects on the search menu button.

Precondition: Search menu button is available for user.

Postcondition: UserP searches for tasks.

Basic flow:
1. The system displays the search menu button.
2. UserP clicks on the search menu button. 
3. System prompts UserP to enter keywords to be searched
4. UserP enters keywords
5. The system displays the task with task requester username, title, status, lowest bid so far (if any).

Exception:

4.   The combination of the keywords the UserP is searching for does not exist.

4.1  System displays an error.

4.2  System prompts UserP to search again. 

<br />

5.   The details of a task are not viewable
(i.e. task requesters username, title, status, and lowest bid).

5.1  System displays an error.

<br />

Qualities: NONE

Relevant Artifacts: US 04.01.01, US 04.02.01

**Test Case:**
1. [SearchTest](https://github.com/CMPUT301W18T10/Y2K/blob/master/Syn-Tax/app/src/androidTest/java/com/example/syn_tax/TestSearch.java)


***
### Use Case 21. 
Name: **VIEW LOCATION**

Participating actors: User

Goal: View location of a certain task.

Triggers: User selects the location of a task.

Precondition: User has added a task or is currently adding a task.

Postcondition: User successfully views the location of a certain task.

Basic flow:
1. System displays tasks. 
2. User selects a task.
3. System prompts the user to view location of a task
4. User then views the location of the task

Exception: 

4.   Could not display the location of the task.

4.1  System displays an error.

<br />

Qualities: NONE

Relevant Artifacts: US 10.02.01

**Test Case:**
1. [GeolocationTest](https://github.com/CMPUT301W18T10/Y2K/blob/master/Syn-Tax/app/src/androidTest/java/com/example/syn_tax/TestGeolocation.java)


***
### Use Case 22. 
Name: **ADD LOCATION**

Participating actors: UserR

Goal: Add location to a certain task.

Triggers: UserR selects the location of a task

Precondition: UserR is adding a task.

Postcondition: UserR successfully adds the location of a certain task.

Basic flow:
1. System displays the task’s detail. 
2. System prompts UserR to add a location to their task
3. UserR adds a location to their task

Exception: 

3.   Could not add a location to their task.

3.1  System displays an error.

<br />

Qualities: NONE

Relevant Artifacts: US 10.01.01

**Test Case:**
1. [GeolocationTest](https://github.com/CMPUT301W18T10/Y2K/blob/master/Syn-Tax/app/src/androidTest/java/com/example/syn_tax/TestGeolocation.java)



***
### Use Case 23. 
Name: **EDIT LOCATION**

Participating actors: UserR

Goal: Edit location of a certain task.

Triggers: UserR selects the location of a task

Precondition: UserR is editing a task.

Postcondition: UserR successfully edits the location of a certain task.

Basic flow:
1. System displays the task’s detail. 
2. System allows UserR to change the location of a certain task
3. UserR changes the location of their task

Exception:

2.   Could not edit the location of their task.

2.1  System displays an error.

<br />

3.   Could not display the location of the task.

3.1  System display an error.

<br />

Qualities:  NONE

Relevant Artifacts: US 10.01.01

**Test Case:**
1. [GeolocationTest](https://github.com/CMPUT301W18T10/Y2K/blob/master/Syn-Tax/app/src/androidTest/java/com/example/syn_tax/TestGeolocation.java)



***
### Use Case 24. 
Name: **NOTIFY**

Participating actors: UserP, UserR

Goal: Notify UserR of a bid

Triggers: UserP bids on a task

Precondition: Task is bidded on by UserP

Postcondition: UserR is successfully notified of the bid.

Basic flow:
1. System displays bid options to UserP
2. UserP then bids on a task. 
3. System notifies UserR of task their task being bidded on

Exception: 

3.   UserR notified when there is no bid

3.1  System displays an error.

<br />

3.   UserR not notified when there is a bid

3.1  System displays an error.

<br />

Qualities: NONE

Relevant Artifacts: US 05.03.01

**Test Case:**
1. [NotifyTest](https://github.com/CMPUT301W18T10/Y2K/blob/master/Syn-Tax/app/src/androidTest/java/com/example/syn_tax/NotifyTest.java)




***
### Use Case 25. 
Name: **CONTACT INFO RETRIEVAL**

Participating actors: User

Goal: Successfully retrieve and see the contact information of a username.

Triggers: User selecting on a username.

Precondition: Existence of a username for the user to select.

Postcondition: Successfully retrieve and see the contact information of a username.

Basic flow:
1. System displays a username. 
2. User selects the username
3. System allows user to view the contact information corresponding to that user

Exception: 

3.   User selects on a username but the contact information corresponding to the username is not shown.

3.1  System displays an error.

<br />

Qualities: NONE

Relevant Artifacts: US 03.03.01

**Test Case:**
1. [ContactInfoRetrievalTest](https://github.com/CMPUT301W18T10/Y2K/blob/master/Syn-Tax/app/src/androidTest/java/com/example/syn_tax/TestContactInfoRetrieval.java)



***
### Use Case 26. 
Name: **CONNECTIVITY**

Participating actors: UserR

Goal: Allow UserR’s offline changes to tasks, to be displayed when they regain connectivity.

Triggers: Network regains connectivity

Precondition: Losing network connectivity

Postcondition: UserR’s offline changes to the tasks are displayed once they regain connectivity.

Basic flow:
While offline, 
1. System launches and displays UserR’s Tasks
2. UserR requests to add/edit a task 
3. System then updates the task list when they regain connectivity

Exception: 

3.   Could not update changes when UserR regains connectivity.

3.1  System displays an error.

<br />

Qualities: NONE

Relevant Artifacts: US 08.01.01

**Test Case:**
1. [ConnectivityTest](https://github.com/CMPUT301W18T10/Y2K/blob/master/Syn-Tax/app/src/androidTest/java/com/example/syn_tax/TestElasticSearchController.java)



***
### Use Case 27. 
Name: **ADD PHOTO**

Participating actors: UserR

Goal: Allow UserR to add a photograph to their task.

Triggers: UserR creates a task.

Precondition: UserR is currently adding a new task.

Postcondition: UserR successfully now has a photograph attached to their task.

Basic flow:
1. System prompts UserR to add a task
2. UserR attaches a photograph to their task. 
3. The system displays UserR’s task with the photograph attached to it.

Exception: 

3.  The photograph is not viewable after being added to the task.

3.1  System displays an error.

<br />

Qualities: Each Photograph should be under 65536 bytes

Relevant Artifacts: US 09.01.01

**Test Case:**
1. [PhotoTest](https://github.com/CMPUT301W18T10/Y2K/blob/master/Syn-Tax/app/src/androidTest/java/com/example/syn_tax/TestPhoto.java)


***
### Use Case 28. 
Name: **DELETE PHOTO**

Participating actors: UserR

Goal: Allow UserR to delete a photograph to their task.

Triggers: UserR editing a task.

Precondition: UserR is currently editing a task

Postcondition: UserR successfully deleted a photograph from a task.

Basic flow:
1. System prompts UserR to edit a task
2. UserR then edits the task
3. System allows UserR to delete a photograph from a Task
4. UserR deletes a photograph from that task 
5. The system displays UserR’s task with the specific photograph deleted

Exception: 

5.   The photograph is still viewable after being deleted.

5.1  System displays an error.

<br />

Qualities: Each Photograph should be under 65536 bytes

Relevant Artifacts: US 09.02.01 US 09.03.01

**Test Case:**
1. [PhotoTest](https://github.com/CMPUT301W18T10/Y2K/blob/master/Syn-Tax/app/src/androidTest/java/com/example/syn_tax/TestPhoto.java)