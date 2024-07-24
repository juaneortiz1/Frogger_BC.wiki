## Frogger Battle Royale

### Author
Juan Esteban Ortiz Pastrana

![_09b739ae-ca38-4e99-8ec7-befc09ef1daa](https://github.com/juaneortiz1/Frogger_BC/assets/97971732/e5573db3-dfa3-4c92-b551-447b6e143f9f)

### Summary
Frogger Battle Royale is an adaptation of the classic game Frogger with the unique feature of being multiplayer. Up to 10 frogs can play simultaneously, and the goal is to cross the road and river as many times as possible. The player who crosses the most times wins. Frogs cannot occupy the same space as another frog.

### Description
#### Background
![image](https://github.com/juaneortiz1/Frogger_BC/assets/97971732/701ec9e0-2e3c-4553-99cc-eee460dae1c1)

The original Frogger game was developed in 1981 by Konami. In the game, players control a frog that must cross a road and a river to reach its home. The challenge lies in avoiding obstacles and coordinating movements to reach the destination.

#### Class Diagram

![image](https://github.com/juaneortiz1/Frogger_BC/assets/97971732/f6e436f4-4f48-4395-9e12-551ac49f5a6b)

#### Deployment Diagram

![image](https://github.com/user-attachments/assets/af899a8a-cf99-471d-9a1b-07ca0195bcbc)

#### Component Diagram

![image](https://github.com/user-attachments/assets/3d2ebd8d-4f53-4adc-8319-2cd9798b43a6)

#### Arquitecture

![image](https://github.com/user-attachments/assets/05897601-ba21-4901-bda6-95897afd6e6e)


#### Problem Solved

This project aims to modernize the classic Frogger game by introducing a multiplayer mode that allows multiple players to compete in real-time. This approach not only revitalizes interest in the game but also provides a platform for more dynamic interaction and competition.

![_c16ba5a3-cb46-4003-8162-fb25df567116](https://github.com/juaneortiz1/Frogger_BC/assets/97971732/6b34c70a-9cd9-482d-b52b-78e1a51d92b8)

#### Technologies Used
- **Maven**: Project management and dependency management.
- **Java**: Handling the project's logic.
- **AWS**: Deployment of the application.
- **Azure**: Deployment of the application.
- **REACT**: Development of the graphical interface.
- **MongoDB**: No Sql Data Bases.
- **Model-View-Controller (MVC)**: Organizing code in a modular and maintainable manner.


### User Stories

# User Stories

## Move Frog

**Description:**
As a Player,  
I want to be able to move my frog  
To navigate across the game area.

**Acceptance Criteria:**
- The player should be able to move their frog using keyboard controls.
- The frog should move in response to user inputs (e.g., arrow keys).

## Die from Collision

**Description:**
As a Player,  
I want my frog to die if it collides with a car  
To reflect the game’s rules and consequences.

**Acceptance Criteria:**
- The frog should be reset to the starting position if it collides with a car.
- The score should decrease by 1 when the frog dies.
- The game should indicate that the frog has died and is being reset.

## Decrease Global Score

**Description:**
As a Player,  
I want the global score to decrease when I die  
To track player progress and challenge.

**Acceptance Criteria:**
- The score should decrease by 1 each time a frog dies.
- The updated score should be reflected in the game interface.

## Register User

**Description:**
As a User,  
I want to be able to register for an account  
To access the game and save my progress.

**Acceptance Criteria:**
- The system should allow users to create a new account with a username and password.
- The registration process should validate input and handle errors.

## Log In

**Description:**
As a User,  
I want to be able to log in to my account  
To start playing the game and track my scores.

**Acceptance Criteria:**
- The system should allow users to log in with their username and password.
- Successful login should redirect the user to the game or main menu.

## Step on Lily Pad and Get Points

**Description:**
As a Player,  
I want to gain points when my frog steps on a lily pad  
To reward successful gameplay and progress.

**Acceptance Criteria:**
- The frog should receive a score increase of 100 points when it steps on a lily pad.
- The score should be updated and displayed in real-time.

## Join Ongoing Game

**Description:**
As a Player,  
I want to be able to join an ongoing game  
To play with friends or other players.

**Acceptance Criteria:**
- The system should allow players to join ongoing games with up to 10 players.
- New players should start with a default score of 5000.
- The interface should indicate the player’s status in the game.

## Host a Game

**Description:**
As a Player,  
I want to be able to host a new game  
To invite others and set up game parameters.

**Acceptance Criteria:**
- The system should allow a player to create and host a new game.
- The host should be able to invite other players to join the game.
- The interface should indicate who the host is.

## Configure Game Parameters (Difficulty)

**Description:**
As a Host,  
I want to configure game parameters such as difficulty  
To adjust the game experience for all players.

**Acceptance Criteria:**
- The host should be able to select the game difficulty level (easy, medium, hard).
- Difficulty settings should impact game elements such as obstacle speed.
- The selected difficulty should be visible in the game settings.

## Start and End Game

**Description:**
As a Host,  
I want to be able to start and end the game  
To manage the game session and determine the winner.

**Acceptance Criteria:**
- The host should have the ability to start the game when all players are ready.
- The host should be able to end the game at any time.
- After the game ends, a summary with final scores and the winner should be displayed.


### Evaluation Criteria
- **Originality**: The game introduces an innovative multiplayer mode for a classic game.
- **Completeness**: Documentation and user stories provide a clear understanding of the project.
- **Clarity and Spelling**: Writing is clear and free of spelling errors.
- **Quality of User Stories**: Stories meet INVEST principles.
- **Performance in Final Presentation**: Soft skills demonstrated during the presentation.




