# Project

Project is the zip container for image files allowing good storage and file management. This allows easy access to multiples files referenced as Pages that are compiled within the project.

![Picture](https://raw.githubusercontent.com/EyeOdin/project_pages/master/project_pages/PREVIEWS/pp_m001.png)

![Picture](https://raw.githubusercontent.com/EyeOdin/project_pages/master/project_pages/PREVIEWS/pp_m002.png)

![Picture](https://raw.githubusercontent.com/EyeOdin/project_pages/master/project_pages/PREVIEWS/pp_m003.png)

* **Open** : Open Project file
* **Save** : Save active Project
* **Location** : Show Project file within the operating system
* **New** : Create a new Project
* **Import** : Import Project file into the list
* **Search** : Search recursively a folder for Project files
* **Clear** : Clear Project file from the list
* **Close** : Close active Project

<br/>

# Page

Pages are the individual image files contained within a Project. The files can be of various formats with preference for `*.KRA` files and they may contain **Illustrations** or **Animations**. Each Page comes included with a corresponding Text note that may contain creative notes, descriptions or even dialog.

![Picture](https://raw.githubusercontent.com/EyeOdin/project_pages/master/project_pages/PREVIEWS/pp_m004.png)

![Picture](https://raw.githubusercontent.com/EyeOdin/project_pages/master/project_pages/PREVIEWS/pp_m005.png)

* **Open** : Open a Page
* **New** : Create a Page using the template options
* **Import** : Import image files into an active project ( corrects animation range )
* **Search** : Search recursively a folder for image files
* **Batch** : Execute a batch operation on all Pages ( requires all Pages to be closed )
     * **Rename** : Renames files in batch
     * **Export** : Export files in batch ( exports active animation frames from KRA files )
* **Thumbnail** : Page image is set as the Project thumbnail
* **Trash** : Page is sent to the Project trash folder. The hidden trash folder is accessible though the **Link** button

<br/>

# Link

Direct Link to the active Project folder. New folders and resource files can be added to the original structure and accessed.

![Picture](https://raw.githubusercontent.com/EyeOdin/project_pages/master/project_pages/PREVIEWS/pp_m006.png)

<br/>

# Files on the Operating System

When opening a `*.project_pages.zip` file the plugin will unpack the file into a temporary project folder, with the same name as the zip file. When a error occurs the plugin will show the file causing the namespace conflict and the user needs to decide how to solve it as to prevent data loss. My recommendation is to have a folder with projects inside isolated from other resources.

![Picture](https://raw.githubusercontent.com/EyeOdin/project_pages/master/project_pages/PREVIEWS/pp_files.png)

<br/>

# Auto-Save

Saving a Page on the canvas will save automatically everything to the zip file.

![Picture](https://raw.githubusercontent.com/EyeOdin/project_pages/master/project_pages/PREVIEWS/pp_autosave.png)
