Block requests BlockManager by using BlockEvent.

1. NEW_BLOCK

   When SingleLineBlock gets `VK_ENTER` once or MultiLineBlock gets `VK_ENTER` twice without any contents, BlockManager creates a new Block after the current block, and moves focus to the new block.
2. DELETE_BLOCK

   When any Block gets `VK_BACK_SPACE` at the first caret position of the block, BlockManager deletes current block and move every raw text and focus to previous block.
3. OUTFOCUS_BLOCK_UP

   When any Block gets `VK_UP` at the first caret position of the block, BlockManager moves focus to previous block if possible.
4. OUTFOCUS_BLOCK_DOWN

   When any Block gets `VK_DOWN` at the last caret position of the block, BlockManager moves focus to next block if possible.


![image](uploads/252b5e66f173232a122aee679cfdbf41/image.png)
![image](uploads/66812f41efe223224839bcf26f5f6324/image.png)

