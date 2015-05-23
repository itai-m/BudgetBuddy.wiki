# Goals Iteration 3
- Implement the connection between the user interface created in iteration 1 to the database API created in
  iteration 2. The implementation will be by creatimg logicl functions that will execute the connection.



# Implementation Evaluation Plan

| #        |           Title                       | 
|----------|---------------------------------------|
|    1     | Registration functionality |
|    2     | Login functionality |
|    3     | Logout functionality |
|    4     | View all budgeteer budgets list functionality |
|    5     | Edit budgeteer properties functionality |  
|    6     | Add & Edit budget entries functionality |
|    7     | Edit budget properties functionality |
|    8     | Viewing a budget functionality |
|    9     | Budget creation functionality |
|    10    | Notifications functionality |



# Unit Test
To determine successful completion of the iteration, we check all the service functionality of submit,retreive and modify data to BudgetBuddy DB.

| #        |           Unit Test                       | Outcome |
|----------|-------------------------------------------|---------|
|    1     | Registration functionality | Validate Password and Confirm Password fields, then send Username and Email fields for existence check against the Datastore, if fails - reload the page and mark the problematic fields, if it succeeds, send the data as a Budgeteer object to the Datastore, store the received userId in the client host as cookie, and redirect to the main page. 
|    2     | Login functionality | Return userId & Forwards Budgeteer home page or in case userName or password incorrect stay in current page. |
|    3     | Logout functionality | Destroys the cookie in the clients host, after logging out client shouldn't be able to view any of the privileged pages (Pages that requires being logged in). |
|    4     | View all budgeteer budgets list functionality | Verify that all the Budget objects are presented with the appropriate functionality for each Budget, derived from the Budgeteer permission in that specific Budget. |
|    5     | Edit budgeteer properties functionality | Verify that the Edit Budgeteer Properties page is loaded with the correct Budgeteer information, and after submitting the changes, verify that all changes has been applied. |
|    6     | Add & Edit budget entries functionality | Adding entry: After submitting the entry, verify that it is being displayed in the Budget page.<br>Editing entry: Verify that the Edit an Entry page is loaded with the correct Entry data, and after submitting the changes, verify that the changes has been applied.|
|    7     | Edit budget properties functionality | Verify that the Edit Budget Properties page is loaded with the correct Budget information, and after submitting the changes, verify that all changes has been applied. | 
|    8     | Viewing a budget functionality  | Verify that all Budget entries are present, and derived from permissions, the ability to add, remove, or edit entries. additionally, verify that the budget data is displayed correctly in the pie charts. |
|    9     | Budget creation functionality | Verifying that after creating a Budget, the Budget indeed appears in the Budgets page, additionally, verify that the budget appears in the Budget page of all the other Budgeteers included in this Budget with the correct permission - Manager permission for the creator, Partner/Viewer permission for every other Budgeteer included. |
|    10    | Notifications functionality | Verify that the Notification appears on all Budgeteer accounts that are the destination for that Notification object, and also has their settings set to show that Notification type. |

# Roles

### Product Owner
TBD.

### Scrum Master
Rotem

### Develop
Nadav <br>
Itai <br>
Liran <br>
Rotem 

### Testing
Nadav

# Iteration Goals Progression
[Iteration 3 Goals - Github Issues](https://github.com/itai-m/BudgetBuddy/milestones/Iteration%203) <br>
[Iteration 3 Board - Gissues](http://gissues.com/?repo=itai-m%2FBudgetBuddy)

# Relevant Diagram
[CRC Cards](http://i.imgur.com/hJJoc7X.jpg) 
<br> 
[ Class/Object Diagrams](http://i.imgur.com/axF6WUM.jpg) 
<br>
[Software Requirements Specification Document - User Story](https://github.com/itai-m/BudgetBuddy/blob/master/ProjectPlanningFiles/srsv4.docx)


# Iteration Summary
## Before Task Board
[Imgur](http://i.imgur.com/ZeiTYrg.png)
## After Task Board
TODO
## Meetings Summary
TODO
