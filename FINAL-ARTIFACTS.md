# Final Use Case Diagram
<img width="606" height="648" alt="Screenshot 2026-03-30 at 12 01 06 PM" src="https://github.com/user-attachments/assets/37cbee23-1722-4571-9669-0cca4c7b51fe" />

# Final Domain Model
<img width="775" height="728" alt="Screenshot 2026-03-06 at 5 00 41 PM" src="https://github.com/user-attachments/assets/c655d393-aa85-4637-97fc-4f8b0787f67e" />

# Final System Sequence Diagrams

## Create Task

<img width="1344" height="798" alt="CreateTaskUpdated" src="https://github.com/user-attachments/assets/4d75ddd7-f4ca-4d34-b7ba-b28d78e258db" />

## Updated Task

<img width="1136" height="937" alt="Update Task" src="https://github.com/user-attachments/assets/006154ba-db9c-44cb-a4eb-5a3e0deab42e" />

## View Task
<img width="518" height="562" alt="viewTask" src="https://github.com/user-attachments/assets/fd7a8fef-fd1d-43a0-9c3e-7772cc6dbb5c" />

## Search Task

<img width="981" height="848" alt="image" src="https://github.com/user-attachments/assets/2790f3a3-8506-473c-ad49-e87f0023e144" />

## *NEW* Export Task to iCal

<img width="796" height="702" alt="ExportTaskFinal" src="https://github.com/user-attachments/assets/1d83aebc-6464-43b1-8217-b3d2dfaea38f" />



# Partial Design Class Diagram
![Iteration 2 class diagram 342](https://github.com/user-attachments/assets/b07d180a-f1f1-4410-aa6a-9dd6df65e548)


[embed-3.html](https://github.com/user-attachments/files/26451520/embed-3.html)

Link: https://drive.google.com/file/d/1Fm_wP6EROJpwXQ8ob8jg8vmz04kOLcUK/view?usp=sharing
<img width="615" height="825" alt="image" src="https://github.com/user-attachments/assets/3a5f1dd4-0db5-4b87-8f28-380d9c1add24" />

# Interaction Diagrams (Sequence)

## UC1 : Create Task
<img width="824" height="651" alt="image" src="https://github.com/user-attachments/assets/3fb4cefb-531d-4ccd-a098-330758bf6f40" />


## UC1 (Alt) : Set Recurrence

<img width="612" height="413" alt="image" src="https://github.com/user-attachments/assets/063e9ccb-984b-47d4-83a1-db2749707baf" />

## UC2 : Update Task

<img width="829" height="523" alt="image" src="https://github.com/user-attachments/assets/628d2e1f-9090-4fac-b196-a23eaea30638" />

## UC2 (Alt) : Assign Collaborator

<img width="647" height="517" alt="image" src="https://github.com/user-attachments/assets/8cecb1d5-6088-4184-af69-5a9fb3e41e95" />

## UC3 : View Task

<img width="829" height="600" alt="image" src="https://github.com/user-attachments/assets/7cdddc94-1f86-465a-839e-6a0df354aa94" />

## UC3 (Alt) : View Activity History

<img width="641" height="401" alt="image" src="https://github.com/user-attachments/assets/a457e215-f566-4f1c-a4a7-126d9881e36e" />

## UC4 : Search Task

<img width="829" height="564" alt="image" src="https://github.com/user-attachments/assets/200e9101-4991-4da8-b297-4e76efafc1d9" />

## UC4 (Alt) : Export to CSV

<img width="829" height="540" alt="image" src="https://github.com/user-attachments/assets/5a525eab-e145-4851-afcb-9db6def86f4c" />

## UC5 : Import from CSV

<img width="829" height="617" alt="image" src="https://github.com/user-attachments/assets/10f83182-c5f9-4aa1-86a6-1010798bd39e" />

# Other Constraints (Object Constraint Language)

## Constraint 1 — A task cannot have more than 20 sub-tasks
 
```ocl
context Task
inv: self.subtasks->size() <= 20
```

## Constraint 2 — The number of open tasks without a due date should not exceed 50
 
```ocl
context TasksCatalog
inv: self.tasks
               ->select(t: Task | t.status = TaskStatus::OPEN (to_do/in_progress) and t.dueDate.oclIsUndefined())
               ->size() <= 50
```
## Constraint 3 — The limit for open tasks for each collaborator category is a positive integer
 
```ocl
context Collaborator
inv: self.taskLimit > 0
```

## Constraint 4 — No collaborator must be overloaded
 
```ocl
context Collaborator
inv: self.tasks
                ->select(s : Subtask | s.status = TaskStatus::OPEN (to_do/in_progress))
                ->size() <= self.taskLimit
```