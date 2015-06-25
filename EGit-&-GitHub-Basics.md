# Basic steps to merge origin updates

> origin master   
> A--B--C-----H--I--J--M--N     
> `       \   /   \  `   
> `yours   \ /     \   `   
> D--E--F--G--------K--L     

- checkout origin - master (i.e. fetch from origin)
- Egit pull
- checkout yourfork - yourbranch
- Egit merge... with your remote origin - master
- Egit Staging View: add to index, commit & push to yourfork
- send pull request via GitHub

## Keep in mind EGit stores changes in files not files themself

A file change that is pushed and later undone and pushed again is not the same as leaving the file unchanged from the beginning. Git requires proper "do" and "undo" commits, to keep track of any changes, otherwise it marks affected files as conflicting. Sometimes doing a 'rebase' locally is the easier way to solve this kind of "invisible" conflicts without overwriting your own changes. Rebase will however "rewrite" the commit history, thus you should not rebase to branches that might have been pulled by other members in the meantime.

## Undo... 

In case of accidently commited content, GitHub Tool allows revert (hard reset - resets workspace) and rollback (soft reset - keeps changes in workspace) of commits quickly. Like 'rebase' this might mess up history, if another developer has pulls in the meantime.

## Ignoring...

Git simply deletes files that where once indexed but then ignored... 
Git does not ignore files that are just hidden in eclipse or via filename .name...
Pull and Fetch affect all directories within git's scope, including directories above the current folder..

http://www.arlocarreon.com/blog/git/untrack-files-in-git-repos-without-deleting-them/

## Merging 

When merging a fork into master manually, git does not know which of 'changes' are intended or just outdated versions. You'll need to check consitency yourself.