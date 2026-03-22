# Domain Model Diagram for the system
<img width="776" height="784" alt="image" src="https://github.com/user-attachments/assets/8d080161-968f-43ac-b400-4a2d70a64438" />

# Use Case Diagram for the system
<img width="836" height="781" alt="image" src="https://github.com/user-attachments/assets/60315ca0-9a78-4f71-9a10-96ea14f3e5f2" />

# System Sequence Diagrams for each Critical Use Case

<img width="761" height="451" alt="createTask" src="https://github.com/user-attachments/assets/f4e369a6-2647-42fd-8d20-d4df08f18d1a" />

<img width="901" height="741" alt="updateTask" src="https://github.com/user-attachments/assets/8a8fd98d-ce11-4631-8af8-90e17d84007c" />

<img width="518" height="562" alt="viewTask" src="https://github.com/user-attachments/assets/fd7a8fef-fd1d-43a0-9c3e-7772cc6dbb5c" />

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

# Operation Contracts

<img width="551" height="786" alt="image" src="https://github.com/user-attachments/assets/267aecd1-87ef-4895-9349-a1de3b99c310" />

<img width="539" height="740" alt="image" src="https://github.com/user-attachments/assets/cf460e69-8c59-4cca-92df-dd2d4e49f8f8" />

