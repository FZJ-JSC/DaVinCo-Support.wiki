# 1. Creating and Sharing a Dataset

The whole idea of **DaVinCo** is centred around the idea of a *Dataset*. A *Dataset* has a 3-Dimensional model at its core and is used to store a bunch of information that will be generated when working with the model. This could e.g., include Comments and Annotations, Transformations and Modifications made to the mesh.

One of the core ideas of **DaVinCo** is communicating and sharing these Changes with everyone that might need them and allowing a collaborative exchange between different computers, companies and parties.

Note: Datasets itself, although in theory totally optional, are recommended for normal use of *DaVinCo*.

## What is the Workspace Directory
The workspace is the central place where the Datasets, including the 3D-Model they are based on, are stored. To store this information, we use the YAML-Format, as it provides a simple, direct and easily readable way of storing the data.

The Workspace Directory defaults to *~/DaVinCo*, which would be *C:\Users\<User>\Documents\DaVinCo* on Windows and */home/<user>/DaVinCo* on Linux. The Place of the Workspace Directory can be changed in the settings.

**Please make sure that the Drive with your Workspace has enough Free Space, as especially bigger 3D Models can consume quite a lot of space**

In your Workspace Directory is a *Dataset.yml*, that will keep track of all the installed Datasets. Each Dataset itself will be stored in a separate folder in the Workspace with the same name as the Dataset. Since all the Changes around the model are stores as plain text in the .yml files you can easily modify and delete any changes made to the Dataset manually.

## The Dataset Menu
The Dataset Window in the Main Menu serves as the central place to organize and view your installed datasets and importing, exporting or removing them.

## Selecting a 3D Model as a Base for your Dataset
To create your very own Dataset, you can use the *Import* Button at the right in the Dataset window. Upon clicking it, you will be presented with a new Window where you can specify a name for the Dataset and additionally name an author and optionally give a small description. After that you need to locate the model file that should serve as the base of your Dataset. 

3D Models are loaded using [Assimp](https://github.com/assimp/assimp) and the file you are using should therefore be in an Assimp-Compatible format. The official list of supported file types can be found [here](https://assimp-docs.readthedocs.io/en/latest/about/introduction.html)

After that you can confirm the creation and a new Dataset will be created in your Workspace. 

If you now look in your *Datasets.yml* you should see a new entry with all the information in it and a new folder that contains a copy of the model file.

## Sharing your Dataset
**This Step can be skipped if you are the only one using the Dataset and you don't need access to the Collaborative features**

Before you can use your Dataset with other users, you need to Upload the Dataset to a place where every other user can access it. The easiest solution would be a public Git Repository, but the specifics are up to you. 

- As a first step, Export the Dataset from the dataset menu. After you have selected a location, you will see 2 new files there: A .yml file and the 3D model file. You need to upload both files to the afore mentioned FTP-Server.

- Once you have uploaded the 3D model file, you need the direct download link to that file. When using GitHub/GitLab, you can get that by replacing the *blob* in the URL with *raw*. Once you open that link, you should immediately get the Popup to confirm the Download of the file (or your browser should display the file in case it's not in a binary format, e.g., a .obj)

- You then need to copy this URL into the exported .yml file under *modelPath: *

- You then repeat the 2nd step with the .yml file and enter that URL under *url: * in your *Datasets.yml* from the Dataset