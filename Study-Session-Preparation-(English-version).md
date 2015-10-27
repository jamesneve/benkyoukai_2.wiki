# Study Session Preparation

**Required installs**

Please install MySQL Server and Typesafe Activator through homebrew

    brew install mysql
    brew install typesafe-activator

You'll also need JDK1.8 (which you can find on the Java website) and Mozilla Firefox (the most recent version is fine). 

**Database Setup**

Once you've installed MySQL, you can enter the server normally with

    mysql -u root -p

Then create the two required databases:

    create database blog_development;
    create database blog_test;

Incidentally, please temporarily unset the root password on your local MySQL if you've already been using it for a while and you have a password. (If you just installed it, you don't need to do anything.)

**Project settings**

Git clone this repository. Enter the directory and type

    activator run

If you open localhost:9000 in your browser, you should see a scary red screen and an error message

    This database requires migrations. [Apply this script now]

To run the migrations, click the [Apply this script now] button. After that, the app should appear normally. 

**Test setup**

If you've followed the above instructions and everything worked, the tests should also be fine. To confirm, enter the Typesafe Activator with

    activator

After that, try running these two commands:

    test-only tests.UnitSpecs
    test-only tests.RequestSpecs

The tests should all be green and yellow. Incidentally, if you just run "activator test", the tests may not complete correctly