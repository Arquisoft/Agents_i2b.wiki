# Setting up MongoDB 

## Download



You can download MongoDB for Windows [here](https://www.mongodb.com/download-center?jmp=nav#community "Mongo DB Download center"). For our project Community Version will suffice.


![alt text](https://media.licdn.com/mpr/mpr/AAEAAQAAAAAAAAggAAAAJDMzNWJmZGUxLWM4YjgtNDg2My05YTU3LTEwZmNjZjQ0YzBkMA.png)


> More links and information about downloading and installing MongoDB may be found on its [documentation](https://docs.mongodb.com/manual/administration/install-community/ "Mongo DB Manual"). 

## Installation

Once downloaded, define a folder in which you'll store your databases (e.g. **C:\MongoDB**) and run the installer (.msi in Windows).

> You may choose whether you install MongoDB Compass or not (a GUI for MongoDB) although in this user guide we’ll be using the command line.


The installer may not define MongoDB commands for the windows prompt, in such case you'll want to move to the folder **C:\Program Files\MongoDB\Server\3.4\bin** and use the .exe files from there.

To start a MongoDB server, do: 
> **C:\Program Files\MongoDB\Server\3.4\bin\mongod.exe** --dbpath **C:\mongodb**


The folder locations being: 

* The installation chosen location
* The database desired location

MongoDB will make a "test" database for you the first time you input data using the shell. The shell application is executed from the **mongo.exe** file. You may review the shell documentation [here](https://docs.mongodb.com/manual/mongo/ "Shell documenation").


## Extras

1. Usually, in projects like this, you'll want to check the data from outside your application in order to get the big picture. We recommend [Robomongo](https://robomongo.org/ "Robomongo site") as an alternative to Compass.
2. To ease your work, you can use this bat file in Windows: 
	> start /d "C:\Program Files\MongoDB\Server\3.4\bin" mongod.exe --dbpath "C:\mongodb"
	
    
*Of course you should replace the first quoted line with your actual MongoDB binaries location, and 	the last one with your path to the database folder.*

