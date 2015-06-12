This page is to indicate the kinds of calculations/functions required when the battle is in progress.

# Regular battle?
1. Pokemon movement according to player joystick.


2. Player presses button to use a pokemon move


3. Regular movement may or may not be locked. Pokemon will begin animation.


4. If pokemon is finished animation, then the prefab for the move will be created


5. When prefab for move collides with another object, check to see if it is enemy or ally pokemon for damage.




# Switching out
When switching out, pokemon data should be stored (or just switch object instances?)


# Choosing pokemon moves & etc
When creating a pokemon from the menu, saving it should create the instances of the specified pokemon



#Saving Team
Should interface with a database and save in json format