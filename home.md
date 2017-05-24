# Manual

## mql-git-groove_v0.2.0
manual version: v0.2.0 |
Tobias Polley |
2017-05-25

## Introduction

This project provides a collection of BASH scripts that take care of the developmental cycles of your MQL project. As these are in BASH, you need to run them in a Unix-like environment.

The goal of this project is to provide a convenient way to incorporate a simple, but yet effective branching model proposed by the [Git-Flow] project. Their branching model is outlined in the article [A successful Git branching model] (Driessen, 2010).

By embracing this model you do all your developmental work on a branch named 'develop'. When your code is stable and ready for production, it gets merged into the 'master' branch along with a nice tag. Bug fixes are constantly fed back to 'develop'. For releases, it offers a way to deal with bugs by creating hotfixes.

Using the BASH scripts provided by this project help to consequently adopt this model with a few refinements and automations that come in handy when you plan to share your work with others via tarball archives or a Git repository. Most importantly, it provides a solid backbone of structured commits throughout your 'develop' and 'master' branch.

In contrast to the branching model from the [Git-Flow] project, this approach prefers to keep only _stable_ work that has been sufficiently tested on the 'master' branch. Therefore, the 'release' branch is kept for some time, giving the opportunity of publishing several release-candidates (RCs) prior to the main release that are not part of the 'master' branch. This should naturally reduce the amount of hotfixes following the main release.

Creating distributable packages can be cumbersome and time consuming, besides being prone to errors. Fixing these errors later may prove to be even more of a hassle. This is where our BASH scripts come into play. They help you create distributable packages in a standardized fashion with a PGP signed tag in your Git history, optionally with a zipped archive containing all dependencies and pre-compiled executables that can be easily passed around.

