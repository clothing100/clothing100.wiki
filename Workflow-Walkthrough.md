1. Start on the `main` branch in your terminal (i.e. `git checkout main`) and run `git pull` to get all of the most recent updates
2. Checkout a new branch to make all of your changes `git checkout -b [insert-branch-name]`
> Let's use the convention of issuenumber-title. So for instance if I am making a new tab then I would call my branch 2-new-tab in response to this issue: https://github.com/annazhang2002/clothing100/issues/2
> I will try to make issues for everything we are working on so there should always be a number
3. Do your coding!! and run `npm start` to continually test it out
4. Once you are done add and commit your changes
`git add .`
`git commit -m 'insert commit message'`
5. Push to your branch. Usually I just run git push and it gives me the command but here it is written out too
`git push --set-upstream origin branch-name`
6. In the terminal after you push you will see there is a link to making a PR like this, and you can cmd-click that link to take to your the github page to make a PR. If that doesn't work you can also just go to github and it should say something like "changes made to xyz branch. Click here to make a pull request"
<img width="648" alt="image" src="https://user-images.githubusercontent.com/20289620/167949537-e60fce31-1a71-4d8f-9b9d-58bd0465dca2.png">

7. Fill out the description of what you did and add a screenshot from the app of your updates. Title it as such `[Issue #] Issue Name`
8. Add everyone as a reviewer and create the pull request (you can also make drafts if you aren't finished yet)
9. Then after someone approves your changes you can merge them in!