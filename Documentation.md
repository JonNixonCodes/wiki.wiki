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
Github is able to host static HTML pages. There are two platforms that can be used to host pages: one is from the user site which can be accessed via: http://*username*.github.io/, and the other is from the project site which can be accessed via http://*username*.github.io/*repository*/. Click [here](https://pages.github.com/) for more information. Below are some instructions on the second method of hosting html from a project.
## Create gh-pages Branch
Create *gh-pages* orphan branch.
```
git checkout --orphan gh-pages
```
## Checkout gh-pages Branch
Checkout *gh-pages* branch if it already exists.
```
git checkout -b gh-pages
```
## Add Static HTML Content
## Push to GitHub
```
git push --set-upstream origin gh-pages
```
# Git: Resolve Merge Conflicts
Click [here](https://stackoverflow.com/questions/161813/how-to-resolve-merge-conflicts-in-git) for more information.
## 1a. Checkout Local Version
```
git checkout --ours <file>
```
## 1b. Checkout Other Version
```
git checkout --theirs <file>
```
## 2. Add, Commit, Push Changes
```
git add <file>
git commit -m <commit-message>
git push origin master
```