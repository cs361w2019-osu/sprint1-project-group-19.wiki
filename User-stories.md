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

Check what is at that coordinate on the opponent's board and return a MISS, HIT, SUNK, or SURRENDER

This necessitates checking of individual ship data to see if all points on a ship have been hit, or if all ships have been sunk

## Confirmation

This user story is done when correct attack statuses are returned after the player attacks a coordinate

Acceptance tests can be done using a test method that runs various attack coordinates on a board with preset ships



# User Story 3

## Card 

As a player, I want to know which coordinates my opponent attacks so that I know whether my ship was hit

## Conversation 

Check if input is a valid coordinate; if invalid, return INVALID

Check what is at that coordinate on the player's board and return a MISS, HIT, SUNK, or SURRENDER

This necessitates checking of individual ship data to see if all points on a ship have been hit, or if all ships have been sunk

## Confirmation

This user story is done when correct attack statuses are returned after the opponent attacks a coordinate

Acceptance tests can be done using a test method that runs various attack coordinates on a board with preset ships


# User Story 4

## Card

As a player, I want to know if I have won or lost the game so that the game can end

## Conversation

Check for SURRENDER attack status from player or opponent

## Confirmation

This user story is done when a SURRENDER condition successfully ends the game and declares the correct winner

Acceptance tests can be done by generating a SURRENDER attack status and seeing if the game ends correctly


