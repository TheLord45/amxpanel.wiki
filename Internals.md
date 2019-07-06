# Internals

This chapter describes how the software works.

## First start

When you start the daemon `amxpanel` the first time, it looks for the original configuration files of the panel you want to emulate. This files are simple XML files. It starts with the file `project.xma`. This is the master file and all other files depend on it.

The daemon creates a lot of Javascript files. One for every page and popup. At least it creates a file called `index.html`. All this files are placed in the root directory defined in the configuration file.

When all is done, a hidden file called `.parsed` is created. This means, that `amxpanel` will not parse and create the XML files again when it is started again.

> If you want `amxpanel` to create all the Javascript files again, you've to delete the file `.parsed` before you start it.

If this is done, the daemon waits for a connection from a browser.

## How it works

On the server a WEB server together with the daemon `amxpanel` is running. There exists only one HTML page. This page contains the Javascript program. The program itself consists of a lot of small Javascript files. All of them are included in the HTML page.

At the moment the browser connects, it loads the HTML page from the WEB server and then it loads all the Javascript files also from the WEB server. The browser starts the Javascript. One of the first things is to connect to the daemon `amxpanel` over a `websocket` channel. If you don't know what a `websocket` is, ask Google.

In case the daemon accepts the browser, which depends on the allowed IPs in the configuration file, the page occurs on the device in the browser. Now you can use it as you would use a real panel.