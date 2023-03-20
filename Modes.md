Project and Pages can be easily understood with a comic book analogy. Pages are the comic book component with the same name, while Project is the comic book itself that contains all the pages.

# Project

Projects are zip files that are containers for pages. These allow easy access to multiple files that are related to each other in some fashion.

![](https://github.com/EyeOdin/project_pages/blob/main/project_pages/PREVIEWS/project_pages_menu_001.png?raw=true)
![](https://github.com/EyeOdin/project_pages/blob/main/project_pages/PREVIEWS/project_pages_menu_002.png?raw=true)

> Requires project none
> * **New** : Select a directory and a project name to create a new project file
> * **File** : Search and open a project file

> Requires recent opened project
> * **Open** : Open recent project from list
> * **Clear** : Clear recent project from list
> Requires an active project
> * **Save** : Manual save of the active project into the `*.project_pages.zip` file
> * **Close** : Closes the active project and will ask if you want to delete the temporary folder
> * **Location** : Open active project location in the operating system





<br/>

# Pages

Pages are the individual working files and should be in theory all KRA files and they may contain illustration or animation. Each Page comes included with a text Note that can hold creative notes, descriptions or even dialog.

![](https://github.com/EyeOdin/project_pages/blob/main/project_pages/PREVIEWS/project_pages_menu_003.png?raw=true)
![](https://github.com/EyeOdin/project_pages/blob/main/project_pages/PREVIEWS/project_pages_menu_004.png?raw=true)

> Requires an active project
> * **New** : Create a new page using the template options (animation range set to 1)
> * **Import** : Search and select a single or multiple files to import into a project file (corrects animation range if file has no animation)
> > Requires all pages closed
> > * **Rename** : Batch rename of all pages
> > * **Export** : Batch export of all pages (files with animation range will have all frames exported)
>
> > Context Menu (right click on page)
> > * **Thumbnail** : Create a thumbnail from the active page and thumbnail is the image used as the face of the zip file in Imagine Board
> > * **Delete** : Moves the page into a "TRASH" folder inside the project so content can be recovered

<br/>

# Operating System Files

When opening a `*.project_pages.zip`, file the plugin will unpack and create a temporary work environment folder with the same name as the zip. This means the plugin requires the namespace to be free in the directory in order to not conflict with existing paths. My recommendation is to store project pages zip files into their own folders. For whatever reason if there is a namespace conflict an error message will appear. When closing the active project or Krita itself this temporary folder will be deleted.

![](https://github.com/EyeOdin/project_pages/blob/main/project_pages/PREVIEWS/project_pages_file_001.png?raw=true)
