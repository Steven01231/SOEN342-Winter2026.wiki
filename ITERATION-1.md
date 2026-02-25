

# Sequence Diagrams for each Critical Use Case

<img width="761" height="451" alt="createTask" src="https://github.com/user-attachments/assets/f4e369a6-2647-42fd-8d20-d4df08f18d1a" />

<img width="901" height="741" alt="updateTask" src="https://github.com/user-attachments/assets/8a8fd98d-ce11-4631-8af8-90e17d84007c" />

<img width="761" height="451" alt="creatTask" src="https://github.com/user-attachments/assets/ae62576e-f33b-4070-83c0-6e7611b12547" />

# Use Case Scenario for a Critical Use Case

## Create Task Use Case

| Field | Description |
|-------|------------|
| **Title** | Create Task |
| **Description** | This use case allows users to add tasks in the application and store them in the database to keep track of every task. |
| **Primary Actor** | User |
| **Stakeholders** | **Users:** Create and store tasks<br>**System:** Validate and persist task data<br>**Database:** Store task data |
| **Preconditions** | - User is logged into the system<br>- User has permission to create tasks |
| **Postconditions** | - The task is stored in the database if the operation succeeds<br>- The system displays an error message if it fails |
| **Inputs** | - Title<br>- Description (Optional) |
| **Outputs** | Success or error message |

---

### Main Success Scenario

1. User selects **Create Task** option.  
2. System asks for title and optional description.  
3. User enters title and description.  
4. User submits information.  
5. System validates input data.  
6. System creates a Task object.  
7. System adds Task to TaskDB.  
8. Database confirms stored data.  
9. System displays a confirmation message to the user.

---

### Failure Scenario

1. User enters title and description.  
2. User submits information.  
3. System validates input data.  
4. If title is empty or invalid → reject request.  
5. If validation fails → skip database operation.  
6. OR system attempts database write operation and encounters:
   - Connection failure  
   - Constraint failure  
   - Write error  
7. System logs the error.  
8. System displays a failure message to the user.