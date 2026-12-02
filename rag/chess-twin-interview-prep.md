# ChessTwin interview prep

Answers to the 73 questions, written in your voice and checked against the code and saved results. Learn the ideas, then say them your own way; reading these word for word will sound rehearsed.

**Before you use these**

- **[Make it yours]** marks text about your own experience, which only you know. Confirm it, change it, or cut it.
- The commit history on GitHub shows the project was built over a few days with heavy AI help. Interviewers may check, so the AI answers are candid about that. Don't overstate how much code you wrote by hand.
- Before the interview, be ready to open and explain `services/api/app/services/twin.py`, `insights.py` and `chat.py`. Those three back up most of the technical claims.

## Questions to prepare first

### 1. Give me a two-minute overview of ChessTwin.

ChessTwin imports someone's games from Lichess, Chess.com or a PGN file, then does three things with them.

- **It trains a twin:** a neural network adjusted to that player's moves, which you can play against in a timed game. It plays like you, mistakes included.
- **It finds real strengths and weaknesses:** where you score better or worse than your ratings predict, and which kinds of positions you handle better or worse than players at your rating.
- **It turns that into practice:** a study plan, drills from your own costliest moves, opponent prep, and a coach chat that answers from your statistics.

Technically it's an Expo app (web, iOS and Android from one codebase) on a FastAPI backend with Stockfish and two ONNX models I trained on Lichess data. It's live on Azure with accounts and Google sign-in. The part I care most about is that every claim is tested on games the model never saw. For example, findings that pass the app's statistical checks held up in newer games 85.5% of the time, against 69.8% for raw differences.

### 2. Why did you decide to build it?

**[Make it yours]** *Your reason goes here. A good answer names a real moment, such as reviewing your own games and not knowing what to study, or losing to a specific opponent's style.*

The technical reason was that existing tools tell you the best move, but not what kind of player you are. I wanted to see whether a small model could capture someone's style, and whether "you're bad at X" claims could be made statistically honest.

### 3. Who benefits most from it, and what problem does it solve for them?

Mainly club players, roughly 1000 to 2200, who play a lot online and want to improve but don't know what to work on. Engine analysis gives them hundreds of "inaccuracies" with no priority. ChessTwin narrows that to a few findings that hold up statistically, shows the games behind each one, and gives them something to do about it: drills, an opening plan, or games against their own twin or an opponent's.

### 4. What happens technically between importing someone's games and seeing their profile?

- **Fetch:** Lichess streams games with its own engine evals. Chess.com is fetched month by month. PGN is parsed from text.
- **Process:** each game is replayed with python-chess. Variants, aborted games and illegal moves are skipped, and every move is stored with its position, clock and eval.
- **Fill gaps:** games without evals, which includes every Chess.com game, go to a Stockfish worker.
- **Score moves:** each eval becomes a win chance. A move's cost is the drop in win chance, and a mistake is a drop of 10 points or more.
- **Label positions:** pawn structure, phase, tension, time pressure, and a learned position type from the encoder model.
- **Compare with peers:** the rating-peer model predicts how often a player at that rating would make a mistake in each exact position.
- **Find insights:** the insight engine compares groups with bootstrap ranges and a false-discovery correction, and keeps only findings that pass.
- **Retrain the twin:** the twin retrains in the background after each import.

### 5. How does the ChessTwin actually learn to play more like an individual player?

There are four parts on top of a frozen base network that predicts what a human at a given rating would play.

- **Personal layer:** 28 weights, one per move trait, such as captures, checks, retreats, or which piece moves in which phase. They're added to the network's scores and trained on the player's moves with Adam and an L2 penalty that keeps them near the typical player. A weight of 2.8× on long moves reads directly as style.
- **Opening memory:** in positions the player has reached before, it leans on what they chose. The more often they've been there, the more it leans, at a rate of n/(n+2).
- **Blunder adjustment:** a short capture search finds moves that hang material. Each twin learns from held-out games how often its player really does that, then scales those moves to match.
- **Clock use:** for timed games, it samples how long to think from how the player actually spends their clock.

### 6. How is the personalized twin different from the general move-prediction network?

The general network answers "what would a typical 1500 play here?" The twin answers "what would this particular player play?" The general network is shared and never changes. The twin is a small set of numbers per player on top of it: trait weights, an opening book and a blunder rate. That makes it cheap to train, a few seconds on a CPU, cheap to store, and readable, because I can show which weights moved. On two real Lichess players, it predicted their exact move 29.3% and 39.7% of the time, against 23.4% and 36.3% for the general network.

