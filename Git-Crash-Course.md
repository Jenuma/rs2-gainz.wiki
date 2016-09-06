# Git Crash Course

I'm just going to jot down a few useful things to know about Git. I'll improve this guide over time. I highly recommend seeking out some guides as well, as it can get a bit complicated and if you're anything like me you'll be afraid to ruin everything.

## Getting Started
You need to `clone` this repo to your local machine. This is essentially downloading all the checked-in files to your computer so you can work with them. You can use `git clone username@host:/path/to/repository` to pull it from GitHub, but I personally use the clone button on the repo's page. This will either give you the link you need for the command, or you can choose to open it in GitHub Desktop, which is what I recommend.

Alternatively, if you are making your own repo for practice or a personal project, you can either create it in GitHub and clone it down to your machine, or use `git init` inside the folder you want to create the repo in.

Once you `clone` the repo, all the files within that directory should be `add`ed to Git. This means Git will track their changes and push them back up when you want to merge your changes. If you add any new files to that directory, you should be prompted (either by your IDE or GitHub Desktop) to add it to Git. You'll usually want to do this. Alternatively, if you want to add files manually, use `git add <filename>`.

## Committing Changes
After you have made some changes to the code, it is said that you have staged changes. When you have completed some unit of work, be it a feature or bug patch or whatever, you will want to `commit` those changes. These changes become known as a commit themselves, which is basically a new version of the program. To commit your files this way, fill out a commit message in GitHub Desktop and hit the commit button, or use `git commit -m "message"`.

You can see any staged changes in GitHub Desktop under the changes tab, or by using `git status`.

## Branches
However, you don't want to add new features or patches directly to the `master` branch. This branch is the one we assume to be stable, where all of our other branches merge into. A `branch` begins as a copy of the master code, and is used as a basis for adding new features and patches. To create a new branch, use `git branch -b <branchname>`. For my branches, I try to stick with the convention of naming my branches "feature/add-logout-button" or "bug/submit-button-broken"; GitHub Desktop may warn you that the names will be converted into "feature-add-logout-button" but that's okay.

Alternatively, to switch to a branch that already exists, use `git branch <branchname>`.
`git branch` will list all branches available in the current repo.
`git branch -d <branchname>` will delete your local branch.
`git push origin <branchname>` will create the branch on the remote repo for other people to see/checkout. If you are on the branch you want to publish, you should just be able to use `git push`. If the branches aren't synchronized for some reason, the `push` may fail. Some recommend using `git push -f` where the `-f` option means `force`. DON'T EVER USE THIS. Instead, use `git push --force-with-lease`. Otherwise, you could overwrite someone else's work.
There are more branch commands worth checking out, but we probably won't use many more than these listed here.

## Get Latest Changes
To get the latest changes, use `git pull`. I believe this pulls down the latest changes for every branch, but I could be mistaken. Make sure you're on the branch you want to update just in case.

## Merging Changes
This was a bit confusing to me at first, so I'll try to explain it the way I learned it. After completing a feature, we want to merge that code into the `master` branch to increment our program version. In order to do this, you have to initiate a "pull request." I believe there is a command for this, but I wouldn't worry about it. Instead, go to GitHub.com, find your branch, and hit the new pull request button. Here, you'll get to describe your change and let someone review it. (Off-topic, but I'll review your code and you'll review mine.) If everything looks good, your reviewer can hit the merge button to merge the code into master.

## Merge Conflicts
As smart as Git is, you will occasionally have merge conflicts, wherein Git won't know which changes to take and which to discard. This is most often encountered when using `git rebase master`, which is complicated to explain, but you'll need to use it after a feature has been merged in so your branches stay up to date. I recommend looking up `rebase` to understand it better.

To solve merge conflicts, you'll look at the git-diff files and edit them so that the correct changes are saved and the old or incorrect work is discarded. Some IDEs help with merge conflicts. Brackets may, and if not it may have an extension for it.

# Conclusion
This is obviously a lot to take in and it's just scratching the surface. If you need any help with any of it, please don't hesitate to ask.