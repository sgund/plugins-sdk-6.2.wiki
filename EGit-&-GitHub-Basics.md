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

A file change that is pushed and later undone and pushed again is not the same as leaving the file unchanged from the beginning. Git requires proper "do" and "undo" commits, to keep track of any changes, otherwise it marks affected files as conflicting. Sometimes doing a 'rebase' locally is the easier way to solve this kind of "invisible" conflicts without overwriting your own changes. Rebase will however 'rewrite' the commit history, thus you should not rebase to branches that might have been pulled by other members in the meantime.

## Undo 

In case of accidently commited content, GitHub Tool allows revert (hard reset) and rollback (soft reset) of commits quickly. 

