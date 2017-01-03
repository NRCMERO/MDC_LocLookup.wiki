This application works with your mobile data capture application like Kobo and Mobenzi. It will look up the name of the area where you are and return the name of that location to the mobile data capture application.

### How it works

It fetches user's accurate location from GPS, then searches the selected map shape files for the area name that the user is located in, returns it to the mobile data capture application. The accurate location will not be cached anywhere, and the app can completely run offline.

The name consists of one or more parts called 'fields'. The user can specify what fields will the name consist of. This can be done once the map is added, also from the popup menu that appears when the user long clicks on a map list item.

### Usage instructions

When running the app for the first time, a welcome message will appear, and maps list will be empty.
You can start adding maps by clicking on the + icon at the header of the application.

Then a file browser will opened and you can go and select the .zip file that contains map shape files.
A valid .zip file has to contain one, and only one file of the following types: *.shp, *.shx, and *.dbf. Missing one of these files or finding any duplicate will lead to a non-acceptable selection. Having redundant files is ok, they will simply be ignored.

If you have Android M operating system or later on your phone, then you may see permission dialogs, please allow required permissions to have the app working properly.

More about shape files: [Wikipedia](https://en.wikipedia.org/wiki/Shapefile)  
Where they can be found: [Site #1](https://data.humdata.org/dataset)  

When shape files are validated, a dialog with a list of all available fields is shown. The fields are like a set of information related to the areas provided within these files. You can select the fields that you like to be returned to the mobile data capture application.
