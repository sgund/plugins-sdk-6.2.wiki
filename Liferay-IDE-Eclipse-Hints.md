##Clean Installation (the easy way for local testing)

1. Download Liferay IDE and Portal 6.2 bundled with Tomcat 
- The Mars version appears to work with 6.2 too (tested on Win 10), at the moment (13th of April 2016) the Mac version seems to be broken though
- Liferay Website has switched to v7. You can still get old portal versions on SourceForge (like here: https://sourceforge.net/projects/lportal/files/Liferay%20Portal/6.2.5%20GA6/)
- It's usefull to retrive source and doc .zip too (you do not need plugins here)
2. Extract portal into a new eclipse workspace folder, together with the source,doc and portal .zip files
3. Start Eclipse and klick "No Servers available. Click this link to create a new server... click next
   - Choose Liferay Inc and then Liferay v6.2 CE Server (Tomcat 7) at localhost, click next
   - Choose [yourworkspace]/liferay-portal-6.2-ce-ga[yourversion]/tomcat-[yourversion], click next
   - Choose the .zip files you dowloaded, according to the entyr fields
4. Go to Packe Explorer and chose new project, then new java project
   - deselect "use default location" but add your liferay-portal-6.2-ce-ga[yourversion] directory below, go to next page and finish
5. Make sure you have a running database with an empty table reserved for liferay (on MariaDB you'll need MySQL JDBC adapter for compatibility)
   - install adapter by dropping it into tomacat's lib folder if needed
6. Start Server, you should be taken tp the setup wizard automatically (http://localhost:8080/)
   - deselect "add sample" data and select and configure database in the bottom section
7. Install, liferay will tell you where it stored its config, usually [yourpath]/liferay-portal-6.2-ce-ga6/portal-setup-wizard.properties
8. Copy the specific lecture2go settings to your portal-setup-wizard
9. Install eGit at eclispe marketplace, add it to your eclipse view and select "clone existing" repository. Enter URI shown on git for your plugin project (https://github.com/lecture2go/plugins-sdk-6.2.git). Finally choose "import all existing projects after clone finishes" 
   - when you store your git repository somewhere else than within the plugin dir (it does not exist yet anyway, but windows will simple put it to your users folder), you'll have to add "app.server.
liferay.sdk.home=[yourpathtogitfolder]/plugins-sdk-6.2" to your build.username.properties
10. Use Add Projects.. Java project and uncheck "default location" to add further folders to project oververview (you'll need plugins folder to configure build)
11. Adjust your own "build.username.properties" with correct paths (use escaped backslashes on windows)

## Autorefresh Folders

In Eclipse: Run -> External Tools -> External Tools Configurations...
Within 'Refresh' Tab you can make ant refresh the workspace (or specific files/folder) after each build. 

Setting must be applied for each build files


## General Autorefresh Setting
You can enable it in Preferences > General > Workspace and select Refresh on access

http://stackoverflow.com/questions/7073348/auto-refresh-eclipse-project-upon-folder-update

## GitHub and Build-Version, service.properties

When Merging Versions Liferay can't handle going down in build number, Git Merge can't know about this and will just merge what it thinks is more up to date (conflicts are good in this case so you can manually chose the larger one). If you fed liferay with low build number, you'll have to either rebuild as many times as its counter is behind your number or fix the numbers in all service.properties manually. 

## An internal error occurred during: "Validating lecture2go-portlet". Requested array size exceeds VM limit.

Every now and then Eclipse fails with validating. Try enhancing memory by configuring eclipse.ini. 
https://wiki.eclipse.org/Eclipse.ini

On mac your path to java should be something like "/Library/Java/JavaVirtualMachines/jdk1.7.0_75.jdk/Contents/Home/bin"

## Eclipse Failure

In case Eclipse crashes with an error like the one above, it asks you to close the workspace and restart. Do not accept this. Doing so will in many cases kill your liferay deploy/destroy listening threads, so that liferay is not able to correctly revert hook deployment. This might break, some lifereay built in plugins like marketplace or dockbar. In that case you'll have to restore the versions manually from a safety copy or fresh copy.

## Kill/F9 

Avoid any action of Eclispe or your operating System that corresponds to unix kill all signal, when liferay is running. Allways shut down tomcat, and wait till it's finished, before killing java, shut down eclipse or restart/reset you pc. 