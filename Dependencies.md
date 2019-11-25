[Node.js] and [Yarn].

[NVM] is recommended (but not required) to manage different Node.js versions

### Debian / Ubuntu

```bash
# Node.js
curl -sL https://deb.nodesource.com/setup_12.x | sudo -E bash -

# Yarn
curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list

# Install packages
sudo apt-get update && sudo apt-get install nodejs yarn
```

**Note:** Using Ubuntu 17.04+ and having issues with a `There are no scenarios` error?  Check the [troubleshooting](https://github.com/drklee3/YOUtinerary/wiki/Troubleshooting) page.

### Arch Linux

```bash
sudo pacman -Syu nodejs yarn

# Or with Yay
yay nodejs yarn
```

### MacOS

```bash
# Install Homebrew
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

# Install Node.js and Yarn
brew install node yarn
```

### Windows

Enable the [Windows Subsystem for Linux][WSL], install Ubuntu (or your preferred
distro), then follow the steps listed above.

[node.js]: https://nodejs.org/en/
[nvm]: https://github.com/nvm-sh/nvm
[wsl]: https://docs.microsoft.com/en-us/windows/wsl/install-win10
[yarn]: https://yarnpkg.com/lang/en/