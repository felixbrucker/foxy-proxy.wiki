## Getting started

To install and use the proxy you will need to follow these steps:

1. [Install nodejs](https://github.com/felixbrucker/bhd-burst-proxy/wiki/Installing-nodejs)
2. Install the proxy:
```
npm i -g bhd-burst-proxy
```
3. Start the proxy for the first time:
```
bhd-burst-proxy
```

4. A config file will be generated for you at
```
/home/<user>/.config/bhd-burst-proxy/config.yaml
```
when using Linux or
```
C:\Users\<user>\.config\bhd-burst-proxy\config.yaml
```
when using Windows.

5. Edit the config file to your preferences, some example configs are located [here](https://github.com/felixbrucker/bhd-burst-proxy/wiki/Config-examples). This can be done using any Texteditor like Notepad when using Windows or `nano` when using Linux:
```
nano /home/<user>/.config/bhd-burst-proxy/config.yaml
```

6. When done just start the proxy again and it will pick up your config:
```
bhd-burst-proxy
```