### 7. What was the biggest technical challenge, and how did you work through it?

Making "plays like you" mean more than copying opening moves. The first design fine-tuned a 0.5-million-parameter layer on the network's position embedding. On real players it gained only about one point of accuracy. With a few thousand moves per player, that many parameters mostly learned noise.

We replaced it with a much smaller, interpretable layer of move-trait weights plus an opening memory, which gained 3 to 6 points on the same players. Then we found a second problem. The network can't calculate, so it put 13% of its probability on moves that simply hang material for a 2386-rated player who does that less than 1% of the time. A capture search plus a per-player blunder rate fixed that. **[Make it yours]** *Say which parts you decided or debugged yourself, and which the AI proposed.*

### 8. How did you measure whether the twin or the player insights were any good?

Always on data the model or finding never saw.

- **Twin:** each player's newest 15% of games are held out, and we compare exact-move accuracy against the general network. The app shows that comparison to the user on the twin page.
- **Insights:** findings are computed on each player's older 80% of games and re-measured on their newest 20%. Across 20 real Lichess players, 85.5% of filtered findings held up (53 of 62, 95% range 75–92%), against 69.8% for unfiltered differences and 50% for chance.
- **Mistake model:** AUC 0.749 on 77,000 held-out positions, against 0.547 using rating alone, with a calibration error of 0.5 points.
- **Coach:** about 50 questions per player, generated from their own statistics and graded automatically. The offline coach scored 287 of 288 on 8 players. I haven't run that test on the AI coach yet.

### 9. How did you use Claude or other AI coding tools? What did you verify yourself?

Claude Code wrote most of the code. My role was closer to product owner and reviewer. I decided what to build and which trade-offs to accept, ran it, tested it as a user and pushed back when results didn't hold up. **[Make it yours]** *Confirm this, and add any other tools you used.*

I made the product and infrastructure decisions myself: accounts with Google and passwords instead of a shared password, Azure App Service on student credit after comparing Hugging Face, Render and a VM, and not going to the App Store yet. I also found real bugs by testing. For example, signing in with Google in an incognito window showed none of my saved data. I held the AI to evidence: every published number has to come from a saved results file or a test, and the README says plainly that the twin result covers only two players.

### 10. What would you improve next if you had another month?

- **Evaluate the twin on many more players.** Two isn't enough. I'd run it on 50 or more players to get an average with a confidence range.
- **Run the coach test with the AI coach,** plus a set of free-form questions written by hand.
- **Scale the base network.** It's 468k parameters on 1.5 million positions. Maia, a research model built for this task, reaches about 50% with far more data and GPUs.
- **Real users.** Five to ten club players for two weeks, tracking whether they open drills and whether their results move.
- **Infrastructure:** a real job queue and Postgres so it can run more than one server.

## Product and user experience

### 11. Why did you choose chess as the problem space?

Chess has unusually good public data: Lichess publishes every rated game each month, many with engine evaluations, and both big sites have free APIs. Every move also has an objective quality measure from Stockfish, so I can test claims instead of guessing. **[Make it yours]** *Add your own connection to chess, such as your rating and how long you've played.*

### 12. What makes ChessTwin different from a standard game-analysis tool or chess engine?

An engine tells you the best move in one position. Game analysis tells you where you went wrong in one game. ChessTwin works across all your games and asks different questions. What kinds of positions do you handle worse than players at your rating? Which openings score below what your ratings predict? Do those findings hold up in newer games? Then the twin models how you play, not how to play perfectly, which is what you want for sparring or preparing for a specific opponent.

### 13. How would ChessTwin help a player who wants to improve but doesn't know what to study?

The Study page builds a plan from findings that passed the statistical checks. It covers openings to keep, openings to review (with the move where results drop most), and kinds of positions to practise. Drills come from that player's own costliest moves, with spaced repetition: missed positions come back first, and solved ones come back after 1, 3, 7, 21 and 60 days. Each item links to the games behind it, so they can see why it's there.

### 14. How does the app balance helping players lean into their strengths with encouraging them to work on weaknesses?

Both appear side by side, and both have to pass the same tests. The style report suggests new openings that lead to positions where the player is measurably strong, plus openings, structures and endgames to practise for the weak spots. Strengths get an extra check: they're re-tested with the weaknesses left out, so "good in open positions" can't just be a side effect of being bad in closed ones.

