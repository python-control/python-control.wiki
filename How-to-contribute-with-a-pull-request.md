The following details suggested steps for making your own contributions to the project using GitHub

1. Fork on GitHub: login/create an account and click the 'Fork' button at the top right corner of https://github.com/python-control/python-control/.

2. Clone to computer (Replace [you] with your Github username):

       git clone https://github.com/[you]/python-control.git
       cd python_control

3. Set up remote `upstream`:

       git remote add upstream https://github.com/python-control/python-control.gi

4. Start working on a new issue or feature by first creating a new branch with a descriptive name:

       git checkout -b <my-new-branch-name>

5. Write great code.
    - Suggestion: write the tests you would like your code to satisfy before writing the code itself.
      This is known as test-driven development.
    - See [coding conventions](https://github.com/python-control/python-control/wiki/Coding-conventions) and [testing conventions](https://github.com/python-control/python-control/wiki/Testing-conventions) for more information

6. Run tests and fix as necessary until everything passes:

       pytest -v

    (for documentation, run ``touch *.rst; make html`` in ``doc`` directory)

7. Commit changes:

       git add <changed files>
       git commit -m "commit message"

8. Update & sync your local code to the upstream version on Github before submitting (especially if it has been a while):

       git checkout master; git fetch --all; git merge upstream/master
       git push

    and then bring those changes into your branch:

       git checkout <my-new-branch-name>; git rebase master

9. Push your branch to GitHub:

       git push origin <my-new-branch-name>
    
    (The first time you run this command you will need to use the following):
    
       git push --set-upstream origin <my-new-branch-name>

10. Issue pull request to submit your code modifications to Github by going to your fork on Github, clicking Pull Request, and entering a description.

11. Other developers will provide commentary and any suggested improvements on github. Repeat steps 5-9 until feature is complete.

If you have any git troubles such as a merge failure, see this site: https://wiki.diasporafoundation.org/Git_workflow