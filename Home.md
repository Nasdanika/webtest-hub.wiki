Nasdanika WebTest Hub is a web application for publishing and hosting [Nasdanika WebTest](https://github.com/Nasdanika/server/wiki/webtest) reports. 

## Overview
WebTest Hub is a [Nasdanika Foundation Server](https://github.com/Nasdanika/server/wiki) model-based application. The root of the model is ``Hub``, which contains users and applications. Nasdanika WebTest publishes test results to a particular application "publish URL", and results are stored under application as "Test sessions".

In the current implementation there are two types of users - admins and guests. It is possible for a user to register, but it doesn't give a registered user any specific privileges over guests, unless an administrator makes that user an administrator by using the script console.

Guests can browse applications and test reports, administrators can add and delete applications and also delete test sessions.

In the future applications will be owned by the Hub (top-level applications) and by users. Each application will have members and owners groups. Members will be able to see application's test reports and owner will be able to manage members and owners, configure the application, and delete test sessions. It will be possible to set up applications as public - visible to anybody and private - visible only to members. Admins will manage Hub configuration and create top-level (hub-owned) applications.

## Binaries
* [Windows x64](http://www.nasdanika.org/webtesthub/products/org.nasdanika.webtest.hub.product-win32.win32.x86_64.zip)
* [Linux x86_64](http://www.nasdanika.org/webtesthub/products/org.nasdanika.webtest.hub.product-linux.gtk.x86_64.zip)

## Installation
Download and unzip binaries to a local folder. Edit ``webtesthub.ini`` before the first launch to customize you installation:
* Hub name. The default name is "Nasdanika WebTest Hub". To customize it add ``-Dhub.hame=<hub name>`` line at the bottom of the file.
* Admins. By default ``admin`` user with password ``admin`` is created. Add ``-Dhub.admins=<admin def>[;<admin def>]*`` line at the bottom of the file to customize creation of administrator accounts. ``admin def := login[:[password]]``. Omitting ``:password`` results in password equal to login name, omitting ``password`` after ``login:`` results in null password - such accounts can be accessed only through NTLM (see below). For example ``-Dhub.admins=joe;jim:secret;jane:`` would result in creation of 3 admin accounts - ``joe`` with password ``joe``, ``jim`` with password ``secret``, and ``jane`` with null password.

You can also modify WebTest Hub HTTP port, which is 18080 by default.

Once you are done with editing of ``webtesthub.ini``, start WebTest Hub by running ``webtesthub.exe`` on Windows or ``webtesthub`` on Linux. You should see several initialization messages and then ``osgi>`` prompt.

The open your browser and navigate to ``http://localhost:18080/index.html``. You should be redirected to the Hub home page. For NTLM authentication navigate to ``http://localhost:18080/ntlm/index.html``.

To shutdown the Hub enter ``shutdown`` in the OSGi prompt and press enter. If the application doesn't stop after several seconds, enter ``ss<Enter>`` at OSGi console - it will show an error message that session is closed, and will exit the JVM.

## NTLM authentication
Nasdanika WebTest Hub can authenticate users using two mechanisms:
* Login/password credentials stored in the Hub's model repository (passwords are not stored in the repository, one-way passwords hashes are). Hub password users shall open ``http://<hub host>:<hub port>/index.html`` in their browsers.
* NTML authentication on Windows. For NTLM authentication user login shall be a fully qualified windows name (case insensitive), and password hash shall be set to null, i.e. a user can be authenticated either by NTLM or by the Hub, but not both at the same time (to avoid confusion). NTLM users shall open ``http://<hub host>:<hub port>/ntlm/index.html`` in their browsers.

## Script console
Administrators has access to the script console to query and manipulate the hub repository objects in situations when required UI is not (yet) available. The script console executes JavaScript code on the server. Console's context objects are:
* ``hub`` to navigate the model.
* ``hubFactory`` to create new objects to add to the model.
* ``context`` to access request, response and other non-model objects.
* ``out`` - a PrintStream to output data.
* ``err`` - a PrintStream to output error messages.

## Running as a (Windows) service
The easiest way to install WebTest Hub as a Windows service is to use [srvany](http://support.microsoft.com/kb/137890). However, this approach has a number of limitations. A better way is to use Java-specific solution, e.g. [Apache Commons Daemon](http://commons.apache.org/proper/commons-daemon/index.html). 

WebTest Hub is an Eclipse application and as such it can be started using Java command line: ``java <options from the ini file> -jar plugins\org.eclipse.equinox.launcher_1.3.0.v20140415-2008.jar``. The main class of the launcher jar is ``org.eclipse.equinox.launcher.Main``. Configure [``procrun``](http://commons.apache.org/proper/commons-daemon/procrun.html) or [``jsvc``](http://commons.apache.org/proper/commons-daemon/jsvc.html) accordingly.

Currently there is no stop class/method to gracefully shutdown the framework. It will be provided in future releases.