### 15. How do you prevent the app from recommending an opening based on too little data?

Opening results under 10 games are labeled "not enough games" instead of getting a verdict. Above that, each gets a 95% range and a confidence label (significant, inconclusive or insufficient), and only significant ones go into recommendations. For position-type findings the minimum is 20 games, 80 moves and an effect of at least 0.75 points, plus a false-discovery correction across every comparison.

### 16. What would a beginner, club player, coach, or tournament player each get from ChessTwin?

- **Beginner:** mostly drills from their own mistakes, and a twin to play that's at their level. They may not have enough games for many findings yet, and the app says so.
- **Club player:** the core user. They get the profile, opening plan, drills and repertoire check.
- **Coach:** a quick evidence-based picture of a new student, with the games behind each finding.
- **Tournament player:** opponent prep, including what they play, your record in those openings, their weak positions, sparring against their twin, and a forecast of the likely openings from 240 twin-versus-twin games.

### 17. How did you decide which features belonged in the first release?

The test was whether a feature supported the main loop: import, understand, practise, play. Analysis and the twin were core, and timed games and post-game review closed the loop. Accounts came in once it went public, because people's chats and twins needed to be private. I deliberately left out native App Store apps (the website installs on a phone's home screen for free) and email (accounts use recovery codes, so I store no email addresses). **[Make it yours]** *Adjust to match your own reasoning.*

### 18. How would you tell whether users find the recommendations useful?

The behavior to watch is whether they act on them: drills opened and solved, recommended openings actually played, and repeat visits. The real outcome is whether flagged weaknesses improve. The app already re-measures findings on newer games, so I could track whether the mistake rate in a flagged kind of position drops after someone drills it. I'd pair that with a short prompt on each finding asking whether it matches their experience. Right now there's no analytics at all, by design, so this would need opt-in tracking.

### 19. What would you change if user research showed that players found the analysis overwhelming?

Lead with one thing: the single biggest finding and one drill for it, with everything else a tap away. Each result already has a plain-sentence summary, so I'd show those first and hide ranges and peer comparisons behind "show the evidence". I'd also test a guided first visit that walks through three findings instead of opening on the full profile.

### 20. What's the next feature you'd prioritize, and why?

Progress over time: re-checking each weakness every month and showing whether it's improving. It closes the loop on "did studying this help?", it's the strongest reason to come back, and it reuses the held-out machinery that already exists. **[Make it yours]** *Or pick the feature you'd genuinely build next.*

## Architecture and backend

### 21. Walk me through the app's architecture. Why did you choose Expo and Expo Router for the client?

The client is one Expo app written in TypeScript. It calls a single FastAPI backend, which uses SQLite or Postgres, Stockfish, two ONNX models and, optionally, OpenAI. Expo was chosen because one codebase targets web, iOS and Android, and the web build is what's live today. Expo Router gives file-based routes that work as real URLs on the web and as screens on phones. TanStack Query handles caching and refetching, and react-native-svg draws the board and charts.

### 22. What backend services does ChessTwin use? Which responsibilities live in FastAPI?

FastAPI owns everything:

- accounts and sessions, and Google sign-in
- imports from Lichess and Chess.com
- game processing and statistics, and the insight engine
- Stockfish analysis jobs
- twin training and play
- the coach, and database snapshots

It also serves the built web app from the same address, so the whole product is one container. The only outside services are Lichess and Chess.com for games, Google for sign-in and OpenAI for the coach, and the last two are optional.

### 23. Why use a single FastAPI service instead of splitting the system into microservices?

At this scale, microservices would add network calls, deployments and failure modes without solving a real problem. One service keeps changes in one place: one test suite, one deploy and one transaction boundary for user data. It costs about $13 a month on Azure student credit. The modules are already separated (importer, engine, twin, chat), so if one part needed to scale on its own, Stockfish analysis would be first and could become a separate worker.

### 24. How do Lichess, Chess.com, and PGN imports flow through the backend?

Each source has a fetcher that yields games in one common format. Lichess streams newline-delimited JSON that includes its evals. Chess.com lists monthly archives, which are fetched one at a time and converted from PGN. Pasted PGN is parsed directly, up to 3 MB. Everything then goes through the same `import_games` function, which stores games in batches of 50 and updates progress as it goes. Openings are named by position, not by each site's label, so a transposition gets the same name whichever site it came from.

