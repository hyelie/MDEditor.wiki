When testing the mouse listeners in Block.java, using event dispatcher from swing enables to test about mouse listeners.

Problem: But when testing the key listeners in SingleLineBlock.java or MultiLineBlock.java event dispatcher does not dispatch the event to the block where we want to conduct a test. This seems to be problem because of focus issue since key event was dispatched to the block only when that block is focused.

Solution: Retrieve direct key listeners from block and call the key listener with event we want to test.

![Screenshot_2023-12-14_at_2.16.53_PM](uploads/74a487b1fc2243fc4a4e604f328997d1/Screenshot_2023-12-14_at_2.16.53_PM.png)

![Screenshot_2023-12-14_at_2.17.59_PM](uploads/8b649d2ce2f84ec6b67bcf311fa96227/Screenshot_2023-12-14_at_2.17.59_PM.png)