When it comes to developing MQL applications, you probably want to accomplish tasks like synchronizing the version numbers across all your files in a unified and straight forward way (_#property version_ "1.00"). Using the BASH scripts take care of this task as well. Automatically updated version numbers in your files make it easier to keep track on what version of a file you are working on. Furthermore will this always show the correct version number in the Metatrader user interface.

## How to set up

Get _mql-git-groove_ either by:
- downloading the zip or tarball archive of the [latest release]
- or by cloning the git repository

```(sh)
git clone https://github.com/tobiaspolley/mql-git-groove.git
```

In case of the archive, unzip it.
Copy the _bin/_ folder to your existing project and you are ready to go.

Alternatively you can clone the 'submodule' branch into your project folder. Make sure to add the submodule to a folder with the name _bin/_ under your base project folder. Initialize and checkout to the latest version and, again, you're ready to roll.
```(sh)
git add submodule https://github.com/tobiaspolley/mql-git-groove.git bin
git submodule update --remote
```
For more information on how to use submodules check out the [Git documentation].

## Folder structure

The scripts provided by this project assume a folder structure outlined in the article: [A proposed folder structure for MQL development] (Polley, 2017).

## How to use

All scripts provided by this project must be rum from within the _bin/_ folder. All operations target the _src/_ folder and sub-folders only. Paths that contain the string "sub/" will be omitted.

There are three _start_-scrips and three _finish_-scripts. Information about the project are contained in the _project.info_ file. The file _func.source_ contains functions used by the other scripts.

In the following section all scripts will be explained. Sometimes a graphical depiction suits better to show what is really going on. Check out this series to follow along the [folder evolution] and the resulting [branch structure].

### project.info

When starting a new project or applying this to an existing project, this is the place to start. Open the file with a text editor and adjust to your needs by following the comments in the file. Leave the date as it is.

As of version v0.2.0 some features can be turned on or off in the _project.info_ file.

+ `version_prefix="v"`:
  Prefixes the version number of any release. The default is 'v'.
+ `date_in_tagsnames="[true|false]"`:
  Prefixes tag names with the current date. The default format is yyyy-mm-dd, but can be customizes by setting 'release_date'.
+ `generate_changelog="[true|false]"`:
  Creates a CHANGELOG from 'git log'. As in most scenarios this function is completely useless, it must be explicitly enabled.
+ `generate_readme="[true|false]"`:
  Creates a README file containing project information and a table of content with checksums. Useful when not using GitHub. Must be explicitly enabled.
+ `generate_archive="[true|false]"`:
  Creates a tarball of the project. As this feature is redundant to GitHub functionality, it must be explicitly enabled. Useful when not using GitHub.

### start-release.sh

Creates a new 'release' branch from 'develop' with todays date and a version number. The format of the version number is suggested to be of the [SemVer] form (Preston-Werner, 2013).

Before branching off to 'release' the version numbers in your files on 'develop' will be updated to that of the release followed by "-dev". This will be your next base.

The commit created by the script is worded "MOVE TO NEW BASE" followed by the release name.

On the 'release' branch, files will be prepared for a release-candidate (RC). Version numbers in files are followed by "-rc0" which is the name for the first RC.

So, When ready to launch a new release, simply run _./folder-evolution-start-release.sh_ from the 'develop' branch and enter a version number in a [x.y.z] format, while _z_ should be zero as it is reserved for fixes.

When all runs smoothly, the script drops you off with a line that says "\*\*\*done\*\*\*". From here you can proceed to the next step of finishing the first RC by running _./folder-evolution-finish-rc.sh_

The commit created by the script is worded "START RC" followed by the release name.

### finish-rc.sh

This intermediate step gives you the opportunity to apply some adjustments that are unique to the RC. Running _./folder-evolution-finish-rc.sh_ finishes off the RC by creating a final commit containing your project files with updated filenames and version numbers along with a zipped tarball containing the whole project. A PGP signed tag will be assigned tho this commit as well with the name of the release number.

When all runs smoothly, the script drops you off with a line that says "\*\*\*done\*\*\*". Optionally, intermediate changes can be merged back into 'develop'.

The commit created by the script is worded "FINISH RC" followed by the release name. The commits for merging back into 'develop' are worded "TOWARDS" and "BACK TO" respectively followed by the version number.

Keeping the RC running for a while helps spotting some bugs that can be addressed in the next RC. To append another RC to the 'release' branch, simply run _./folder-evolution-start-rc.sh_ from this branch.

Finally, when the RC eventually runs gold, you can finish the final release by running _./folder-evolution-finish-release.sh_ from the 'release' branch.

### start-rc.sh

To create another RC run this script on the 'release' branch right where you left off finishing the latest RC. Running _./folder-evolution-start-rc.sh_ will upgrade the release number "rc0" to "rc1" or higher, respectively. Version number in the files will be updated along with the filenames.

When all runs smoothly, the script drops you off with a line that says "\*\*\*done\*\*\*". Now you can implement bug fixes.

The commit created by the script is, again, worded "START RC" followed by the release name.

### finish-release.sh

To finish the actual release run _./folder-evolution-finish-release.sh_ on the 'release' branch right where you left off finishing the latest RC. Running _./folder-evolution-finish-release.sh_ will strip the "rc*" part off the recent RC and updates version numbers in the files and filenames likewise.

Merging into 'master' is done in a way that cuts off everything from a prior release and replaces it entirely with the content from the 'release' branch.

When all runs smoothly, the script drops you off with a line that says "\*\*\*done\*\*\*".

There are two commit created on the 'master' branch. One is worded "ENDING OLD RELEASE", the other "NEW RELEASE" followed by the release name.

It is important to note that the 'release' branch is not automatically deleted by the script. Either leave it that way or remove the branch manually if no longer needed.

Merging back to 'develop' is not done by this script. To incorporate more changes prior to the final release, creating a new RC first is what you want.

### start-hotfix.sh

This and the following script offer the opportunity to fixes bugs on a stable release. Running _./folder-evolution-start-hotfix.sh_ branches 'master' to a 'hotfix' branch and upgrades the last digit in the version number by one, followed by "-hotfix". Version number in the files will be updated along with the filenames.

When all runs smoothly, the script drops you off with a line that says "\*\*\*done\*\*\*". Now you can implement bug fixes. To finish the hotfix run _./folder-evolution-finish-hotfix.sh_ from the 'hotfix' branch.

### finish-hotfix.sh

This final script finishes a 'hotfix' and merges it back to 'master'. Running _./folder-evolution-finish-hotfix.sh_ will strip the "-hotfix" part off the current version number and updates the version numbers in files and filenames accordingly.

When all runs smoothly, the script drops you off with a line that says "\*\*\*done\*\*\*". Optionally, intermediate changes can be merged back into 'develop'.

The commit created by the script is worded "NEW RELEASE" followed by the release name. The commits for merging back into 'develop' are worded "TOWARDS" and "BACK TO" respectively followed by the version number.

It is important to note that the 'hotfix' branch is not automatically deleted by the script. Either leave it that way or remove the branch manually if no longer needed.

<!-- intern refs -->
[latest release]: https://github.com/tobiaspolley/mql-git-groove/releases/latest

[A proposed folder structure for MQL development]: https://github.com/tobiaspolley/mql-git-groove/wiki/a-proposed-folder-structure-for-mql-development
[Folder Evolution]: https://github.com/tobiaspolley/mql-git-groove/wiki/folder-evolution-00-develop
[branch structure]: https://github.com/tobiaspolley/mql-git-groove/wiki/branch-structure

<!-- extern refs-->
[Git-Flow]:         https://github.com/nvie/gitflow
[A successful Git branching model]: http://nvie.com/posts/a-successful-git-branching-model/
[SemVer]:           http://www.semver.org
[Git documentation]: https://git-scm.com/book/en/v2/Git-Tools-Submodules

## References

Driessen, V. (2010, January 05). A successful git branching model. [Blog post]. Retrieved
from http://nvie.com/posts/a-successful-git-branching-model

Polley, T. (2017, May 21). A proposed folder strucrture for MQL development. [Blog post]. Retrieved from http://tobiaspolley.com/pub/2017-05-22-A-proposed-folder-structure-for-mql-development

Preston-Werner, T. (2013). Semantic versioning 2.0.0. [Web page]. Retrieved from
http://semver.org/spec/v2.0.0.html