### 25. How do you handle duplicate games, malformed PGNs, and platform rate limits?

- **Duplicates:** a database constraint on (player, source game ID), so re-importing a game does nothing. Refreshing fetches only new games.
- **Malformed or odd games:** each game is replayed move by move. An illegal move, a variant, an aborted game or a player who isn't in it skips that game, counts it and moves on. One bad game never fails the import. Games over 600 plies are rejected.
- **Rate limits:** requests are made one at a time, as both sites ask. On a 429, Lichess waits a full minute as its API docs say, and Chess.com waits and retries up to three times. Requests also carry an identifying user agent with a contact.

### 26. Which database options does the project support, and how do Alembic migrations fit in?

SQLAlchemy 2 with SQLite by default and Postgres through a connection URL. The live site uses SQLite with snapshots every 60 seconds to Azure's persistent storage, restored at startup. Every schema change is an Alembic migration applied automatically on startup. A test fails if the models and migrations drift apart, so you can't forget to write one.

### 27. How do you keep one user's games, analyses, and twin separate from another user's?

Every request's database session carries the signed-in user's ID, and every player lookup goes through one function, `find_player`, which filters by that ID. Players are unique per (owner, site, username), so two accounts can analyze the same Lichess user without sharing anything. Everything else (games, drills, twins, chats) hangs off the player. Tests check that one account can't reach another's data. The browser keeps separate caches per account, too.

### 28. What happens if Stockfish or the model runtime is unavailable?

The app degrades rather than failing.

- **Without Stockfish:** Lichess games still use Lichess's own evals, and the app reports that engine analysis isn't available.
- **Without the peer model:** findings fall back to comparing the player with their own other moves.
- **Without the policy network:** the twin shows as off.
- **If twin training fails after an import:** the error is logged and the import still succeeds.

### 29. How are background imports and analysis jobs handled? What would you change to support more users?

Imports and analyses run as FastAPI background tasks, capped at three running jobs across the whole server. Twin training uses its own queue thread. Progress is written to the player row, so the app can show it. On startup, jobs that were cut off by a restart are marked as interrupted. That works for one server.

For more users I'd move jobs to a real queue with separate workers, such as RQ or Celery on Redis, so jobs survive restarts. Stockfish would run on its own scaled machines and the database would move to Postgres.

### 30. How is the app deployed, and what does GitHub Actions automate?

There are two workflows:

- **CI** runs on every push: backend tests with Stockfish installed, a TypeScript type check, a test of the game clock logic and a web build.
- **Image** runs on pushes to main: it builds the container, smoke-tests it and publishes it to GitHub's container registry.

Azure App Service (B1 plan) runs that image as a single instance and picks up the new version on restart. I keep it to one instance on purpose, because two copies would overwrite each other's SQLite data.

### 31. What did you consider when designing account recovery and sign-in?

I didn't want to store email addresses, so recovery uses a one-time recovery code shown at sign-up, or a linked Google login. Passwords are hashed. Sessions are random tokens stored hashed on the server and sent as an HttpOnly, SameSite cookie, and cross-site requests are refused. Google uses OpenID Connect with PKCE, state and nonce, and asks only for the `openid` and `profile` scopes. Sign-up is open but has server-wide limits on accounts and sign-ups per day.

### 32. What data is sent to OpenAI, and how does the app ask for consent?

Only the user's question and the statistics the model asks for through tool calls: insight cards, opening stats and example games. Nothing is sent until the user agrees in the app, and that agreement is stored per account. Without consent, or without a key on the server, the offline coach answers instead. The privacy page says the same. There are daily limits of 50 questions per account and 300 in total to cap cost.

### 33. What would you need to change before handling a much larger user base?

- Postgres instead of SQLite, so more than one server can run.
- A real job queue with separate Stockfish workers.
- Rate limits and daily counters stored in shared storage, since today they reset on restart.
- A backup policy that's safe across accounts. Deleting an account today also deletes older snapshots for everyone.
- Monitoring and alerts.
- Abuse protection at sign-up.
- Caching insights instead of recomputing them after every import.

## Machine learning, statistics, and chess analysis

### 34. Explain the difference between the policy network that predicts moves and the rating-peer model that estimates mistake likelihood.

The **policy network** takes a position and a rating and outputs a probability for every move, answering "what would a human of this rating play?" It powers the twin.

