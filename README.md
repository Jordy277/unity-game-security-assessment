# unity-game-security-assessment
Documenting security exercises and experiments using my unity game as the test dummy

## Phase 1 - Memory Scanning

### Overview and Objective 
This phase uses Cheat Engine to locate and modify an in-game value in a single-player Unity game I helped develop. The aim is to understand how easily runtime state can be read and changed by a player, and what that means for game integrity.

### Scope and Authorisation 
- **In scope:** the offline, single-player Windows build of the game, run on my own machine.
- **Out of scope:** online services, other players' machines, and any software I don't own or have permission to test.
- **Authorisation:** This was a team project I worked on during semesters 1 and 2 over the 2025 period. I was the lead 3D artist and assisted in writing scripts and testing. 
### Envionment
- **OS:** Windows 10
- **Unity version / scripting backend:** Unity 6 / Mono
- **Cheat Engine version:** 7.7
- **Build type:** Standalone Windows build

### Method
The target was the *sand* resource, a limited resource the player consumes by holding a button. Its starting value was unknown, so the process was:

1. **Initial scan:** attached Cheat Engine to the running game and ran an *Unknown initial value* scan.
2. **Narrowing:** consumed some sand in-game, then ran a *Decreased value* scan. Repeated this cycle until the list of candidate addresses was small.
3. **Identifying the address:** identified an address that's value changed in step with the in-game resource each time. The value was stored as a 2-byte integer.
4. **Modifying the value:** changed the value to a higher number and confirmed that the in-game resource increased immediately.
5. **Labelling:** saved the address to the address list as *Sand Amount*. 

<img width="803" height="747" alt="Cheat Engine screenshot of address" src="https://github.com/user-attachments/assets/8f931697-2561-4fd0-a1c5-eb8fc3dad127" />

*Figure 1: The located address within Cheat Engine.*

<img width="199" height="206" alt="Sand resource " src="https://github.com/user-attachments/assets/063698d0-d473-4f5c-bb69-95ff1f708ad5" />

*Figure 2: The in-game resource that was targeted and changed.*

### Result 
The sand value was stored in plain, unprotected memory and the game accepted the modified value without any validation.

### Impact
- **Impact:** a player can give themselves unlimited use of a resource designed to be limited, which removes the intended challenge. In an offline single-player game the consequence is limited. In a game with leaderboards, multiplayer or purchases, the same weakness would be serious.

### Lessons Learned
- Any value held on the player's machine can be read and modified by the player.

### Ethics Note and Disclaimer
This assessment was carried out offline, on my own machine, against a single-player student project that I had significant involvement in. No other systems, players or data were affected. These techniques should only be used on software you own or have explicit permission to test. 
