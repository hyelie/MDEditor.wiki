A problem occurs with the caret position in the rendered state and the caret position in the text in the marked down state.

![image](uploads/2363eb672d27e76031130261a854f011/image.png)

The location of the caret in the rendered state

![image](uploads/837358c28ea29a3f301006988a93e596/image.png)

The caret location is different in the markdown text

This problem is caused by the prefix. Therefore, we added a function to align the caret according to the type of markdown.
The markdown type was distinguished through prefix, and the problem was solved by adjusting the position of the caret in consideration of the size of the prefix for each type.