The **rating-peer model** takes a position and a rating and outputs one probability: that a player at that rating makes a mistake here, meaning a drop of 10 or more win-chance points. It's the baseline for "compared with players at your rating". If you make mistakes 26% of the time in closed-center positions where peers would make them 4%, that's a finding.

### 35. What data was used to train each model?

Both used the Lichess open database from October 2026.

- **Peer model:** 1.5 million positions from about 100,000 games that had engine evals, out of the first million games in the file. 77,000 positions were held out, split by game.
- **Policy network:** 1.5 million positions from 187,500 games, eight positions per game, with about 75,000 held out.

Both are small residual CNNs trained on CPU in PyTorch and exported to ONNX.

### 36. Why does the personal twin keep the base network frozen and learn a smaller personal layer?

A player has a few thousand moves, which is far too few to fine-tune 468,000 parameters without overfitting. We tried a 0.5-million-parameter layer and it gained only about a point. Twenty-eight trait weights are something a few thousand moves can actually pin down. They train in seconds on a CPU, and they're readable: the app can say "you play long moves 2.8× as often as a typical 1500". The L2 penalty pulls weights back toward the typical player unless the data clearly says otherwise.

### 37. What does the player's opening memory add to the personalized twin?

Openings are the most repeatable part of anyone's play, and they're exactly where a general network can't know your choices. If you've reached a position several times, the twin leans on what you chose there, more strongly the more often you've seen it (n/(n+2)). That's most of the gain in the opening. The trait layer covers the rest of the game, where positions rarely repeat.

### 38. Why does the twin need a blunder adjustment if it already predicts human moves?

The network recognizes patterns but doesn't calculate. Personalization made it worse: if you like checks and queen moves, the twin boosted every check and queen move, including ones that simply lose the queen. For one 2386-rated player, it put 13% of its probability on moves that give away material, while that player does so in under 1% of moves. A short capture-only search finds those moves, and each twin learns from held-out games how often its player really gives material away, then scales them to match.

### 39. How do you evaluate whether the personalized twin predicts its player better than the generic model?

The player's newest 15% of games are held out. The twin is trained on the rest, then both the twin and the general network predict every move in the held-out games, and we compare exact-move accuracy. We also report the average probability each model gave the move actually played. The stored twin is then refit on all games. The app shows this comparison on every twin, so users see the real number for their own twin rather than a marketing claim.

### 40. Why hold out a player's newest games? How does that help you avoid overstating performance?

A random split would let the model see games from the same weeks, with the same openings and form, on both sides, which inflates the score. Holding out the newest games matches real use: train on the past, predict what you'll play next. It also checks whether a pattern still holds after the player has changed. If a finding only held in old games, the held-out check catches it.

### 41. The repo reports exact-move prediction improvements for two players. What can you conclude from that, and what can't you conclude yet?

For those two players, the improvement is real and not small: 23.4% to 29.3% on 25,256 moves, and 36.3% to 39.7% on 15,030 moves. With that many moves, a gain of 3 to 6 points is far outside noise for each player.

What I can't conclude is the average gain across players, how it depends on rating or number of games, or whether it holds for people with few games. Both were strong, active players. The fix is to run the same evaluation on 50 or more players and report the average with a range. The README says it covers only two players.

### 42. What does an AUC of 0.749 mean for the mistake-prediction model?

Pick a random position where someone made a mistake and one where they didn't. 74.9% of the time, the model gives the mistake position a higher risk. 0.5 would be guessing. Rating alone gets 0.547, so the board itself adds most of the signal. AUC is only about ranking, though. Since the app compares players against these probabilities directly, calibration matters too: on held-out data the average predicted mistake rate was within 0.5 points of the real rate.

### 43. Why do the statistical comparisons resample whole games instead of individual moves?

Moves within a game aren't independent. One bad position, or time trouble, produces several mistakes in a row. Resampling single moves treats them as independent evidence and gives ranges that are much too narrow, so you'd report "weaknesses" that were really two or three bad games. Resampling whole games keeps that correlation and gives honest ranges.

### 44. What are bootstrap confidence ranges and false-discovery correction doing in the insight pipeline?

The bootstrap answers "how sure are we about this one difference?" It recomputes the difference on many resampled sets of games and takes the middle 95% as the range.

The false-discovery correction (Benjamini–Hochberg) handles the fact that we test dozens of groups per player: structures, phases, time pressure and learned types. With that many tests, some look significant by luck. The correction raises the bar so that, across everything we report, only a controlled share are expected to be false. Comparisons are also made within matching phases, so one finding isn't another in disguise.

