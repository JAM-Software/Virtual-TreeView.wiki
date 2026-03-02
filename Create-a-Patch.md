If you want to submit a changes, you may create a **pull request**. The steps in short:

* Create a fork of this repository in your private account.
* Make the necessary code changes.
* Create a pull request.

In case you are unfamiliar with Git(Hub) or do not want to use pull requests, you may also create a **patch file** and attach it to the [issue](https://github.com/Virtual-TreeView/Virtual-TreeView/issues). The steps using **TostoiseSVN** are:

* If not already installed, install [TortoiseSVN](https://tortoisesvn.net/downloads.html).
* In Windows Explorer, right click on the background of a folder and choose "SVN Checkout".
* Checkout: https://github.com/Virtual-TreeView/Virtual-TreeView/trunk
* Make your changes in the newly checked out project directory.
* In Windows Explorer, right click in the background, select "TortoiseSVN > Create patch".
* Attach the created patch file to an opened [issue](https://github.com/Virtual-TreeView/Virtual-TreeView/issues).

If you work with **TortoiseGit** and a clone of Virtual-TreeView you can create a patch with the following steps.

* Commit your changes locally.
* Right-click on the project folder and select "Create patch serial..."
* In the "Version" section select "Since" and from the drop-down list select "remotes/origin/master"
* Press OK and your patch will be generated.
