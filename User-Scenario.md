## Who is it for?

For users who are not yet familiar with markdown grammar, it is an editor developed to use markdown document modification more intuitively.

---

## Key Features

- It is really easy to find the part that the user wants to modify.
    
    This function will be very helpful for users who are not familiar with markdown grammar by making only the part that they want look like markdown grammar.
    

---

## How to open Editor

Simply open the .md file in the project to which the plugin is applied, and the Editor tab is automatically formed at the bottom.
![How_to_open_Editor](uploads/b3a5f985296c19e4131a73923198f582/How_to_open_Editor.gif)
---

## Synchronization between Editor and File

Editor, .md files are modified whenever user move the tab.

⇒User does not have to consider this part separately.
![Synchronization_between_Editor_and_File](uploads/e6abbbca10eb10d9b5a2b0056b02187e/Synchronization_between_Editor_and_File.gif)
---

## Modifying with Editor

### How to select the part that user want to modify

There are two ways to select

- Click the part that user want
- Move to the desired part via the up and down arrow keys

The selection is made by the type of markdown (headers, BlockQuote, Ordered List, Unordered List, ...).
![How_to_select_the_part_that_user_want_to_modify](uploads/936e89776c30e0ec4ad695dee50ad981/How_to_select_the_part_that_user_want_to_modify.gif)
### Type distinction

The editor divides the types into two main categories

- Single Block
    - What's inside a line or block
    - Plain Texts, Headers, …
- Multiblock
    - This is something that consists of multiple blocks together, occupies multiple lines, and forms part of a document
    - Ordered List. Unordered List, Block Quote, …

### Modifying

- Only the selected part will be undone, and it will look like a markdown grammar
- If user select another block after the modification, user can view the rendered text with the modification reflected

### Create new block

- Single block
    - Just need to press Enter once
    
    ![Create_new_block-single_block](uploads/b9c7e0aa84d09f0ae7830681ad8b4623/Create_new_block-single_block.gif)
- Multi block
    - Press Enter once to create an item, so press it once more in this state
    
    ![Create_new_block-multi_block](uploads/327001963bec8a483cef95df0283403e/Create_new_block-multi_block.gif)

### Delete block

- Single block
    - Press the delete button while the content has been erased
    
    ![Delete_block_-_single_block](uploads/5beddb94b4b2f2d784972f74f02e58d3/Delete_block_-_single_block.gif)
- Multi block
    - To delete each item, delete the contents of the item and press the delete button
    - Clear all contents and press delete button to delete the entire block
    
    ![Delete_block_-_multi_block](uploads/67da168c7d7fb25fbe8ad487d76c3c8f/Delete_block_-_multi_block.gif)

### Multi-block seperate

- When the format of the first or second line is destroyed
    - All lines are converted to single blocks.
- When other lines are destroyed
    - The corresponding line is converted into a single block
    - If there are more than two lines up or down, it is split into multi blocks
    
    ![Multi-block_seperate](uploads/35db4715b4512978dd8b97a2e951004d/Multi-block_seperate.gif)

### Single-block merge

- If there are consecutive single blocks, merge all those blocks into one multi block

![Single-block_merge](uploads/968a6ccc68dce7acdadce6812a5ba0a2/Single-block_merge.gif)

### Caret Position

- The location clicked before focus and the location after focus are the same
- Move the focus to the optimal caret position by considering the caret position even if you move the focus with the up and down key

⇒ User will not feel uncomfortable with the position of the caret

![Caret_Position](uploads/47472c709e630eafcac2113f83d4ce7d/Caret_Position.gif)

---

## How to Save

If user move the tab to an existing .md file, close the tab, or terminate the project, the modifications are automatically applied to the .md file.
=>User doesn't have to think about the storage at all!![How_to_open_Editor]