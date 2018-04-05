#  1: Testing Dash Left from Idle
Use Case:
As a game player I will hit the blue start button at the center of the Main Menu Screen to begin the game. When I start the game, I will see a knight character with a sword, black armor, and red hair as well as another knight character with the same appearance to the left of this character. The knight on the right that starts out facing me is the character I possess. This current stance my character is in is called Idle. If I double tap the left arrow keys while in Idle, I will perform a quick dash in the respective direction. If your character is on the ground and you aren’t pressing any keys, your character should reset to the Idle stance. Then you should be able to perform the aforementioned instructions to Dash again if you failed the first time.

Target:
The target is to test the ability for the player’s knight character to dash given the proper arrow key inputs when the player’s knight character is currently in an Idle stance.

Testing Procedure:
On the main menu screen, use the mouse to click on the blue start button at the center of the Main Menu Screen. This will start the game, where you will see two knight characters with a sword, black armor, and red hair. You will control the character on the right who’s facing you. The current stance your character is in is called Idle. While your character is in this stance, double tap the left arrow keys in quick succession.

Expected Outcome:
The character’s animation should change to a dashing animation where he holds his sword behind him and he should do a quick dash to the left. This dash should trigger a dust particle effect where the character began the dash, and the dash distance should cover about half the screen. 

#  2: Testing Combo Attack
Use Case:
As a game player I will hit the blue start button at the center of the Main Menu Screen to begin the game. When I start the game, I will see a knight character with a sword, black armor, and red hair as well as another knight character with the same appearance to the left of this character. The knight on the right that starts out facing me is the character I possess. This current stance my character is in is called Idle. If i hold down the left arrow key, my character will transition to the Walk state as well as to a walking animation and move to the left. I will release my finger from left when my character is right in front of the enemy character on the left. Then, I will quickly press Z 5 times in under 4 seconds to perform a 5 hit combo attack on the other player.

#  3: Testing Death
Use Case:
As a game player I will hit the blue start button at the center of the Main Menu Screen to begin the game. When I start the game, I will see a knight character with a sword, black armor, and red hair as well as another knight character with the same appearance to the left of this character. The knight on the right that starts out facing me is the character I possess.This current stance my character is in is called Idle. If i hold down the left arrow key, my character will transition to the Walk state as well as to a walking animation and move to the left. I will release my finger from left when my character is right in front of the enemy character on the left. Then, I will keep pressing Z to  attack my enemy which will reduce his health. The amount of HP the enemy has left is displayed by the red bar labeled Enemy HP. When all of the red is gone from the Enemy HP bar, that indicates the enemy has no HP remaining. At this point, the enemy will change to a Death animation. After the death animation plays, the enemy enemy will disappear.

#  4: Testing Platforms

Use Case:
As a game player I will hit the blue start button at the center of the Main Menu Screen to begin the game. When I start the game, I will see a knight character with a sword, black armor, and red hair as well as another knight character with the same appearance to the left of this character. The knight on the right that starts out facing me is the character I possess. This current stance my character is in is called Idle.If i tap the up arrow key, the character should move upwards and enter a jumping animation. If i press up while my character is beneath a platform and my jump propels my entire character to be at a higher elevation than the platform, then my platform will allow my character to pass through on the way up. However, on the way down, my platform will block the character from falling through it and keep the character on the platform. 

Target: 
The target is to test the doubled sided collision of the platform directly above the spawn location of the player. The platform should allow players to pass through it during an upwards jump, while also allowing players to land on their way down.

Testing Procedure: 
As a game player I will hit the blue start button at the center of the Main Menu Screen to begin the game. When I start the game, I will see a knight character with a sword, black armor, and red hair as well as another knight character with the same appearance to the left of this character. The knight on the right that starts out facing me is the character I possess. This current stance my character is in is called Idle. Press the up key.

Expected Outcome: 
The character should change its animation to a jumping animation and begin moving upwards. It should go through the platform on its way up. After the jump has hit its apex and the character begins falling again, the platform should block the characters fall and the character should land on the platform. 
