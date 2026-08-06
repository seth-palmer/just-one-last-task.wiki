## Test on new game save for Base Game
1. Start a new Game 

## Test on new game save for Space Age
1. Start a new Game with all space age mods installed
2. Open the JOLT tasks menu by clicking the **shortcut icon**

### Testing Task Features
1. Click <img width="53" height="30" alt="image" src="https://github.com/user-attachments/assets/e7243610-968a-4865-95c6-38449d6bd5d4" /> button to add a task
2. In the New Task window Enter _"title"_ press TAB
3. Enter _"desc"_ press TAB again then press ENTER
 - [ ] Only task title should be displayed
4. Click the task to expand and view the description.
  - [ ] "desc" should now be visible
5. Click the "+ Subtask" button
6. In the New Subtask window Enter _"subtask"_ in the title field then press ENTER
- [ ] Subtasks icon should be displayed with the number "1" next to it.


### Select, Move, and Delete tasks

#### Move tasks
1. Load Save "[item=repair-pack]Test_Functionality"
2. Switch to the "repair pack" group "Test Select, Move, Delete Tasks"
- [ ] The action buttons should be disabled <img width="367" height="43" alt="image" src="https://github.com/user-attachments/assets/f0005d5d-2530-4261-bfc5-3e39953eb7c3" />

3. Ctrl + Click "move 1" and "move 2"
4. Try to Ctrl + click "sub move 1" and get the error "Cannot select tasks from different levels"
5. Click the now enabled move up button <img width="34" height="35" alt="image" src="https://github.com/user-attachments/assets/43d9df2b-0c1c-4c59-b710-d7b3fa0b076e" /> 
- [ ] "move 1" and 2 should not swap positions

6. Click the move down button <img width="30" height="30" alt="image" src="https://github.com/user-attachments/assets/cdec0892-e3d5-4084-be7a-18f8da3b409a" /> until the tasks are at the bottom
- [ ] "move 1" and 2 should move down and stay in the same order

#### Delete Tasks
1. select "delete me" task and press the delete button <img width="48" height="47" alt="image" src="https://github.com/user-attachments/assets/9657fbb0-5624-4be2-9250-19c4e812e8e0" /> 
2. Do the same for the subtask "sub delete me"
- [ ] tasks should both be deleted

## Test on existing save with JOLT
Load saves with older versions
- v0.1.0
- v0.1.1
- v0.2.0
- v0.3.0
- v0.4.0
- v0.5.0
- v0.6.0


## Test on existing save without JOLT
Load "Test_groups_added_to_existing_saves", groups should be added.

Groups should be added for Gleba, Vulcanus, Fulgora, and Aquilo

## Test group added when planet researched
run 
```
/c game.player.force.technologies['planet-discovery-vulcanus'].researched = true
```
A group should be added with the title "Vulcanus" and the vulcanus icon

## Test removing Space Age
1. Disable Space age in mods list.
2. Load "Space_Age_Planets_Researched" (a save that has space age installed and groups with icons for planets).

All group icons should be "?" icons except Nauvis.

