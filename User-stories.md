# User Story 1

## Card
 
As a player, I want to be able to choose where to place ships on my board so that I can plan a strategy


## Conversation

To place ship: 

Clarify this format with an example when prompting user input

Check, probably in this order:
* if each input is a valid coordinate
* if ship is hanging off the edge
* if the new ship placement overlaps with the placement of another ship

If input is invalid, prompt user to re-enter an input


## Confirmation

This user story is done when the placeShip method in Board.java successfully detects invalid ship placement and places ships in valid locations on the board

Acceptance tests can be done using BoardTest.java



# User Story 2

## Card

As a player, I want to decide which coordinates to attack so that I can hit the opponent's ships

## Conversation

Check if input is a valid coordinate; if invalid, return INVALID

Check what is at that coordinate on the opponent's board and return a HIT or MISS


## Confirmation

This user story is done when the correct attack is returned after the player or opponent attacks a coordinate

Acceptance tests can be done using a test method that runs various attack coordinates on a board with preset ships



# User Story 3

## Card 

As a player, I want to know if my ships have been sunk or if I surrender so that the game can progress

## Conversation 

This section of code is called when a player attacks a coordinate and results in a HIT

This necessitates checking of individual ship data to see if all points on a ship have been hit (to generate SUNK), or if all ships have been sunk (to generate SURRENDER)

## Confirmation

This user story is done when correct attack statuses are returned after player or opponent attacks a coordinate

Acceptance tests can be done using a test method that runs various attack coordinates on a board with preset ships and hit/miss data


# User Story 4

## Card

As a player, I want to know if I have won or lost the game so that the game can end

## Conversation

Check for SURRENDER attack status from player or opponent

## Confirmation

This user story is done when a SURRENDER condition successfully ends the game and declares the correct winner

Acceptance tests can be done by generating a SURRENDER attack status and seeing if the game ends correctly


