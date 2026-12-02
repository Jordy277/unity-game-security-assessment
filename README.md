# unity-game-security-assessment
Documenting security exercises and experiments using my unity game as the test dummy

# Overview and Objective 

# Scope and Authorisation 

# Envionment

# Method

## Phase 1 - Memory Scanning
Cheat Engine was used to scan for the 'sand value' resource in the game. This is a limited resource that the player consumes by holding a button. The initial value of the resource was unknown so the method 'scan type: unknown value' was used first. In game the resource was consumed by an unknown value so 'scan type: decreased value' was used next. This process was repeated until the Cheat Engine list was reduced to a small size. The player's resource was depleted until an address stood out that could be the 'sand value'. The value of the address was modified to a higher number which increased the 'sand resource' in-game. The address was saved and description changed to 'Sand Amount' to properly label the value. 


# Impact and Remediation

# Lessons Learned

# Ethics Note and Disclaimer
