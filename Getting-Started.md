# LaTex
## Installation
To edit and compile LaTex documents you need
* A LaTex Distribution: 
   [Miktex](https://miktex.org/) for Windows or
   Texlive for Linux.  Some Linux distributions provide a "tex" software package.
* A LaTex Editor:
   [TexStudio](https://www.texstudio.org/) works very well. Any Latex editor is suitable.
* [A pdf viewer]:
    Most LaTex editors have a built-in pdfviewer. 
    Otherwise [SumatraPDF](https://www.sumatrapdfreader.org/free-pdf-reader.html) is a fantastic PDFviewer for writing LaTex documents, 
    due to its support of autoreloading and forward 
    as well as backwards search between Latex code and generated pdf.
## Environment
Refer to the document's .cls file(s) to find the required LaTex packages.
You can ensure that the packages are installed by
* using a complete LaTex installation, 
* installing the packages manually or
* activating on-the-fly package installation from your LaTex editor, if it has that functionality.
# Git
You cannot work anonymously on ELISA Tech white papers.
All authors must therefore have a GitHub account before starting.
## Create a GitHub Repository for the New Document (Principal Author)
You need write permission to push changes from your local machine directly to the [elisa-tech repository](https://github.com/elisa-tech/ELISA-White-Papers), which is generally not permitted.
Instead you should use the following procedure:
* Create a _**document repository**_ by forking the [elisa-tech repository](https://github.com/elisa-tech/ELISA-White-Papers) to your GitHub site.  Refer to [About Forks - GitHub Help](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/about-forks?algolia-query=fork).
* Create your local working environment (see below).
* On your local machine:
    * Create a new directory for the document on your local machine.
    * Copy the appropriate template from the Templates folder and rename it. 
    Add information to the document to indicate that it is is a work in progress 
    (hint: give a contact person).
   * Commit your changes and push them to the _**document repository**_.
* Issue a pull request to the [elisa-tech repository](https://github.com/elisa-tech/ELISA-White-Papers) 
  to prevent collisions with future documents.
  Refer to the [Workflow page](https://github.com/elisa-tech/ELISA-White-Papers/wiki/Workflow) 
  for detailed instructions.
* Invite the document team to be collaborators, thus allowing them to push to the _**document repository**_.
  Refer to [Permission levels for a user account - GitHub Help](https://help.github.com/en/github/setting-up-and-managing-your-github-user-account/permission-levels-for-a-user-account-repository).
* Activate the issue tracker in the repository options of your fork, to allow the contributors to create issues, otherwise all issues created get forwarded to the main white papers repository instead.
##  Create a Local Working Environment (Document Team)
The document team works with the _**document repository**_ that the Principal Author has forked from the 
[elisa-tech repository](https://github.com/elisa-tech/ELISA-White-Papers).
* If you haven't already done so, install git on your machine.
  In corporate environments, the central IT department may have to install it for you.
  Git is a standard package in many Linux distributions.  Otherwise you can install git with the package manager.
  Windows users can install [Git for Windows](https://gitforwindows.org/).
* For people prefering a graphical user interface, there are several GIT front ends available, for instance [TortoiseGit](https://tortoisegit.org/)
* Clone the _**document repository**_ to your machine.
  Refer to [Cloning a repository from GitHub - GitHub Help](https://help.github.com/en/github/creating-cloning-and-archiving-repositories/cloning-a-repository-from-github).
* Set your GitHub user name and e-mail in your cloned repository.  Refer to [Set up Git - GitHub Help](https://help.github.com/en/github/getting-started-with-github/set-up-git) for directions.
* Work on the clone.
Refer to the [Workflow page](https://github.com/elisa-tech/ELISA-White-Papers/wiki/Workflow).
