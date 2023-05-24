Hooks are scripts used to setup environments. It's a simple 3 step process: pre-hooking, symlinking and post-hooking.
They are associated with their Configs group, if there's a group `Configs/foo` and another group `Hooks/foo` they will be assumed to be a single hook. 

Hooks are run by using the following command:
```sh
$ tuckr set foo
```

## A practical example
If one has a neovim config, where one needs to download a plugin manager (packer), the npm and pip neovim libraries and after installation download all plugins and LSPs, this could be achieved with hooks.
The setup would happen like this:
1. Prehook: all required dependencies are installed
2. Symlink: the configs are deployed
3. Posthook: a command is run to install plugins with packer and then install all LSPs with mason
