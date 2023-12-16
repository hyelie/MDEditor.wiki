Related with #9.

## Problem
 In order for the WYSIWYG MarkdownEditor to be seen as a UI, the `getComponent()` function must be called.
```
    /**
     * Returns a component which represents the editor in UI.
     */
    @Override
    public @NotNull JComponent getComponent() {
        //jTextPane.setText(makeHtmlWithCss("<center><u>Text</u></center>" + content));
        jTextPane.setText(Utils.stringToHtml(content));
        return jTextPane;
    }
```
 The `getComponent()` function sets the `content` variable with the most up-to-date text value to the text of the `jTextPane` and returns the `jTextPane`.

```
    //Markdown to Editor
    private void setContentFromFile()
    {
        try {
            content = VfsUtil.loadText(file);
        } catch (IOException e) {
            throw new RuntimeException(e);
        }
    }
```
The problem is that the time when the `content` is updated is when the tab is changed.This means that if you modify the editor's text (modify the text value of `jTextPane`) while the Editor tab is open and you do not select another tab, the content is no longer up-to-date.

![image](uploads/c26a92663fff5c2904016565a67a3230/image.png)

If the editor tries to end the project without moving the tab after modifying the text, the `getComponent()` function is called and the `content` is set to the editor's text rather than the latest value, causing the correction to be rolled back.

## Solution
### Correct `EditorText`'s text bar after deleting the `content` variable
```
//Markdown to Editor
    private void updateEditor()
    {
        try {
            EditorText.setText(VfsUtil.loadText(file));//Change jTextPane variable name to 'EditorText'
        } catch (IOException e) {
            throw new RuntimeException(e);
        }
    }
```
```
/**
     * Returns a component which represents the editor in UI.
     */
    @Override
    public @NotNull JComponent getComponent() {
        return EditorText;
    }
```
As above, the problem was solved by deleting the `content` variable and implementing the editor's corrections so that they could be applied immediately.

