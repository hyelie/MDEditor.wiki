there are some case Focus lost at mdEditor.updateUI() is called in blockevent.

```plaintext
case OUTFOCUS_CLICKED ->{
                BlockParse(idx);
                blockOnFocus.renderHTML();
                mdEditor.updateUI();
                blockList.get(idx).requestFocusInWindow();
                blockOnFocus = blockList.get(idx);
            }
```

we can resolve it by covering the requestFocusInWindow() with SwingUtilities.invokeLater().

for example.

```plaintext
case OUTFOCUS_CLICKED ->{
                BlockParse(idx);
                blockOnFocus.renderHTML();
                mdEditor.updateUI();
                SwingUtilities.invokeLater(()->{
                    blockList.get(idx).requestFocusInWindow();
                });
                blockOnFocus = blockList.get(idx);
            }Troubleshhootings/focus lost when mdEditor.updateUI() is called
```