This N2S is about Visual Studio Code remote development. These are just minimal notes for my personal usage, but if they are of help to anyone else great. 

For more detailed information go and see the [official site](https://code.visualstudio.com/docs/remote/remote-overview).

## Git
Remote - Containers extension provides the support for using local Git credentials, so you don't have to configure Git on each dev container. This is great, but if you're using WSL there are a few things to consider though.

If in your workflow you mainly use WSL, and hence have installed Git on WSL (only), the above mentioned support for local Git credentials won't work. So you have to setup Git on the host system i.e. Windows. To avoid the problem of having to configure two Git clients on your system (Windows & WSL), create symlinks from WSL to windows side:

```console
$ ln -s /c/User/<your user name>/.gitconfig ~/.gitconfig
```

And if you're using SSH:

```console
$ ln -s /c/User/<your user name>/.ssh ~/.ssh
```

***Note!*** *Sharing the .gitconfig between Windows and WSL might create some problems e.g. if you've configured the default editor it most likely won't work on both sides...*


Check the [official guide](https://code.visualstudio.com/docs/remote/containers#_sharing-git-credentials-with-your-container) for more details and advanced configuration.

