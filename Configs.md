The following operations act upon the Configs directory:
- `status`:
reads the state of all dotfiles and displays them in a digestible form

- `add`:
tries to symlink all unsymlinked dotfiles, if the dotfile is  marked as not_owned they're ignored unless explicitly told to not do so

- `rm`:
remove all symlinked dotfiles

## Status
When status is run with no arguments:
 ```sh
$ tuckr status
```
 
it checks the status of all programs and displays it, returning either 0 or 1 depending on whether there were any remaining unsymlinked dotfiles.  
If one wishes to check the status of individual or multiple programs that is achieved by running: 
```sh
tuckr status program...
```
When returning tuckr returns an error code pertaining to the specified programs.

## Add 
The add command symlinks unsymlinked groups, returning an error code in case of failure symlinking.
By default add ignores all conflicting files, conflicts should be handled by checking the status command and deciding whether to adopt or override conflicts.

Say there's a group foo in conflict, to adopt the system's dotfile:
```sh
$ tuckr add -a foo
```
To override conflicts:
```sh
$ tuckr add -f foo
```

## Rm
The remove command removes dotfiles marked as symlinked, it only returns an error if there was a failure to remove files.
It accepts either a single program or multiple
```
$ tuckr rm foo
$ tuckr rm foo bar
```

## Globbing and excluding programs
**Globbing** permits you to select every group at once.
Using `*` is the same as selecting every group that match the following criteria:
- Is not currently symlinked
- Does not contain conflicting files
- Is supported by the current platform (for example `group_windows` would only work on windows, `group_linux` only on linux, `group` everywhere) 

If you try to use `tuckr add -f \*` to try to override every conflict, this won't work. You need to manually name every group you want to override like so `tuckr add -f group1 group2`. It's recommended that you don't blindly just override everything, check `tuckr status <groups>` to see what files are causing conflict and if you want to delete or adopt certain files or if you you're 100% sure that is the case for all the files you can then use the `-a` or `-f` flags, otherwise you could always just manually resolve them, depending on your needs.

```
$ tuckr add \*
```

**Note:** on some systems the glob symbol `*` is not part of the shell's operators and thus do not need to be escaped.

---

**Exclusion** permits you to exclude specified groups
```
$ tuckr a firefox nvim hyprland -e firefox
$ tuckr a \* -e firefox,nvim,hyperland
```
Exclusion is most useful when globbing, it always you to add and remove groups en masse. 