### 45. How do you decide when there isn't enough evidence to show a strength or weakness?

A finding needs at least 20 games, 80 moves and an effect of 0.75 win-chance points per move, and it has to survive the false-discovery correction. Anything short of that isn't shown as a finding. Openings use labels instead: under 10 games is "not enough games", and above that it's significant or inconclusive depending on whether the range excludes zero. The coach is tested on thin-data questions and should say there isn't enough evidence.

### 46. What are the limits of describing positions with learned clusters?

The 24 clusters come from k-means on the model's 128-number summary of each position, and they're named automatically from their average traits, such as phase, who's winning, material and pieces under attack. Clusters with the same name are merged into 17 types. A cluster can still mix positions that a human wouldn't group together, so a few example positions may not match the name. The names describe averages, not rules. That's why every finding links to the actual positions, and the docs say to check cluster names against examples.

### 47. How does Stockfish analysis become a win-chance change or a move-quality signal?

Stockfish gives an evaluation in centipawns. That's converted to a win chance with the same curve Lichess uses: 50 + 50 × (2 / (1 + e^(−0.00368 × cp)) − 1). A move's cost is how much win chance the mover lost between the position before and after it. A drop of 10 points or more counts as a mistake. Win chance is used instead of raw centipawns because losing 200 centipawns matters hugely in a level position and hardly at all when you're already up a rook.

### 48. What would you monitor to make sure the model remains calibrated as new users and games arrive?

- **Calibration on live data:** predicted against actual mistake rates by rating band and time control. Drift there is what breaks peer comparisons.
- **Ratings outside the training range:** very low or very high ratings, and Chess.com ratings, which sit on a different scale from Lichess.
- **Twin accuracy per player over time.**
- **Held-out pass rate:** the share of findings that hold up on newer games, as a check on the statistics.
- **Periodic retraining** on a newer month of Lichess data, with an automatic comparison before switching models.

## AI coach and verification

### 49. How does the coach use the player's statistics without making up numbers?

The model never sees raw games. It answers through tool calls into the app's own data, such as insight cards, opening stats, repertoire and example games, and its instructions say to use only numbers from tool results. After it answers, code extracts every number from the reply and checks it against the numbers in the tool results. If any don't match, the answer is sent back once for a rewrite. If it still fails, it's flagged to the user instead of shown as verified.

### 50. What happens when the OpenAI integration isn't configured?

A deterministic offline coach takes over. It matches the question to known topics (overall results, colors, time controls, a named opening, weak spots, kinds of positions, style) and answers straight from the same insight cards, with links to games. It labels itself as the offline coach. It handles common questions well but not free-form ones, which is what the AI coach is for.

### 51. Why use tool calls into the app's own data instead of asking an LLM to analyze raw games directly?

LLMs are poor at chess calculation and at statistics over hundreds of games, and they'll produce confident numbers either way. The app already computes verified statistics, so the model's job is to choose the right evidence and explain it, not to do the analysis. It's also cheaper, since a few tool results are much smaller than hundreds of PGNs, and it means every claim can be traced back to a number.

### 52. How do you check that a coach answer's numbers match the underlying statistics?

Every number in the tool results is collected into an allowed set, including reasonable roundings. The answer's numbers are extracted and compared against that set, skipping small counts like move numbers and list numbers. Anything unmatched triggers one rewrite, then a flag. Separately, the coach test generates about 50 questions per player from their own statistics and grades whether the right numbers appear, whether thin data is acknowledged, and whether any unchecked number slipped through.

### 53. How would you handle a user asking a question the available data can't answer?

The coach should say so and say what would answer it: "you've played this opening in only 4 games, which isn't enough to judge". If an opening has never been played, it should say that rather than make up a record. Off-topic questions get redirected. Those are all categories in the coach test: thin data, never-played openings, false premises and off-topic questions.

### 54. How would you test the coach against false premises, small samples, or questions about openings the player has never played?

That's what `coach-eval` does. For each player it builds questions from their real statistics:

- false premises, such as "why am I so good with Black?" when they aren't
- openings with very few games
- openings they've never played
- a range of normal questions

Answers are graded automatically on correct numbers, honesty about thin data and no unverified numbers. The offline coach scored 287 of 288 across 8 players it wasn't tuned on. Those questions follow templates, so for the AI coach I'd add a hand-written free-form set.

## Vibe coding and AI-assisted development

