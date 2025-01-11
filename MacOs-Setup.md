Table of Contents
You can setup the program via
1. Instruction Guide

##Instruction Guide

### Install Java 22 or later
[Install Java](https://www.java.com/en/download/help/mac_install.html)

### Building 
1. Download [GameLoom.zip](https://rawcdn.githack.com/Game-Loom/GameLoom/e2a7036f83844198a9da7e7d9b955df38eb0d61e/GameLoom.zip)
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
