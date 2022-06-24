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
These directions are based on this [blog post](https://rossta.net/blog/how-to-specify-local-ruby-gems-in-your-gemfile.html) and the linked documentation in the steps.
If you are making changes to the Fireblocks gem in conjunction with changes to the prime_trust_api repo, you can work with both locally without pushing branches. Check the documentation for [bundle config](https://bundler.io/v2.3/man/bundle-config.1.html#LOCAL-GIT-REPOS) for the most up to date directions. But the basic steps are:
1. In gemfile on the branch in the other repo you are working with (not the fireblocks gem repo) point towards the branch you created. It will be something like this:
`gem 'fireblocks', '0.3.0', require: false, git: 'https://github.com/fundamerica/fireblocks.git', branch: 'mburns/CRYPTO-141-old-workspace-credentials'`
2. Run the bundle config (see [documentation](https://bundler.io/v2.3/man/bundle-config.1.html#LOCAL-GIT-REPOS) for how to write the complete command) in your terminal. It will be something like
`bundle config set --local local.GEM_NAME /path/to/local/git/repository`
3. Important! You have to undo the local config when you are done working with your local fireblocks gem branch in order for your gemfile to resume using the remote gem.
`bundle config --delete local.YOUR_GEM_NAME`
4. After your fireblocks gem branch is merged into main, update the gemfile in the prime trust api repo to remove the path to your development branch and update the version number.

