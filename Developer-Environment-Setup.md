### Install Java 22 or later
[Install Java](https://www.java.com/en/download/help/mac_install.html)

### Install JavaFX 22 or Later
[Install JavaFx](https://www.oracle.com/java/technologies/install-javafx-sdk.html)

### Building 
1. Download [GameLoom.zip](https://github.com/Game-Loom/GameLoom/blob/development/GameLoom.zip)
2. Extract the file to your desired location 

### Running
1. In the terminal window, run with the following command, replacing `<insert_path_to_extracted_folder>` with the file path of the location

```bash
java --module-path <insert_path_to_extracted_folder>/GameLoom/lib/mac/javafx-sdk-22.0.2/lib/ --add-modules javafx.controls,javafx.fxml -jar GameLoom.jar
```

2. For example:

```bash
java --module-path /home/chris/Downloads/GameLoom/lib/mac/javafx-sdk-22.0.2/lib/ --add-modules javafx.controls,javafx.fxml -jar GameLoom.jar
```
