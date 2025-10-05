# Task Manager Database Project

## Overview
This project is a simple **Task Manager** database built using **MySQL**, where users can manage their assigned tasks.  
It demonstrates creating databases, relationships, CRUD operations, joins, sorting, pagination, and use of aggregate functions.



## Database Details

### **Database Name**
`task_manager`



### **Tables Created**

#### `users` Table
| Column Name | Type | Description |
|--------------|------|-------------|
| id | INT (PK, AUTO_INCREMENT) | Unique user ID |
| name | VARCHAR(100) | Name of the user |
| email | VARCHAR(100), UNIQUE | Email address |
| created_at | TIMESTAMP | Record creation time |

#### `tasks` Table
| Column Name | Type | Description |
|--------------|------|-------------|
| id | INT (PK, AUTO_INCREMENT) | Unique task ID |
| user_id | INT (FK → users.id) | The user who owns this task |
| title | VARCHAR(150) | Title of the task |
| description | TEXT | Details of the task |
| status | ENUM('pending', 'in_progress', 'completed') | Current task status |
| created_at | TIMESTAMP | Record creation time |

---

## Relationship
**One-to-Many (1:N)**  
One user can have many tasks.  
This relationship is implemented through the foreign key:  
```sql
FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE;

---


| Operation        | Query Example                                                       |
| ---------------- | ------------------------------------------------------------------- |
| Create DB        | `CREATE DATABASE task_manager;`                                     |
| Create Tables    | `CREATE TABLE users (...); CREATE TABLE tasks (...);`               |
| Insert Data      | `INSERT INTO users...; INSERT INTO tasks...;`                       |
| Select All Tasks | `SELECT * FROM tasks;`                                              |
| Update Task      | `UPDATE tasks SET status='completed' WHERE id=2;`                   |
| Delete Task      | `DELETE FROM tasks WHERE id=8;`                                     |
| Sorting          | `SELECT * FROM tasks ORDER BY created_at DESC;`                     |
| Pagination       | `SELECT * FROM tasks LIMIT 5 OFFSET 0;`                             |
| Count Tasks/User | `SELECT users.name, COUNT(tasks.id) FROM users LEFT JOIN tasks...;` |
| Inner Join       | `SELECT users.name, tasks.title FROM users INNER JOIN tasks...;`    |
| Left Join        | `SELECT users.name, tasks.title FROM users LEFT JOIN tasks...;`     |
| Right Join       | `SELECT users.name, tasks.title FROM users RIGHT JOIN tasks...;`    |
