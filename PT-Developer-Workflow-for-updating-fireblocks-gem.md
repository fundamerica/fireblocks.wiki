These directions are for a development work flow for making changes to the PT internal fireblocks gem.

## Creating, pushing, merging branches
1. Create a branch. Including the Jira ticket number in the branch can help identify the ticket that goes with the changes.
2. Develop and test locally if you can (see below for how to work with the branch locally so you don't have to push all your changes to test them)
3. Update the version as needed. If the changes are breaking, up the major version, if the changes add or change functionality, bump the minor. Any changes less that, change the tiny.
4. Create a pull request. Make sure that it is merging into our main, not the repo we forked off from.
5. In the PR description include a link the Jira ticket and a description of why the changes are needed.
6. Get reviews from other members of the team.
7. Once changes are approved, merge into main.
8. In the gemfile of our prime trust api repo, update the reference to the fireblocks gem. Remove any paths to local branches that may have been added for development and update the version.

## Working with your gem branch locally
In the Gemfile comment out the fireblocks gem and add
`gem "fireblocks", path: "/path/to/fireblocks"`

Or to point to your pushed branch on github
`gem: 'fireblocks', git: 'https://github.com/fundamerica/fireblocks.git', branch: 'my-branch-name'`

