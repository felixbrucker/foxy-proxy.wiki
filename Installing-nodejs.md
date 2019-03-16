## Windows

1. Head to https://nodejs.org/en/download/
2. Download the LTS Windows Installer file
3. Execute the installer

***

## Linux

### Using nvm (Recommended)
<details><summary>click</summary><p>

1. Make sure you have `curl` installed:

```
sudo apt update
sudo apt install curl
```

2. Install nvm:

```
curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.34.0/install.sh | bash
```

3. Add nvm to the PATH so we can use it right away without logging out and back in:

```
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"  # This loads nvm
[ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion"  # This loads nvm bash_completion
```

4. Install node using nvm:
```
nvm install --lts
```
</p></details>

***

### Using apt (Debian/Ubuntu based systems):
<details><summary>click</summary><p>

1. Add the nodejs apt repo:
```
curl -sL https://deb.nodesource.com/setup_10.x | sudo -E bash -
```

2. Install nodejs:
```
sudo apt-get install -y nodejs
```

3. As by default npm installs global packages into a directory where your user does not have permissions to write to you should change the global install dir as seen [here](https://docs.npmjs.com/resolving-eacces-permissions-errors-when-installing-packages-globally#manually-change-npms-default-directory).

</p></details>