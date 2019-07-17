Feedback, bug reports, comments and suggestions are welcome. Please check [this page](https://github.com/AtChem/AtChem2/issues) for a list of known and current issues, and [this page](https://github.com/AtChem/AtChem2/projects/1) for the development roadmap of Atchem2.

If you want to contribute to the model development, the best way is to use **git**. A basic level of [knowledge of git](https://swcarpentry.github.io/git-novice/) is _required_. A style guide is available for code contributions in the AtChem2 manual (see the `doc/` directory). The procedure to contribute code is described below.

1. Fork the official repository (`AtChem/AtChem2`) to your github account (`username/AtChem2`).

2. Configure git so that `origin` is your fork (`username/AtChem2`) and `upstream` is the official repository (`AtChem/AtChem2`). The output of `git remote -v` should look like this:
    ```
    origin	git@github.com:username/AtChem2.git (fetch)
    origin	git@github.com:username/AtChem2.git (push)
    upstream	git@github.com:AtChem/AtChem2.git (fetch)
    upstream	git@github.com:AtChem/AtChem2.git (push)
    ```

3. Create a new branch in your local repository. Make your edits on the branch, commit and push. Before committing, it is advised to run the test suite locally to verify whether the changes could cause any problem. Note that the test suite also checks the style and indentation of the code.

4. Submit a pull request, together with a brief description of the proposed changes. One of the admins will review the edits and approve them or ask for additional changes, as appropriate.

Contributions can also be submitted via email or via the [issues page](https://github.com/AtChem/AtChem2/issues).
