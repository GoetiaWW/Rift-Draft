<p align="center">
  <img src="./assets/banner.svg" width="100%" alt="Veyra for Windows — By Dev.Goetia">
</p>

<p align="center"><strong>League of Legends companion for Windows</strong><br>Version 0.10.3 · C# · WPF · WebView2</p>

<p align="center"><a href="https://github.com/GoetiaWW/Veyra/releases/download/v0.10.3/Veyra-0.10.3-Setup.msi"><strong>Download for Windows x64</strong></a> · <a href="https://github.com/GoetiaWW/Veyra/releases/tag/v0.10.3">Release notes and checksum</a></p>

## In a match

Press **Ctrl+X** for both teams, rank and win rate where available, KDA, CS and your item path. Drag the header to move the panel within League. Click outside or press Ctrl+X again to hide it. The shortcut is active while League has focus in a match. Use windowed or borderless mode.

<p align="center"><img src="./assets/panel.png" width="688" alt="Compact team panel using demonstration players with a Sylas Jungle item path"></p>

## Players and news

Click the Veyra logo to search for a player on their server, open a champion guide or catch up on [League news](https://www.leagueoflegends.com/en-us/news/). The Patch notes tab lists titles from [Riot](https://www.leagueoflegends.com/en-us/news/tags/patch-notes/) and the [League wiki](https://wiki.leagueoflegends.com/en-us/Patch). Open a title to read the article in Veyra.

![Player search, latest news and champions](./assets/start.png)

## Tier list

Choose All to see every champion in their most-played lane, or filter by role. Sort by champion, win rate, pick rate, wins or games. The board uses historical EUW matches. A champion needs 3,000 games in a role to earn a tier. We sort by the lower bound of a 95% Wilson interval to give smaller samples less weight.

![Champion rankings with champion portraits and win rates](./assets/01-Tier-board.png)

Select a champion to compare rune pages, spells, items, matchups and a four-row ability order. Veyra estimates the opposing lane from visible locked picks and historical role frequencies. You can correct it manually. Build suggestions display pick rates and win rates where data is available. Each component has its own sample.

**Save to League** sends the previewed build to **Collection → Items** and checks the result. The guide, overlay and export share the same champion and role data. Item sets use patch 26.24 samples. Fewer than 100 core builds count as a small sample. Builds without reliable item data cannot be saved. Later item groups show options for each slot. Rune pages have their own controls. Every Jungle pair includes Smite. Choose D or F for Smite in Jungle and Flash in other roles. Keep preserves your current key where possible.

![Fizz Jungle guide](./assets/jungle-build.png)

Edit either rune tree and the three stat shards. **Apply runes** checks the active page in League. Automatic rune and summoner spell imports have separate switches. A change made directly in League pauses automatic replacement of that page.

![Rune editor](./assets/rune-editor.png)

Support guides show the World Atlas quest and all five reward options.

![Nautilus Support guide](./assets/support-build.png)

Guide data includes League recommendations and available samples from [OP.GG](https://op.gg/lol/champions), [U.GG](https://u.gg/lol/tier-list) and [OneTricks](https://www.onetricks.gg/champions/builds/Sion?role=jungle). Coverage varies by champion and role.

### Counters

Choose an opponent by name or portrait. The left column shows threats to your champion. The right suggests other picks into your opponent. Each pair has at least 100 recorded games. Opening a different build keeps the opponent selected. Abilities includes the passive, Q/W/E/R descriptions, cooldowns and a level-by-level order where available.

![Sion against Lee Sin with threats and alternative jungle picks](./assets/06-Counters.png)

### Leaderboard

Switch between EUW, EUNE, NA and KR. Each region shows 20 players with top champions, LP, wins and losses. Veyra checks [OP.GG’s leaderboard](https://op.gg/lol/leaderboards/tier?region=euw) every three minutes while the tab is open. Updates depend on the source. This preview uses anonymized standings.

![Challenger standings with rank colors and region controls](./assets/07-Challenger.png)

Press **F11** to enter or leave full screen. Select Draft to view your queue settings.

![Centered draft preferences](./assets/home.png)

## Draft settings

I wanted to switch from Jungle to Support without having to set up my champions again. Veyra remembers separate choices for each role and account. Use the tabs to edit your settings for Normal Draft, Ranked Solo/Duo and Ranked Flex. When League assigns your role, Veyra loads the saved choices for that role automatically. All five roles work, including your second choice and autofill. The queue clock follows the time reported by League. Each action gets its own countdown. The wait shortens when planning or ban time runs low. Press Esc with the app focused to pause.

The gold icon shows which role you’re editing. A saved hover comes first. If it’s unavailable or you have no fixed pick, Veyra looks at your recent games in that role and your champion mastery. It skips teammates’ choices and leaves lock-in to you. Bans only use the champion you explicitly saved for the assigned role. The ban picker shows how often each champion’s team won when they faced each other, with a warning for small samples.

<p align="center">
  <img src="./assets/picker.png" width="920" alt="Champion search with portraits and names in a scrollable grid">
</p>

## Profile

Hover over the account name to browse saved profiles. Each day shows wins, losses, win rate, KDA and known LP changes. Click a game for its scoreboard. Click a name to open a public profile with available recent games. Expand a match for damage, gold, vision and KDA. Click the portrait to see that player's match stats. The searchable champion pool combines roles and queues. The timeline shows recorded events. Graphs track gold, XP, CS and levels.

![Daily record and match cards with both teams](./assets/history.png)

![Ten-player scoreboard and individual stats](./assets/scoreboard.png)

**Rank comparison** inside a match lets you compare the same role across Iron through Challenger. The center mark is the selected benchmark. Opponent ranks reflect the standings at lookup time. The champion pool and LP chart use local records, with gaps left unfilled. Mouse side buttons and Alt+Left or Alt+Right move through the app.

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

**Windows test release · Version 0.10.3**

[Download the Windows x64 installer](https://github.com/GoetiaWW/Veyra/releases/download/v0.10.3/Veyra-0.10.3-Setup.msi) or check the [release notes and checksum](https://github.com/GoetiaWW/Veyra/releases/tag/v0.10.3). The installer is unsigned. Application source remains private. Screenshots use demonstration accounts and sample personal histories. Matchup percentages use the bundled dataset.

The experimental build includes automated ready checks, hovers, bans and spell selection. [Riot’s guidance on third-party applications](https://support-leagueoflegends.riotgames.com/hc/en-us/articles/225266848-Third-Party-Applications) warns that automation can put an account at risk. The project has no Riot endorsement.

## Privacy and credits

Settings, champion mastery order, personal ban history and saved scoreboards, LP records and timelines stay on the user’s PC. The Leaderboard tab requests public regional standings. Player lookups send the requested Riot ID and region to OP.GG. A build lookup sends champion and role selections to OP.GG and U.GG. It excludes account IDs. Champion portraits and names come from [Riot Data Dragon](https://developer.riotgames.com/docs/lol#data-dragon).

Veyra isn’t endorsed by Riot Games and doesn’t reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. Riot Games, and all associated properties are trademarks or registered trademarks of Riot Games, Inc.

<p align="center"><strong>By Dev.Goetia</strong> &nbsp; · &nbsp; <a href="https://github.com/GoetiaWW">GitHub</a> &nbsp; · &nbsp; <a href="https://github.com/GoetiaWW/Rift-Reset">Rift Reset</a></p>
