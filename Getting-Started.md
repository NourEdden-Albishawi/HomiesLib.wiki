# Getting Started with HomiesLib

Welcome to HomiesLib! This guide will help you quickly integrate the framework into your Minecraft Spigot plugin project and create your first command.

---

## 1. What is HomiesLib?

HomiesLib is a modular Java framework designed to simplify and accelerate Minecraft Spigot plugin development. It provides robust, platform-agnostic abstractions and powerful code generation tools for common plugin functionalities, including:

*   **Annotation-Driven Command System:** Define commands and subcommands with ease.
*   **Flexible Database Integration:** Support for Redis, MySQL, and SQLite with an ORM-like approach.
*   **Player Abstraction:** A unified `HomiesPlayer` interface across different server versions.
*   **Menu & Inventory Management:** Tools for creating interactive GUIs.
*   **Event Handling, Scheduling, Cooldowns, Parties, Minigames, and more!**

Our goal is to reduce boilerplate code and allow you to focus on your plugin's unique features.

---

## 2. Prerequisites

Before you begin, ensure you have the following set up:

*   **Java Development Kit (JDK) 17 or newer:** HomiesLib is built with modern Java features.
*   **Apache Maven 3.6.3 or newer:** For project management and building.
*   **An Integrated Development Environment (IDE):** IntelliJ IDEA (recommended), Eclipse, or VS Code with Java extensions.
*   **Basic knowledge of Java and Spigot/Paper plugin development.**

---

## 3. Installation: Adding HomiesLib to Your Maven Project

To use HomiesLib, you need to add its modules as dependencies to your plugin's `pom.xml`.

### Step 1: Add the PaperMC Repository

HomiesLib relies on the PaperMC API. Ensure you have the PaperMC repository configured in your `pom.xml`:


### Step 2: Add HomiesLib Dependencies

You'll typically need `homieslib-api` (for core interfaces and annotations) and `homieslib-spigot` (for the Spigot-specific implementations). Both should be `provided` scope, as they will be present on the server at runtime.

### Step 3: Configure the Annotation Processor

HomiesLib uses an annotation processor (`homieslib-processor`) to generate boilerplate code (like command dispatchers). You need to configure your `maven-compiler-plugin` to use it.


---

## 4. Your First HomiesLib Command: The "Hello" Command

Let's create a simple command `/hello` that sends a greeting to the sender.

### Step 1: Create your main plugin class

Your main plugin class should extend `lib.homies.framework.spigot.HomiesLibSpigot`. This class handles the initialization of all HomiesLib services for you.

### Step 2: Create your command class

Create a new package `com.yourplugin.commands` and a class `HelloCommand.java`. Annotate it with `@Command` and define a method with `@SubCommand`.

### Step 3: Update your `plugin.yml`

Ensure your `plugin.yml` points to your main plugin class. You **do not** need to list individual commands here; the `homieslib-processor` and `HomiesLibSpigot` handle that automatically.


### Step 4: Build and Run!

Build your plugin using `mvn clean install` and place the generated JAR in your Spigot/Paper server's `plugins` folder. Start the server, and you should be able to use `/hello` and `/hello <name>`!

---

## 5. Next Steps

*   **Explore the Command System:** Learn more about advanced command features, tab completion, and asynchronous commands in the Command System Deep Dive page.
*   **Database Integration:** Understand how to persist data using Redis, MySQL, or SQLite with the Database Guide.
*   **API Reference:** For detailed information on all classes, interfaces, and methods, refer to the HomiesLib Javadoc.
*   **Join Our Community:** [Link to your Discord server or other community channels].
*   **Contribute:** Check out our Contribution Guidelines if you'd like to help improve HomiesLib!

---

