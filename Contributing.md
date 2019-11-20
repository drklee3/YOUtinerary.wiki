We follow the [**git feature branch workflow**](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow).  This means individual contributors work on their specific features on separate branches as to keep the main codebase on `master` undisturbed.

Steps to follow when adding a feature:

1. Clone this repository and cd into the directory

   ```bash
   git clone git@github.com:drklee3/YOUtinerary.git
   # or with HTTPS
   git clone https://github.com/drklee3/YOUtinerary.git

   cd YOUtinerary
   ```

   **Note:** If you already cloned the repository, make sure you keep `master` up to date with `git pull` on master before making a feature branch.

2. Make a new branch off **master**.  Do **not** make the new branch off another feature branch as they should be independent.  Group members also do not need to fork this repository, make a branch on this repository as you are added as a contributor and have write access.  Feature branches should have clear and concise names.

   **Note**: You should make new branches for every individual "feature" to keep features branches small and localized.  This means if you want to work on something unrelated to or independent from your current feature branch, commit your work and create a new branch.
    
   ```bash
   git checkout -b username/feature
   # example
   git checkout -b drklee3/docs-add-contributing-guide
   ```

   If you are already in another feature branch, change to the master branch with `git checkout master` before running the command above, or add `master` after it.  Example: `git checkout -b username/feature master`

   You should also try to keep your feature branch up to date with master as you are making changes to not have to run into too many merge conflicts all at once later on.  To update your branch with master, follow the steps below

   ```bash
   # switch to master
   git checkout master
   # fetch remote changes and merge into working master
   git pull
   # switch back to your feature branch   
   git checkout username/feature
   # merge in changes from master
   git merge master
   ```

3. Update, add, and commit changes.  Be sure to follow [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) for the commit message.  Some examples of scopes are `web` and `api`.  You should run tests locally to ensure they pass before adding and committing files.  More examples of commit messages can be found in the [commit history](https://github.com/drklee3/YOUtinerary/commits/master).

   ```bash
   git status
   git add <some file>
   git commit -m "commit message"

   # example
   git add README.md
   git commit -m "docs: Add contributing guide"
   ```

4. Push your changes to the repository

   ```bash
    git push -u origin branch-name
    # example
    git push -u origin drklee3/docs-add-contributing-guide
    ```

5. Make a [pull request](https://github.com/drklee3/YOUtinerary/pulls) on GitHub.  Be sure your changes are up to date with master (or at least not too outdated that there would be a lot of merge conflicts).  You can update your branch automatically on the GitHub pull request if there are no merge conflicts, or merge in master via command line as listed above in step 2.  

   **Note**: Set the pull request assignee as who you want to review your pull request.  The reviewer should assign it back to you if there are pending tasks (e.g. revisions) for you to complete before it is ready.  After revisions, assign it back to the reviewer for them to know it is ready to be reviewed again.