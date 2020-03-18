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
    - [Search](#search)
      - [Search Form](#search-form)
      - [Search List](#search-list)
      - [Search Results](#search-results)
    - [Timeline](#timeline)
      - [Timeline List](#timeline-list)
      - [Timeline Table](#timeline-table)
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

- <img src="./img/icon-dark-search.png" alt="Search" width="20" height="20" style="margin-top:-20px" /> **Search**: It searches a string inside an image.

- <img src="./img/icon-dark-timeline.png" alt="Timeline" width="20" height="20" style="margin-top:-20px" /> **Timeline**: It generates a list with the activity on a specific file system.

> **NOTE:** All the panels the default applications can be resized.


### Explorer

The explorer's *AppLayout* contains four panels: **Case Structure, Active Item, Properties and Terminal**.

![Explorer Layout](./img/explorer/layout.png)


#### Case Structure

<img src="./img/explorer/case-structure.png" alt="Case Structure"  align="left" height="300px" />

It lists all the files on the current workspace. Watson automatically watches the file systems events within the selected workspace and maps the file system tree on memory. Explorer plugin uses this information and represents it into this panel.

If a *.dd* file is detected, it will use *TSK-JS* in background to perform an analysis and will complement the tree with the partitions and files within it. The files will only be listed if the expected hash is properly filled. This field appears on the [Properties](#properties) panel.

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
  <img src="./img/explorer/active-file-hex.png" alt="Active File Hex"  height="200px" style="margin-top: 10px"/>

  <img src="./img/explorer/active-file-string.png" alt="Active File String" height="200px" style="margin-top: 10px"/>
</p>

#### Properties

<img src="./img/explorer/properties.png" alt="Properties"  align="right" height="150px" />

The panel **properties** shows the properties of the current file. Only disk/partition images are implemented. It will show the **expected hash**, **type** and **number of partitions** if it is a disk image. The expected hash is a writeable field.

<br clear="right"/>

#### Terminal

<p align="center">
  <img src="./img/explorer/terminal.png" alt="Case Structure" height="170px" />
</p>

The **terminal** panel shows messages that progress of certain operations. It has an open API that helps other plugins to print any message within this terminal.


### Search

The search's *AppLayout* contains three panels: **Search Form, Search List and Search Results**. 

![Search Layout](./img/search/layout.png)

#### Search Form

<img src="./img/search/form.png" alt="Search Form"  align="left" height="160px" />

The **search form** has two fields. **Needle** is the exact string that will be looked for while **search path** is the selected item within the explorer's [Case Structure](#case-structure). Note that search path is not editable.

When the search button is clicked, it will add one item inside the [Search List](#search-list) and a background worker will use *TSK-JS* to perform the search operation. The results will appear on a table within the panel [Search Results](#search-results).

<br clear="left"/>

> **NOTE**: The results will be stored on disk when the search process finishes.

#### Search List

<img src="./img/search/list.png" alt="Search List"  align="right" height="160px" />

Once the search is properly configured an executed using the [Search Form](#search-form), an item appears on this panel. The selected one will show its results in the [Search Results](#search-results) panel.

If you right click one item, a context menu will appear. It has an option to delete this search result.

<br clear="right"/>

#### Search Results

<p align="center">
  <img src="./img/search/results.png" alt="Search Results" height="270px" />
</p>

The results of the selected search item are displayed on a table inside 
this panel. If you click on the headers of this table, the results will be sorted. 

The first column shows the path of the files that contain the needle and how many times it appears. If the toggle button is clicked, the row uncollapses and shows the context and index where the string if appears inside this file.

### Timeline

The timeline's *AppLayout* contains two panels: **Timeline List and Timeline Table**.

![Timeline Layout](./img/timeline/layout.png)

> **NOTE 1**: To generate a timeline, use the context menu option *generate timeline* that appears within explorer's [Case Structure](#case-structure) items.

> **NOTE 2**: The results will be stored on disk when the timeline is generated.

#### Timeline List

<img src="./img/timeline/list.png" alt="Timeline List"  align="left" height="160px" />

All the timelines generated appear on this panel. Each item has a context menu to export the data or delete the timeline. The selected item's results will appear on the [Timeline Table](#timeline-table).

<br clear="left"/>

#### Timeline Table

<p align="center">
  <img src="./img/timeline/table.png" alt="Timeline Table" height="250px" />
</p>

The list of the actions of each file appear on this table. The fist column is the item path (relative to the disk image), the second one is the action (which can be created, modified, changed and accessed), the third is action date and the last one is the inode.
