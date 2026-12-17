# GAME_PROGRAM – EXERCISE 07
## AI Chasing When AI Sees the Player

### 1. Aim
To implement an AI character in Unreal Engine that detects the player using AI Perception and automatically chases the player when detected.

### 2. Software Requirements
- Unreal Engine 5
- Blueprint Visual Scripting
- AI Controller
- Behavior Tree
- Blackboard
- AI Perception

### 3. Concepts Used
- **AI Controller:** Controls the AI character.
- **AI Perception:** Detects the player using the Sight system.
- **Blackboard:** Stores the detected player's information.
- **Behavior Tree:** Controls the AI's decision-making and chasing behavior.
- **Move To:** Moves the AI towards the player's location.

### 4. Procedure

1. Create an AI Character Blueprint named `AICharacter_Chase`.
2. Create an AI Controller named `MyAIController`.
3. Add an AI Perception component and configure its Sight settings.
4. Create a Blackboard and add the required target actor key.
5. Create a Behavior Tree and configure the chasing sequence.
6. Use the `On Target Perception Updated` event to detect the player.
7. Update the Blackboard when the player is detected.
8. Use the Move To task to make the AI chase the player.
9. Add a Nav Mesh Bounds Volume to enable navigation.
10. Run the game and test the AI behavior.

### 5. Blueprint Implementation

**AI Character Chase**

![AI Character Chase](https://github.com/user-attachments/assets/cd509df0-de72-4357-8723-1879271674a7)

**AI Controller Event Graph**

![AI Controller](https://github.com/user-attachments/assets/d1c026ab-c3e0-4cc2-9cca-d97b1c7c9b38)

**Behavior Tree**

![Behavior Tree](https://github.com/user-attachments/assets/f91d85fe-9b51-4b47-83ba-6d47a9e1b7b4)

### 6. Expected Output

- AI detects the player when they enter its sight range.
- AI automatically starts chasing the player.
- AI follows the player's changing location.
- AI stops chasing when the player is no longer detected, if the target is cleared.

### 7. Result

Thus, the AI chasing mechanism was successfully implemented in Unreal Engine using AI Perception, AI Controller, Blackboard, and Behavior Tree.
