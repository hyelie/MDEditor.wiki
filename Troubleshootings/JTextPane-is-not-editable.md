Related with #14.

## Problem
My code inherits FileEditor, and when I open a file in `.md` format, it will create a multi-line JTextPane to take input from the user.

I have succeeded in printing multiple JTextPane. As I intended, when multiple JTextPane are displayed on the screen and if there is a margin, they are displayed glued on top.

However, when I run my code, it outputs several `asdf` strings, but they are **not editable**.

```
public class MyEditor implements FileEditor {
    List<Block> list = new LinkedList<>();
    Box interiorPanel = Box.createVerticalBox();
    JPanel wrapper = new JPanel( new BorderLayout() );
    JScrollPane scrollPane = new JScrollPane(wrapper);

    public MyEditor(Project project, VirtualFile file) {
        wrapper.add(interiorPanel, BorderLayout.PAGE_START);

        for(int i = 0; i<4; i++){
            Block block = new Block();
            block.setText("asdf");
            block.setEditable(true);
            list.add(block);
        }
    }

    @Override
    public @NotNull JComponent getComponent() {
        for(JTextPane elem : list){
            elem.setEditable(true);
            interiorPanel.add(elem);
        }

        return scrollPane;
    }

    ...
```

Block is simply an inheritance from JTextPane.

```
public class Block extends JTextPane {
    // nothing here yet
}
```

![Kh6Uk](uploads/f7fcd1cea73a3133aeff367c2f6489d1/Kh6Uk.png)

The execution result is as shown in the picture above. They are **not editable**.

## What I did

I tried running the same code in Java to see if there was a problem with the use of the swing component, and it's output fine there. As shown in the picture below, the cursor is displayed well, and the text can be edited here.

![xA65p](uploads/0be18b5cd328164578afcee24577e3a3/xA65p.png)

## Solution
### Define scrollPane as final
The solution is not perfect, but IntelliJ's FileEditor's `getComponent()` function seems to be called multiple times. Such as when a file is saved, or when the user clicks on the screen, etc.

I'm not sure, but it seems that when `getComponent()` is called multiple times, the components **crashed** so the JTextPane cannot be modified.

Therefore, I used the scrollPane only once in the GUI.

```
@Override
public @NotNull JComponent getComponent() {
    return scrollPane;
}
```
In the upper code, `scrollPane` is defined as `final` and updated its content in other functions.

### SwingUtilities.invokeLater()

Also, I used `SwingUtilities.invokeLater()`. It is a method for safely performing tasks related to GUI updates and event handling in the Swing framework. `SwingUtilities.invokeLater()` allows safely manipulate Swing components from another thread.

Therefore, when update GUI, `SwingUtilities.invokeLater()` **must** be called.

```
SwingUtilities.invokeLater(() -> {
    update();
});
```