**[BotExia](Home) > Troubleshooting**

Find solutions to all the problems we got while developping our solution. Don't be stuck for so small problems.

## Outdated NodeJS version (Linux users)

Discord.JS requires at least to use NodeJS under its version 8.0 or latest. Under linux, specially for debian users, the Aptitude package manager only offers an outdated version of NodeJS. There is still a simple solution for updating node to its latest version using NPM:

```
sudo npm cache clean -f
sudo npm install -g n
sudo n stable
```

To upgrade to latest version (and not current stable) version, you can use

`sudo n latest`

### To undo:
sudo apt-get install --reinstall nodejs-legacy     # fix /usr/bin/node
sudo n rm 6.0.0     # replace number with version of Node that was installed
sudo npm uninstall -g n

source: https://askubuntu.com/questions/426750/how-can-i-update-my-nodejs-to-the-latest-version