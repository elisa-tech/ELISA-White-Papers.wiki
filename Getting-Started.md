# LaTex
## Installation
To edit and compile LaTex documents you need
* A LaTex Distribution: 
   Miktex for Windows or
   Texlive for Linux  Some Linux distributions provide a "tex" software package.
* A LaTex Editor:
   TexStudio works very well. Any Latex editor is suitable.
* [A pdf viewer]:
    Most LaTex editors have a built-in pdfviewer. 
Otherwise SumatraPDF is a fantastic PDFviewer for writing LaTex documents, 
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
* Create a new directory for the document.
* Create the document from the appropriate template. 
Add information to the document to indicate that it is is a work in progress 
(hint: give a contact person).
* Issue a pull request to the [elisa-tech repository](https://github.com/elisa-tech/ELISA-White-Papers) to prevent collisions with future documents.
* Give write permission for the _**document repository**_ to the document team 
and notify them of its location.
##  Create a Local Working Environment (Document Team)
* Clone the _**document repository**_ to your machine.
* Set your GitHub user name and e-mail in your cloned repository.  Refer to [Set up Git - GitHub Help](https://help.github.com/en/github/getting-started-with-github/set-up-git) for directions.
* Work on the clone.
Refer to the [Workflow page](https://github.com/elisa-tech/ELISA-White-Papers/wiki/Workflow).
