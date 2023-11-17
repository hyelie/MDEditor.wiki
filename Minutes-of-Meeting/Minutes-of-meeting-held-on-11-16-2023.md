## Minutes of Meetings on [11-16-2023 21:00 ~ 01:00]
Author : [Shin Donghun](@sdh728)

#### Venue
CHANGeUP Ground 5F meeting room C1 / Microsoft Teams 

#### Members in Present
| Name         | Attendance        | Role |
| ------------ | ----------------- | ---- |
| Hyeil Jeong  | O                 |      |
| Donghun Shin | O                 |      |
| Minsu Sun    | O                 |      |
| Hawoo Jung   | O                 |      |
| Hyeonsik Ham | O                 |      |
| Yonghwan Kim | O                 |      |

## Agenda
Class structure

## Meeting Notes
- Class structure
    - Add new block when Enter has pushed
    - manage each block
    - table, list - escape when two serial Enter had pushed
        - multiple lines in a block - quote, list, table, codeblock
    - the very first prefix is used to main prefix.
    - bold, italic, underbar etc are rendered in block, not make new block.


- events
    - input enter
        - create new block
        - if enter in the middle of line, create new block start from the rest text
        - if end line of list, table etc, then escape current block
    - move cursor
        - by arrows
            - move between blocks or internal block, with proper cursor place.
        - by mouse
            - cursor move to the place user clicked.
    - Backspace

- Class structure

![image](uploads/89f4c4641498203a0c972cb743416e18/image.png)

## Deliverables by next meeting
Next Monday(11-13-2023) 21:00