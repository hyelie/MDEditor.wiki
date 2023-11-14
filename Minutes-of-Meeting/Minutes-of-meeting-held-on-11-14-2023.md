## Minutes of Meetings on \[11-14-2023 22:00 \~ 22:30\]

Author : Hyeonsik Ham

#### Venue

Library 5th floor, Group meeting room A

#### Members in Present

| Name | Attendance | Role |
|------|------------|------|
| Hyeil Jeong | O | Moderator |
| Donghun Shin | O |  |
| Minsu Sun | O |  |
| Hawoo Jung | O |  |
| Hyeonsik Ham | O | Scribe |
| Yonghwan Kim | 1 minute late |  |
|  |  | TA |

## Agenda

Iteration 1 Demo

- Project Wiki
  - Wiki page
  - Progress report
  - Development policy
    - Decided to use Kanban
      - Issue unique ticket number for each task
    - Git rules
      - Branches: main, develop, hotfix, feature
      - Commit message rules:
        - Tag issue number and commit.
        - Do not exceed 50 letters.
        - rebase-based Merge request: Commit looks prettier!
  - issue board
  - Weekly meeting: 5 meetings, usually on Microsoft Teams meeting
- git
  - commit log
  - gitignore
- user story
  - user story list & what we have done & demo
- Contributions:
  - Hyeli Jeong: Team/Development Leader, Developed 3 user stories (8 units)
  - Hyeonsik Ham: HTML to MD, Searching options for implementing the task. converter rules with Minsu Sun
  - Hawoo Jung: Developed 2 user stories (6 units)
  - Donghun Shin: Planning Leader, Working on planning editor, Approved 2 Merge Requests
  - Yonghwan Kim: QA Leader, Found 2 TextPane for GUI options.
  - Minsu Sun: Presenter, MD to HTML, Looking for the options. Progress report & converter rules with Hyeonsik Ham
- SD-based
  - Listener, Observer pattern
  - No code smell yet

## Meeting Notes

- How to implement?
  - **Object (Node) for each component (tag)**
    - Use abstract class for object creation. (Inherits JTextPanel)
    - Manage nodes inside the linked list.
    - Keep both original markdown text and html in the node.
    - When a node is clicked, ready for the update.
    - When a node is updated, destruct the node and create a new node.
    - When markdown is being saved, parse every object in the linked list and copy to virtual file, overwrite the original file.
    - Render back to markdown **line by line.**
    - CSS should be delivered for each nodes.
    - No need to make HTML2MD
    - Tree-based implementation?
      * 
  - Undecided method
    * Table
      * Parser
    * Image
    * Inline markdown syntax such as bold, underbar, italic
    * ...
  - QA
    - Whether it works fine with every markdown/html syntax
    - Impossible to test UI

### Comments

- TA Feedback:
  - Each member should be assigned to any roles.
  - We need a large screen for iteration demo.
  - Since this is TA's first iteration 1 meeting, TA cannot tell we're doing well or not.
  - Use concepts learned during SD class
    - Module-based design
    - Test-driven development
  - Call TA anytime if you have any questions.

## Deliverables by next meeting

- Iteration 2 meeting fixtures.