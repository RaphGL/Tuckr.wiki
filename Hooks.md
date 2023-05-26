Hooks are scripts used to setup environments. It's a simple 3 step process: pre-hooking, symlinking and post-hooking.
They are associated with their Configs group, if there's a group `Configs/foo` and another group `Hooks/foo` they will be assumed to be a single hook. 

## Creating a hook
A hook is a directory in the `dotfiles/Hooks` directory. To create a hook foo, one creates a directory `dotfiles/Hooks/foo` and put scripts there. The scripts have to be prefixed with either `pre_` or `post_`, if they're not prefixed they're ignored.

## Running hooks
Hooks are run by using the following command:
```sh
$ tuckr set foo
```

All hooks setup are run if the following command is used:
```sh
$ tuckr set \*
```

A few flags can be used to change the behavior of the hooking and symlinking steps, check `tuckr help set` to know more.

## A practical example
If one has a neovim config, where one needs to download a plugin manager (packer), the npm and pip neovim libraries and after installation download all plugins and LSPs, this could be achieved with hooks.
The setup would happen like this:
1. Prehook: all required dependencies are installed
2. Symlink: the configs are deployed
3. Posthook: a command is run to install plugins with packer and then install all LSPs with mason
