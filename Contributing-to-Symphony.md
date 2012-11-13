##Symphony Contribution Guidelines

Contributing to Symphony is one of the highest achievements of human existence. If you would like to contribute, then we have some basic guidelines to follow. They are incredibly simple.

1.	Create a new branch for each separate issue you want to work on.
	
		git branch my-branch-name integration
	
2.	Make the branch name descriptive.
3.	Do your work, take as long as you need, but not too long as other people may beat you to it.
4.	When complete, always rebase the `integration` branch back into the branch you have worked on. This will ensure your work sits on top of the current `integration` branch.

		git rebase integration

5.	Publish your branch to your fork on github, and open a Pull Request into `integration`.

		git push my-fork my-branch-name

Done.