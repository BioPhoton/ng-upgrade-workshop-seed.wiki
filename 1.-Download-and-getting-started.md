# Downloading and starting the starter kit for the Migration Workshop

Please download the starter kit for the workshop and try to run it.

## Before you start

This is a part of a ng-upgrade tutorial that is used on conferences. Make sure that you have complete the other parts before you start this part. Please find the content overview here.

## Prerequisites

- NodeJS ([http://nodejs.org](http://nodejs.org))
- Webstorm ([https://www.jetbrains.com/webstorm/download/](https://www.jetbrains.com/webstorm/download/))
- Git (in some cases, see below; [https://git-scm.com/](https://git-scm.com/))
- Chrome (Recommended)
- Clear Cache Plugin for Chrome (Recommended; [https://goo.gl/njgr7](https://goo.gl/njgr7))

## Downloading the sample

1. Download or clone the GIT repository with the starter kit for the workshop:
	- Option 1: ``git clone https://github.com/BioPhoton/ng-upgrade-workshop-seed``
	- Option 2: Use the download button in the upper right corner at [https://github.com/BioPhoton/ng-upgrade-workshop-seed](https://github.com/BioPhoton/ng-upgrade-workshop-seed) to download a zip file. After that, extract it.
3. After downloading or cloning the GIT repository switch to its root folder and run
	
	```
	npm install
	```

## Running the sample

1. Navigate to the root folder of the repository. This is the folder that contains the file ``tsconfig.json``.
2. To start the project run:

	```
	npm start
	```

3. After the web server started, navigate to ``http://localhost:8081`` and use the application to search for flights from ``Hamburg`` (in Germany) to ``Graz`` (in Austria). Select one of the found flights.

## Appendix - Configuring corporate proxy servers

If you are behind a corporate proxy server and if you have troubles with using ``git`` or ``npm``, use the following commands:

```
npm config set proxy [http|https]://[proxy-address]:[port]
npm config set https-proxy [http|https]://[proxy-address]:[port]

git config --global http.proxy [http|https]://[proxy-address]:[port]
```

Please note, that you can directly include an url encoded username and an url encoded password in the url:

```
[http|https]://[username]:[passwort]@[proxy-address]:[port]
```

To configure the tool ``typings`` that is part of the starter kit, create a file ``.rctypings`` in your home directory (e. g. ``c:\users\max`` on Windows):

```
proxy=[http|https]://[proxy-address]:[port]
rejectUnauthorized=false
```