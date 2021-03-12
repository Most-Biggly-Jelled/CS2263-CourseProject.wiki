# Use Case Diagram
![UML use case diagram for to-do list manager](images/uml/UseCaseDiagram.png "To-do list use case diagram")


# Use Cases
## Creating a List (ID: List-Create)

User A                                        | System
:--                                           | :--
(1) User presses button to create a new list. | &nbsp;
&nbsp;                                        | (2) Open List Creation window and prompt for a list name.
(3) User types a name and presses Enter.      | &nbsp;
&nbsp;                                        | (4) Check list name doesn't already exist. If so, create the new list and set as current list.

## Modifying Lists (ID: List-Modify)

User A                                                    | System
:--                                                       | :--
(1) User selects a list and presses Edit button.          | &nbsp;
&nbsp;                                                    | (2) Ensure list belongs to User A. If not, disallow editing. Otherwise, open List Edit window.
(3) User modifies the name of the list and presses Enter. | &nbsp;
&nbsp;                                                    | (4) Check list name doesn't already exist. If so, duplicate all tasks and information from the list to a new list with the modified name. Delete old list and alert user of successful modification.

## Searching For a Task (ID: Task-Search)

| Actor                                                              | System                                                    |
|--------------------------------------------------------------------|-----------------------------------------------------------|
| 1.User selects the search "Button" or "Prompt"                     |                                                           |
|                                                                    | 2.System Asks user to input search                        |
| 3.User inputs search and apply filters (labels priority, due date) |                                                           |
|                                                                    | 4.System displays Tasks matching or similar to user input |
| 5.User Can Select a task from list                                 |                                                           |
|                                                                    | 6.System Displays Task                                    |

## Modifying Tasks (ID: Task-Modify)

| Actor                                                                  | System                                                                                                      |
|------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------|
| 1. User Opens Program                                                  |                                                                                                             |
|                                                                        | 2. System shows splash screen, opens program, and prompts for login                                         |
| 3. User logs in                                                        |                                                                                                             |
|                                                                        | 4. System verifies credentials, if correct continue, otherwise display error and prompt for new login info  |
| 5. User can select their list/tasks or search for list/task            |                                                                                                             |
|                                                                        | 6. User can select "edit" from list or task page(only available if this was a task or list created by them) |
| 7. User is allowed to edit list or task and must save before exiting.  |                                                                                                             |
|                                                                        | 8. If user has not saved, prompt with warning message if user has saved, skip this step                     |
| 9. User may now view edited list and task                              |                                                                                                             |                                                                                                     |

## Creating Sub-Tasks (ID: Subtask)
| Actor                                             | System                                                                                                                                                                  |
|---------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| (1) User selects a task from a list.              |                                                                                                                                                                         |
|                                                   | (2) Display task details.                                                                                                                                               |
| (3) Select 'Add Subtask'.                         |                                                                                                                                                                         |
|                                                   | (4) Checks that selected task does not have a parent class.  If it does, system prints the appropriate message and exits.  If not, prompt user for name of new subtask. |
| (5) Enters the name/title of the Subtask.         |                                                                                                                                                                         |
|                                                   | (6) Prompts user for further information about the new subtask; due date, etc.                                                                                          |
| (7) Select save when finished adding information. |                                                                                                                                                                         |


## Deleting Tasks (ID: Task-Delete)
| Actor                                          | System                                                                                 |
|------------------------------------------------|----------------------------------------------------------------------------------------|
| (1) Selects the task that needs to be deleted. |                                                                                        |
|                                                | (2) Accesses and displays task.                                                        |
| (3) Selects "Delete"                           |                                                                                        |
|                                                | (4) Confirms that the user wishes to delete the task and associated subtasks (if any). |
| (5) Selects "Yes"                              |                                                                                        |
|                                                | (6) Deletes task and updates the JSON file for that user.                              |

## Moving Tasks Between Lists (ID: Task-Move)

User                                                           | System
:--                                                             | :--
(1) User selects "Move to Another List" under the task options."  | &nbsp;
&nbsp;                                                          | (2) System provides a list of available lists for the user to choose from.
(3) User selects list to move task to.                          | &nbsp;
&nbsp;                                                          | (4) System asks for confirmation "Move <name_of_task> to <selected_list>?"
(5) User selects "Move" (or cancel to cancel the process).       | &nbsp;
&nbsp;                                                          | (6) System removes task from original list and adds it to the selected list.

## Changing Views (ID: List-Change)

User | System
:--                                                             | :--
(1) User selects a "Change List" options.                        | &nbsp;
&nbsp;                                                          | (2) System provides a list of available lists for the user to view
(3) User selects list to view.                                   | &nbsp;
&nbsp;                                                          | (4) System removes current tasks from view and displays tasks in the selected list.
(5) User selects "Move" (or cancel to cancel the process).       | &nbsp;
&nbsp;                                                          | (6) System removes task from original list and adds it to the selected list.

## Admin Resets User Password (ID: Admin-Reset)

Admin | System
:-- | :--
(1) Admin starts program and logs in with admin username and password | &nbsp;
&nbsp; | (2) Validate admin credentials and show modified admin UI with list of users.
(3) Admin selects specific user to reset their password | &nbsp;
&nbsp; | (4) Open UI to modify the specified user
(5) Admin changes user's password and notifies user of change so they can log in. | &nbsp;

## Creating New User (ID: User-Create)

New User                                     | System
:--                                          | :--
(1) User starts program                      | &nbsp;
&nbsp;                                       | (2) Show login screen with a button to Create New User
(3) User presses Create New User button      | &nbsp;
&nbsp;                                       | (4) Switch to Create New User window. Prompt user for email, full name, picture, bio, and password.
(5) User fills all fields and presses enter. | &nbsp;
&nbsp;                                       | (6) Ensure all fields are filled and check email is not already in use. If so then add user information to user.json and log into the system as the newly created user.
