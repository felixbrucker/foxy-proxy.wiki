## Getting started

To install and use the proxy you will need to follow these steps:

1. [Install nodejs](https://github.com/felixbrucker/foxy-proxy/wiki/Installing-nodejs)
2. Install the proxy:
```
npm i -g foxy-proxy
```
3. Start the proxy for the first time:
```
foxy-proxy
```

4. A config file will be generated for you at
```
/home/<user>/.config/foxy-proxy/config.yaml
```
when using Linux or
```
C:\Users\<user>\.config\foxy-proxy\config.yaml
```
when using Windows.

5. Edit the config file to your preferences, some example configs are located [here](https://github.com/felixbrucker/foxy-proxy/wiki/Config-examples). This can be done using any Texteditor like Notepad when using Windows or `nano` when using Linux:
```
nano /home/<user>/.config/foxy-proxy/config.yaml
```

6. Don't forget to add `isInstalledGlobally: true` to the config at the bottom, so you can update the proxy through the web ui.

7. When done just start the proxy again and it will pick up your config:
```
foxy-proxy
```

## Updating the proxy

Just run `npm update -g foxy-proxy` and then restart the proxy.

## Starting the proxy on boot

#### Windows
<details><summary>click</summary><p>

**!! The following steps will start the proxy on login, not boot !!**

1. Create a .bat file which contains the following lines:
```
cls
:start
call foxy-proxy
goto start
```

2. Create a shortcut to that bat file and move it into `C:\Users\Felix\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup`

</p></details>

#### Linux
<details><summary>click</summary><p>

1. Install pm2:
```
npm i -g pm2
```

2. Start the proxy through pm2:
```
pm2 start foxy-proxy
```

3. Save the current running configuration and create a startup cmd:
```
pm2 save
pm2 startup
```

4. Depending on if you are `root` the `pm2 startup` command either runs directly or outputs a sudo command you will need to execute.

</p></details>

## Optimizations

### Configuring maxScanTime per miner

If one operates multiple miner with different plot scanning times and wants to use dual mining it is crucial to configure the maxScanTime per miner so each miner starts lower prio blocks as soon as possible. This can be configured in scavenger only as it supports full url's. To do so, just append the preferred maxScanTime in seconds to the url, like so: `http://localhost:12345/burst-bhd/25`. That would result in that miner setting its maxScanTime to 25 seconds.