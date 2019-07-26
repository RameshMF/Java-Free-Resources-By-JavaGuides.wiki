In this tutorial, we will learn how to create our first JavaFX application.

Before getting started let's understand what is JavaFX and what can we build with JavaFx
# What Is JavaFX?
JavaFX is a java library for designing, creating, testing and deploying cross-platform GUI applications. It is intended to replace Swing as the standard GUI library for Java.

# Creating Hello World JavaFX application

Let's start step by step creating our first hello world JavaFX application. 

## The JavaFX Application Class

The JavaFX library provides javafx.application.Application class from which JavaFX applications extend. The entry point for JavaFX applications is the Application class. 

Open an IDE of your choice, or a Text editor and create a new file HelloWorld.java with the following class -

```java
package com.javaguides.javafx.helloworld;

import javafx.application.Application;
 
public class HelloWorld extends Application {
}
```
Note that in above example HelloWorld extends javafx.application.Application class.

## Implementing start() method
All subclasses of the javafx.application.Application class must implement the abstract start() method of the Application class (or be an abstract subclass of Application itself).

The start() method is called when the JavaFX application is started. Here is the example from above, but with the start() method implemented:

```java
package com.javaguides.javafx.helloworld;

import javafx.application.Application;
import javafx.stage.Stage;
 
public class HelloWorld extends Application {
	
    @Override
    public void start(Stage primaryStage) {
        primaryStage.setTitle("Hello World!");
        primaryStage.show();
    }
}

```
The start() method takes a single parameter of the type Stage. The stage is where all the visual parts of the JavaFX application are displayed. The Stage object is created for you by the JavaFX runtime.

The example above sets a title on the stage object and then calls show() on it. That will make the JavaFX application visible in a window with the title visible in the top bar of the window.

## Adding a main() Method
You can actually launch a JavaFX application without a main() method. But, if you want to pass command line parameters to the application you need to add a main() method. In general, I prefer to add a main() method because it makes it more explicit which code launches the application.

Here is the example from above with a main() method added:
```java
package com.javaguides.javafx.helloworld;

import javafx.application.Application;
import javafx.stage.Stage;
 
public class HelloWorld extends Application {
	
    public static void main(String[] args) {
        launch(args);
    }
    
    @Override
    public void start(Stage primaryStage) {
        primaryStage.setTitle("Hello World!");
        primaryStage.show();
    }
}
```
From above program, the main() method calls the static launch() method with the command line parameters. The launch() method is a static method located in the Application class. This method launches the JavaFX runtime and your JavaFX application.

## Adding a Scene to Stage
The previous JavaFX examples only open a window, but nothing is displayed inside this window. To display something inside the JavaFX application window you must add a Scene to the Stage object. This is done inside the start() method.

All components to be displayed inside a JavaFX application must be located inside a scene. The names for "stage" and "scene" are inspired by a theater. A stage can display multiple scenes, just like in a theater play. Similarly, a computer game could have a menu scene, a game scene, a game over scene, a high score scene etc.

Here is an example of how to add a Scene object to the Stage along with a simple Label:

```java
package com.javaguides.javafx.helloworld;

import javafx.application.Application;
import javafx.scene.Scene;
import javafx.scene.control.Label;
import javafx.stage.Stage;

public class HelloWorld extends Application {

    public static void main(String[] args) {
        launch(args);
    }

    @Override
    public void start(Stage primaryStage) {
        primaryStage.setTitle("My First JavaFX App");

        Label label = new Label("Hello World, JavaFX !");
        label.setAlignment(Pos.CENTER);
        Scene scene = new Scene(label, 400, 200);
        primaryStage.setScene(scene);

        primaryStage.show();
    }
}
```
The output of above program:

diagram here

# Lifecycle of a JavaFX application

The entry point for JavaFX applications is the Application class. JavaFX runtime does the following, in order, whenever an application is launched: 
1. Constructs an instance of the specified Application class
1. Calls the init method
1. Calls the start method
1. Waits for the application to finish, which happens when either of the following occurs: 
* the application calls Platform.exit
* the last window has been closed and the implicitExitattribute on Platform is true

1. Calls the stop method

Note that the start method is abstract and must be overridden. The init and stop methods have concrete implementations that do nothing.

Calling Platform.exit is the preferred way to explicitly terminate a JavaFX Application. Directly calling System.exit is an acceptable alternative, but doesn't allow the Application stop method to run. 

Here is the Complete HelloWorld example with all the Lifecycle methods -
```java
package com.javaguides.javafx.helloworld;


import javafx.application.Application;
import javafx.geometry.Pos;
import javafx.scene.Scene;
import javafx.scene.control.Label;
import javafx.stage.Stage;

public class HelloWorldApp extends Application {

    /**
     * The application initialization method.
     */
    @Override
    public void init() throws Exception {
        super.init();
        System.out.println("Inside init() method! Perform necessary initializations here.");
    }

    /**
     * The main entry point for all JavaFX applications.
     * The start method is called after the init method has returned,and 
     * after the system is ready for the application to begin running. 
     */
    @Override
    public void start(Stage primaryStage) throws Exception {
        primaryStage.setTitle("My First JavaFX App");

        Label label = new Label("Hello World, JavaFX !");
        label.setAlignment(Pos.CENTER);
        Scene scene = new Scene(label, 400, 200);
        primaryStage.setScene(scene);

        primaryStage.show();
    }

    /**
     * The main entry point for all JavaFX applications.
     * The start method is called after the init method has returned,
     * and after the system is ready for the application to begin running. 
     */
    @Override
    public void stop() throws Exception {
        super.stop();
        System.out.println("Inside stop() method! Destroy resources. Perform Cleanup.");
    }

    /**
     * main method to lunch the application with parameters
     * @param args
     */
    public static void main(String[] args) {
        launch(args);
    }
}
```
The output of the above JavaFX application:

