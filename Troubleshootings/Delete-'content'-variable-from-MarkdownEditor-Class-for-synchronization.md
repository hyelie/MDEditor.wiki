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