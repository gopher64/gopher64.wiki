The RetroAchievements team did not grant "hardcore compliant" status to Gopher64. They told me it is because the emulator does not have a menu which lets you look at your measured progress towards an achievement (for example, 33/100 coins collected).

This information is displayed when it happens (for example, when you collect a coin, a message will pop up telling you that you are at 33/100), but because there is no overview page, they did not grant hardcore compliance.

I don't plan on adding this feature, so unless/until something changes, their servers will block users from acquiring hardcore achievements using Gopher64.

---
### Why don't you just add an achievement list overview to the GUI?
A list of which achievements a user has unlocked is already available on the user's profile on the RetroAchievements website, and the GUI provides a direct link to the user's profile page. The only missing data is the progress a user has made towards a currently locked achievement.

When you click "Open ROM", Gopher64 opens the game in a new process. This means that the GUI does not have access to the memory/data from the game itself. The GUI is essentially a launcher; it does not maintain a connection to the game while the game is running.

Therefore, it is not very easy to pull the achievement progress from the game and display it in the GUI. Also, the game window itself only has the ability to show simple text messages across the bottom of the screen.

Would it be possible? Of course, with enough re-architecturing and re-work, but I did not see the value in doing that amount of work for such a small feature. As mentioned above, this data is already shown across the bottom of the screen when the player makes progress towards an achievement.