# Graphical User Interface (GUI)

**Table of contents**
<!-- TOC -->
- [Graphical User Interface (GUI)](#graphical-user-interface-gui)
  - [Watson startup](#watson-startup)
  - [Watson default apps](#watson-default-apps)
    - [Explorer](#explorer)
      - [Case Structure](#case-structure)
      - [Active Item](#active-item)
      - [Properties](#properties)
      - [Terminal](#terminal)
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

![watson-empty](./img/empty/layout.png)

## Watson default apps

Each plugin defines an application (app) with its name. With the default plugins, there are tree apps within the *AppBar*:

- <img src="./img/icon-dark-explorer.png" alt="Explorer" width="20" height="20" style="margin-top:-20px" /> **Explorer**: It examines disk images in a non-intrusive way.

- <img src="./img/icon-dark-timeline.png" alt="Explorer" width="20" height="20" style="margin-top:-20px" /> **Timeline**: It generates a list with the activity on a specific file system.

- <img src="./img/icon-dark-search.png" alt="Explorer" width="20" height="20" style="margin-top:-20px" /> **Search**: It searches a string inside an image.

### Explorer

![watson-dark](./img/explorer/layout.png)

The explorer's *AppLayout* contains four panels: **Case Structure, Active Item, Properties and Terminal**. The user can adjust the size of those panels regarding his needs.

#### Case Structure

<img src="./img/explorer/case-structure.png" alt="Case Structure"  align="left" height="300px" />

It lists all the files on the current workspace. Watson automatically watches the file systems events within the selected workspace and maps the file system tree on memory. Explorer plugin uses this information and represents it into this panel.

If a *.dd* file is detected, it will use *TSK-JS* in background to perform an analysis and will complement the tree with the partitions and files within it. The files will only be listed if the expected hash is properly filled. This field appears on the [properties](#properties) panel.

Each item has a context menu with useful operations such as create timelines, export and open.

<br clear="left"/>

#### Active Item

This panel shows the content within the current selected item in the case structure. 

<p align="center">
  <img src="./img/explorer/active-folder.png" alt="Active Folder" 
    height="200px" />
</p>

On the one hand, if the selected item is a folder or a disk image, it will show a list with the files or directories it contains. On the other hand, files show its content in different formats: **hexadecimal or string**.


<p align="center">
  <img src="./img/explorer/active-file-hex.png" alt="Case Structure"  height="200px" style="margin-top: 10px"/>

  <img src="./img/explorer/active-file-string.png" alt="Case Structure" height="200px" style="margin-top: 10px"/>
</p>

#### Properties

<img src="./img/explorer/properties.png" alt="Case Structure"  align="right" height="150px" />

The panel properties shows the properties of the current file. Only disk/partition images are implemented. It will show the **expected hash**, **type** and **number of partitions** if it is a disk image. The expected hash is a writeable field.

<br clear="right"/>

#### Terminal

<p align="center">
  <img src="./img/explorer/terminal.png" alt="Case Structure" height="170px" />
</p>

### Timeline

### Search
