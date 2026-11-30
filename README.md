# Three Card Poker (Two-Player Edition)

A Java 25 and JavaFX 25 desktop implementation of Two-Player Three Card Poker.

<img width="1912" height="1142" alt="three-card-poker" src="https://github.com/user-attachments/assets/a353477d-23f2-41ad-9e54-eee0a76ad29c" />

---

## How to Build and Run the Application

### Prerequisites
* **Java 25+**
* **Apache Maven 3.9+**

### Build and Run Commands

1. **Compile the project:**
   ```bash
   mvn clean compile
   ```
   
2. **Launch the App**
   ```bash
   mvn javafx:run
   ```

## Running Tests
This project uses JUnit Jupiter to verify different parts of the program (mainly game logic regarding hand detection & payout calculations, deck making/shuffling, etc.) To run the automated test, use the following command:
   ```bash
   mvn test
   ```
## Responsibilities of Major Software Components

This project's code is structured into different sections to ensure the separation between game logic, UI, and gameplay states.

### Main Folder (poker)
Despite Main.java being the starting point for the program, it only initializes the primary Stage and loads the Welcome screen. The rest of the screen navigator code is instead in SceneNavigator.java, where screen transitions and the CSS styles are handled.

### Model Folder (poker/model)
The Model folder contains all code pertaining to the game logic. This is where you'll find the object classes for the Cards, Deck, Player, as well as the underlying logic for Three Card Poker.

### Service Folder (poker/service)
The Service Folder contains all code pertaining to the different phases of the game. This is where you'll find the defined game phases, as well as the code for managing the phases of each round.

### Controller Folder (poker/controller)
The Controller Folder contains all code pertaining to the UI buttons and animations. This is where you'll find FXML definitions for buttons & code for animations and other visuals.

## Demo Video
A demo video for Three Card Poker can be found below.
https://github.com/user-attachments/assets/f22a949a-3916-42d0-8bce-53ebf1e8722c
