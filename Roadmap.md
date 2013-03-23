# Turns

## User interaction

### Select a unit
1. move it to a destination sector within range.
2. instruct it to begin an operation on next turn (e.g. set to intercept enemy ships, or colonise)

### Select a planet
1. instruct it to build a structure (currentTurn + HoweverManyTurnsItTakes)
2. instruct it to build a new ship (if applicable)
3. change power 
4. instruct it to sell structure

## AI interaction

1. AI decides where to move units
2. AI decides what structures to build / sell 

## Turn Manager (decides whether there are any conflicts)

1. Units are moved around the map first
2. If units of different sides within the same sector, then signal a confrontation
3. Build queue of each planet advances by 1