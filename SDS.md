## Introduction 
This document purpose is to provide a design for the implementation of "BudgetBuddy" in terms of architecture and data storage.

## 1. Capabilities & Risks 

|  -  | Capabilities  | Description           | Risks |
| --- | ------------- | ----------------------| ----- |
|  0. | General      |         | • Team not familiar with python . |
|  1. | Register     | In order to use BudgetBuddy service ,user will need to register service by service registration or by google account. |   $12 |       
|  2. | Login | In order to get access to Budgeteer account, user need to login to BudgetBuddy.  |    $1 | 
|  3. | Create Budget |  In order to manage expenses for a specific occasion, Budgeteer need to create a Budget.       | • Team not familiar with python . |
|  4. | View a Budget | In order to get information regarding a budget budgeteer member of.   |   $12 |       
|  5. | Edit Entries | In order to edit entries in the budget. Permissions: budgeteer Manager Or Partner            |    $1 |    
|  6. | Edit proprieties | In order to  set up the budget properties Permissions: budgeteer Manager Or Partner       | • Team not familiar with python . |
|  7. | Add\Remove Budgeteers | In Order share the access of the budget. Permissions: budgeteer Manager |   $12 |       
|  8. | Logout| In case budgeteer want to finish the session.            |    $1 |    
|  9. | Forget Password | In case budgeteer forget his password and want to restore the password to get access to service .              |    $1 |   
|  10. | Invite a friend | In case budgeteer wants to share budget  with non member of service              |    $1 |   
|  11. | Site navigation | In order to get information about company  and help  use the service.            |    $1 |   

## 2. Deployment Diagrams
[Deployment Diagram](http://i.imgur.com/X9vo0Iv.jpg)

## 3. CRC Cards & Class/Object

[ Class/Object Diagrams](http://i.imgur.com/axF6WUM.jpg)

## 4. Sequence Diagrams
[Possible post-budget creation scenarios](http://i.imgur.com/tyJx0gS.jpg)
[Registration or signing in with Google service scenario](http://i.imgur.com/Vqief2c.jpg)

## 5. Persistence
[Persistence Diagram](http://i.imgur.com/nJPeTss.jpg)

## 6. Non Functional Requests
There are no non-functional requirements at this stage.

## 7. Risks Management

## 8. User Manual