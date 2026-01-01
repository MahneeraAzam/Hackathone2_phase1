# Tasks: Task CRUD Operations

**Input**: Design documents from `/specs/1-feature-task-crud/`
**Prerequisites**: plan.md (required), spec.md (required for user stories)

**Tests**: Tasks for tests are included to follow a TDD-like approach as outlined in the plan.

**Organization**: Tasks are grouped by user story to enable independent implementation and testing.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1, US2)
- Include exact file paths in descriptions.

---

## Phase 1: Setup & Core Model

**Purpose**: Initialize the project structure and define the core data entity.

- [X] T001 Create the file structure defined in `plan.md`: `src/models.py`, `src/services.py`, `src/cli.py`, and `tests/test_services.py`.
- [X] T002 In `src/models.py`, define the `Task` dataclass with fields for `id`, `title`, `description`, and `completed`. *(Ref: Plan - Project Structure)*

---

## Phase 2: Business Logic & Testing (Services)

**Purpose**: Implement and validate the core application logic. Tests should be written first to fail, then the implementation should make them pass.

### User Story 1: Create Task
- [X] T003 **[Test]** In `tests/test_services.py`, write a failing test for `create_task`.
- [X] T004 **[US1]** In `src/services.py`, implement the `create_task(title, description)` function. It should handle ID auto-incrementing.

### User Story 2: View Tasks
- [X] T005 **[Test]** In `tests/test_services.py`, write failing tests for `get_all_tasks` and `get_task_by_id`.
- [X] T006 **[US2]** In `src/services.py`, implement `get_all_tasks()` and `get_task_by_id()`.

### User Story 3: Update Task
- [X] T007 **[Test]** In `tests/test_services.py`, write a failing test for `update_task`.
- [X] T008 **[US3]** In `src/services.py`, implement `update_task(task_id, title, description)`.

### User Story 4: Delete Task
- [X] T009 **[Test]** In `tests/test_services.py`, write a failing test for `delete_task`.
- [X] T010 **[US4]** In `src/services.py`, implement `delete_task(task_id)`.

### User Story 5: Complete Task
- [X] T011 **[Test]** In `tests/test_services.py`, write a failing test for `toggle_task_completion`.
- [X] T012 **[US5]** In `src/services.py`, implement `toggle_task_completion(task_id)`.

---

## Phase 3: User Interface (CLI)

**Purpose**: Build the user-facing command-line interface.

- [X] T013 In `src/cli.py`, implement the main menu loop that continuously prompts the user for action until they exit.
- [X] T014 **[UI for US1]** In `src/cli.py`, implement the UI flow for adding a task, which calls `services.create_task`.
- [X] T015 **[UI for US2]** In `src/cli.py`, implement the UI flow for displaying all tasks, which calls `services.get_all_tasks`.
- [X] T016 **[UI for US3]** In `src/cli.py`, implement the UI flow for updating a task, which calls `services.update_task`.
- [X] T017 **[UI for US4]** In `src/cli.py`, implement the UI flow for deleting a task, which calls `services.delete_task`.
- [X] T018 **[UI for US5]** In `src/cli.py`, implement the UI flow for marking a task as complete, which calls `services.toggle_task_completion`.
- [X] T019 In `src/cli.py`, add user-friendly error handling (e.g., for "task not found").

---

## Phase 4: Final Integration

**Purpose**: Connect all the pieces and create the application entry point.

- [X] T020 In `main.py`, write the script entry point (`if __name__ == "__main__":`) that imports from `src.cli` and starts the main application loop.
