### Iteration 2
- Due Date: ~ 2023.11.23
- Meeting: 2023.11.23 21:00 PM @ ChangeUP Ground

### Iteration 2 Objectives & What we have done
1. Re-organize and construct the structure of blocks for md block. (**DONE**)
2. Specify the block structure (**DONE**)
3. Implement specific block features (**TODO**)
4. Implement our features (**Work In Process**)

### Define Block Structure
<div align="center"><img src="uploads/e7667a10819961143c781279262d3656/image.png" style="width: 20%; height: auto;"></div>

### BlockManager Flow
![image](uploads/541db31a08f024bfcc6d50a2baf253cd/image.png)

### Integrated Flow
![Screenshot_20231123-205226_Samsung_Notes](uploads/5351127736481913541f09983e8cd5fc/Screenshot_20231123-205226_Samsung_Notes.jpg)

##### User Story
- Expcted Speed: `1 unit/hour`

| Issue Number | Title                                                                         | Actual  | Estimated | Priority | Author                 |
| ------------ | ----------------------------------------------------------------------------- | ------- | --------- | -------- | ---------------------- |
| #14           | [Multi line editor](User-Story/Multi-line-text-editor)     |   11 units       | 4 units   | 1 | [Hyeli Jeong](@hyelie) |
| #13           | [Define Block class](User-Story/Define-Block-Class)     |   2 units       | 2 units   | 1 | [Hyeonsik Ham](@hhs0515)<br/>[Minsu Sun](@poodding397) |
| #15           | [Concrete Single Line Class](User-Story/Concrete-Single-Line-Class)     | 2 units | 2 units   | 1 | [Hyeonsik Ham](@hhs0515)<br/>[Minsu Sun](@poodding397) |
| #15           | [Concrete Multi Line Class](User-Story/Concrete-Multi-Line-Class)     | 2 units | 2 units   | 1 | [Hyeonsik Ham](@hhs0515)<br/>[Minsu Sun](@poodding397) |
| #15           | [Compatibility with Manager](User-Story/Compatibility-With-Manager)     | 6 units | 4 units   | 1 | [Hyeonsik Ham](@hhs0515)<br/>[Minsu Sun](@poodding397)<br/>[Yonghwan Kim](@kyh102824) |
| #16           | [Block classification from Manager](User-Story/Block-Classification-From-Manager)     |    | 4 units   | 1 | [Hyeonsik Ham](@hhs0515)<br/>[Minsu Sun](@poodding397)<br/>[Yonghwan Kim](@kyh102824) |
| #9           | [Complete text synchronization between Editor and Markdown](User-Story/Complete text synchronization between Editor and Markdown)     |     5 units     | 4 units   | 1 | [Hawoo Jung](@howru0321) |
| #9           | [Delete Listener Listening to Markdown Save Signals](User-Story/Delete Listener Listening to Markdown Save Signals)     |     1 units     | 1 units   | 2 | [Hawoo Jung](@howru0321) |
| #9           | [Applying Editor's Modifications to .md Files](User-Story/Applying Editor's Modifications to .md Files)     |   3 units       | 2 units   | 1 | [Hawoo Jung](@howru0321) |
| #9           | [Save Editor's Modifications](User-Story/Save Editor's Modifications)     |     3 units     | 3 units   | 1 | [Hawoo Jung](@howru0321) |
| #14           | [Apply CSS to editor](User-Story/Apply-CSS-to-editor)     |   2 units       | 3 units   | 1 | [Hyeli Jeong](@hyelie) |
| #14           | [Append key listener to JTextPane](User-Story/Append key listener to JTextPane)     |   2 units       | 2 units   | 1 | [Hyeli Jeong](@hyelie) |
| #12           | [Implement Block Manager](User-Story/Define-BlockManager-Class)     |   4 units       | 4 units   | 2 | [Yonghwan Kim](@kyh102824) |
| #10 , #11          | [Add Markdown(string) to html Util Function](User-Story/Add-Markdown(string)-to-html-Util-Function)     |   1 units       | 1 units   | 1 | [Donghun Shin](@sdh728) |

##### Feedback
- Try to implement with TDD(Test Driven Development)
- Try to pair-code fully
- Try to rotate the pair members
- Don't forget to mention about the pair-coding on the commit message
- Try to satisfy the criteria on the documents