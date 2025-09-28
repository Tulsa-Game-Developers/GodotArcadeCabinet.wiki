# Brainstorming

## Game Loop

- P1 Start
  - Enter main road with NPC cars
    - Drive until next ramp
      - Your path is added as a ghost
      - You get points equal to your precision/speed
      - P3 is able to join
    - Crash into NPC
      - If you have sufficient points
        - You destroy the other car, removing it's path
        - You lose N points
      - Else
        - -Insurance Claim Filed-
        - You wreck, your path since the last exit is trashed
        - Play Again?
    - Crash into player
      - They are knocked back, losing ground
      - points distributed based on who hit who (highest velocity wins? lol)
    - Either player falls too far behind
      - Other player wins!
      - paths from most recent ramp and backwards are stored
      - Play Again?
- ***P2 join***
  - Animate car appearing in some way as a ghost
    - Could be fun ideas here, different ways to spawn in
  - 5 Second countdown to "de-ghosting"
    - Blink to signify car to be taken over
    - P2 Claims control once countdown STARTS
    - P2 becomes tangible once countdown ENDS

## MVP

### UI

- Start Menu
- Death Screen
  - Insurance Claim Filed
- Points

### 3D Art

- Car
- NPC Cars
- Road
- Tulsa Landmarks

### Gameplay

- Car controller
- Camera controller
- Path recording
  - Follow recorded path
- Camera death
- P2 Spawn
- NPC Crash death
- Player Crash knockback
- Spawning ghost cars