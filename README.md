# Slavanator
 
An Akinator-style guessing game for the NRHA, an online Roblox hockey league. Think of any player from Season 7, answer a series of yes/no questions, and Slavanator tries to work out who you picked from a roster of 95 players.
 
**Play it:** [add live link here]
 
![Screenshot of Slavanator](screenshot.png)
 
## How it works
 
1. Press **Start Guessing** and think of a Season 7 player.
2. Answer **Yes**, **No**, or **Don't know** to each question.
3. When only one candidate is left, the game guesses. If it is right, it shows the player's team, position and stats.
You can undo your last answer or restart at any time.
 
## Features
 
- **Adaptive questions:** Questions are not a fixed script. After every answer, the game scores each remaining question by how evenly it would split the players still in the running, and asks the best one.
- **Safe guessing:** The game never guesses while two or more candidates remain. If no question can tell the last few players apart, it shows them and lets you pick instead of guessing at random.
- **Derived traits:** Besides raw attributes (team, position, playoffs, awards, roles), questions are built from combinations of stats, such as scoring more goals than assists or having earned a Player of the Game award.
- **Player-specific confirmations:** Some players have a custom final question to confirm the guess.
- **Undo and "Don't know":** Answers can be undone, and unsure answers do not eliminate anyone.
- **Community input:** Players can submit their jersey number if it is not on file, and leave feedback or suggestions. Both are stored in Supabase.
## The data
 
The roster is an array of player objects at the top of the script. Each player has:
 
| Field | Description |
| --- | --- |
| `name`, `team`, `position` | Basic identity (position can be Winger, Center, Defense, Goalie or UTIL) |
| `jersey` | Jersey number, or `-1` if not yet known |
| `playoffs` | Made the playoffs in Season 7 |
| `veteran` | Started playing before Season 1 |
| `gp`, `goals`, `assists`, `potg` | Season 7 stats |
| `everFO`, `secretary`, `exec` | Front-office roles |
| `nominated`, `wonAward` | Season 7 award results |
| `slavaCups` | Slava Cups won |
| `suspended` | Suspended at any point in Season 7 |
| `confirmQ` | Optional final confirmation question |
 
Stats come from the NRHA Season 7 stat sheet. The database was compiled by hand.
 
## Tech
 
- HTML, CSS and vanilla JavaScript in a single file, with no build step
- [Supabase](https://supabase.com/) (REST API) for jersey number and feedback submissions
- Google Fonts (Oswald and Inter)
## Running locally
 
1. Clone the repository.
2. Open the HTML file in a browser.
The game itself works offline. Jersey number lookups and submissions, and feedback, need an internet connection to reach Supabase.
 
## Adding or updating players
 
Add or edit an object in the `PLAYERS` array and follow the fields above. The question logic reads the data directly, so new players are included automatically with no other changes needed.
 
## Credits
 
The player database and game design are my own. The code was written with AI-assisted coding.
 
