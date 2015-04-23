## Introduction 
This document purpose is to design the implementation of "BudgetBuddy" in terms of architecture and data storage.

## 1. Capabilities & Risks 

[SDS - Software Design Specification Document](https://github.com/itai-m/BudgetBuddy/raw/master/projectPlanningFiles/SDS.docx)

|  -  | Capabilities  | Description           | Risks |
| --- | ------------- | ----------------------| ----- |
|  0. | General      |         | • Team not familiar with python . |
|  1. | Register     | In order to use BudgetBuddy service ,user will need to register service by service registration or by google account. | •	No team experience in google API.<br> •	No team experience in DataStore.<br> **Solution**: learn and test the google API & DataStore. |      
|  2. | Login | In order to get access to Budgeteer account, user need to login to BudgetBuddy.  |   •	Hacking to Budgeteer account. <br>**Solution**: create authentication by google authentication or by service authentication. | 
|  3. | Create Budget |  In order to manage expenses for a specific occasion, Budgeteer need to create a Budget.       | •	No team experience in DataStore, creating budget will cause save data in DataStore. <br>**Solution**: learn and test DataStore. |
|  4. | View a Budget | In order to get information regarding a budget budgeteer member of.   |  •	No team experience in DataStore ,view budget cause query on data in DataStore.<br> •	No team experience in creating  statistics  analyze. <br>**Solution**: learn and test DataStore and create methods that analyze our data and give statistic results. |       
|  5. | Edit Entries | In order to edit entries in the budget. Permissions: budgeteer Manager Or Partner            |    •	No team experience in DataStore , Edit Entries cause add data or change exist data in DataStore.<br> **Solution**: learn and test DataStore. |    
|  6. | Edit proprieties | In order to  set up the budget properties Permissions: budgeteer Manager Or Partner       | •	No team experience in DataStore , Edit proprieties cause add data or change exist data in DataStore.<br>**Solution**: learn and test DataStore. |
|  7. | Add\Remove Budgeteers | In Order share the access of the budget. Permissions: budgeteer Manager |   •	No team experience in DataStore, Add\Remove Budgeteers cause add\delete data in DataStore.<br> **Solution**: learn and test DataStore. |       
|  8. | Logout| In case budgeteer want to finish the session.            |    •	No predictable risks  |    
|  9. | Forget Password | In case budgeteer forget his password and want to restore the password to get access to service .              |    •	No predictable risks  |   
|  10. | Invite a friend | In case budgeteer wants to share budget  with non member of service              |    •	No predictable risks  |   
|  11. | Site navigation | In order to get information about company  and help  use the service.            |    •	No predictable risks  |   

## 2. Deployment Diagrams 
[Deployment Diagram](http://i.imgur.com/X9vo0Iv.jpg) 

## 3. CRC Cards & Class/Object 
[CRC Cards](http://i.imgur.com/hJJoc7X.jpg) 
<br> 
[ Class/Object Diagrams](http://i.imgur.com/axF6WUM.jpg) 

## 4. Sequence Diagrams 
[Possible post-budget creation scenarios](http://i.imgur.com/tyJx0gS.jpg)  
<br> 
[Registration or signing in with Google service scenario](http://i.imgur.com/Vqief2c.jpg) 

## 5. Persistence 
[Persistence Diagram](http://i.imgur.com/nJPeTss.jpg) 
 
## 6. Non Functional Requirements
There are no non-functional requirements at this stage. 

## 7. Risks Management 

| Risks  |The severity of the impact on the project  | Probability that the risk will occur |What steps will performed lowering risk |If the risk is realized | 
| --- | ------------- | ----------------------| ----- | ----| 
| Spam Bots | Spam bots that submit garbage values to the database (Google's Datastore) and corrupt the authenticity of the data (Global statistics won't be as accurate)| The probability for this risk to occur is a function of the exposure the service gets | A captcha on the registration page and an additional captcha that will appear on the entry submission form after a user have submitted several entries in an improbable timeframe| Find the offending users and remove all their entries from the database| 
|Denial of Service | Overload the website with requests that cause the website to work slowly or not at all|As mentioned above, the probability is a function of the exposure and success level of the service| Using CDN services such as Cloudflare to help mitigate the attacks | Once a DoS attack has been identified, the CDN will be turned on to help mitigate the attack|   
|Brute Force Attacks | Hack a Budgeteer account by brute forcing the password and tamper with the data|Depends on the will of the person to get the information| After 2 failed login attempts a captcha will be added to the login page| Reset the user's password, send it to his mail, and block attacker |   
## 8. User Manual 
[User Manual](https://github.com/itai-m/BudgetBuddy/wiki/User-Manual) 
