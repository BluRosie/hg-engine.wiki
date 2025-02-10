# Battle Engine Modernization Documentation
Hey there! I'm Aero, and today I will be your guide to the fasinating yet complicated battle engine. The Generation 5+ battle engine is an event-based system, while the Generation 4 battle engine is a state machine. Obviously this means much needs to be updated in order to imitate the modern behaviours. In this wiki page I'll try and explain my rationale of different changes, so that if you want to help contribute, it would be easier to understand the logic behind some of the changes. Together, we will embark on a grand expedition to discover our hidden treasure -  understanding the obscure logic and edge cases of the battle engine. Without further ado, let's dive right in!

## Order of Move Success Checks

### State Machine
This is a greatly simplified diagram showing what happens before a move is executed.

```mermaid
graph TD
    ServerBeforeAct --> ov12_02249460 --> BattleController_BeforeMove --> BattlerController_TryMove
```


#### `ServerBeforeAct`
Handles resetting Fury Cutter counter, Focus Punch, random speed rolls.

After modernising, handles
1. Resetting Defiant flag
2. Resetting Fury Cutter
3. Random speed rolls, Quick Claw, Custap Berry and O-Power
4. Escaping
5. Switching
6. Rotating
7. Using items
8. Mega Evolution/Ultra Burst
9. Dynamxing
10. Terastallizing
11. Focus Punch, Beak Blast, Shell Trap
12. Rage

#### `BattleController_BeforeMove` and `BattlerController_TryMove`
These 2 functions handle checks to see if a move fails and how it fails. In Generation 4, all checks run for each defender in `BattleController_BeforeMove`, then the move is used, then more checks happen in `BattlerController_TryMove`, before damage and effects happen, and finally it loops back for the next defender. However, in Generation 5+, each check checks all defenders before moving onto the next check. All checks are moved to `BattleController_BeforeMove`, and `BattlerController_TryMove` is now only used to determine whether to execute the move against the defender and assign the correct values to the vanilla members of the struct.
