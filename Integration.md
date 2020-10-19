**1. Add environment variables to `settings/secrets` page**

![secrets](https://image.prntscr.com/image/hsZ0t4V6R4uXtGNcEvZyYQ.png)

You can find those variables here.

- Github repo Id and Workspace Id

![](https://image.prntscr.com/image/LxqfRnV_Rsy-J9xtTFOD5g.png)

- For Zenhub api token, you can create a new one here.

https://app.zenhub.com/dashboard/tokens

- For pipeline Ids, please go to zenhub board and check the WS data when moving a card from one column to another.

![](https://image.prntscr.com/image/aSAZBJ3gTCCq4w1vLmb5wQ.png)

**2. Add github action files to your project.**

https://github.com/second-front/zenhub-sandbox/tree/master/.github/workflows

In order to update Javascript github actions, you should clone this repo, update index.js file, push it to your own repo and publish that repo to Github market place. 

https://github.com/taylorg198739/workflow-actions

For details of Creating a JavaScript action, please see this document.

https://docs.github.com/en/free-pro-team@latest/actions/creating-actions/creating-a-javascript-action

**3. Test out your actions in a workflow by following steps in [Testing Instructions document](https://github.com/taylorg198739/workflow-actions/wiki/Testing-Instructions)**
