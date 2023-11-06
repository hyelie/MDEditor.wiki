# TODO
- Branching Rules
- Merge Rules
- Milestone Rules
- Issue Rules
- **Below are just template**

## Kanban
[Issue Board](https://csed332.postech.ac.kr/md_editor/md_editor/-/boards)

It is a system that divides columns according to progress status and tasks and writes down issues in each column to understand the current status of work at a glance.

We decided to organize Kanban in [Project Issue Board](https://csed332.postech.ac.kr/md_editor/md_editor/-/boards). All tickets will be issued and automatically assigned a unique number. For example, if #4 is assigned, the related commit is
Just write MK-4. Tickets (issues) must be archived and closed after completion.

#### Why use Kanban
This is to manage in real time who is doing what and what needs to be done in the future. And commit management becomes easier.

#### What is a ticket?
- One ticket (issue) per task.
- It is easier to manage commit records with tickets than to search for commit records later. Currently, a ticket number (issue number) is automatically assigned to each task in the GitHub project, so you can just use it as is. (i.e. git commit -m "MK-22 fix: fix something") +Not all commits need to have a ticket number.
- Whenever you think of something to do, add a ticket to the unfinished ticket, and mark anything in progress as an in-progress ticket. After moving it, just assign it to yourself.
- It doesn't necessarily have to be one commit per ticket. There will be many tickets with no commits at all, and one ticket may have multiple commits.



<br>

## Git Rules
### Branch creation rules
- The reason we use branch instead of just pushing to main is to use **Pull Request**.
- Branch names format is `hyelie/feature`. For example, `hyelie/extendSomething`.

### Commit message rule
- **Use the appropriate header for Commit.**
- Write concisely and understandably.
- All commit header and content should be written in English.
- When using a new header, please add it below.
- If you add the ticket number, the unique ticket number will be added in front of the header like this: commit -m "#302 fix: fixed some issues."

#### Commit Headers
| header | Meaning | Example |
|---|---|---|
| fix | Bug fixes | fix: fixed logo sticking out from top navbar in mobile |
| feat | Add new features | feat: added page skeleton for user login |
| BREAKING CHANGE | Commit with major changes in config or functionality | BREAKING CHANGE: Changed the Calendar component to something else!|
| docs | Edit development documentation | docs: minor fix in the backend readme |
| config | Change development or build config | config: changed gitignore config to rule out more files|
| test | Test related addition, change, deletion | - |
| refactor | Refactoring | - |
| etc | Various cases of ambiguous tagging | etc: added toy files to check git commands |

Reference: https://www.conventionalcommits.org/en/v1.0.0/



### Commit conflict resolution
For the safety of main, modify the project in each branch.
```
git checkout -b hyelie/newFeature # Create the newFeature branch by hyelie and use that branch
```

When committing, use stash and rebase basically. You need to commit frequently to avoid many conflicts.

Below is how to resolve commit conflicts. Please follow the steps below before every push until you get used to it. The reason why we use git rebase instead of git merge is because it makes my git log cleaner.
```
git add .
git stash                 # Save all changes you made to stash
git fetch origin          # Fetch new changes so far from remote
git rebase -i origin      # Get commits made by people on remote
git stash pop             # Retrieve saved information from stash.
git add [file name or .]  # Add files resolved after interactive conflict resolution.
git rebase --continue     # After add, continue and repeat until the rebase is finished. (If you do it all at once, you only need to add and rebase --continue once.)
git push                  # Push to your remote branch (later create a pull request)
```
- In this way, all changes made by other people are reflected and your own commit is overwritten. After that, you can resolve rebasing conflicts by going into each file.
- Now go to your own branch on the git homepage and create a Pull Request.
- After creation, merge if it is not important.
- **All merge or pull request muse be done after all test cases are passed!**