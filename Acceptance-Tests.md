Below are the acceptance tests organized according to their corresponding use case.

## Creating a List (ID: List-Create)
### Main Flow
**Given:** To-do list manager main window after logging in.

**When:** User clicks a "Create New List" button.

**And:** User enters a valid and unique name for the new list.

**Then:** Create a new empty list using the name input.

### Non-Unique List Name
**Given:** To-do list manager main window after logging in.

**When:** User clicks a "Create New List" button.

**And:** User enters a list name that already exists for that user.

**Then:** Alert user a list with that name already exists. Return to name input window.

### Illegal List Name
**Given:** To-do list manager main window after logging in.

**When:** User clicks a "Create New List" button.

**And:** User enters a list name that contains illegal characters.

**Then:** Alert user the list contains illegal characters and can not be created. Return to name input window.


## Modifying Lists (ID: List-Modify)
### Main Flow
**Given:** At least 1 list already created with a valid name.

**When:** User selects a list and clicks a "Edit List" button.

**And:** User enters a valid and unique name for the list.

**Then:** Create a new list using name input. Move all tasks from old list to the new list. Ensure new list is created correctly then delete the old list.

### Non-Unique New Name
**Given:** At least 1 list already created with a valid name.

**When:** User selects a list and clicks a "Edit List" button.

**And:** User enters a list name that is already in use for the user.

**Then:** Alert user the list name is already in use. Return to List Modification window.

### Illegal New List Name
**Given:** At least 1 list already created with a valid name.

**When:** User selects a list and clicks a "Edit List" button.

**And:** User enters a list name that contains illegal characters.

**Then:** Alert user the list contains illegal characters and can not be modified. Return to List Modification window.


### Corrupted List to Modify
**Given:** At least 1 list already created that has been corrupted either by external user modification or a write error.

**When:** User selects the list and clicks a "Edit List" button.

**Then:** Alert user the list is corrupted. Attempt to move all tasks from list to a new placeholder list. Prompt user to delete the corrupted list.

## Searching For a Task (ID: Task-Search)

**Given:** A task

**When:** User inputs task they are searching for

**Then:** System Displays tasks with similar entries/keywords to user search

## Modifying Tasks (ID: Task-Modify)

**Given:** User selects a task

**When:** User selects modify task

**Then:** System allows user to modify task with text fields and is then prompted to save. 

## Creating Sub-Tasks (ID: Subtask)

### Main Flow
**Given:** One task

**When:** The user selects "Add SubTask"

**Then:** The system creates a new task under the parent task with information supplied by the user.

### Task has a Parent Task

**Given:** A task

**When:** The task already has a parent task (i.e. the task is already a subtask)

**Then:** Print appropriate message to the user and exit.

### Illegal Name
**Given:** A task

**When:** The user tries to name the new subtask using illegal characters

**Then:** The system informs the user that the subtask name is illegal and prompts user to give a legal subtask name.

## Deleting Tasks (ID: Task-Delete)

### Main Flow
**Given:** A task

**When:** User selects "Delete"

**And:** The system asks to confirm deletion and user confirms

**Then:** The system deletes the task, any associated subtasks, and updates the JSON file for that user.

### User fails to Confirm
**Given:** A task

**When:** User selects "Delete"

**And:** The system asks to confirm deletion and user selects "Cancel Deletion"

**Then:** System exits without deleting.

## Moving Tasks Between Lists (ID: Task-Move)

**Given:** At task to be moved

**And:** A list to move the task to

**When:** User select the "Move to Another List" option

**Then:** System removes the given task from its current list and adds it to the given list

## Changing Views (ID: List-Change)

**Given:** A list to view

**When:** The user requests to change the displayed list

**Then:** System removes current list from the window and adds the requested list

## Admin Resets User Password (ID: Admin-Reset)
### Main Flow
**Given:** To-do list manager main window after logging in as an admin.

**When:** Admin selects a user who cannot remember their password. Admin clicks a "Reset Password" button and inputs a new password.

**Then:** Change password for the selected user. Notify admin the password was successfully changed.

### Corrupted User
**Given:** To-do list manager main window after logging in as an admin where a user has forgotten their password and corrupted their files in the process of attempting to recover their password.

**When:** Admin selects a user whose file has been corrupted either by external user modification or a file write error.

**Then:** Alert admin the user is corrupted and cannot be accessed. Attempt to recover any data from user and move it to a new temporary user. Prompt admin to delete the corrupted user.

## Creating New User (ID: User-Create)
### Main Flow
**Given:** To-do list manager login screen.

**When:** New user selects "Create New User" button and enters a unique, legal user name and a password.

**Then:** Create new user using name and password input. Log the user in and show the main window.

### Non-Unique E-Mail
**Given:** To-do list manager login screen.

**When:** New user selects "Create New User" button and enters an email already in use by another user.

**Then:** Alert the user the email is already in use.
