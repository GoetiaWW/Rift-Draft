<p align="center">
  <img src="./assets/banner.svg" width="100%" alt="Rift Draft for Windows — By Dev.Goetia">
</p>

<p align="center">
  <strong>Keep your draft settings and recent matches in one window.</strong><br>
  A Windows companion for League of Legends, built with C# and WPF.
</p>

<p align="center">
  <a href="#draft-settings">Draft settings</a> &nbsp; · &nbsp;
  <a href="#match-history">Match history</a> &nbsp; · &nbsp;
  <a href="#matchups">Matchups</a> &nbsp; · &nbsp;
  <a href="#project-status">Project status</a>
</p>

<p align="center">
  <img src="./assets/home.png" width="920" alt="Support is selected in green. Nautilus is the preferred hover, Caitlyn is the ban, and recent matches are shown on the right.">
</p>

## Draft settings

I wanted to switch from Jungle to Support without having to set up my champions again. Rift Draft remembers separate choices for each role and account. Use the tabs to edit your settings. When League assigns your role, Rift Draft loads the saved choices for that role automatically. A role with no saved choices stays manual. The queue clock follows the time reported by League.

<p align="center">
  <img src="./assets/picker.png" width="920" alt="Champion search with portraits and names in a scrollable grid">
</p>

## Match history

Browse up to 20 recent games for a saved account, including results, champions, match duration and K/D/A. Viewing another account leaves the signed-in player in control of the draft.

## Matchups

Select a champion and an opponent to open their matchup on OP.GG, or use the U.GG link to see a champion’s counters. Exploring a matchup leaves your draft preferences unchanged.

<p align="center">
  <img width="49%" src="./assets/accounts.png" alt="Switch between saved histories">
  <img width="49%" src="./assets/matchups.png" alt="Nautilus and Thresh selected for a matchup comparison">
</p>

## Project status

**Design preview · Version 0.4.2**  
This repository showcases the Windows app. The source is private and there is no public download. All screenshots use demonstration accounts and sample games.

The experimental build includes automated ready checks, hovers and bans. [Riot’s guidance on third-party applications](https://support.riotgames.com/en-us/riot/events/third-party-applications) warns that automation can put an account at risk. The project has no Riot endorsement.

## Privacy and credits

Settings and recent match summaries stay on the user’s PC. Opening external links sends the selected profile or champion details to the chosen site. Champion portraits and names come from [Riot Data Dragon](https://developer.riotgames.com/docs/lol#data-dragon).

Rift Draft isn’t endorsed by Riot Games and doesn’t reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. Riot Games, and all associated properties are trademarks or registered trademarks of Riot Games, Inc.

<p align="center"><strong>By Dev.Goetia</strong> &nbsp; · &nbsp; <a href="https://github.com/GoetiaWW">GitHub</a> &nbsp; · &nbsp; <a href="https://github.com/GoetiaWW/Rift-Reset">Rift Reset</a></p>
