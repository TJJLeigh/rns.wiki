Once you've created your MySQL database and have added some data to it, it's time to actually use that data in your application. To start you must navigate to where you installed MySQL (for me it's C:\Program Files (x86)\MySQL) and open the folder called "Connector.J 5.1". In that folder there should be a .jar file called "mysql-connector-java-5.1.35-bin.jar". You need to add this .jar file to your project as a library. ([click here for a guide on that](http://stackoverflow.com/questions/2824515/how-to-add-external-library-properly-in-eclipse)) That .jar file is contains what's called the driver for the database, and is how java knows how to get data from the database.

Once you've added the file to your library, the fun part begins. Create a new folder in "com" of your library called something along the lines of "dataaccess". I've called mine "dal" short for data access layer. In this folder you want to create a new class called "BMIDAL". This class is how you will interact with your database.

To start, you need to initialize some variables:
```java
import java.sql.*;

class BMIDAL{
    Connection databaseConnection;
    String connectionHost = "jdbc:mysql://localhost:3306/";
    String databaseName = "rns"; //If you named your schema something else, you have to use that name
    String userName = "YOUR USERNAME HERE";
    String passWord = "YOUR PASSWORD HERE";
}
```

This is pretty simple, the first line creates an empty connection, this is what's used to connect to the database. The next strings are all data that is going to be fed to the connection in order for it to find and access the database.

Next, we create a function to connect to the database.
```java
public void connect(){
    try{
        Class.forName("com.mysql.jdbc.driver");
        databaseConnection = DriverManager.getConnection(connectionHost+databaseName, userName, passWord);
        Statement st = databaseConnection.createStatement();
        ResultSet r = st.executeQuery("SELECT * FROM bmi"); 
        //You have to replace "bmi" with whatever you named your table
        while(r.next()){
            System.out.println(r.getString("name")); // "name" has to be whatever you made your name column
        }
    } catch (Exception e){
        e.printStackTrace();
    }
}
```

In our connect() function, we start by telling java which driver to use to connect to the database; in this case it's "com.mysql.jdbc.driver". Next we establish the database connection by telling the drive manager to connect to the database at localhost (your computer). The next lines send a query to the database and print the results from the "name" column. This isn't exactly what we want, but you can probably figure out how to turn all these strings into Person objects. If you want to see how I did it, you can see my code [here](https://github.com/TJJLeigh/rns/blob/master/src/com/rns/dal/BMIDAL.java) or you can have a look at what Brian made [here](https://github.com/r6brian/rns/blob/master/src/com/rns/dataaccess/BMIDAL.java).

Resources I used to make this: 
[http://mrbool.com/how-to-connect-with-mysql-database-using-java/25440](http://mrbool.com/how-to-connect-with-mysql-database-using-java/25440)

