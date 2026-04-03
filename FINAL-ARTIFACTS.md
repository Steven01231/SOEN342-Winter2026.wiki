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



# Complete Class Diagram
```mermaid
classDiagram
    direction TB

    class TaskStatus {
        <<enumeration>>
        OPEN
        COMPLETED
        REOPENED
        CANCELLED
    }

    class PriorityLevel {
        <<enumeration>>
        LOW
        MEDIUM
        HIGH
    }

    class Category {
        <<enumeration>>
        JUNIOR
        INTERMEDIATE
        SENIOR
    }

    class PatternType {
        <<enumeration>>
        DAILY
        WEEKLY
        MONTHLY
        CUSTOM
    }

    class TaskSearchUI {
        +submitCreateTask(data: TaskDTO) void
        +submitUpdate(taskId, data: TaskDTO) void
        +viewTask(taskId) void
        +submitSearch(criteria) void
        +requestCSVExport() void
        +requestICalExport() void
        +displaySuccess() void
        +displayTask(taskData) void
        +displayResults(tasks: List~Task~) void
        +promptDownload(file: File) void
    }

    class CSVImportUI {
        +submitImport(file: File) void
        +displayReport(result: ImportResult) void
    }

    class CollaboratorMenuUI {
        +requestOverloadedCollaborators() void
        +displayCollaborators(collaborators: List~Collaborator~) void
    }

    class TaskController {
        -tasksCatalog: TasksCatalog
        -projectsCatalog: ProjectsCatalog
        -collaboratorsCatalog: CollaboratorsCatalog
        -iCalService: ICalExportService
        +createTask(data: TaskDTO) Task
        +updateTask(id, data: TaskDTO) Task
        +searchTasks(filter: TaskSearchFilter) List~Task~
        +viewTask(id) Task
        +exportToICal(filter: TaskSearchFilter) File
        +getOverloadedCollaborators() List~Collaborator~
    }

    class CSVController {
        -tasksCatalog: TasksCatalog
        -projectsCatalog: ProjectsCatalog
        -tagsCatalog: TagsCatalog
        -collaboratorsCatalog: CollaboratorsCatalog
        +importFromCSV(file: File) ImportResult
        +exportToCSV() File
    }

    class Task {
        -title: String
        -description: String
        -creationDate: Date
        -dueDate: Date
        -priorityLevel: PriorityLevel
        -status: TaskStatus
        +getTitle() String
        +getDescription() String
        +getDueDate() Date
        +getStatus() TaskStatus
        +setStatus(s: TaskStatus) void
        +addSubtask(s: Subtask) void
        +getSubtasks() List~Subtask~
        +addTag(t: Tag) void
        +setRecurrence(r: RecurrencePattern) void
        +toCSVRow() String[]
        +hasDueDate() boolean
    }

    class Project {
        -name: String
        -description: String
        +getName() String
        +addTask(t: Task) void
        +addCollaborator(c: Collaborator) void
        +getTasks() List~Task~
        +getCollaborators() List~Collaborator~
    }

    class Collaborator {
        -name: String
        -category: Category
        -taskLimit: int
        +getOpenTaskCount() int
        +canAcceptTask() boolean
        +isOverloaded() boolean
        +getCategory() Category
        +getTaskLimit() int
    }

    class Subtask {
        -title: String
        -status: TaskStatus
        +complete() void
        +reopen() void
        +getStatus() TaskStatus
        +getTitle() String
    }

    class RecurrencePattern {
        -patternType: PatternType
        -customInterval: int
        -startDate: Date
        -endDate: Date
        -selectedDays: List~DayOfWeek~
        +generateOccurrences() List~Date~
        +getNextOccurrence() Date
    }

    class Tag {
        -keyword: String
        +getKeyword() String
    }

    class Record {
        -timestamp: Date
        -description: String
    }

    class TasksCatalog {
        -tasks: List~Task~
        +addTask(t: Task) void
        +removeTask(t: Task) void
        +findById(id) Task
        +findByTitle(title: String) List~Task~
        +findByStatus(status: TaskStatus) List~Task~
        +findByDateRange(from: Date, to: Date) List~Task~
        +search(filter: TaskSearchFilter) List~Task~
        +getOpenTasksWithoutDueDateCount() int
    }

    class ProjectsCatalog {
        -projects: List~Project~
        +addProject(p: Project) void
        +findByName(name: String) Project
        +getOrCreate(name: String) Project
        +getAllProjects() List~Project~
    }

    class TagsCatalog {
        -tags: List~Tag~
        +getOrCreate(keyword: String) Tag
        +getAllTags() List~Tag~
    }

    class CollaboratorsCatalog {
        -collaborators: List~Collaborator~
        +addCollaborator(c: Collaborator) void
        +getOverloaded() List~Collaborator~
        +getAllCollaborators() List~Collaborator~
    }

    class RecordsCatalog {
        -records: List~Record~
        +add(r: Record) void
        +getRecordsByTask(taskId) List~Record~
    }

    class TaskSearchFilter {
        -titleMatch: String
        -startDate: Date
        -endDate: Date
        -dayOfWeek: DayOfWeek
        -status: TaskStatus
        -projectName: String
        -collaborator: String
        +matches(t: Task) boolean
        +isEmpty() boolean
    }

    class CSVParser {
        +parse(file: File) List~TaskDTO~
        +validateRow(row: String[]) boolean
    }

    class CSVExporter {
        +export(tasks: List~Task~) File
        +buildRow(t: Task) String[]
    }

    class ICalExportService {
        -gateway: ICalExportGateway
        +generateICalFile(tasks: List~Task~) File
    }

    class ICalExportGateway {
        <<interface>>
        +exportToICal(tasks: List~Task~) File
    }

    class ICal4jAdapter {
        -calendarData: Object
        +exportToICal(tasks: List~Task~) File
        -formatSubtaskSummary(t: Task) String
    }

    %% Relationships and Patterns
    ICalExportGateway <|.. ICal4jAdapter
    ICalExportService o--> ICalExportGateway : uses

    TaskSearchUI ..> TaskController : uses
    CSVImportUI ..> CSVController : uses
    CollaboratorMenuUI ..> TaskController : uses

    TaskController ..> TasksCatalog : uses
    TaskController ..> ProjectsCatalog : uses
    TaskController ..> CollaboratorsCatalog : uses
    TaskController ..> RecordsCatalog : uses
    TaskController ..> ICalExportService : uses

    CSVController ..> TasksCatalog : uses
    CSVController ..> ProjectsCatalog : uses
    CSVController ..> TagsCatalog : uses
    CSVController ..> CollaboratorsCatalog : uses

    CSVController ..> CSVParser : delegates
    CSVController ..> CSVExporter : delegates
    TaskController ..> TaskSearchFilter : creates

    Project "1" *-- "0..*" Task : contains
    Project "1" *-- "0..*" Collaborator : has
    Task "1" *-- "0..20" Subtask : contains
    Task "1" *-- "1..*" Record : logs
    Task "1" o-- "0..1" RecurrencePattern : has

    Task "0..*" -- "0..*" Tag : tagged with
    Task "0..*" -- "0..1" Collaborator : assigned to

    TasksCatalog "1" *-- "0..*" Task
    ProjectsCatalog "1" *-- "0..*" Project
    TagsCatalog "1" *-- "0..*" Tag
    RecordsCatalog "1" *-- "0..*" Record
    CollaboratorsCatalog "1" *-- "0..*" Collaborator

    Task ..> TaskStatus : uses
    Task ..> PriorityLevel : uses
    Collaborator ..> Category : uses
    RecurrencePattern ..> PatternType : uses
```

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
    ->select(t : Task |
        (t.status = TaskStatus::TODO or t.status = TaskStatus::IN_PROGRESS)
        and t.dueDate.oclIsUndefined())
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
    ->select(t : Task |
        t.status = TaskStatus::TODO or t.status = TaskStatus::IN_PROGRESS)
    ->size() <= self.taskLimit
```