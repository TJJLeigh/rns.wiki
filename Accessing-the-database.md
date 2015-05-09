Once you've created your MySQL database and have added some data to it, it's time to actually use that data in your application. To start you must navigate to where you installed MySQL (for me it's C:\Program Files (x86)\MySQL) and open the folder called "Connector.J 5.1". In that folder there should be a .jar file called "mysql-connector-java-5.1.35-bin.jar". You need to add this .jar file to your project as a library. ([click here for a guide on that](http://stackoverflow.com/questions/2824515/how-to-add-external-library-properly-in-eclipse)) That .jar file is contains what's called the driver for the database, and is how java knows how to get data from the database.

Once you've added the file to your library, the fun part begins. Create a new folder in "com" of your library called something along the lines of "dataaccess". I've called mine "dal" short for data access layer. In this folder you want to create a new class called "BMIDAL". This class is how you will interact with your database.

To start, you need to initialize some variables:

    `Connection databaseConnection;`
    `String connectionHost = "jdbc:mysql://localhost:3306/";`
    `String databaseName = "rns"; //If you named your schema something else, you have to use that name`
    `String userName = "YOUR USERNAME HERE";`
    `String passWord = "YOUR PASSWORD HERE";`