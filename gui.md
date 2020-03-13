# Graphical User Interface (GUI)

**Table of contents**
<!-- TOC -->
- [Graphical User Interface (GUI)](#graphical-user-interface-gui)
  - [Watson startup](#watson-startup)
  - [Watson default apps](#watson-default-apps)
    - [Explorer](#explorer)
    - [Timeline](#timeline)
    - [Search](#search)
<!-- /TOC -->

## Watson startup

*Watson* uses case folders (or workspaces), which contain overall information of a specific case. The first time the application is started, the user must select the workspace to work. 

<p align="center">
  <img alt="select-case" src="./img/select-case.png"/></br>
</p>

Once it is selected, it creates a folder called *.settings* inside the workspace where all the project configuration is stored. Next time the user selects this workspace, the state will be retrieved using this configuration.

![watson-dark](./img/watson-dark.png)

As all the applications, it has an upper *application menu*. Below this menu, we have the main layout, which consists on a side bar, called *AppBar*, and the application layout, called *AppLayout*. The previous interface contains the default plugins but, without them, looks as follows:

![watson-empty](./img/watson-empty.png)


## Watson default apps

Each plugin defines an application (app) with its name. With the default plugins, there are tree apps within the *AppBar*:

- <img src="./img/icon-dark-explorer.png" alt="Explorer" width="20" height="20" style="margin-top:-20px" /> **Explorer**: It examines disk images in a non-intrusive way.

- <img src="./img/icon-dark-timeline.png" alt="Explorer" width="20" height="20" style="margin-top:-20px" /> **Timeline**: It generates a list with the activity on a specific file system.

- <img src="./img/icon-dark-search.png" alt="Explorer" width="20" height="20" style="margin-top:-20px" /> **Search**: It searches a string inside an image.

### Explorer



### Timeline

### Search
