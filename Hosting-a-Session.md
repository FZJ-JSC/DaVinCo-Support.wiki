# 2. Hosting a new Session
Once you have the saved URL to the .yml file, you can Host a Session and Share your Dataset with other users. To do so, select *Host Session* in the Main Menu.

Enter a name for your session, a maximum number of players and select a Map.

The Map is mainly for decorative purposes but depending on the size of your model the space for presentation might be too small.

Below that you now need to specify the 3D-model you want to use:

- The easiest and recommended method is, that you use a Dataset that you created beforehand and uploaded to the web
- Alternatively, you can use a file from your disk to host a session. Similar to the creation of a Dataset, the format must be [readable by assimp](https://assimp-docs.readthedocs.io/en/latest/about/introduction.html)
- You can also use data that was uploaded to the web without a generated YAML. This will cause you and all joining players to download that model from the given URL

Note that all these methods come with their own overhead. When using a Dataset, you are required to not only create but also upload it to the web. Using a local file or an URL however, you do not have the ability to [store states of the Session](https://github.com/FZJ-JSC/DaVinCo-Support/wiki/Saving-the-current-State). 
When using a local file as data for the Session, all joining players will receive this data over your network connection. Depending on the speed and stability of your network and the size of the file, this can occupy a big part of your network capacity and can take quite some time!

Once you have done all that, you can click on Launch and start the new Session.

## Joining a Session
You can easily join an existing Session by clicking *Join Session* in the Main Menu. Once you have loaded into the level, you will automatically download the data the host has selected. Once that is done you will see the Dataset in the level and can start working with it.

To see what you can do with the 3D model, see a list of all the [Tools](https://github.com/FZJ-JSC/DaVinCo-Support/wiki/Tools)!