Creating a List

User A                                        | System
:--                                           | :--
(1) User presses button to create a new list. | &nbsp;
&nbsp;                                        | (2) Open List Creation window and prompt for a list name.
(3) User types a name and presses Enter.      | &nbsp;
&nbsp;                                        | (4) Check list name doesn't already exist. If so, create the new list and set as current list.

Modifying Lists

User A                                                    | System
:--                                                       | :-- 
(1) User selects a list and presses Edit button.          | &nbsp;
&nbsp;                                                    | (2) Ensure list belongs to User A. If not, disallow editing. Otherwise, open List Edit window.
(3) User modifies the name of the list and presses Enter. | &nbsp;
&nbsp;                                                    | (4) Check list name doesn't already exist. If so, duplicate all tasks and information from the list to a new list with the modified name. Delete old list and alert user of successful modification.

Searching for a Specific Task

Actor | System
:-- | :-- 
(1) Example | &nbsp;
&nbsp; | (2) Response

Modifying Tasks

Actor | System
:-- | :-- 
(1) Example | &nbsp;
&nbsp; | (2) Response

Creating Sub-Tasks
| Actor                                             | System                                                                                                                                                                  |
|---------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| (1) User selects a task from a list.              |                                                                                                                                                                         |
|                                                   | (2) Display task details.                                                                                                                                               |
| (3) Select 'Add Subtask'.                         |                                                                                                                                                                         |
|                                                   | (4) Checks that selected task does not have a parent class.  If it does, system prints the appropriate message and exits.  If not, prompt user for name of new subtask. |
| (5) Enters the name/title of the Subtask.         |                                                                                                                                                                         |
|                                                   | (6) Prompts user for further information about the new subtask; due date, etc.                                                                                          |
| (7) Select save when finished adding information. |                                                                                                                                                                         |


Deleting Tasks
| Actor                                          | System                                                                                 |
|------------------------------------------------|----------------------------------------------------------------------------------------|
| (1) Selects the task that needs to be deleted. |                                                                                        |
|                                                | (2) Accesses and displays task.                                                        |
| (3) Selects "Delete"                           |                                                                                        |
|                                                | (4) Confirms that the user wishes to delete the task and associated subtasks (if any). |
| (5) Selects "Yes"                              |                                                                                        |
|                                                | (6) Deletes task and updates the JSON file for that user.                              |

Moving Tasks Between Lists

Actor | System
:-- | :-- 
(1) Example | &nbsp;
&nbsp; | (2) Response

Changing Views

Actor | System
:-- | :-- 
(1) Example | &nbsp;
&nbsp; | (2) Response

User Log In

Actor | System
:-- | :-- 
(1) Example | &nbsp;
&nbsp; | (2) Response

Creating New User

New User                                     | System
:--                                          | :-- 
(1) User starts program                      | &nbsp;
&nbsp;                                       | (2) Show login screen with a button to Create New User
(3) User presses Create New User button      | &nbsp;
&nbsp;                                       | (4) Switch to Create New User window. Prompt user for email, full name, picture, bio, and password.
(5) User fills all fields and presses enter. | &nbsp;
&nbsp;                                       | (6) Ensure all fields are filled and check email is not already in use. If so then add user information to user.json and log into the system as the newly created user.