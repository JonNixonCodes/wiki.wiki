This is the documentation page.

# Github Flavoured Markdown (GFM)
Github markdown is easy. Below are couple key syntax rules:

## Headers
```
# This is an <h1> tag
## This is an <h2> tag
###### This is an <h6> tag
```

## Emphasis
```
*This text will be italic*
_This will also be italic_

**This text will be bold**
__This will also be bold__
_You **can** combine them_
```

## List
### Unordered List
```
* Item 1
* Item 2
  * Item 2a
  * Item 2b
```
### Ordered List
```
1. Item 1
1. Item 2
1. Item 3
   1. Item 3a
   1. Item 3b
```

## Links
```
http://github.com - automatic!
[GitHub](http://github.com)
```

Click [here](https://guides.github.com/features/mastering-markdown/) for full syntax guide.
Click [here](https://github.com/ikatyang/emoji-cheat-sheet/blob/master/README.md) for Emoji Cheat Sheet!

# Github Pages
Github is able to host static HTML pages. Click [here](https://help.github.com/en/articles/creating-project-pages-using-the-command-line) or [here](https://stackoverflow.com/questions/8446218/how-to-see-an-html-page-on-github-as-a-normal-rendered-html-page-to-see-preview) for more information.
## Create gh-pages Branch
Create *gh-pages* [orphan branch](https://bugfactory.io/2016/02/12/orphaned-brachnes-in-git/).
```
git checkout --orphan gh-pages
```
## Checkout gh-pages Branch
Checkout *gh-pages* branch if it already exists.
```
git checkout gh-pages
```
## Add Static HTML Content
## Push to GitHub
```
git push --set-upstream origin gh-pages
```
# Git: Resolve Merge Conflicts
Click [here](https://stackoverflow.com/questions/161813/how-to-resolve-merge-conflicts-in-git) for more information.
## Checkout Local Version
```
git checkout --ours <file>
```
## Checkout Other Version
```
git checkout --theirs <file>
```
## Add, Commit, Push Changes
```
git add <file>
git commit -m <commit-message>
git push origin master
```