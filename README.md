<p align="center">
  <img src="./assets/banner.svg" width="100%" alt="Veyra for Windows — By Dev.Goetia">
</p>

<p align="center">
  <strong>Find your lane picks, compare opponents and plan a build before the game.</strong><br>
  A single-window League of Legends companion for Windows, built with C#, WPF and WebView2.
</p>

<p align="center">
  <a href="#tier-list">Tier list</a> &nbsp; · &nbsp;
  <a href="#draft-settings">Draft settings</a> &nbsp; · &nbsp;
  <a href="#match-history">Match history</a> &nbsp; · &nbsp;
  <a href="#matchups">Matchups</a> &nbsp; · &nbsp;
  <a href="#project-status">Project status</a>
</p>

<p align="center">
  <img src="./assets/home.png" width="920" alt="Support is selected in gold. Nautilus is the preferred hover, Caitlyn is the ban, and recent matches are shown on the right.">
</p>

## Tier list

Pick a lane to browse the board. Sort by win rate or games played under Rankings, or open Spotlight for the highest-ranked picks. The board uses historical EUW matches. A champion needs 3,000 games in a role to earn a tier. We sort by the lower bound of a 95% Wilson interval to give smaller samples less weight.

![Jungle tier board with champion portraits and win rates](./assets/01-Tier-board.png)

Select a champion to compare rune pages, spells, items, matchups and a four-row ability order. Veyra estimates the opposing lane from visible locked picks and historical role frequencies. You can correct it manually. Rune counts use the six core runes from eligible matches in your last 20 games. Suggestions fall back to class-based rules or the first League page when samples are thin.

![Sion Jungle with three rune pages and separate Q, W, E and R rows](./assets/04-Sion.png)

**Copy build** saves an item set and activates a dedicated Veyra rune page in League. **Apply runes** handles just the rune page. Both actions require a click. The clipboard button copies text. Spells, purchases and leveling stay manual. The integration is experimental.

Sion Jungle includes sample item paths from [OP.GG](https://op.gg/lol/champions/sion/build/jungle) and [OneTricks](https://www.onetricks.gg/champions/builds/Sion?role=jungle) and a skill order from [U.GG](https://u.gg/lol/champions/sion/build/jungle). Other item paths and supported skill orders are examples.

### Counters

Choose an opponent by name or portrait. The left column shows threats to your champion. The right suggests other picks into your opponent. Each pair has at least 100 recorded games. Opening a different build keeps the opponent selected. Abilities includes the passive, Q/W/E/R descriptions, cooldowns and a level-by-level order where available.

![Sion against Lee Sin with threats and alternative jungle picks](./assets/06-Counters.png)

### Challenger

Switch between EUW, EUNE, NA and KR. Each region shows 20 players with LP, wins and losses. Veyra checks [OP.GG’s leaderboard](https://op.gg/lol/leaderboards/tier?region=euw) every three minutes while the tab is open. Updates depend on the source. This preview uses anonymized standings.

![Challenger standings with rank colors and region controls](./assets/07-Challenger.png)

Press **F11** to enter or leave full screen. The queue panel slides away when you switch sections. Select Draft to bring it back.

## Draft settings

I wanted to switch from Jungle to Support without having to set up my champions again. Veyra remembers separate choices for each role and account. Use the tabs to edit your settings for Normal Draft, Ranked Solo/Duo and Ranked Flex. When League assigns your role, Veyra loads the saved choices for that role automatically. All five roles work, including your second choice and autofill. The queue clock follows the time reported by League. Each action gets its own countdown. The wait shortens when planning or ban time runs low. Press Esc with the app focused to pause.

The gold icon shows which role you’re editing. A saved hover comes first. If it’s unavailable or you have no fixed pick, Veyra looks at your recent games in that role and your champion mastery. It skips teammates’ choices and leaves lock-in to you. Bans only use the champion you explicitly saved for the assigned role. The ban picker shows how often each champion’s team won when they faced each other, with a warning for small samples.

<p align="center">
  <img src="./assets/picker.png" width="920" alt="Champion search with portraits and names in a scrollable grid">
</p>

## Match history

Check your rank and LP, then scan up to 20 games for CS per minute, kill participation, vision and gold. The arrows in the damage column switch between damage dealt to champions and total damage taken. Veyra estimates your position among all ten players. It awards MVP to its highest-rated player on the winning team and SVP to the highest on the losing team. These are local ratings.

Open the account menu to browse another saved history. Your signed-in account keeps control of the draft. The expanded table adds role, opponent and date when available.

![Expanded match history](./assets/history.png)

<p align="center">
  <img width="920" src="./assets/accounts.png" alt="Switch between saved histories while keeping the current draft active">
</p>

## Matchups

Choose a champion to see their most-played role and frequent opponents. Select any lane icon under either champion to compare that exact pair of roles. The percentage beside a role shows how often the champion played there. The meter shows how often the opponent’s team won. Red means above 50%, gold means exactly 50%, and green means below 50%. Each comparison shows the number of games and the difference from 50%.

Compare up to four alternative picks without changing your saved hover. Their win rates use each alternative’s perspective. Larger samples carry more weight in the ordering.

<p align="center">
  <img width="920" src="./assets/matchups.png" alt="Nautilus against Thresh with lane selectors, opponent frequencies and four alternative picks">
</p>

Search either side by name and click a portrait, or open the compact picker from the center of the matchup. Type a name or double-click a portrait to compare another champion.

<p align="center">
  <img width="920" src="./assets/matchpicker.png" alt="A compact champion search window with the matchup visible in the background">
</p>

The app stores aggregate counts from 840,431 EUW ranked games played October 24 through November 22, 2026. These historical results come from [heyitsfahd’s LoLGamesDataset](https://www.kaggle.com/datasets/heyitsfahd/lolgamesdataset) (MIT). Individual match outcomes depend on more than the champions selected.

## Project status

**Design preview · Version 0.7.1**

This repository showcases the Windows app. The source is private and there is no public download. Screenshots use demonstration accounts and sample personal histories. Matchup percentages use the bundled dataset.

The experimental build includes automated ready checks, hovers and bans. [Riot’s guidance on third-party applications](https://support.riotgames.com/en-us/riot/events/third-party-applications) warns that automation can put an account at risk. The project has no Riot endorsement.

## Privacy and credits

Settings, champion mastery order, personal ban history and recent match summaries stay on the user’s PC. The Challenger tab requests public regional standings. Champion portraits and names come from [Riot Data Dragon](https://developer.riotgames.com/docs/lol#data-dragon).

Veyra isn’t endorsed by Riot Games and doesn’t reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. Riot Games, and all associated properties are trademarks or registered trademarks of Riot Games, Inc.

<p align="center"><strong>By Dev.Goetia</strong> &nbsp; · &nbsp; <a href="https://github.com/GoetiaWW">GitHub</a> &nbsp; · &nbsp; <a href="https://github.com/GoetiaWW/Rift-Reset">Rift Reset</a></p>

