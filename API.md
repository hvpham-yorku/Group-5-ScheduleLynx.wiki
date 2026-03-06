# Event Requests



# Task Requests

The Task API allows users to create, retrieve, update, and delete personal tasks. All routes are prefixed with `/api/tasks`

## 🔵 Creating a New Task

| URL          | Method | Header                               | Body | Success Response |
| :---         | :---   | :---                                 | :--- | :---             |
| `/api/tasks` | `POST` | `"Content-Type": "application/json"` | JSON | `201 Created`    |

##### JSON Body Payload

| Type   | Name           | Requirements | Acceptable Values/Formatting | Example       |
| :---   | :---           | :---         | :---                         | :---          |
| String | title          | @NotBlank    | Any                          | "Eat Cookies" |
| String | dueDate        | @NotNull     | YYYY-MM-DD                   | "1985-10-26"  |
| int    | estimatedHours | @Min(0)      | Zero or greater              | 5             |
| String | difficulty     | @NotNull     | "LOW", "MEDIUM", "HIGH"      | "MEDIUM"      |

Editor's Note: This needs to get fixed to EASY, MEDIUM, HARD.

## 🔵 Updating/Overwriting an Existing Task

| URL               | Method | Header                               | Body | Success Response  |
| :---              | :---   | :---                                 | :--- | :---              |
| `/api/tasks/{id}` | `PUT`  | `"Content-Type": "application/json"` | JSON | `202 Accepted`    |

##### JSON Body Payload

| Type   | Name           | Requirements | Acceptable Values/Formatting | Example       |
| :---   | :---           | :---         | :---                         | :---          |
| int    | id             | @Min(0)      | Zero or greater              | 2697          |
| String | title          | @NotBlank    | Any                          | "Eat Cookies" |
| String | dueDate        | @NotNull     | YYYY-MM-DD                   | "1985-10-26"  |
| int    | estimatedHours | @Min(0)      | Zero or greater              | 5             |
| String | difficulty     | @NotNull     | "LOW", "MEDIUM", "HIGH"      | "MEDIUM"      |

Be sure to pass the correct ID or else you may overwrite the wrong task!