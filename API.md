# Event Requests



# Task Requests

The Task API allows users to create, retrieve, update, and delete personal tasks. All routes are prefixed with `/api/tasks`

## Endpoints

### Creating a New Task

| URL          | Method | Header                               | Body | Success Response |
| :---         | :---   | :---                                 | :--- | :---             |
| `/api/tasks` | `POST` | `"Content-Type": "application/json"` | JSON | `201 Created`    |

#### JSON Body Payload

| Type   | Name           | Requirements | Acceptable Values/Formatting |
| :---   | :---           | :---         | :---                         |
| String | title          | @NotBlank    | Any                          |
| String | dueDate        | @NotNull     | YYYY-MM-DD                   |
| int    | estimatedHours | @Min(0)      | Zero or greater              |
| String | difficulty     | @NotNull     | "LOW", "MEDIUM", "HIGH"      |  

Editor's Note: This needs to get fixed to EASY, MEDIUM, HARD.