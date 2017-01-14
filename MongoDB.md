# Installation

## Windows

* [Download the production released installation](www.mongodb.org/downloads). 
* Run the downloaded Installation file (.msi)

Note:
  These instructions assume that you have installed MongoDB to ```C:\Program Files\MongoDB\Server\3.x\```.

* To run the server 
```"C:\Program Files\MongoDB\Server\3.x\bin\mongod.exe" ```

This starts the main MongoDB database process. The waiting for connections message in the console output indicates that the mongod.exe process is running successfully.

* To stop MongoDB, press Control+C in the terminal where the mongod instance is running.

### Troubleshooting
If the server failed to start saying ```"api-ms-win-crt-runtime-l1-1-0.dll is missing"``` you might need to install/update  Visual C++ Redistributable to a latest version [(Referance)](http://stackoverflow.com/questions/33265663/api-ms-win-crt-runtime-l1-1-0-dll-is-missing-when-opening-microsoft-office-file). 



### Referance
[Mongodb documentation](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-windows/)
