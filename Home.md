# Welcome

This is a mirror of the contents of the /src folder in the Material Design Lite (https://github.com/google/material-design-lite) repository.

Folder Link: https://github.com/google/material-design-lite/tree/mdl-1.x/src
Used to do a proper subtree in projects without including all the unwanted cruft outside of the src folder in projects wanting to use the SASS folders in MDL.

Written in SASS.

Should be periodically synced with the base repository.

# Relevant Links

* Source Repository - https://github.com/google/material-design-lite
* Source Folder in Source Repository - https://github.com/google/material-design-lite/tree/mdl-1.x/src
* Material Design Lite Main Page - https://getmdl.io/
* SASS Main Page - http://sass-lang.com/

# For Users

## Include this repo in your project

Note: You cannot add a new subtree if there are any changes in the current working directory. So make sure to commit any changes before doing this.

...@todo

## Update this repo in your project

...@todo

## Remove the Subtree from your project (with history)

...@todo

## Remove the Subtree from your project (erase from history)

This will be mainly handy when you bring in a subtree temporarily for private modifications from a shared repository so you don't clutter their history with you adding and then later removing a subtree.

...@todo

## Protips

* [SourceTree by Atlassian](https://www.sourcetreeapp.com/) has built in support for subtrees, and can be convenient. 
* Recommend not mixing commits across trees. In other words, when you make a commit all the files should be either in your main project, or in a single subtree. This should be a logical separation for purely organizational reasons, but also prevents any oddities if the subtree is later removed from the project.
    * On a related note: I like to prefix my commit messages with the name of the subtree. But make sure the commit prefixes wouldn't look awkward in a pull request to the original repository later.


# General (Users and Contributors)
## How to Work with Subtrees in General

See: [Subtrees in a Nutshell](#subtrees-in-a-nutshell)

## Why use Subtrees?

This lets you keep another project in it's entirety in your project, while allowing you to:

1. Edit your local copy, keeping track of subtree-specific commits
2. Merge in changes in the remote so your project doesn't have to stagnate
3. Eventually do a pull request back to the original repository if desired

# For Contributors

## Update this repo

As far as I can tell, I would need to have a local copy of the full Material Design Lite repo, then re-split and push the split branch onto a local version of this repository. Finally, push from that repository to Github.

### Procedure

#### With local "split" branch

In this case, we want to do another "git subtree split" with our "split", but using the "onto" option to specify we are trying to continue where we left off.

``` bash
# In the material-design-lite repo
git subtree split --prefix=src --onto split
git push ../material-design-lite-src.git/ split:master
git --git-dir ../material-design-lite-src.git/ push -u origin master
```

#### Without Local "split" branch

``` bash
# In the material-design-lite repo, cloned if needed, given that you have a copy of this repo at ../material-design-lite-src.git and it's origin is pointed at Github
git subtree split --prefix=src -b split
git push ../material-design-lite-src.git/ split:master
git --git-dir ../material-design-lite-src.git/ push -u origin master
```

### Questions / Thoughts

* Could I push onto this repository directly from the "split" branch?  
    * If this is possible, then I could remove the need for a local copy of *this* repo. 
* Could I somehow make the "subtree split" command use the google repo, and put the resulting split into a local branch?  (ie onto "master") 
    * If this was possible, then I could remove the need for a local "material design lite" repo.

# Subtrees in a Nutshell

(...as I understand them)

Here are some good resources:
* Atlassian has an excellent page explaining it: [https://www.atlassian.com/blog/git/alternatives-to-git-submodule-git-subtree](https://www.atlassian.com/blog/git/alternatives-to-git-submodule-git-subtree)
* Official documentation for subtree merging - https://git-scm.com/book/en/v1/Git-Tools-Subtree-Merging
* "Making Software" Blog - [Using Git subtrees for repository separation](https://makingsoftware.wordpress.com/2013/02/16/using-git-subtrees-for-repository-separation/)

A "subtree" is when you tell GIT that a folder in your project as being part of a separate project. Once GIT is aware of this, it opens up a few options.

Normally you would choose a remote project to track, make a subtree in a folder (effectively, clone the remote repository into a folder using subtree commands). Then the foreign repository becomes part of your project, tracked just like the rest of your files. 

## Git Subtree Methods Available

* [git read-tree](https://git-scm.com/docs/git-read-tree) - Reads tree information into the index
```
git read-tree [[-m [--trivial] [--aggressive] | --reset | --prefix=<prefix>]
		[-u [--exclude-per-directory=<gitignore>] | -i]]
		[--index-output=<file>] [--no-sparse-checkout]
		(--empty | <tree-ish1> [<tree-ish2> [<tree-ish3>]])
```
* [git diff-tree](https://git-scm.com/docs/git-diff-tree) - Compares the content and mode of blobs found via two tree objects
```
git diff-tree [--stdin] [-m] [-s] [-v] [--no-commit-id] [--pretty]
	      [-t] [-r] [-c | --cc] [--root] [<common diff options>]
	      <tree-ish> [<tree-ish>] [<path>…​]
```
* ``git subtree add   --prefix=<prefix> <commit>``
* ``git subtree add   --prefix=<prefix> <repository> <ref>``
* ``git subtree merge --prefix=<prefix> <commit>``
* ``git subtree pull  --prefix=<prefix> <repository> <ref>``
* ``git subtree push  --prefix=<prefix> <repository> <ref>``
* ``git subtree split --prefix=<prefix> <commit...>``
```
usage: git subtree add   --prefix=<prefix> <commit>
   or: git subtree add   --prefix=<prefix> <repository> <ref>
   or: git subtree merge --prefix=<prefix> <commit>
   or: git subtree pull  --prefix=<prefix> <repository> <ref>
   or: git subtree push  --prefix=<prefix> <repository> <ref>
   or: git subtree split --prefix=<prefix> <commit...>

    -h, --help            show the help
    -q                    quiet
    -d                    show debug messages
    -P, --prefix ...      the name of the subdir to split out
    -m, --message ...     use the given message as the commit message for the merge commit

options for 'split'
    --annotate ...        add a prefix to commit message of new commits
    -b, --branch ...      create a new branch from the split subtree
    --ignore-joins        ignore prior --rejoin commits
    --onto ...            try connecting new tree to an existing one
    --rejoin              merge the new branch back into HEAD

options for 'add', 'merge', and 'pull'
    --squash              merge subtree changes as a single commit
```

## Quick Notes

* As far as I can tell, you can't specify a particular subfolder for the remote for a subtree, hence why this repository exists.

# Archive

## How I did this in the first place

_See: [Using Git subtrees to split a repository](https://lostechies.com/johnteague/2014/04/04/using-git-subtrees-to-split-a-repository/) by John Teague on https://lostechies.com_

### Reconstructed Verbatim commands

These are the commands I ran to get this repository made in the first place.

``` bash
git clone https://github.com/google/material-design-lite.git
cd material-design-lite/
git subtree split --prefix=src -b split
mkdir ../material-design-lite-src.git
git --git-dir ../material-design-lite-src.git/ init --bare
git --git-dir ../material-design-lite-src.git/ remote add origin https://github.com/TheOnlyMerlin/material-design-lite-src.git
git push ../material-design-lite-src.git/ split:master
git --git-dir ../material-design-lite-src.git/ push -u origin master
```

# About This Wiki

``` bash
git clone https://github.com/TheOnlyMerlin/material-design-lite-src.wiki.git
```

Wiki pages are normal files, with the .md extension. You can edit them locally, as well as creating new ones.
