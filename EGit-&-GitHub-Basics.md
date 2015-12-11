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
WARNING: Rebase should only be considered an option if nobody else is working on a fork of the origin in the meantime, or manual merge is inevitable anyway

## Essential differences to SVN

The version storage mentioned above! When comparing an with an old commit, git is only going back its change history until it reaches the requested point in commit history. Any missing or corrupt commit messages, will prevent or corrupt recovery. There a no orignial backup files in git, except for the first addition! That is also the reason why direct compare and merge or change reversion through eclipse compare view, is handled like passing a whole fresh set of changes.

Second important differnce is that git has 3 layers of operation: workspace, head commit and remote, whereas SVN has only two. In SVN workspace and head commit are always the same, and remote is the target server. 

Git is meant to work with a larger group of contributers after all. Instead of a direct local development - public repository connection, having multiple forks is more prefareble. The master than serves as stable base revision, taht all contributers are able to fork, but editing the master itself is restricted. 

## Undo... 

In case of accidently commited content, GitHub Tool allows revert (hard reset - resets workspace) and rollback (soft reset - keeps changes in workspace) of commits quickly. Like 'rebase' this might mess up history, if another developer has pulls in the meantime.

## Ignoring...

Git simply deletes files that where once indexed but then ignored... 
Git does not ignore files that are just hidden in eclipse or via filename .name...
Pull and Fetch affect all directories within git's scope, including directories above the current folder..

http://www.arlocarreon.com/blog/git/untrack-files-in-git-repos-without-deleting-them/

## Merging 

When merging a fork into master manually, git does not know which of 'changes' are intended or just outdated versions. You'll need to check consitency yourself.

## Workflow that is most error resitant

1. Do changes in local 'master' branch, ensure "Umpstream" push & fetch always point to your personal fork
2. Keep local copy of original master branch with different name, do only configure fetch from origin, not push
3. When Origin is Updated, do fetch from remote 'origin'
4. Stash or commit changes in your 'master' and switch to your copy of origin
5. When switch works, do 'pull' (otherwise rename/delete your current copy and checkout a fesh local copy of original master, ensure setting it to 'no push')
6. If pull succeeds, switch back to your master copy
7. Chose "Merge..." with your local origin master copy and let egit prepare a merge commit
8. Fast Forward, means that merge has succeeded, otherwise solve conflicts via staging view or git's compare tool and add changed files to index. Eclipse compare editor will give you a better overview, but you might miss removing all of git's conflict annotations manually and automtic matching of code fragments (HINT: you can make eclipse show git's annotations in settings (default will show head without tags instead of workspace version))
9. Now build and deploy each plugin, consequently start tomcat to test everything's fine, make neccessary ajustments, add to index and commit
10. Do push to "Upstream" (better refrain from using commit & push from staging view as it often fails silently) With default settings 'push' will also backup all other locally checked out branches.
11. Now check that there is no newer version on origin in the meantime, otherwise go back to step 3
12. Compare should now show taht merge can be done automtically, do a pull request. 
    (Base Fork = target to merge your stuff into, Head Fork: the stuff you want to add to origin)