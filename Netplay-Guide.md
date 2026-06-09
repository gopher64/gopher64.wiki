## Finding games to play
You can join the #netplay Discord channel here: https://discord.gg/JyW6ZgBUyS. This channel is for netplay discussion. 

## Syncing saves and settings
Save files, cheats, and settings are synced from the first player (their save files and settings will be used for everyone).

## Controller
You should test your controller in single-player/local mode before trying netplay. Make sure your controller works as expected for a single-player game.

## Local Input Delay
A number is recommended to you in the waiting room, which is based on your ping to the other players. Setting this too low will cause the game to freeze as it waits for inputs from other players. It can be decreased in-game by pressing F2, and increased by pressing F3.

Only the first player can change this value.

# FAQ
## Is P2P supported?
Yes, gopher64 uses [GGRS](https://github.com/gschup/ggrs). There is a server which facilities matchmaking and NAT traversal, but all player inputs are transmitted P2P.

## Do I need to forward ports to host a session?
No, Gopher64 hosts a NAT traversal server, which should make port forwarding unnecessary.

## Will playing with someone with a high ping cause input latency?
The waiting room will recommend an amount of local input latency to set for your game. The higher the ping between you and your peers, the higher this value will need to be.

## What is the bandwidth usage like?
No specific measurements have been done, but Gopher64 netplay only sends key input data, not savestates or graphics, so bandwidth usage will be very low.