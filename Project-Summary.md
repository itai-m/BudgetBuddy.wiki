# Iteration 4 Summary
[Iteration 4](https://github.com/itai-m/BudgetBuddy/wiki/Iteration-4%2C-Refactoring%2C-Testing%2C-Features-and-Deploying/_edit)
# Project Summary Presentation
[Project Summary Presentation](https://github.com/itai-m/BudgetBuddy/blob/master/ProjectPlanningFiles/final/BudgetBuddy%20-%20Final.pptx)
# Updated project documents
###[Updated SRS](https://github.com/itai-m/BudgetBuddy/blob/master/ProjectPlanningFiles/SRS.docx)
# Product durability 
## Input validation:
- Valid email validation (contains the '@' character).
- Validate that mandatory fields are filled and provide indication if data is missing.
## Accessibility
- Bad URL requests are redirected to a 404 page.
- Permission checking for every action done by the user (Cookies, BudgetBuddy permission level).
## Password hashing
- Passwords are stored in the MD5 hash instead of plain text.

# Environment
- The product is only supported from web browser - not supported from mobile phone.

# Team values
- Integrity: Throughout the project, the team communicated with integrity, and we didn't have to deal with cases of dishonesty. 
The work throughout the project was pleasant thanks to that value.
- Discipline: For most of the time, the team conducted its work in a disciplined manner, every team member took care of his portion of the team effort.
- Accountability: For most of the time, the team members were aware of the objectives they had to complete, and when some objectives could not be met, the member took accountability for it.
- Professionalism: The team members accepted the challenges of working in unfamiliar environment and technologies, and completed his objective in a professional manner.
 
# Iterations effectiveness
- The division of the project into iteration helped us to build the project in a modular way.
- Each iteration had its own goals that helped us focus.
- The iteration length was a little tight, but all in all we met our goals.

# Reflections on the project
## Lessons learned
- **Researching and learning of new technologies before starting to use them**: During the project we weren't acquired with large portions of the technologies used, such as: Django, Datastore, JSON and combining those together in order to achieve a functioning project.
The fact we didn't do our research caused us to spend time in the beginning of each iteration.
- **Combining different templates (HTML/CSS)**: Since we worked in parallel creating the website layout, there has been a lot of HTML/CSS collisions, the lack of short-term integration caused us to lose some time when combining everything together.
- **Providing a visual product to the customer at the end of each iteration**: In iteration 2, we focused on building the Datastore module and API, and even though it provided us with important infrastructure for the future iteration, it did not provide a visual product to the customer to show progress.
- **Meeting the code convention agreed upon**: In the project planning stage, we agreed to a certain coding convention, but during the project we did not enforce them, which resulted in a non-consistent code, and caused us some time at Iteration 4 when we refactored most of the code to fit the convention.

## Facing challenges
- **Teamwork**: Since and no team member had experience at working in a project of this magnitude, at the beginning of the project, it was challenging to coordinate and cooperate.
As the project progressed, the team work has improved, we learned to recognize each member weaknesses and strengths and assign the tasks accordingly.
- **New technologies**: During the project we were exposed to several new technologies, since no team member had experience with these technologies, we had to to put aside some time dedicated to understand the manner of using team and how to tie them together, and bring the project to its final completed state.

## Conservation points:
- **Meeting the goals in the given time constraints**: At the end of each iteration, all the goals were successfully achieved (And sometime we even added a little extra).
- **Arranging of the project files**: The arrangement of the project files were done in a solid manner, separating them into folder by categories - for example, Django pages, static content, templates etc.
- **Validation**: Validated invalid/missing input, maximum characters constraint, checking invalid URL, hashing the user password in the Datastore, permission by BudgetBuddy defined permission-levels and by valid cookies to represent a logged-in user, preventing duplicate requests by disabling the button after the first click, and enabling it when getting a success back from the server side.

## Project development process (Agile):
- Inception
- Drafting the SRS document.
- Drafting the SDS document.
- Iteration 0 - ZFR - Providing the an initial product with minimal functionality.
- Iteration 1 - Site interface design - Designing the layout for the website without functionality.
- Iteration 2 - Datastore API - Design the Datastore models, implementing and providing an API for the Datastore.
- Iteration 3 - Logical implementation - Implementing the logic, and lacing the logic with the site layout and the Datastore API to bring the product to production state.
- Iteration 4 - Testing, refactoring, features and deployment - Finalizing the code, adding new features, adding various validations and deployment of the product.

## Summary
### Tools used
- **GitHub**: Contributed a lot to the parallel work between the team members, and assisted in managing and synchronizing the source code.
- **PyCharm**: This IDE has assisted us in many ways, since it provided support for all the languages we used in the project - Javascript, Pytohn, HTML, CSS and additionally, it provides support with Google App Engine so you can run the code directly from the IDE without using the Google App Engine Launcher.

### Working with the project mentors
- During the project, the project mentors has given us technical and practical advice, that assisted us in understanding and executing our ideas with the different technologies. <br>At the end of each iteration the mentors has given us knowledge that assisted us in the next iteration.

### Future plans for the product
- We currently have no plans to continue the project, as it's in his final state.

### Course Summary
- The course has given us knowledge and instruments in planning, designing and executing a project of this magnitude from its inception to a working production state.
- The course has exposed us to a various new technologies that was unfamiliar for us.
- The course has taught us to work with source control (git and GitHub) in an appropriate way.
- The course has given us the experience of working as a team.