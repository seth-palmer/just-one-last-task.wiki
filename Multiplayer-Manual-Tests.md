## Overview
Don't test the features in detail, just see that the refreshes work.
Handle edge cases in automated single player tests.

## Setup

### Launch A Factorio
1. Launch Factorio in from the local (non-steam) version
2. Select **Multiplayer**.
3. Select **Host saved game**.
4. Load "Multiplayer_Manual_Tests_v0.5.0"

### Launch B Factorio
1. Launch other Factorio (steam is OK)
2. Select **Multiplayer**.
3. Select **Browse LAN games**.
4. Wait for the list to load and join the game you hosted before.

## Basic Tasks Features
### Setup
1. A & B both open Factorio and pin the windows open.

### Adding a Task
1. A adds a task "hi"
2. the task appears in B's task list

### Expanding details
1. A expands the details for "hi"
2. A's details are shown but B's task list does not change

### Adding subtasks
1. A clicks "+ Subtask" below "hello" adding the subtask "you"
2. the subtask number counter appears
3. A adds another subtask "general"
3. The task appears for A and the subtask counter increments to 2 for A&B

### Editing a Task
1. The details are expanded for A & B
2. A edits the task "hi" to "hello" with description "there"
3. the task title is updated and the description appears for both

### Editing a task that has moved groups
1. A presses the edit button for "hello"
2. B presses the edit button and moves

### Marking a task complete
1. A marks "hello" as complete
2. For both the task disappears and is replaced by the message "No tasks for this group..."

### Adding multiple tasks
1. A adds the tasks: "a", "b", "c" by pressing CTRL + ENTER in the task title field

### Viewing completed tasks
1. A marks "c" as complete
2. A clicks "show completed"
3. "hello" and "c" now appear for both A&B

### Marking a task incomplete
1. A unchecks "hello"
2. The task appears for B

## Controls Features
### Setup
1. A & B both open Factorio and pin the windows open.
2. A & B change to the "Controls Tests" group

### Move Up/Down
1. A does Ctrl + Click to Select "Down"
2. The controls panel is enabled, and the task is highlighted for A only
3. Press down once, then up twice
4. The task moves for both A&B

### Move multiple
1. A selects "Down" and "Up"
2. move both down to the bottom

### Deselect a task
1. A does Ctrl + Click to deselect "Down"
2. The task is un-highlighted

### Delete Subtask
1. A selects the subtask "sub Delete"
2. A presses Delete button
3. The task is removed for both players
4. The subtask icon is removed

### Delete Multiple
1. A selects "Delete 1" and "Delete 2"
2. A presses delete
3. The tasks are removed for both players

### Add subtask for deleted task
1. A Expands presses "+ subtask"
2. B deletes that task
3. A type "no crash" as the title and presses ENTER
4. An error message "Error: Parent task was deleted" is displayed

### Editing a deleted task
1. A presses the edit button for a task
2. B deletes that task
3. A presses "Confirm"
4. An error message appears

## Groups
### Setup
1. A & B both open Factorio and pin the windows open.
2. A & B open Group Management window

### Adding a Group
1. A Presses the New Group button
2. A new group with a "?" icon appears for both in both of their windows

### Editing a Group
1. Both players change to the new group
2. A edits to title to be "boo!"
3. A changes the icon to the "!"
4. A presses "Save"
5. The group title and icon updates for all windows

### Moving a Group
1. A Press the left arrow to move the group
2. The group changes order
3. (future feature the order changes only for player A)

### Deleting a Group with tasks
1. A selects the "Delete" group
2. A presses delete
3. A presses to confirm the deletion
4. The group disappears from all windows
5. For both players a new group is selected

