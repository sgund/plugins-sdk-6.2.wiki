# Basic steps to merge origin updates

> origin master<br>
> A--B--C-----H--I--J--M--N</br>
>        \\   \/    \\</br>
> yours   \\ \/      \\</br>
> D--E--F--G--------K--L</br>

- checkout origin - master (i.e. fetch from origin)
- Egit pull
- checkout yourfork - yourbranch
- Egit merge... with your remote origin - master
- Egit Staging View: add to index, commit & push to yourfork
- send pull request via GitHub

# Keep in mind EGit stores changes in files not files themself

A file change that is pushed and later undone and pushed again is not the same as leaving the file unchanged from the beginning.


