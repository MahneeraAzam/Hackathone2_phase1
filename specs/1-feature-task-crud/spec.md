# Feature Specification: Task CRUD Operations

**Feature Branch**: `1-feature-task-crud`  
**Created**: 2025-12-29  
**Status**: Draft  
**Input**: User description: "Phase 1: Task CRUD ki specifications bana sakein."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Create a Task (Priority: P1)
As a user, I want to create a new task with a title and description, so I can keep track of what I need to do.

**Why this priority**: This is the most fundamental action; without it, the application has no data to work with.

**Independent Test**: Can be tested by calling the 'add' command and verifying that a new task appears in the subsequent 'view' command output.

**Acceptance Scenarios**:
1. **Given** I am in the main menu, **When** I select "Add a new task" and provide a title and description, **Then** a new task is created with a unique ID and a "Pending" status.
2. **Given** I am adding a new task, **When** I provide an empty title, **Then** the system shows an error and the task is not created.

---

### User Story 2 - View Tasks (Priority: P2)
As a user, I want to see a list of all my tasks with their status, so I can review my pending and completed items.

**Why this priority**: Viewing tasks is essential to track progress and decide what to do next.

**Independent Test**: Can be tested by calling the 'view' command after adding one or more tasks.

**Acceptance Scenarios**:
1. **Given** there are existing tasks, **When** I select "View all tasks", **Then** all tasks are displayed with their ID, title, description, and completion status.
2. **Given** there are no tasks, **When** I select "View all tasks", **Then** a message like "No tasks yet" is displayed.

---

### User Story 3 - Update a Task (Priority: P3)
As a user, I want to modify the title and description of an existing task, so I can correct mistakes or add more details.

**Why this priority**: Updating allows for flexibility as tasks evolve.

**Independent Test**: Can be tested by calling the 'update' command on an existing task and verifying the changes with the 'view' command.

**Acceptance Scenarios**:
1. **Given** an existing task, **When** I select "Update a task" and provide its ID and new details, **Then** the task's title and/or description are updated.
2. **Given** I try to update a task, **When** I provide a non-existent ID, **Then** the system shows a "Task not found" error.

---

### User Story 4 - Delete a Task (Priority: P3)
As a user, I want to remove a task from my list by its ID, so I can clear out items that are no longer needed.

**Why this priority**: Deleting helps keep the task list clean and relevant.

**Independent Test**: Can be tested by calling the 'delete' command on an existing task and verifying its removal with the 'view' command.

**Acceptance Scenarios**:
1. **Given** an existing task, **When** I select "Delete a task" and provide its ID, **Then** the task is permanently removed from the list.
2. **Given** I try to delete a task, **When** I provide a non-existent ID, **Then** the system shows a "Task not found" error.

---

### User Story 5 - Complete a Task (Priority: P2)
As a user, I want to mark a task as complete, so I can track my accomplishments.

**Why this priority**: Completing tasks is the primary goal of a to-do application.

**Independent Test**: Can be tested by calling the 'complete' command on an existing task and verifying the status change with the 'view' command.

**Acceptance Scenarios**:
1. **Given** a pending task, **When** I select "Mark a task as complete" and provide its ID, **Then** the task's status changes from "Pending" to "Done".
2. **Given** a completed task, **When** I select the same action, **Then** its status toggles back to "Pending".

### Edge Cases
- What happens when the user enters an invalid command or choice in the menu?
- How does the system handle non-numeric input when an ID is expected?
- What is the behavior if the in-memory storage becomes very large? (Out of scope for Phase 1, but a consideration).

## Requirements *(mandatory)*

### Functional Requirements
- **FR-001**: System MUST allow users to create a task with a title and description.
- **FR-002**: System MUST allow users to view all tasks.
- **FR-003**: System MUST allow users to update an existing task's title and description by its ID.
- **FR-004**: System MUST allow users to delete a task by its ID.
- **FR-005**: System MUST allow users to toggle a task's completion status by its ID.
- **FR-006**: System MUST store tasks with a unique, auto-incrementing ID.
- **FR-007**: System MUST operate on in-memory storage only for this phase. Data will not be persisted between application runs.

### Key Entities *(include if feature involves data)*
- **Task**: Represents a to-do item.
  - `id` (integer, unique)
  - `title` (string)
  - `description` (string)
  - `completed` (boolean)

## Clarifications

### Session 2025-12-29
- Q: Should data be persisted to a file (e.g., JSON) or remain in-memory only for this phase? → A: In-Memory Only

## Success Criteria *(mandatory)*

### Measurable Outcomes
- **SC-001**: A user can successfully perform all five CRUD operations (Create, View, Update, Delete, Complete) through the CLI menu.
- **SC-002**: The application correctly handles invalid input (e.g., non-existent IDs, non-numeric choices) by displaying user-friendly error messages without crashing.
- **SC-003**: Task IDs are unique and auto-increment correctly, starting from 1 for the first task.
