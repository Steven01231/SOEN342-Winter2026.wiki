

# Sequence Diagrams for each Critical Use Case

<img width="761" height="451" alt="createTask" src="https://github.com/user-attachments/assets/37ab7485-215d-4aba-aec4-74955b055396" />

<img width="901" height="741" alt="updateTask" src="https://github.com/user-attachments/assets/8a8fd98d-ce11-4631-8af8-90e17d84007c" />

<img width="761" height="451" alt="creatTask" src="https://github.com/user-attachments/assets/ae62576e-f33b-4070-83c0-6e7611b12547" />

# Use Case Scenario for a Critical Use Case

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-a18a33f3-7fff-8e8c-f191-0e3bb00e0322"><div dir="ltr" style="margin-left:-1.5pt;" align="left">
Title: | Create Task
-- | --
Description: | This use case allows users to add tasks in the application and store them in the database to keep track of every task
Primary Actor: | User
Stakeholders | Users: create and store tasksSystem: validate and persist task dataDatabase: store task data
Preconditions: | User is logged in the systemUser has permission to create tasks
Postconditions | The task is stored in the database if the operation has succeededThe system displays an error message if it fails
Inputs: | TitleDescription (Optional)
Outputs | success/error message
Main Success Scenario: | Success:User selects ‘Create Tasks’ OptionSystem asks for title and description, if wantedUser enters title and descriptionUser submits informationSystem validates input dataThe system creates a Task objectSystem adds Task to TaskDBDatabase confirms stored dataThe system displays a confirmation message to the userFailure:User enters title and descriptionUser submits informationSystem validates input dataIf title is empty or invalid → reject request.If validation fails → skip database operationOR system attempts database write operation and encounters:Connection failure/Constraint failure/Write errorSystem logs the errorThe system displays a failure message to the user

</div></b><!--EndFragment-->
</body>
</html>