*These answers present your real role as confidently as possible. Every commit on GitHub lists Claude as co-author, so don't claim you wrote the code by hand: an interviewer can check that in seconds.*

### 55. Which AI coding tools did you use, and what did you use each one for?

I used Claude Code, Anthropic's coding agent, as my engineering team. I ran the project like a technical lead: I set the direction, broke the work into milestones, and decided what was good enough to ship. Claude Code did most of the implementation, including code, tests and docs. When work could run in parallel, I had several agents build features at once and others review the security and account code. In the product itself, OpenAI's API powers the coach. **[Make it yours]** *Add any other tools you actually used.*

### 56. Can you give an example of an AI-generated suggestion you rejected or substantially changed?

- **Sign-in:** the first deployment protected the whole site with one shared password. I pushed back on why users needed a password at all, and redirected the project to real accounts with Google and username/password sign-in. That changed the data model, so every player, twin and chat now belongs to an account.
- **Hosting:** the plan was a virtual machine. When the size it needed wasn't available, I questioned whether we needed a VM at all, and moved us to App Service, a managed host with nothing to maintain, paid for with student credit.

### 57. How did you check AI-generated code for correctness, security, and compatibility with the rest of the system?

I didn't take "it's done" at face value. I required evidence at three levels:

- **Automated:** about 200 backend tests, plus a type check and a production build that run on every push. The container is smoke-tested before it's published.
- **Independent review:** I had separate agents review the security, account and screen code, and the issues they found were fixed before release.
- **Real use:** I tested the live site as a user and caught a bug the tests missed. Signing in with Google in an incognito window showed none of my saved data. I reported it, we found the cause, and I verified the fix live.

I also caught an operational problem. The deploy script started creating resources in my university's Azure subscription instead of my student one, and I stopped it immediately. The script now refuses to run anywhere else.

### 58. How did you keep an AI coding tool from making unsupported claims about the chess models or statistics?

I set a rule: no number goes into the README or the app unless it comes from a saved results file or a script anyone can rerun. Every model has its metrics saved beside it, and the held-out benchmark writes its results to a file. When we rewrote the README, I had the published numbers checked against those files. I kept the limitations explicit: the twin result is labeled as two players, and the AI coach as not yet tested. The same principle is in the product, where the coach's numbers are checked automatically before they're shown.

### 59. How did you decide which design and architecture decisions were yours?

Anything with consequences for users, cost or risk was mine:

- real accounts, and storing no email addresses
- Google sign-in
- Azure App Service on student credit, after comparing Hugging Face, Render and a VM
- one server with database snapshots instead of paying for a managed database
- open sign-up with limits
- the name ChessTwin
- web first instead of the App Store

I delegated implementation within those decisions, then held it to tests and my own testing. **[Make it yours]** *Remove anything you don't remember deciding.*

### 60. If you had to make a feature change without an AI coding assistant, how would you approach it?

I'd start from the tests: find the test file for that area, write a failing test for the new behavior, then make the smallest change that passes it. The backend has a clear structure. Routers call services, and every player lookup goes through one function, `find_player`, so most changes touch one router, one service and one test file. **[Make it yours]** *Before the interview, make one small change yourself, such as a new statistic or a new label, so you can describe doing it.*

### 61. What did using AI tools help you do faster, and where did they create extra debugging work?

**Faster:** I shipped a full product in days: a trained model, a statistics engine, a web and mobile app, accounts and a live deployment, with tests and docs. That would take a team weeks.

**Extra work:** problems that only show up in the real world.

- The tests once picked up my real OpenAI key from a local settings file, until we made them reset settings to defaults.
- The deploy script ran in the wrong Azure subscription, as described above.
- Bugs only appeared on the live site, like the incognito sign-in.
- Region quotas blocked the first deployment.

Those are the judgment calls I spent my time on.

### 62. How do you explain and maintain code that an AI assistant helped draft?

The same way you'd take over any codebase: through its tests and docs. Key modules start with a plain explanation of what they do and why. `HOW_IT_WORKS.md` explains the methods, and about 200 tests pin down the behavior. Before changing an area, I read its tests first. **[Make it yours]** *Name one module you can walk through confidently, such as twin.py or insights.py, and practise explaining it.*

### 63. Did you share private credentials, user data, or sensitive configuration with an AI tool? How did you prevent that?

