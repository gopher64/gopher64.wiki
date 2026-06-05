## Finding games to play
You can join the #netplay Discord channel here: https://discord.gg/JyW6ZgBUyS. This channel is for netplay discussion. 

## Syncing saves and settings
Save files, cheats, and settings are synced from the first player (their save files and settings will be used for everyone).

## Controller
You should test your controller in single-player/local mode before trying netplay. Make sure your controller works as expected for a single-player game.

## Local Input Delay
Adding input delay reduces the number of rollbacks by giving remote inputs time to arrive before they are needed. The trade-off is a small but constant increase in perceived input latency. This is usually preferable to frequent rollbacks at higher network latencies. A number is recommended to you in the waiting room, which is based on your ping to the other players.

# FAQ
## Is P2P supported?
Yes, gopher64 uses [GGRS](https://github.com/gschup/ggrs), which is an implementation of rollback networking. There is a server which facilities matchmaking and NAT traversal, but all player inputs are transmitted P2P.

## Do I need to forward ports to host a session?
No, Gopher64 hosts a NAT traversal server, which should make port forwarding unnecessary.

## Will playing with someone with a high ping cause input latency?
No, rollback netplay means that your peers' ping does not affect your input latency. You can read about how rollback works [here](https://drive.google.com/file/d/1cV0fY8e_SC1hIFF5E1rT8XRVRzPjU8W9/view). Playing with someone with a high ping will cause more rollbacks (unless you set a high local input delay), which increases the load on your system, as well as makes the game more "jumpy".

## What is the bandwidth usage like?
No specific measurements have been done, but gopher64 netplay only sends key input data, not savestates or graphics, so bandwidth usage will be very low.