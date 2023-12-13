This is how 'Easy Markdown Editor' works:

![image](uploads/f6965523925fa3b25f81f0e14101e0a8/image.png){width="614" height="487"}

The system is largely implemented in two types of observer patterns. (1) blocks notifies the blockManager, (2) blockManager notifies the MarkdownEditor. This structure helped to lower the degree of decoupling among objects.

This class diagram briefly shows the relationships among the actual classes.

![image](uploads/c970e353f2552f2513af56f52f06568c/image.png){width="653" height="516"}

1. `block` is a basic class where we change markdown contents. They contain mdText, which is a raw text for .md file. Features are implemented for how blocks should be displayed as well as mouse activity listeners.
2. `SingleLineBlock` and `MultiLineBlock` extends block, and they have different purposes to help convenient markdown usages.

   Because these two block types have different behaviors in terms of keyboard activities, `SingleLineBlock` and `MultiLineBlock` have different keyListeners. `MultiLineBlock` has additional field called `type`, which literally carries the type such as ordered/unordered list, quotes, checkbox, etc. Picture below elaborates which block type is responsible for the functions of markdown.

    ![image](uploads/29ab7026b3fd00619562189618cdf54e/image.png){width=410 height=238}
3. blockManager has a linked list for the blocks, and blockEvent handling functions. blockManager also merges/seperates/type-casts blocks. You can see the types of `blockEvent` below.

   ![image](uploads/27eb84a4c7b0884c11b35a8804361f0e/image.png){width="395" height="174"}
4. markdownEditor handles the total system. This class loads the text in the beginning, and saves in the end. It also has role to update UI during the operation.