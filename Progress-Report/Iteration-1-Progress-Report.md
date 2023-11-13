_**Remarks**_ (_**You should remove this comment from your webpage.**_)

  - _**Actual: actual story points you have spent of the user stories in this iteration: initially, blank.**_
  - _**Estimated: estimated story points of the user stories in the current or future iterations.**_
  - _**You should revise the user stories and estimates for the next iterations for each iteration.**_
  - _**If needed, user stories should be divided into several smaller stories to fit in one iteration, when doing revision.**_
  - _**Considering your new estimates, you should divide the user stories among iterations (which user story is going to be done in which iteration).**_


### Iteration 1
- Due Date: ~ 2023.11.14

##### Confirm Out Project Topic & Details
- Topic: Development of "_**REALTIME**_ Rendered Markdown Editor"
- Details: 
  - Real Time: Use file synchronization on converting tabs for raw file and editor view
  - Rendering: Use Markdown <-> HTML Converter to Render and Update the file contents
  - Editor: Provide two tabs for edit
    - Raw File Tab: Show the raw contents of markdown file -> original view of markdown file in provided by Intellij
    - Editor Tab: Show the web view(HTML) of markdown file. We can edit where and when we click the contents of the view.

##### Development Policy
_(more details at [Development Policy](./Development-Policy))_

###### Commit Policy
- Use appropriate commit headers in front of commit messages
- Clarify the issue number in front of commit header if the commit involves to the issue.

###### Branch Policy
- Use modified git flow.
- Use total 4 branches mainly. (`main`, `develop`, `hotfix`, `feature`)
- Feature branches will be used during implementation of each features.
- Branch names should be intuitive enough to recognize feature's behavior by it.

###### Commit Conflict Policy
- Basically use `git rebase` for the merging the features.
- Each merge should be conducted after the pull/merge request issued by developers.

##### Set up initial base codes for development
- Write basic gradle projects and commited them to repository.
- Publish `development` branch

##### Decide Features and Assign Features to Developers
###### Features
- GUI: Floating two tabs(raw markdown file view, editor view)
- File Synchronization: Synchronizing file on changing the tabs
- Markdown <=> HTML Converter: Convert markdown and html in both way
- Editor: Editor used to modify contents

###### Assignments
- **Team 1**
  Members: [Yonghwan Kim](@kyh102824), [Hawoo Jung](@howru0321), [Hyeli Jeong](@hyelie)
  | Feature Name         | # of Assigned Developer(s) | Developers                                       |
  | -------------------- | -------------------------- | ------------------------------------------------ |
  | GUI                  | 1                          | [Yonghwan Kim](@kyh102824)                       |
  | File Synchronization | 2                          | [Hawoo Jung](@howru0321), [Hyeli Jeong](@hyelie) |

- **Team 2**
  Members : [Minsu Sun](@poodding397), [Donghun Shin](@sdh728), [Hyeonsik Ham](@hhs0515)
  | Feature Name         | # of Assigned Developer(s) | Developers                |
  | -------------------- | -------------------------- | ------------------------- |
  | MD -> HTML Converter | 1                          | [Minsu Sun](@poodding397) |
  | HTML -> MD Converter | 1                          | [Hyeonsik Ham](@hhs0515)  |
  | Editor               | 1                          | [Donghun Shin](@sdh728)   |


##### User Stroy
_(more details at [User Story](./User-Story))_
- Expcted Speed: `1 unit/hour`


|   Title          |  Actual  | Estimated |  Priority  | Description |
| ---------------- | -------- | --------- | ---------- | ----------- |
| Set Timeout      | 5 units  |  3 units  |      1     | Allow User to specify thresholds for test duration |
| On-the-fly Test  |          |  1 units  |      3     | Collect test information on the fly                |
| Show New Results |          |  8 units  |      2     | Display newly failing/passing tests                |

Initialize the plugin
MD -> HTML Converter
HTML -> MD Converter


##### Feedback
