# The maze of waze

In this project, we have robots and fruits on a graph, just like road map - the graph is the map, and the robots are the cars. Our objective is to collect as many fruits as possible in a limited time, and score enough to unlock higher levels. 

## gameClient

In this package, we have AutomaticMove and ManualMove class, Fruit_Client and Robot_Client classes, GameServer_Client, MyGameGUI, Ex4Client, and KML_Logger.

### Robot_Client

This class represents a Robot on a graph. It has an id, a position on the graph, value, speed, and a fruit target. It also has a source node and a destination node. It is a simple class with getters and setters, and init from Json option.

### Fruit_Client

This class represent a fruit, which has a location, a value, a type and the edge it is on. If the fruit type is -1, it will be a banana, and if it is 1, it will be an apple. This is a simple class and has getters and setters, and init from Json. 

### GameServer_Client

This class represent the same Game Server information that give us the server.
In this class we are simply parsing information from the server in Json format and build a Robot object
This class have the same variables and methods such as:
Constructors, Getters, Setters, init from Json, toString.

### KML_Logger

The purpose of this class is to make a KML file of a running game. It will run alongside with the game, and save the robots and fruits' coordinates every second. The method to create the file will be called when the constructor is used. 

The public function getKMLFile will return the content of the KML file.

### MyGameGUI

This class draws the graph, robots and fruits, and allow us to see the robots' movements.

First, the user will enter his ID, and choose the level he wants. Then, decide if you want to manually move the robots or not. If the you chose manual, you will have to click first on the robot you want to move, and then click on the node you want it to move to.

It diplays: current level, time left to the end, score, number of moves, ranking, best score, and how many games you played. 

There is an empty constructor, and one that gets Dgraph, list of robots, a list of fruits, an ID and the level. 
This class has getters and setters, and a draw function. For the drawings, we use the StdDraw library, so the running time is slower than graphics.

### Ex4_Client

In the main function, we create a thread. In the run method, we create the game, login to the data base, and then call the GameGUI and the KML_Logger. 

### AutomaticMove

This class has a constructor and a public function "nextNodeAuto", which returns the next node which robot needs to go to.


### ManualMove

This class receives from the GameGUI the selected robot and the selected node, creates the shortest path from the robot's
location to the selected node, and the function "nextNodeManual" returns the next node the robot needs to go in order to get to its destination.

## Data 

This package contains the kml files, the maps used for the graph, and a table with the best scores we got.

## algorithms, dataStructure, utils

To learn more about these packages: https://github.com/MikePeri/Graph/wiki


