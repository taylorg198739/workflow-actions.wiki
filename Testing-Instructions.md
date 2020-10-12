1. Create a new issue on Zenhub board

![](https://image.prntscr.com/image/4sPejSJRTpqCiTuIWNiiCg.png)

2. On local, create a new feature branch for that issue. Branch name should follow this format {issue_number}/{branch_name}.
For further details, please see [`feature-branch` name convention](https://github.com/taylorg198739/workflow-actions/wiki/Branching-Guide)

```
$ git checkout develop
$ git pull
$ git checkout -b <issue number>/<keywords description>
$ git push --set-upstream origin <issue number>/<keywords description> # git will provide this command for you if you push the code without setting the upstream
```

3. Publish that feature branch and Check if the issue card is moved to In Progress column.

![Create branch action](https://image.prntscr.com/image/oT7Tf3FYR5ukdiWTTWUB6g.png)

![Move a card to In progress](https://image.prntscr.com/image/tvWnpaVjT1CQGSlQf5QFjQ.png)

4. Create a new PR (base: develop, compare: new_branch) and merge it in develop branch
   And Check whether the issue card is moved to Review/QA column on Zenhub board

![Merge in Dev action](https://image.prntscr.com/image/zMCejou4TDOFoOVvsNF-kw.png)

![Move a card to Review](https://image.prntscr.com/image/OgtexW0cSD2frX5_B--wvg.png)

5. Repeat above steps 2-3 times

6. Create a new PR (base: master, compare: develop) and merge it in master branch

![Create a PR](https://image.prntscr.com/image/B9nBIZD0Qt2SpenJm0Z4fQ.png)

   And check whether the issue cards are moved to Done column on Zenhub board (all issue cards which are already merged in develop but not merged in master branch will be moved to Done column)

![Move card to Done](https://image.prntscr.com/image/tVmhXk59QceiL24RQBxG7g.png)
