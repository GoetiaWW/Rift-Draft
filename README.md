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

Choose All to see every champion in their most-played lane, or filter by role. Sort by win rate or games played under Rankings, or open Spotlight for the highest-ranked picks. The board uses historical EUW matches. A champion needs 3,000 games in a role to earn a tier. We sort by the lower bound of a 95% Wilson interval to give smaller samples less weight.

![Jungle tier board with champion portraits and win rates](./assets/01-Tier-board.png)

Select a champion to compare rune pages, spells, items, matchups and a four-row ability order. Veyra estimates the opposing lane from visible locked picks and historical role frequencies. You can correct it manually. Rune counts use the six core runes from eligible matches in your last 20 games. Suggestions fall back to class-based rules or the first League page when samples are thin.

![Sion Jungle with three rune pages and separate Q, W, E and R rows](./assets/04-Sion.png)

**Copy build** saves an item set and activates a dedicated Veyra rune page in League. **Apply runes** handles just the rune page. Both actions require a click. The clipboard button copies text. Auto spells checks the selected role and applies the recommended pair once after lock-in. It keeps Flash on its existing key when recommended. Purchases and leveling stay manual. The integration is experimental.

Sion Jungle includes sample item paths from [OP.GG](https://op.gg/lol/champions/sion/build/jungle) and [OneTricks](https://www.onetricks.gg/champions/builds/Sion?role=jungle) and a skill order from [U.GG](https://u.gg/lol/champions/sion/build/jungle). Other item paths and supported skill orders are examples.

Champion select opens your champion's guide. For supported roles, the guide checks [OP.GG build stats](https://op.gg/lol/champions/sion/build/jungle?target_champion=leesin) for the visible matchup. Expand **Details** to compare sample sizes and win rates, then import the suggested items and runes. Each component has its own sample. Late-item win rates only include games that reached those items.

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

Hover over the account name to browse saved profiles. Each day shows wins, losses, win rate, KDA and known LP changes. Click a game for its scoreboard. Choose a player to compare items, runes, damage, gold, vision and multikills. The timeline shows recorded events. Graphs track gold, XP, CS and levels.

![Daily record and match cards with both teams](./assets/history.png)

![Ten-player scoreboard and individual stats](./assets/scoreboard.png)

**Rank comparison** lets you compare the same role across Iron through Challenger. The center mark is the selected benchmark. The opponent filter uses the ranks returned at lookup time. The champion pool and LP chart use local records, with gaps left unfilled. Mouse side buttons and Alt+Left or Alt+Right move through the app.

![Role-specific benchmarks and tier selector](./assets/rank-compare.png)

The all-role averages come from [SenseOS](https://senseos.gg/guides/league-of-legends/cs-kda-and-game-length-by-rank/). Role comparisons use [EUW ranked match data](https://www.kaggle.com/datasets/heyitsfahd/lolgamesdataset) for Platinum through Challenger lobby averages and [Fogbreak](https://fogbreak.eu/numbers-by-rank/) for role medians. [Am I Tilted?](https://amitilted.com/stats) supplies NA benchmarks and [Gamercraft](https://www.gamercraft.com/blog-posts/lol-kda-cs-vision-benchmarks-by-rank) supplies lower-tier KDA medians. Where a source pools Master and above, the UI shows Master+. The [15-minute win estimate](https://fogbreak.eu/numbers-by-rank/gold-lead-at-15/) uses a historical gold difference by rank. It does not account for team compositions or objectives.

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

**Design preview · Version 0.8.1**

This repository showcases the Windows app. The source is private and there is no public download. Screenshots use demonstration accounts and sample personal histories. Matchup percentages use the bundled dataset.

The experimental build includes automated ready checks, hovers, bans and spell selection. [Riot’s guidance on third-party applications](https://support.riotgames.com/en-us/riot/events/third-party-applications) warns that automation can put an account at risk. The project has no Riot endorsement.

## Privacy and credits

Settings, champion mastery order, personal ban history and saved scoreboards, LP records and timelines stay on the user’s PC. The Challenger tab requests public regional standings. A build lookup sends champion and role selections to OP.GG. It excludes account IDs. Champion portraits and names come from [Riot Data Dragon](https://developer.riotgames.com/docs/lol#data-dragon).

Veyra isn’t endorsed by Riot Games and doesn’t reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. Riot Games, and all associated properties are trademarks or registered trademarks of Riot Games, Inc.

<p align="center"><strong>By Dev.Goetia</strong> &nbsp; · &nbsp; <a href="https://github.com/GoetiaWW">GitHub</a> &nbsp; · &nbsp; <a href="https://github.com/GoetiaWW/Rift-Reset">Rift Reset</a></p>

