1. Create a new issue on Zenhub board

![Image 2020-10-12 at 2.16.18 PM.png](https://share.getcloudapp.com/llu221gw)
1. On local, create a new git branch for that issue (branch name should follow this {issue_number}/{branch_name})
1. Publish that branch and Check if the issue card is moved to In Progress column
1. Create a new PR (base: develop, compare: new_branch) and merge it in develop branch
1. Check whether the issue card is moved to Review/QA column on Zenhub board
1. Repeat above steps 2-3 times
1. Create a new PR (base: master, compare: develop) and merge it in master branch
1. Check whether the issue cards are moved to Done column on Zenhub board (all issue cards which are already merged in develop but not merged in master branch will be moved to Done column)
