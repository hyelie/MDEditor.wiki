## Minutes of Meetings on [12-13-2023 21:00 ~ 23:00]
Author : [Hyeil Jeong](@hyelie)

#### Venue
CHANGeUP Ground 5F meeting room C1 & Microsoft Teams

#### Members in Present
| Name         | Attendance        | Role |
| ------------ | ----------------- | ---- |
| Hyeil Jeong  | O            |      |
| Donghun Shin |  O                 |      |
| Minsu Sun    |   O                |      |
| Hawoo Jung   |    O               |      |
| Hyeonsik Ham |     O              |      |
| Yonghwan Kim |      O             |      |

## Agenda
- The content written in [see problems](https://csed332.postech.ac.kr/md_editor/md_editor/-/wikis/Miscellaneous/Problems%20of%20Original%20plugin) is about formula rendering, and we Since I didn't cover this, I think I should make a gif of the internal instability and explosion rather than this part.
- user scenario
   - Currently only the line text is shown, but it would be nice to show the movement itself as a gif.
   - [Reference](https://csed332.postech.ac.kr/team7-2019/team7_project)
   - What's missing
     - There is a new block, but there is no delete block.
     - There is multi-block separate, but there is no multi-block union.
- Made a draft of [readme](https://csed332.postech.ac.kr/md_editor/md_editor/-/tree/develop?ref_type=heads)
- user story
   - Now we have to organize what we each did...
   - + Should I delete the user story in the documentation?
- test driven development
   -What should We add?
- It would be good to create a project structure diagram and how each module operates (overall structure diagram). It would be good to dig up a document explaining how the representative variables we use (MarkdownEditorImpl, BlockManager, Block, MultilineBlock, SinglelineBlock, and Keylistener) work.
- Everything on the issue board must be moved to closed.
- In the end, we need to remove unnecessary imports and remove all unused functions. I think I need to do some tweaking to the package configuration, and I need to write a javadoc. Coverage must also be provided.



## Meeting Notes

- Fixes
   - Name changed to `Easy Markdown Editor`
- @sdh728 - Edit table & prepare presentation
- @howru0321 - user scenario
- @poodding397 - Test Coverage
- @kyh102824 - Design landing page image
- @hyelie - Code and package refactoring, write Javadoc
- @hhs0515 - Class structure diagram, remove last prefix when new block is made.
- Problems with existing editor - @hyelie
- TDD documentation - @hyelie
- Added a line to the feature and deleted the image, deleted wysiwyg from Readme and wiki



## Deliverables by next meeting
This meeting is the last meeting before the final presentation. Last meeting is final iteration.