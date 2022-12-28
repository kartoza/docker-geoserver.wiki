When a user opens either the **Layer Groups** or the **Tile Layers** tabs (not a specific group or layer within those tabs) and get the following error message, the likely cause is from a faulty layer: 

![image](https://user-images.githubusercontent.com/79740955/209821150-d82965fb-fa84-4985-8b86-7f17de9e5559.png)

The difficulty at resolving this issue, is that the user cannot access the **Group Layers** or **Tiling Layers** tabs, making it impossible to use the Geoserver web interface to disable or remove layers which can be the possible cause. This section will deal with how a user can resolve such cases.

![image](https://user-images.githubusercontent.com/79740955/209822930-5a65ec80-9580-4c98-8557-2f3b2e5a0f64.png)

## Disable layers

If the **Layers** tab is still functional, it will be best for the user to disable each layer and also disable the layer's Tile Caching. Do the following:
* Click on the **Layers** tab;
* Select the layer you would like to disable;
* Uncheck the _Enabled_ and _Advertised_ boxes;

![image](https://user-images.githubusercontent.com/79740955/209823675-91a7d73c-2346-49e1-9bb6-7c76a578e0f3.png)

* Click on the **Tile Caching** tab for the layer; and
* Uncheck the _Create a cached layer for this layer_.

![image](https://user-images.githubusercontent.com/79740955/209824023-c851f116-474e-4e7f-8287-2c32011ba18a.png)

Doing this will remove the layer from the Geoserver Tile Caching. Best will be to remove one layer at a time to determine which layer is the cause. This may not solve the problem, but is the simpliest solution to get started with and there is also no need to completely remove the layer from Geoserver.

## Console-based approach

If your problem still persists (e.g. Group Layers and/or Tile Layers is still broken), or the above approach could not be applied, the user will need to go into the Geoserver files to fix the problem. This approach is much more difficult to apply, as it needs to be done using the console/terminal.
**NOTE**: The user should also not completely delete or change files, and therefore backups are essential!

### Access the Docker console

Do the following when accessing the docker console:
* Check if the container is running using "docker container ls". The response should include the geoserver docker container. Make note of the container name for later reference ('kartozageoserver_geoserver_1' in this case);

![image](https://user-images.githubusercontent.com/79740955/209826356-d275d6e6-66db-4379-9410-8762031361e3.png)

* Now the user can access the container console. Use the following command to accomplish this: "_docker exec -it <container_name> bash_";
* Simply use the "_exit_" command to go back to the host computer's console.

### Backup the Geoserver

It's important to make a backup of the Geoserver prior to making manual changes, to avoid additional issues. Here is a quick guide on how this can be done:
* Open the docker console for the Geoserver container;
* Zip all of the contents of the Geoserver: "zip -r /tmp/geoserver.zip /opt/geoserver/data_dir". This will zip all of the contents of '/opt/geoserver/data_dir' into '/tmp/geoserver.zip';
* User the following command to copy the zip file to your local machine for save keeping and easy access: "_docker cp <container-id>:/tmp/geoserver.zip /directory/geoserver.zip_"

### Directories of the xml files

* Open the docker console for the Geoserver container;
* Go to the Geoserver data directory: "_cd /opt/geoserver/data_dir_";
* Type "ls" to see all of the folder contants: The main folders we will be looking at is the **layergroups** and **gwc-layers** folders, depending on whether the issue is with groups or with tiling (or both). The **layergroups** folder contains an xml file for each group, whereas **gwc-layers** contains the xml file for each layer or group-layer which has tiling enabled. Ignore the gwc folder. Its also related to the tiling but not of interest now.

![image](https://user-images.githubusercontent.com/79740955/209829705-23f7b409-fdb9-4de4-b7e5-4c368edb516f.png)











