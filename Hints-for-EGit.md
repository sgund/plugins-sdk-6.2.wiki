## Checkout conflict with files....

Sometimes Git "pull" completely fails with an eclipse error because of minor changes. The popup message will be something like: Checkout conflict with files: filename.ext. In this case neither matching via eclipse "compare" nor "replace" will repair the issue. Instead use egit staging view, right click file and choose "replace with HEAD REVISION" this overwrites local changes, but solves "pull" issue.

## Undoing/Reversing/Deleting

Deleting remote brnaches is extremly easy via GitHub website and reverting Commits/Pushes is easier  via GitHub desktop tool than with egit.

## Accidentally pushed to origin

This should only happen when manually pushing to upstream when origin branch is checked out. This is why you should keep yor local copy with a different name. The it's easy to remove from origin via website.
In egit menue it is not possible to switch push target once and it will be switching fetch setting at the same time. Its more save to duplicate/copy branches locally with new fetch & push settings.