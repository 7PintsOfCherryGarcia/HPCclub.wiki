In general to hang with us, you need to install & set up 3 things:

1. A UNIX-like development environment (If you’re on Linux or macOS, you already have this - for PC users see the 'Coming from PC/Windows' section
2. GCC compiler
3. Git and GitHub

# GCC compiler
`gcc` compiler is a toolkit, that allows us to make our C code executable/runnable. 

In other worse, we need it if we want our code to actually do something.

**Install `gcc` compiler**

- 🍎 Mac
    - If you use homebrew: `brew install gcc`
    - Else, install xcode (Apple’s official dev framework, which comes with gcc)
    Open Terminal and run:
    `xcode-select –install`
- 🪟 Windows
    - Install WSL (Windows Subsystem for Linux) (see section below)
    - Install Visual Studio Code (a.k.a. VS Code), install the appropriate extensions and configure your system + Terminal to run C code
    [https://code.visualstudio.com/docs/cpp/config-linux](https://code.visualstudio.com/docs/cpp/config-linux)
- 🐧 Linux
    - Let’s be real - if you’re using Linux, you’ve probably got this… but if you insist, here are some vanilla installation instructions for Ubuntu:
    [https://linuxize.com/post/how-to-install-gcc-compiler-on-ubuntu-18-04/](https://linuxize.com/post/how-to-install-gcc-compiler-on-ubuntu-18-04/)

# Coming from PC/Windows
It is possible to set up a UNIX-like/Linux development environment on top of your existing Windows installation (i.e. without having to [dual-boot Linux](https://opensource.com/article/18/5/dual-boot-linux)).

This is done by installing the WSL (Windows Subsystem for Linux).

Long story short: WSL is a kind of ‘emulation layer’ that allows you to Linux on top of your Windows. If you’re worried about installing some strange hack/work-around, fear not: this is a project by Microsoft themselves! 😮

Don’t believe me? Behold:

- Official installation instructions Microsoft:
[https://learn.microsoft.com/en-us/windows/wsl/install](https://learn.microsoft.com/en-us/windows/wsl/install)
- Barebones straight-forward:
[https://linuxhint.com/install-ubuntu-windows-from-windows-store/](https://linuxhint.com/install-ubuntu-windows-from-windows-store/)

Once you’ve got it up and running, try to understand how WSL interacts and co-exists with your existing Windows. 

Think of the WSL as a ‘pocket dimension’ that we can visit and peek into, but doesn’t really interact with the rest of the Windows ‘universe’ on your computer. 

This video explains it better. Some aspects like installation instructions are outdated, but it’ll give you a general idea of how it works, and what it is capable of:

[https://youtu.be/-atblwgc63E](https://youtu.be/-atblwgc63E)

If you **HATE** sitting through a 10 minute video, there is an accompanying article that **summarises** the content of the video in a nice [little digestable nugget](https://fireship.io/lessons/windows-10-for-web-dev/).

# Git & Github
See the wiki page dedicated to all things `git`.

# Miscellaneous
## Text editors
It's very important to have a text editor that's designed for code - in case it wasn't obvious, MS Word and Google Docs are **not** options. 

If you want something versatile and functional, Microsoft's [Visual Code Studio](https://code.visualstudio.com/) (a.k.a. VS Code) has excellent syntax highlighting, an integrated Terminal, and supports the big three OS's (PC, Mac and Linux). 

If you want some bare-bones options:
* Windows: [Notepad++](https://notepad-plus-plus.org/)
* Mac: [BBEdit](https://www.barebones.com/products/bbedit/)
* Linux: [gedit](https://wiki.gnome.org/Apps/Gedit)

If you want to feel fancy and/or are a masochist, consider a terminal-based text editor (a text editor that runs directly in your terminal) like [vim](https://www.vim.org/), [emacs](https://www.gnu.org/software/emacs/) or [nano](https://www.nano-editor.org/) - in some cases one or more of these will come pre-installed with your dev. environment - your mileage may vary. 

