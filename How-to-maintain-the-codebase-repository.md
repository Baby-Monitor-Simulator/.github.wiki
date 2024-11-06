# Maintaining the codebases
Currently rules have been implemented to stimulate a certain way of maintaining branches and pull requests. The rules currently enforced on all main and dev branches are:
- Only users with the maintainer or owner role can delete matching refs (branches or repo)
- Users can not directly push to branches
- A pull request is required before merging
	- This request needs to be reviewed by 2 other users
	- Approval needs to be given to the most recent commit
- Force pushes are blocked

# How to set up new rulesets
You can use the .json template provided [here](https://github.com/Baby-Monitor-Simulator/.github/blob/main/templates/PRs%20and%20commits.json) to import the base settings currently used for repository. This template can be imported in the repository settings>rules>rulesets and selecting to import the ruleset from the downloaded .json file.

![Add rulesets](https://github.com/Baby-Monitor-Simulator/.github/blob/main/attachments/screenshot%20ruleset.png)
<image/>