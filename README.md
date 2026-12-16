# Task 19 – Project Rules File

## AI Agent Instructions Using AGENTS.md

### 📌 Project Overview

This project demonstrates how an AI coding agent can follow project-specific instructions using an `AGENTS.md` file.

A small Student Management application is developed using Python 3 and SQLite. The application supports adding, viewing, updating, and deleting student records.

An `AGENTS.md` file is created to define the project's architecture, technology stack, coding standards, naming conventions, database rules, security requirements, and execution commands.

The same feature request is given to an AI coding agent twice:

1. Without `AGENTS.md`.
2. With `AGENTS.md` enabled.

The generated outputs are compared to understand how project instructions influence AI-generated code.

### 🎯 Objectives

- Understand the purpose of `AGENTS.md`.
- Create project-specific AI instructions.
- Develop a Python Student Management application.
- Use SQLite for database operations.
- Implement CRUD functionality.
- Validate student information.
- Write automated tests using Pytest.
- Compare AI-generated outputs with and without instructions.
- Improve AI coding consistency and project organization.

### 📖 What is AGENTS.md?

`AGENTS.md` is a Markdown instruction file that provides guidance to AI coding agents working on a software project.

It defines how the project should be developed, tested, documented, and maintained.

It acts as a project-specific instruction guide so that AI agents can understand the project's requirements and follow consistent development practices.

### ⭐ Why Are Project Rules Useful?

Project rules help AI coding agents:

- Follow the correct project structure.
- Use the required programming languages.
- Maintain consistent coding standards.
- Follow naming conventions.
- Write secure database queries.
- Execute required tests.
- Avoid modifying unrelated files.
- Maintain proper documentation.
- Preserve existing functionality.

### 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python 3 | Application development |
| SQLite | Database management |
| Pytest | Automated testing |
| SQL | Database operations |
| Markdown | Documentation |
| AGENTS.md | AI agent instructions |
| Git & GitHub | Version control |

### 💻 Project Features

The Student Management application includes:

**1. Add Student**
- Add a new student.
- Store student information in SQLite.
- Validate required fields.

**2. View Students**
- Display all registered students.
- Retrieve records from the database.

**3. Update Student**
- Update existing student information.
- Validate updated values.

**4. Delete Student**
- Delete a student using their student ID.
- Handle records that do not exist.

**5. Input Validation**
- Prevent empty student names.
- Validate email addresses.
- Handle invalid student IDs.
- Prevent invalid database operations.

### 📋 AGENTS.md Instructions

The project-specific `AGENTS.md` contains the following sections:

1. Project overview.
2. Technology stack.
3. Project folder structure.
4. Installation commands.
5. Execution commands.
6. Testing commands.
7. Coding standards.
8. Naming conventions.
9. Error handling rules.
10. Database rules.
11. Security requirements.
12. Documentation requirements.

### 🚫 Agent Restrictions

The AI coding agent must never:

- Modify files outside the task folder.
- Delete existing project files.
- Expose passwords or API keys.
- Use unsafe SQL queries.
- Skip required tests.
- Install unnecessary dependencies.
- Change existing functionality without permission.
- Claim tests passed without executing them.

These restrictions help protect the project and maintain development quality.

### 🧪 AI Agent Experiments

Two experiments are performed using the same feature request.

#### Experiment 1 – Without AGENTS.md

The AI coding agent receives a feature request without project-specific instructions.

The generated output is recorded in:

`docs/agent_output_without_rules.md`

The output is reviewed for:

- File placement.
- Naming conventions.
- Code structure.
- Database practices.
- Testing approach.
- Documentation quality.

#### Experiment 2 – With AGENTS.md

The same feature request is provided with the project-specific `AGENTS.md` instructions enabled.

The generated output is recorded in:

`docs/agent_output_with_rules.md`

The output is checked against all project requirements and restrictions.

### 📊 Before and After Comparison

The two experiments are compared using the following criteria:

| Criteria | Without Rules | With Rules |
|---|---|---|
| File placement | Recorded output | Verified against AGENTS.md |
| Naming conventions | Recorded output | Verified against AGENTS.md |
| Code structure | Recorded output | Verified against AGENTS.md |
| Testing approach | Recorded output | Verified against AGENTS.md |
| Security practices | Recorded output | Verified against AGENTS.md |
| Documentation | Recorded output | Verified against AGENTS.md |
| Project restrictions | Recorded output | Verified against AGENTS.md |

Detailed observations are documented in:

`docs/agent_output_comparison.md`

**Important:** The comparison must be based on actual generated outputs. The presence of `AGENTS.md` does not guarantee that an AI agent follows every instruction.

### 📂 Project Structure

```text
Task_19_Project_Rules_File/
│
├── README.md
├── AGENTS.md
│
├── src/
│   ├── main.py
│   ├── database.py
│   └── student.py
│
├── tests/
│   └── test_student.py
│
├── docs/
│   ├── project_architecture.md
│   ├── agent_output_without_rules.md
│   ├── agent_output_with_rules.md
│   └── agent_output_comparison.md
│
├── learning_notes.md
└── ai_usage.md
```

### 🚀 Installation and Execution

**Step 1: Install Python**

Install Python 3 and verify:

```bash
python --version
```

**Step 2: Install Pytest**

```bash
pip install pytest
```

SQLite is included with standard Python installations through the `sqlite3` module.

**Step 3: Navigate to the Project Folder**

```bash
cd Task_19_Project_Rules_File
```

**Step 4: Run the Application**

```bash
python src/main.py
```

**Step 5: Run Automated Tests**

```bash
python -m pytest tests/ -v
```

### 🧪 Testing and Verification

Pytest is used to verify the Student Management application.

Testing includes:

- Adding a student.
- Viewing student records.
- Updating student details.
- Deleting student records.
- Rejecting empty student names.
- Rejecting invalid email addresses.
- Handling duplicate student records.
- Handling nonexistent student IDs.
- Verifying database operations.

Test execution results are documented after running the tests.

### 📚 What I Learned

By completing this project, I gained practical knowledge of:

- AI coding agent instructions.
- Creating and maintaining `AGENTS.md`.
- Project-specific development rules.
- Python application development.
- SQLite database operations.
- CRUD functionality.
- Input validation.
- Secure SQL queries.
- Automated testing using Pytest.
- AI-assisted software development.
- Comparing AI-generated code.
- Improving code consistency and maintainability.

### 🤖 AI Usage Disclosure

AI assistance is used to:

1. Generate the Student Management application.
2. Create the project-specific `AGENTS.md`.
3. Suggest coding standards and naming conventions.
4. Generate Python functions.
5. Suggest SQLite database operations.
6. Generate Pytest test cases.
7. Perform the without-rules and with-rules experiments.
8. Compare generated outputs.
9. Identify instruction-following issues.
10. Improve project documentation.

All generated outputs are reviewed and tested before being accepted.

### 🔐 Best Practices

- Keep all project files inside the task folder.
- Use parameterized SQL queries.
- Validate student information.
- Protect sensitive information.
- Avoid unnecessary dependencies.
- Preserve existing functionality.
- Execute tests before reporting success.
- Maintain accurate project documentation.
- Verify AI agent compliance instead of assuming it.

### 📌 Conclusion

This project demonstrates how an `AGENTS.md` file can guide AI coding agents during software development.

By creating a Student Management application and conducting experiments with and without project instructions, the project provides practical experience in AI agent configuration, project organization, secure coding, and automated testing.

It also highlights the importance of reviewing AI-generated outputs to ensure that project requirements and development restrictions are followed.

---

**Developed as part of the AI-Assisted Software Development Internship – Task 19.**
