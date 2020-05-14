This page describes the actions necessary to modify an existing document and keep it in sync with other contributions to the document as well as updates to central ELISA styles / bibliographic references / graphics.
## Prerequisites
ELISA white papers are published under the Creative Commons Attribution-ShareAlike 4.0 license (see [White Papers License](https://github.com/elisa-tech/ELISA-White-Papers/blob/master/LICENSE/CC-BY-SA-4.0.txt). 
For details about the license, 
refer to [About The Licenses - Creative Commons](https://creativecommons.org/licenses/).
You must contribute your work according to this license.

Your work must be signed.
## Contributing Work (Document Team)
* Make changes to the document on your machine.
Refer to the [Tips and Tricks](https://github.com/elisa-tech/ELISA-White-Papers/wiki/Tips-and-Tricks) 
page for guidance on structuring your work.
* Commit your work periodically.  You must at least commit your work before you push it to the _**document repository**_.
    * Use the command: `git commit --all --signoff`
    * A text editor window will appear with a commit message template and a signoff message with your e-mail address.
    Refer to [How to Write a Git Commit Message](https://chris.beams.io/posts/git-commit/)
    for an explanation of the commit message structure and
    recommendations about formulating your commit message.
    * Git uses vi as its default editor. If you don't know how to to use vi or don't want to, refer to 
     [Associating text editors with Git - Git Help](https://help.github.com/en/github/using-git/associating-text-editors-with-git) 
     to change the default to your preferred editor.
    * The commit is finished when you close the editor window.
* When you're ready to push, merge your changes with the _**document repository**_.  Refer to 
    * [Syncing your branch - GitHub Help](https://help.github.com/en/desktop/contributing-to-projects/syncing-your-branch)
     * [Resolving a merge conflict using the command line - GitHub Help](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/resolving-a-merge-conflict-using-the-command-line)
* Push the changes to the _**document repository**_.
## Syncing / Publishing The Document (Principal Author)
* When you're ready to make the document visible to the general ELISA community, merge the _**document repository**_ with the 
[elisa-tech repository](https://github.com/elisa-tech/ELISA-White-Papers).  
Refer to 
    * [Syncing a fork - GitHub Help](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/syncing-a-fork?algolia-query=fork)
     * [Resolving a merge conflict using the command line - GitHub Help](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/resolving-a-merge-conflict-using-the-command-line).
* Create a pull request. Refer to [About pull requests - GitHub Help](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/about-pull-requests?algolia-query=pull).
## Reviewing
tbd