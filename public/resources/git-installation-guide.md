# Install and verify Git

Git records project history on your computer. GitHub hosts repositories online; installing Git does not create a GitHub account.

## Windows

1. Download the installer from https://git-scm.com/download/win.
2. Run it. The defaults are suitable for this exercise. Keep the option that makes Git available from the command line (PATH).
3. Finish setup and close/reopen PowerShell or Windows Terminal.
4. Run `git --version`. You should see a version number.

## macOS

1. Open Terminal and run `git --version`.
2. If prompted to install Command Line Developer Tools, choose Install and wait for it to finish.
3. Run `git --version` again. Alternatively, follow https://git-scm.com/download/mac.

## Ubuntu or Debian Linux

Run `sudo apt update`, then `sudo apt install git`. For Fedora use `sudo dnf install git`. Other distributions: https://git-scm.com/download/linux.

## If the command is not found

Close and reopen the terminal first. If it still fails on Windows, rerun the installer and ensure Git is added to PATH. On macOS/Linux, install the developer tools or the package for your distribution, then start a fresh terminal.
