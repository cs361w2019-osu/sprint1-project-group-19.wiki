# User Story 1

**Card** : As a user, I want to be able to hit the captain's quarters so I can sink my opponent's ships faster


**Conversation** : The ship class will need a captain's quarters location that differs for each ship and results in a MISS when first hit (for destroyers and battleships) and return a SINK after 2 hits (for destroyers and battleships). Minesweepers return a SINK after the first hit


**Confirmation** : This user story is done when hitting the captain's quarters of a ship results in the correct returned action (MISS, then SINK; or SINK on first hit)



# User Story 2

**Card** : As a user, I want to be able to use two sonar pulses to reveal the locations of my opponent's ships so I can hit them without guessing where they are


**Conversation** : Sonar pulses are only available after successfully sinking the first enemy ship, and a total of two are available to each player for the duration of the game. When used, a 3x3 diagonal grid of squares is revealed, centered on the player's selected location. Empty squares are colored grey, and squares containing ships are colored black. The sonar pulse does not reveal the location of the captain's quarters



**Confirmation** : This user story is done when the sonar pulse shows all empty and occupied squares around a selected location, but only after the player has sunk the first enemy ship.