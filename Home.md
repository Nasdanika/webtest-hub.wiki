Nasdanika WebTest Hub is a web application for publishing and hosting [Nasdanika WebTest](https://github.com/Nasdanika/server/wiki/webtest) reports. WebTest Hub is a [Nasdanika Foundation Server](https://github.com/Nasdanika/server/wiki) application.

## Binaries
* [Windows x64](http://www.nasdanika.org/webtesthub/products>org.nasdanika.webtest.hub.product-win32.win32.x86_64.zip)
* [Linux x86_64](http://www.nasdanika.org/webtesthub/products/org.nasdanika.webtest.hub.product-linux.gtk.x86_64.zip)

## Installation
Download and unzip binaries to a local folder. Edit ``webtesthub.ini`` before the first launch to customize you installation:
* Hub name. The default name is "Nasdanika WebTest Hub". To customize it add ``-Dhub.hame=<hub name>`` line at the bottom of the file.
* Admins. By default ``admin`` user with password ``admin`` is created. Add ``-Dhub.admins=<admin def>[;<admin def>]*`` line at the bottom of the file to customize creation of administrator accounts. ``admin def := login[:[password]]``. Omitting ``:password`` results in password equal to login name, omitting ``password`` after ``login:`` results in null password - such accounts can be accessed only through NTLM (see below). For example ``-Dhub.admins=joe;jim:secret;jane:`` would result in creation of 3 admin accounts - ``joe`` with password ``joe``, ``jim`` with password ``secret``, and ``jane`` with null password.

## Overview

security model

## Windows authentication


## As a service


