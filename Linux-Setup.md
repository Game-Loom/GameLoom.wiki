## Table of Contents
You can setup the program via
1. Setup Tutorial Video
2. Setup Instruction Guide

## Setup Tutorial Video
[![How to Run GameLoom From a Jar File in Linux](https://github.com/user-attachments/assets/8e5f662a-1fb8-4462-8412-a75a655c2ed8)](https://www.youtube.com/watch?v=tZD4-sFCjF0&t=15s)

## Setup Instruction Guide

### Install Java 22 or later
[Install Java](https://www.java.com/en/download/help/download_options.html#windows)

### Building 
1. Download [GameLoom.zip](https://github.com/Game-Loom/GameLoom/blob/development/GameLoom.zip)
2. Extract the file to your desired location 

### Running
1. In the terminal window, run with the following command, replacing `<insert_path_to_extracted_folder>` with the file path of the location

```bash
java --module-path <insert_path_to_extracted_folder>/GameLoom/lib/linux/javafx-sdk-22.0.2/lib/ --add-modules javafx.controls,javafx.fxml -jar GameLoom.jar
```

2. For example:

```bash
java --module-path /home/chris/Downloads/GameLoom/lib/linux/javafx-sdk-22.0.2/lib/ --add-modules javafx.controls,javafx.fxml -jar GameLoom.jar
```