No. I entered every secret, including the Google client secret, the OpenAI key and passwords, directly into Azure's settings or into prompts that hide what you type, never into the chat. Local settings files are excluded from Git, and the tests can't use a real key. I deliberately kept an evaluation folder with real Lichess usernames out of the public repo.

## Behavioral and ownership questions

### 64. Tell me about a project decision you had to revisit.

Hosting. I first wanted Hugging Face because I already had a plan there, but free Spaces sleep and lose their disk, so data would vanish. Render had similar problems on its free plan. A VM on Azure needed a size that wasn't available in my region. I settled on Azure App Service using student credit: about $13 a month, no server to maintain, and database snapshots to persistent storage. Then the first region had no quota, so I moved to Norway East. The lesson was to check constraints like disk, quota and sleeping before committing.

### 65. Describe a bug that took longer than expected to diagnose.

After adding Google sign-in, I linked Google to my account and then signed in from an incognito window. None of my data showed: no player and no trained twin. There were two possible causes. Either Google had created a second, empty account, or the account was right but the app didn't know which player to open. The chosen player was stored in the browser, so a fresh browser had no choice saved. The fix: on a device with no saved choice, the app opens the account's most recently synced player. After the fix went live, I retested in a fresh incognito window and my player and trained twin opened straight away.

### 66. Tell me about a time you had to choose between shipping a feature and making its results more trustworthy.

Two examples:

- **Profile findings:** it would have been easy to show every difference the data found. Instead, findings must pass minimum sizes, whole-game bootstrap ranges and a false-discovery correction. That shows fewer findings, but the ones shown held up 85.5% of the time against 69.8% without the checks.
- **The README:** I kept the twin result labeled as two players rather than presenting it as a general result.

### 67. What part of ChessTwin are you most proud of, and why?

**[Make it yours]** *Pick what you genuinely feel.* A strong option is the held-out testing that runs through everything. The twin shows its own accuracy against the general network, findings are re-checked on newer games, and the coach's numbers are verified automatically. It's the difference between a demo that looks impressive and a tool you can trust.

### 68. What part of the project is least polished today?

- The twin evaluation covers only two players.
- The AI coach hasn't been through the coach test.
- Google sign-in works only on the web, not in native app builds.
- The chosen player is remembered per device.
- Deleting an account removes older backups for everyone.
- It runs on one small server, so analysis slows down if several people use it at once.

### 69. How did you break a large project into manageable milestones?

- Analysis that works for one player: import, statistics, findings and the coach.
- Trained models and the twin, with evaluations.
- Deployment with backups.
- Accounts and privacy.
- Playing: timed games, post-game review and PGN export.
- Presentation: the README, screenshots and results.

Each milestone ended in something I could use and test before moving on. **[Make it yours]** *Adjust to how it actually went for you.*

### 70. What did you learn about building a product for people who already use established chess platforms?

Don't compete with them; build on them. People already play and review on Lichess and Chess.com, so ChessTwin imports from both and exports PGN back, with links to the original games. It also has to respect their rules: one request at a time, waiting after rate limits, identifying itself, and not using their names in a way that suggests endorsement. Their data formats also differ (Chess.com has no engine evals and its ratings are on a different scale), which shaped the engine worker and the position-based opening names.

### 71. Tell me about a time you had to explain a technical limitation in plain language.

The twin can't calculate. In plain language: "It knows what kinds of moves you like, but it doesn't look ahead, so without a safety check it would happily hang its queen because you like queen moves." The app explains the blunder check the same way: "You give away a piece in X% of your moves. The network on its own would in Y%, so your twin was tuned to match you."

### 72. How did you decide what claims the product should, and should not, make?

A claim has to be measured on data the model didn't see, with a range, and the size of the evidence must be visible. So the app says "your twin guesses your move 24% of the time, against 20% for a typical player", not "your twin plays exactly like you". It says "players at your rating would make mistakes in 4.4% of these positions", not "you're bad at closed positions" on its own. It says "not enough games" instead of a verdict. Things it doesn't claim: that the twin matches Maia, that the AI coach is fully tested, or that the findings will make you improve.

### 73. What would you do differently if you started ChessTwin again?

- Design the evaluation set first: 50 or more players, fixed before any modelling. Then every result could be reported across many players from day one.
- Build accounts from the start instead of adding them on top of a shared-password site.
- Choose hosting based on persistent storage and quotas up front.
- Pick the final name early. The app is ChessTwin, but the web address still says repertoire-coach.

**[Make it yours]** *Add anything you'd personally do differently.*
