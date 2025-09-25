App development, as we know, isn't two-dimensional. There are many things that go into app development behind the scenes that the average Android app user doesn't realize. These are things such as app designs like user interfaces, databases used for the app, fragments, content providers, broadcast receivers, etc... The Android Jetpack guide shows us how app development architecture can be used in order to improve app development and app stability, as well as the overall user experience of our apps by providing us with a foundation of how to properly design them in the back-end. (Guide to app architecture, n.d.). The who in this case would refer to the app developers, the what would refer to the actual tools that app developers are using to create the apps, the when would refer to the time period in the apps development when it is just starting, the where would refer to mobile app environments such as Android, the how would refer to would refer to back-end components in our program, and finally, the why would be to minimize the amount of errors that are made in the app development process. These concepts are very important to the app development process because they help us in order to make sure that our app is keeping up with the proper visual standards. Making sure that our apps are looking clean and easy to use for the user will ultimately drive up the user experience a ton and make our apps more appealing to the user, in turn, giving our users more of a chance to continue using the app, leading to its further success.

Databases also play a huge role in app development and app design. It is important that we choose the correct database for our app, depending on the app's needs. Choosing a database like SQL will reap the benefits of taking care of complex queries and it will overall be more consistent, whereas choosing a database such as NoSQL will offer more scability and less latency, this will allow for faster-changing data to be read quicker. (Solanki, 2022). Understanding which databases to use for our apps is crucial in order to make sure that we are storing the data for the app safely and carefully. It is also important because choosing the right database for our app will make our app more usable for the user. Forensics also relates to databases in the sense that databases keep track of users information as user activity logs. These are kept secure in the database so if any sort of legal team needs any user information from the database for whatever reason, they can access it. (Database Forensics, n.d.)

Wiki Instructional Guide:

Before going ahead and creating a database, it is importnat that we take a moment beforehand and sketch out the database on paper before as a wireframe. Creating a wireframe for our database is important so that we can map out our database before creating it, in order to see if it makes sense before actually creating it. Wireframing is also important becuase it can save us a ton of time, since we will already know what we want our database to look like when we start to create it.&nbsp;

1. SQLite

SQLite is a local SQL database that will be used fo structured data.

2. Define schema and contract class

Create a contract class that will store tables and column names so that your schema can be centralized.

3. Create the database

Use SQLiteOpenHelper in order to create the database, then use the onCreate() command to call db.execSQL(SQL_CREATE_ENTRIES) and onUpgrade. Call getWriteableDatabase() and getReadableDatabase().

4. Customization

This is where you insert rows, columns, etc. This is important because you want to customize it the database to how you want it so that it makes sense for you, since you will be the one working in it.

5. Closing Database

Once you are done with your database and you wish to close it, use the command db.close();.

References:

Android Developers. (n.d.). Guide to app architecture. Android Developers. https://developer.android.com/topic/architecture

Android Developers. (n.d.). Save data using SQLite. Android Developers. https://developer.android.com/training/data-storage/sqlite#kotlin

ScienceDirect. (n.d.). Database Forensics. ScienceDirect. https://www.sciencedirect.com/topics/computer-science/database-forensics

Solanki, J. (2022, May 19). How to Choose the Right Mobile App Database for Your Application. Simform. https://www.simform.com/blog/mobile-app-developers-database-selection/