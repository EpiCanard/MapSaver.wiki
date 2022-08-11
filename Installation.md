## Requirements

To install MapSaver you will need two things :
- A mysql/mariadb database
- The plugin [ScalaLoader](https://www.spigotmc.org/resources/scalaloader.59568/).


## Steps
1. Download [ScalaLoader](https://www.spigotmc.org/resources/scalaloader.59568/)
2. Drag and drop _ScalaLoader-x.y.z-SNAPSHOT.jar_ in your _plugins_ folder
3. Create the folder _plugins/ScalaLoader_ and _plugins/ScalaLoader/scalaplugins_
4. Drag and drop last version of _MapSaver-x.y.z.jar_ from [releases page](https://github.com/EpiCanard/MapSaver/releases) in the folder _plugins/ScalaLoader/scalaplugins_
5. Start your server
6. It will throw errors, it's normal, you must configure database credentials
7. Update config _plugins/ScalaLoader/scalaplugins/MapSaver/config.yml_ with the credentials of your database
8. Restart your server