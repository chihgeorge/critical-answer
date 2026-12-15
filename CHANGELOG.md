# Changelog

All notable changes to Critical Answer are documented here.

## [0.117.1.0] - 2026-12-15

### Added
- `docs/designs/simplify-and-mode-split-research.md`: research notes on simpler rules, cleaner screens, a more flexible bank, the 16-system review for #472, and the idea of a party mode and a solo mode. Research only, no code change.

## [0.117.0.1] - 2026-12-03

### Changed
- The agent rules name `/gstack-ship` (gstack renamed `/ship`) and no longer route bugs to `/investigate`, which gstack removed.

## [0.117.0.0] - 2026-11-23

### Added
- The host can swap out the question a team is facing right now: 「🔄 換掉目前這題」 in the row under the judge buttons opens the picker with the team's current difficulty (or the boss phase's questions outside a buzzer phase). The new question starts fresh (countdown and video restart, picks and wrong marks cleared), the swapped-out one counts as revealed and is never dealt again, and a persuasion check already rolled is kept. Too late once the team has locked, submitted an answer or waits for a judgment.

## [0.116.7.0] - 2026-11-23

### Changed
- Multi-field music questions in the buzzer phase (for example song title and singer) now score each field on its own. A team that gets some of the fields right takes one heart per right field and that share of the reward right away, the answer is revealed, and the team picks the next song's category, just like an all-right answer. The host no longer has to judge a partly right answer as all right to give it points. All wrong is still an ordinary wrong buzz. The second round and the host page's partly-right list are gone. (#468)

## [0.116.6.4] - 2026-11-23

### Added
- `docs/designs/tutorial-pages-snapshot.md`：#415 合併後 4 頁版教學文字的歷史快照，供簡化系統（#470）和重做擲骰（#469）對照。

## [0.116.6.3] - 2026-11-22

### Fixed
- **Big screen: the sneak attack banner is no longer cut off by the video on a video question with answer tiles.** On a YouTube or uploaded video multiple-choice or sort question, the banner now stands left of the video's top, above the first tile, instead of half under the video.

## [0.116.6.2] - 2026-11-22

### Fixed
- Big screen: on a multiple-choice or sort question without a picture, the sneak attack banner now sits in the question box under the question, as it does on picture questions. It no longer covers option tiles A and B (option B 「LISA」 read 「SA」). Fill-in, picture fill-in and video questions keep their layout.

## [0.116.6.1] - 2026-11-22

### Fixed
- Big screen: on an image question with option or sort tiles, the sneak attack banner no longer covers the image or the B tile. It now sits in the question box, under the question, and a long question shrinks to make room. Questions without an image, video questions and image questions without tiles look the same as before.

## [0.116.6.0] - 2026-11-22

### Fixed
- Big screen: when an explanation video plays full screen (YouTube, uploaded or Instagram), the small monster no longer sits on the video's bottom right corner. It stays under the video until the video shrinks back. Before the video is enlarged, the monster still stands half size at the dialogue box's right end.
- Big screen: on an image question, the sneak attack banner, the persuasion pill, the mage's first-character hint and the team's typed answer now stand beside the image, not over it, and the answer countdown moves to the corner above the dialogue box, so it no longer covers the banner. An image question with none of these looks the same as before.

## [0.116.5.0] - 2026-11-21

### Fixed
- The big screen's option tiles always show the whole option: a long option no longer stops at two lines with "…". All four tiles shrink together (24 px down to 12 px) until the longest option fits inside its tile.

## [0.116.4.0] - 2026-11-21

### Fixed
- Big screen: a video no longer hides the monster. While a player is up (the video between the option tiles, the player in the question panel, an Instagram explanation), the monster steps down to the right end of the dialogue box at half size, with its nameplate beside it; the narration, the countdown pill, the sneak chip and the 💢 / 💗 / parry effects make room or follow it. Questions without a video look the same as before.

## [0.116.3.0] - 2026-11-21

### Fixed
- 占卜師's effect card now lists every team's actual change, not only the teams the condition hit: who loses or gains how much 飽足感 (救濟's receivers and 進貢's payers included), who gets a lucky die, a blessing or a curse, and who skips its next turn. The host page's reveal line and each changed team's phone show it too.
- A YouTube explanation now plays in the big screen's own player at the answer reveal: the host's ▶ 播放, ⏸ 暫停 and ⟲ 從頭 drive it, the background music goes silent while it plays, and it covers the whole screen like an uploaded or Instagram explanation (it shrinks back only on ⏸, 🍲 上菜, a die roll or the next question). Left alone it plays to the end of the video, not the bank's end seconds; its start seconds still apply. Before, it was a bare embed nobody could start from the host page, under the music, stopping at the bank's end.
- Under a correct answer's reveal the narrator only says who got it right; the dish die and the cooking are talked about once the host rolls the die.

## [0.116.2.0] - 2026-11-21

### Fixed
- Bank editor, boss tab: 「↑ 上移」 / 「↓ 下移」 now work while a 難度 or 類別 filter is on. A question swaps places with the previous or next question the filter shows, and the questions the filter hides keep their places, so you can order a category's songs without going back to 「全部」. The filtered list follows the new order, and 第 N 題 still counts bank order.

## [0.116.1.0] - 2026-11-21

### Fixed
- Bank editor: only one YouTube 「▶ 試聽片段」 preview plays at a time. Previewing another question (or a timing question's 試聽) closes the one before, so previewing many questions no longer keeps a YouTube player per question playing and filling the browser's memory.

## [0.116.0.0] - 2026-11-21

### Added
- Bank editor: a saved uploaded image, video or audio file now previews under its slot when the question is open (image thumbnail, native video/audio player that reads only the length until played). A file that can't be read shows a red error line instead of a broken element. The Worker's `/api/bank/image` answers `GET ?key=<uuid>` with a redirect to the file's public R2 address.

## [0.115.1.0] - 2026-11-21

### Changed
- Boss questions now come in bank order, whatever their difficulty: each boss phase deals its questions exactly as the bank lists them (questions the last game revealed still go last). Difficulty still sets what a hit pays. With 首領題隨機順序 on, a phase is still shuffled within a difficulty and dealt easiest first.
- The bank editor lists each boss phase in bank order again, so the list is the play order; 第 N 題 follows it everywhere, and ↑/↓ move a boss question across difficulties again. The difficulty and category filter chips stay.

## [0.115.0.0] - 2026-11-21

### Added
- Big screen: an explanation video (an uploaded video or an Instagram explanation) covers the whole stage while it plays at the reveal. It plays to the end of the file and stays big on its last frame: only the host shrinks it back (⏸, Instagram's ⏹, a die roll, the next question). YouTube and audio explanations and a timing question's reveal keep their usual size.

## [0.114.0.0] - 2026-11-21

### Added
- 題庫編輯器的首領頁可以照難度和類別篩選：每個階段上方有「難度」一排鈕，搶答階段有填類別時再多一排「類別」鈕，兩排可以一起用，鈕上寫各有幾題。篩選時改了題目的類別或難度，那題不會從清單消失；搜尋或存檔錯誤要跳到被藏起來的題目時，篩選會回到「全部」並寫出原因。
- 首領每個階段的題目改成照難度由易到難列，跟遊戲的基本出題順序一樣；每題多一個「類別・難度」小標，上移／下移只在同難度的題目之間換順序。

### Fixed
- 首領題的難度說明原本寫「沒改就是 5」，實際沒設難度算 3，已改正。

## [0.113.1.0] - 2026-11-21

### Fixed
- 卡點題 now names itself: the host page's tag reads 「🎯 卡點題（聽大螢幕）」 instead of 「🎵 聽歌題」, and the phone's top line reads 「階段名稱：卡點題」 instead of the phase's music-question rule.
- Right after the host presses ▶ on a 卡點題, the phone button reads 「等音樂開始…」 for up to 3 s while the big screen's play clock reports in, instead of flashing 「大螢幕卡住了，等一下」. A clock lost later in the song still shows the stuck line at once.
- On a video question, the host page no longer shows 「好像卡住了」 before ▶ was ever pressed, and once the clip has played to its end it reads 「大螢幕：播完了」 instead of 「大螢幕：播放中」.

## [0.113.0.4] - 2026-11-21

### Fixed
- Host page: the question line no longer shows a bare question id such as 「題目 meme26-09」. During the 說服成功 card it says the question is coming, in a ❓ 神秘房 占卜師 event it names the event, and a picture or video question with no words says to watch the big screen.

## [0.113.0.3] - 2026-11-21

### Fixed
- Big screen: during the 說服成功 card the top-left chip no longer shows a bare 「難度」 with no stars. The room holds the question back during the card, so the chip steps aside until the question shows.

## [0.113.0.2] - 2026-11-21

### Fixed
- Host page: while the big screen's 說服成功 card is up, the result line under the question now reads 「…・稍後出題」, then the first-character hint once the question shows. Before, the line only appeared after the card.
- Big screen: the fortune effect card's 「⏳ 時間到」 tag stays inside the card instead of crossing its right border.
- Hosting guide: describes the host page's persuasion result line.

## [0.113.0.1] - 2026-11-21

### Fixed
- The big screen's floor chip (「地下 N 樓」) steps aside while a die rolls, so the dish die's 「答對！擲料理骰」 banner no longer covers it.

## [0.113.0.0] - 2026-11-21

### Added
- The host page shows the persuasion result under the question (pass or fail, and the first-character hint), for a host who cannot hear the narrator.

### Fixed
- A failed persuasion check's narrator line is no longer dropped when the turn's narration is full.
- The 說服成功 card now waits for the big screen to read its line (up to 6 more seconds) before the question shows, as the rules say.
- After a restart, a natural 1's replayed scene waits for its kick line again, as the first one did.

## [0.112.0.0] - 2026-11-21

### Added
- Normal rooms now deal their questions in bank order: within the difficulty a room needs, the first question not asked yet, skipping one another team holds. A new lobby setting 「出題順序」 (照題庫順序 / 隨機, bank order by default) switches back to the random draw; it is fixed once the game starts and kept across a restart. A game saved before this setting keeps drawing at random.

## [0.111.0.4] - 2026-11-21

### Changed
- A correct answer now leads to a fork half the time (was a quarter), so a 4-team game meets about 3.4 ❓ rooms and 1.7 fortune tellers instead of 1.9 and 1.0; class win rates stay inside the balance target.

## [0.111.0.3] - 2026-11-21

### Fixed
- The fortune teller's effect card no longer runs under the narration box on the big screen: the matching teams' heroes stay on one row and shrink when 「選的人自己也中了！」 shows or 7 or more teams match.

## [0.111.0.2] - 2026-11-21

### Changed
- The ❓ door now meets the fortune teller half the time (chest and statue a quarter each, was one third each), so she shows up about 1.9 times in a six-team game instead of 1.3. With no team fitting any condition yet, she still gives way to the chest or the statue.

## [0.111.0.1] - 2026-11-21

### Fixed
- After a natural 20 on a persuasion check, the big screen now keeps the persuaded monster and its nameplate on stage while the dish die rolls, the same as after a normal correct answer. Before, it showed a placeholder green monster named 「…」. The host page, the phones and a big screen that reconnects mid-roll (a room restart too) get the same monster.
- On a natural 1, the 💢 now sits beside the monster's face. Before, it covered the bottom edge of the question card and the red 「🗣️ 擲出 1：被轟出門」 pill.

## [0.111.0.0] - 2026-11-20

### Changed
- A natural 1 on a fill-in question's persuasion check now throws the team out (被轟出門), the mirror of a 20. The question never shows, it scores nothing, and the team flees to a new monster in the same room, the same as 「逃跑・換房」: the question drops one difficulty and the flee counts. The turn then passes to the next team. On the big screen the question card is labelled 「說服失敗・被轟出門」, the question's place stays empty, and the red 「🗣️ 擲出 1：被轟出門」 sits in the middle check pill (a 20 shows 「說服成功・免答」 and a green 「🗣️ 擲出 20：免答」). The phone and the host page say 「🗣️ 擲出 1！{怪物}把{隊名}轟出門了」. The old rule, where a correct answer paid only half, is gone.
- A throw-out is not an answer, so the cleric cannot pray, the 🍀 lucky die stays with the team, and there is nothing to 改判. The host fixes the score with 修正. The next team's check does not wait the 5 seconds.
- A natural 1 and a natural 20 each play a short scene on the big screen. The narrator says what the monster does, then the monster acts once the narrator has said that line. On a 1 it stomps under a 💢, then fades away, and the next team goes. On a 20 it hops for joy under hearts and its catalog ingredient flies to the team, then the dish die rolls and 🍲 上菜 plays the meal as before. The monster waits for the narrator up to 6 s, the act takes about 2.4 s, and it runs on its timer in 手動 pacing. Every persuasion die now waits for the big screen to finish reading the turn's narration first (at most 0.4 s per unread character plus 3 s; no wait with no screen), and its result pill sits just under the question card instead of over the monster's face. The phone and the host page say it in one line.
- The narration has new scripted lines for the throw-out (the kick, then landing in front of the new monster), the 20's gift, and the gift dish after the dish die (no more 「+分」 line before the dish), and the AI prompts match. The tutorial owl, the dice chip and the rules (both languages) say 「擲到 1 被轟出門」.

## [0.110.0.0] - 2026-11-20

### Added
- 首領血量 −5 / +5 in the host's ⚙ 更多 (其他, under 送王房): once a team is in the boss room, the host shortens or lengthens the boss fight. It moves only the current phase (a buzz-in phase included), never below 1 HP so a team still lands the final blow and the finishing 4d20, and never above 60 (the bank's per-phase limit; past the bar's top the bar grows). The big screen shows 「🍄 吃到毒菇菇 −5！」 / 「🍖 偷吃大餐 +5！」 and the owl says one of two scripted dungeon-cooking lines; the bar and phones update, the change is saved with the room, and the narration log records each press. Refused during phase changes, dice (the kill roll included), lock reveals, door beats and fortunes.

## [0.109.5.0] - 2026-11-20

### Fixed
- Host page: 送王房's 「確定送？」 stays armed until the host taps it again or taps the new 取消 button, instead of cancelling itself after 3 seconds.
- Host page: during a reveal, the next team's question and answer stay folded behind 「先看題目」, so the host does not read the wrong question aloud.
- Host page: team cards label their numbers (技能 / 進度 / score), and a row next to the judge buttons gives the team on turn 🍀 給幸運骰 and ⚖️ 改判 without opening ⚙ 更多.
- Room: a restart during the warrior's failed-charge beat, an option lock's reveal beat, or the boss kill's 4d20 (and its 擊倒 card) now resumes the same beat with the same values.
- Big screen: initiative dice tumble in lobby order and sort only after they land, and stay sorted.

## [0.109.4.0] - 2026-11-20

### Fixed
- The big screen waits with 「等牧師決定要不要祈禱……」 after a cleric team's wrong answer, instead of saying the cleric is already praying.
- Narration order: a warrior's charge result is said before 「接下來擲料理骰」, a lucky die's line comes before the dish it judged, and a successful prayer no longer walks the same team into a 「new room」.
- The finishing-blow narration says the same total the dish card shows (boss base points included).
- A natural-20 persuasion shows a 「說服成功・免答」 card on the big screen and the real question on the host page, not an empty card or an internal id.
- The persuasion chip no longer sits on the question card's text; once the die stops it shows the result in colour (「說服成功：5+4=9≥8」, 「說服失敗：…」, 「擲出 1：答對只拿一半」).
- The initiative order appears only after the dice land.
- The podium opens with an intro line instead of an empty 「…」 step, a title every team ties on is not awarded, and the scores under the podium are readable.
- Only the last phase of a two-phase boss says 「最後的挑戰！」.
- The host's 「指定下一題」 says 「下一次換新題時出：」, since a team already holding a question keeps it.
- The phone shows a burnt dish by its result only (「🍳 焦黑！+1 飽足感」), not a chain of steps that missed a persuasion 1's halving.
- Tutorial page 6 keeps the ▶ on its header and its small line is larger.
- The host page keeps the winner hidden until the big screen's reveal reaches it.

## [0.109.3.0] - 2026-11-20

### Fixed
- The host can no longer judge the next team during the 5 seconds before its persuasion check rolls (after a 答錯): its question is not out yet. The room refuses it and the host page keeps the judge buttons dark until the check rolls.
- A room restart (a deploy) after a correct answer's reveal and before its dish die lands no longer replays the question: the reveal comes back, and a die already rolling lands on the same number.
- In the boss room, once the answer clock shows 「⏰ 時間到」, the team on turn can no longer pick or lock an answer; a lock made in time still reveals, and the host's 下輪換題 counts the turn as wrong.
- In 手動 pacing the class dice a team presses (mage 洞悉, cleric 祈禱, thief 偷襲) no longer hold for ▶ 下一步: they land on their usual timer. The warrior's missed-charge card and the kill's 4d20 still hold.

## [0.109.2.0] - 2026-11-20

### Changed
- Manual pacing (⏸ 手動) now stops only where the room would move on by itself. A step your own press starts plays out on its usual time: the beat after 公布答案, the 🎲 擲料理骰 die, and the persuasion die with its success card. A correct answer now takes 4 presses: 公布答案 → 擲料理骰 → 上菜 → 下一題. The warrior's charge die lands by itself too. Initiative, a fork, the oracle, the mage, cleric and thief dice, a boss miss, the boss phase card, the defeated boss and the kill dice, and the podium still wait for ▶ 下一步. The 「⚙ 更多」 label now says so.
- At a fork or the oracle in manual, picking for the team is its own 「⏰ 時間到（替隊伍選）」 button with no key. Pressing `1` out of habit no longer picks for the team.

### Fixed
- After a correct answer, the answering team's phone says 「答對了！」 through the reveal, the dish die and 上菜, instead of 「下一個是我們！」.
- A missed warrior charge now stays on screen before the next team, for example 「⚔️ 戰士隊衝鋒大失敗 −20（擲出 1）」. It shows on the big screen and the phones, and in manual it waits for ▶ 下一步. A phone that drops during it still takes the miss.
- The big screen no longer falls back to the buzz screen (「X隊 搶到了！」, full hearts) while the kill dice roll after a buzzed finishing blow. It stays on the defeated boss.
- The narrator no longer reads the turn's opening lines twice when a persuasion check passes, the game's opening lines included.

## [0.109.1.0] - 2026-11-20

### Fixed
- A correct answer now shows its answer and explanation (詳解, with its image or video) before the dish die and the cooking. The reveal comes up right away with nothing scored, the narrator says 「{隊名}答對了！接下來擲料理骰」, and it waits for the host in both automatic and manual pacing. The host's 「🎲 擲料理骰」 (key `1`) then rolls the die over the reveal and stops the explanation's video. The answer is scored when the die lands, then 「🍲 上菜」 cooks the monster and 「下一題」 moves on. The scoring is unchanged. A persuasion 20 (no answer shown) still rolls its die at once. The finishing blow and the boss buzzer phase still roll no dish die. The 「接下來擲料理骰」 card before the die is gone: the reveal now takes its place.

## [0.109.0.0] - 2026-11-20

### Changed
- The persuasion check now rolls by itself: when a team's fill-in turn opens outside the boss room, the room rolls the d20 on the big screen with no button to press. The phone reads 「🎲 說服骰馬上自動擲・過了給第一個字」 until it lands. A pass still gives the first character, a 20 still lets the team skip the question (with a dish die), and a 1 still halves the points. The phone's 「🎲 擲骰說服」 button and the host's 「好像卡住了」 / 「替○○擲骰」 row are gone. An older phone that still sends the roll gets a harmless refusal. Right after the host judges the previous team's fill-in wrong, the next team's check waits 5 seconds first, so the host can still press 改判答對 before a 20 lets that team through; an undo in those 5 seconds hands the turn back and that check never rolls.
- The lucky potion is now the 🍀 幸運骰 (lucky die), and it still has to be pressed (「🍀 用幸運骰」). It goes on the team's next class skill die (洞悉, 祈禱, 衝鋒, 偷襲). A chef, a team with no class, or a team with no skill uses left puts it on its next dish die. It never goes on the persuasion check. A lucky die is used before a roll: once a mage has cast 洞悉 on the question, a cleric has prayed on it, or a thief's sneak die has landed on it, the lucky die cannot be used for the rest of that question (the button greys out with 「這題洞悉骰擲過了・下一題再用」) and does not move to the dish die; it works again on the next question. When that die does not roll, the team keeps the lucky die. The host's give, the fortune teller and the wrongful-catch compensation still hand it out. The podium title is now 「🍀 骰子成癮」 (most lucky dice used), and the fortune condition is 「用最多顆幸運骰的隊伍」.
- Every user-facing 幸運藥水／藥水 is renamed to 幸運骰 (host page, phone, big screen, map, narration, rules, hosting guide, DESIGN.md), with the 🍀 icon.
- How-to-play page 3 now says the persuasion die rolls by itself. Page 6 explains the lucky die (skill die, or the dish die when there is no skill to use). The owl on page 3 now says 「填空題先說服，說服成功有提示！擲到 20 免答，擲到 1 只拿一半！」, and on page 8 「答錯別慌！等等還能再試一次喔。準備好了嗎？主持人再按一次 ▶，冒險開始！」.

### Fixed
- `scripts/balance-sim.ts` now spends a potion on the die it doubled. Before, it was drunk in an inline argument, so it was never consumed. The sim now models the new rules: the check rolls itself, and the lucky die goes on the skill die, or on the dish die when no skill uses are left.

## [0.108.1.0] - 2026-11-20

### Fixed
- The big screen's narration no longer shows its next line before the voice has finished the one before it on the 叉路, 神秘房 and 占卜 screens and on the end screen: like the turn screen, each line waits for the voice, or for its safety timeout when a voice hangs. A line also stays up at least as long as it does with no voice (typed, then the reading pause), so a voice that ends or fails every line at once (some TVs) never flashes the lines past. With 🔊 off or no voice, the lines keep their usual pace.

## [0.108.0.0] - 2026-11-20

### Added
- Lobby option 「首領題隨機順序（同難度內）」 (off by default): every boss phase's questions come in a random order within each difficulty, still easiest difficulty first and with last game's revealed answers last within their difficulty. Off keeps the bank order.

## [0.107.2.1] - 2026-11-20

### Fixed
- A room alarm that ran a few milliseconds before its own time set that same time again. The platform treats an unchanged alarm as handled and deletes it, so the room then never closed idle connections or expired. It now sets the next check 1 ms later (#396).

## [0.107.2.0] - 2026-11-20

### Removed
- The big screen's old flat dungeon look and its switches: `?art=classic` on the big screen's URL, `DUNGEON_ART` in `lib/pixel-art.ts`, the stone/moss room alternation and the cloud fog on the map strip. The torch-lit dungeon is the only look; it draws exactly as before.

## [0.107.1.0] - 2026-11-20

### Fixed
- During the boss's 「首領被擊敗了！」 beat, before the four kill dice roll, the host page and the phones stay held as they are during the dice: their judge and ability buttons no longer reopen for two seconds. The big screen still shows the defeated boss first (#394).
- 🚨 成立 sends the one 逃跑 value the room now uses; the accused team still flees and keeps its monster. The anti-cheating design note no longer mentions 逃跑・同房.
- The idle-close e2e test (`e2e/lifecycle.spec.ts`) checks the close codes separately and waits for the second idle close until the room's end instead of a fixed 15 s. It also keeps the test worker's log in `test-results/` so the next CI failure can be read (#396).

## [0.107.0.0] - 2026-11-20

### Changed
- The how-to-play slideshow is now 8 pages instead of 4: taking turns, multiple choice, fill-in (with the persuasion check), sort questions, the dish die after a correct answer, the lucky potion, the class dice (when each class rolls and the shared 1／2–6／7–19／20 scale, no per-class table) and a wrong answer and how to win (one 逃跑: another monster, an easier question). Each page keeps its picture, big text, owl line and host script.
- A dish die of 2–6 no longer looks like a failure for a team that is not a chef: the big screen shows the same plain 「成功：上菜，獎勵不變」 as 7–19 (no red bar), the phone reads 「🍳 料理骰 N：上菜」, the dish keeps its own name and the narrator uses the served lines. A chef's 2–6 reads 「沒加成」 in plain cream, not red.
- A class die's 2–6 is now called 「失敗」 instead of 「小失敗」 on the big screen, in the rules and in the how-to-play slideshow, so every place reads 1 大失敗／2–6 失敗／7–19 成功／20 大成功.
- Every how-to-play page now opens with a title ribbon showing its topic (page 1 reads 「輪到：藍鯨隊」), the dice in the pictures are the game's own D20, page 3 (fill-in) is shorter, page 7 shows only each class's skill name and the 1／2–6／7–19／20 scale.
- Skills are renamed everywhere (phone, lobby, big screen, narration, rules, README): the mage's 施法 is now 「洞悉」 (Insight), the warrior's roll instead of answering is 「衝鋒」 (Charge, ⚔️ on the phone), the chef's passive is 「提鮮」 (Seasoning); 「祈禱」 (Pray) and 「偷襲」 (Sneak Attack) stay. The die stays 料理骰.
- A natural 20 now looks special wherever a d20 lands on it (dish die, class dice, persuasion, potion, initiative, the boss kill): the die turns gold, glows and four pixel sparkles blink around it (they stay still under reduced motion). A tumbling die never flashes a 20 before it lands.
- A potion's kept die keeps its normal colours and gets a green outline and a ✓ badge; the dropped die fades. Before, the kept die was only pale yellow.
- How-to-play: page 1 is shorter, page 2 shows the phone before and after the reveal (answer green ✓, a wrong pick red ✗), page 3 shows the hint 「💡 提示：海」 on the phone and ① 看提示 ② 打字，按「送出」, page 7's owl says 「每個職業都有職業技能」, and page 8 shows a small champion podium (the end screen's look, the winner crowned) at the slime's pixel scale.

## [0.106.2.0] - 2026-11-20

### Fixed
- While an answer is revealed, the big screen and the phones no longer receive the next question's text early: STATE blanks it until 下一題, and the host page still previews it (#362).
- The answer countdown on a phone, the big screen or the host page stands still while that page is disconnected, and jumps to the room's figure on reconnect. The rules now say the time keeps running during a server restart (#406).
- After a boss-entry dish, the narrator says the entrance (and its 最後衝刺 line) before handing over to the next team, also after a restart; a failed beat restore is now logged (#394).
- During an answer reveal the big screen reads this turn's narration in step with the phones; only the handoff to the next team still waits for 下一步. A line that overrides one already read (sending a team to the boss, taking a ruling back) shows at once instead of after the reading pause (#405).

## [0.106.1.0] - 2026-11-19

### Fixed
- A thief whose last 偷襲 never rolled its sneak die (the room restarted in the beat) can press 偷襲 again on that question. It still costs no second use.
- A caught 偷襲 (sneak die 1) now writes its deduction to the transcript, next to the 修正 lines, because no judgment records it.
- A game saved before the class-dice rework keeps its chef and thief 改判 rows: after a restart, 改成答對 on one of them rolls the dish die. Older rows still pay the plain reward they were judged with.
- The potion's "two bad dice" and "saved" lines no longer fire on a dish die of 2–6, which pays ×1 like 7–19.
- After a cleric's prayer die stands (7–19 or 20) outside the boss room, the narrator no longer adds 「聖光降臨，再答一次！」-style lines (those are removed). The prayer die's own line already says the team answers again, so the retry gets a single atmosphere line. The AI narrator is told the same.
- The host's cleric waiting row uses as many columns as it has buttons, so a cleric with no prayers left gets no empty column.
- `scripts/balance-sim.ts` plays the reworked dice through lib (a dish die on every correct turn-based answer and on a warrior's hit, and the real sneak die). The `REWORK`, `DISHALL`, `DISHM`, `SNEAK1*`, `SNEAKLOSE`, `CHEF*`, `HIDECRIT`, `HIDEDIE`, `CHEFFIX` and `NODIE` what-ifs are removed. Tooling only.

## [0.106.0.0] - 2026-11-19

### Changed
- **One 逃跑 after a wrong answer.** 「逃跑・同房」 is gone: outside the boss room the team's one 「逃跑」 (second line 「換一隻怪，換簡單題」) always brings another monster and a question one level easier, and the room number stays. The host page has one 逃跑 button too, on keyboard `3` (`4` while a cleric's fill-in waits). The boss room is unchanged. A phone or host page from before the change that still sends the old same-room flee gets the one 逃跑. The rules and the README say the same.
- **「改成答對」 on a finishing blow rolls no dish die.** When the host turns a 答錯 into 答對 and that answer defeats the boss, the game goes straight to the kill and its 4d20, like any finishing blow. A test now covers it.

## [0.105.0.0] - 2026-11-19

### Changed
- Class-dice rework (`docs/designs/class-dice-rework.md`): the crit die and the answer die are gone. Every team now rolls the 料理骰 (dish die) after a correct turn-based answer, in rooms and the boss room, and after a warrior's hit: 1 burns the dish (×0.1), 20 is a legendary dish (×1.5), anything else changes nothing. The chef's dish die pays more (2–6 ×1, 7–19 ×1.2, 20 ×2). It takes no boss heart and never touches the finishing blow's 4d20, the buzzer phase or fork and mystery rewards.
- A dish die that changes the score shows it as before → after on the big screen's dish card and the phone, e.g. 「焦黑！ 20 → 2 飽足感」 or 「傳說級！ 20 → 30 飽足感」.
- The thief's 偷襲 rolls its own sneak die at the press, once per question: 1 caught and loses a tenth of the question's reward, 2–6 nothing, 7–19 a correct answer pays ×1.5 and takes 2 boss hearts, 20 pays ×2 and takes 3.
- A lucky potion now doubles the team's next die on the question, whichever it is (roll two, keep the higher), and the warrior can drink one too.
- Persuasion check bonuses: mage +6, chef +4 (thief +3, cleric +2, no class +1, warrior +0 unchanged).
- New narrator lines for every class die tier, the dish die, persuasion passes and fails, and the potion. The how-to-play pages, lobby class lines, phone results and docs follow the new rules.
- The how-to-play slideshow before the first question is now 4 pages instead of 7: 輪流上陣・用手機作答, 說服檢定與料理骰, 各職業什麼時候擲骰 (a table with one row per class: when it rolls and what a 7 or higher does), and 答錯與怎麼贏. The host's speaker notes and the phone's 「第 n／4 頁」 line follow the new pages.
- The balance simulation (`scripts/balance-sim.ts`) gains `HIDEDIE`, `CHEFFIX` and `LIB` to try rebalancing ideas for 隱藏暴擊骰 without editing lib. Tooling only; no game change.

### Removed
- The host's 「隱藏暴擊骰」 lobby option: there is no crit die to hide.

## [0.104.0.0] - 2026-11-19

### Changed
- Phones are shorter: the answer countdown sits at the right end of the 「輪到我們了！」 flag, the 「正在面對」 card is gone, and the team card is one line (character, name, ability uses, score).
- A team that is not up sees the correct answer once, in one line, and its reaction buttons sit on the first screen; the narration box is gone from phones (narration plays on the big screen only).
- The lobby class picker is one line per class (it points to the opening 玩法說明 for each class's dice rules), and the lobby shows only the phone's own team, with its character.
- The host's 「⚙ 更多」 folds into groups, one open at a time; the sound switches and pacing stay at the top. 「隊伍」 is one row per team with its character, score and −5/+5, and a 「⋯」 for the rarer tools (指定下一題, 🧪 給藥水, 交給新手機, 設定分數, ability uses, 收回🧪).

## [0.103.4.3] - 2026-11-19

### Changed
- Vercel deploys only `main` now (`vercel.json` `git.deploymentEnabled`): pull request branches no longer create preview deployments, so they cannot use up the daily deployment limit and block a production deploy.

## [0.103.4.2] - 2026-11-19

### Fixed
- Phone, after a wrong multiple-choice lock: the four grey options collapse into one line 「你們選的：A … ✕ 答錯」, so 下輪再答, 祈禱 and both 逃跑 buttons fit on the first screen (a cleric's two flee buttons were cut off on an iPhone 13).

## [0.103.4.1] - 2026-11-19

### Fixed
- The podium and the phones now show the team that killed the boss with its full score, boss dish included. Before, a finished game kept hiding the unserved boss dish, so first place could show fewer points than second until a reconnect after a room restart (#400).

## [0.103.4.0] - 2026-11-19

### Fixed
- Phones no longer show a die's value before the big screen's die lands: they say 「擲暴擊骰中，看大螢幕」 and show a ? die (#328).
- A team back for 下輪再答 still faces the monster that asked the question, instead of a new one picked to avoid the previous team's (#328).
- When every team misses in a buzzer phase, the narrator says 「同一題再搶一次」, not 「同一首」, which only fits a song (#328).
- At the end of a boss phase, the host page's ⏭ preview says the new phase comes next, instead of showing the question just answered (#328).
- The host's 改判 list keeps a retried question's rows together and numbers questions in the order they were last judged, so the numbers only go down (#328).
- Quick 下一頁 presses in the how-to-play pages are no longer dropped; only 開始冒險 on the last page keeps the double-tap guard (#328).

## [0.103.3.3] - 2026-11-19

### Fixed
- The boss stays on the big screen through the beat after a right answer (「接下來擲暴擊骰」, 「接下來擲尾刀骰」), in the buzz phase too, instead of turning into a green slime named 「…」. A normal room's beat keeps its monster's name as well. The room now sends the monster on stage with each beat (#401).

## [0.103.3.2] - 2026-11-19

### Changed
- The balance simulation (`scripts/balance-sim.ts`) gains `HIDEDIE`, `CHEFFIX` and `LIB` to try rebalancing ideas for 隱藏暴擊骰 without editing lib. Tooling only; no game change.

## [0.103.3.1] - 2026-11-19

### Changed
- The balance simulation (`scripts/balance-sim.ts`) follows the boss room's no-persuasion-check rule, and `HIDECRIT=1` models the lobby's 隱藏暴擊骰. Tooling only; no game change.

## [0.103.3.0] - 2026-11-19

### Fixed
- A score the host sets (改分) while a dish waits for 上菜 shows as set, instead of short by the dish's 飽足感 (or below 0).
- The boss-defeated sound plays once on the final blow, not again when the kill dice land.
- A room restart during 「說服成功」 shows that card again before the question, and a restart during a boss-entry dish still has the narrator announce the team walking into the boss room.

## [0.103.2.0] - 2026-11-19

### Added
- End-to-end tests for the buzzer phase's category and type pick, the big screen's media test, uploaded and Instagram clips and their playback errors, memory and timing questions (with their bank-editor fields), and the host's room-closing warning, fixes and re-judging.

## [0.103.1.1] - 2026-11-19

### Changed
- README and the hosting guide (both languages) match the current game: the home page is a title screen with a player door and a host door, a boss hit scores by the question's difficulty (5/10/15/20/25, unset counts as 3), fleeing reveals the old question's answer, a team whose phones step away keeps its turn, and the README names the four songs (title, tavern lobby, boss, victory) and when each plays. The overview screenshot is retaken with the dungeon art, and the question-bank guide now says an unset boss difficulty is 3, not 5 (#327).

## [0.103.1.0] - 2026-11-19

### Changed
- `scripts/balance-sim.ts` (tooling only, no game change) now models 抓包與神諭 (oracle use, a cheating team, catches upheld or dismissed, with the `CATCH_PAY` values as knobs), rates boss questions the way the game does (unset = difficulty 3, plus `BOSSD` / `BUZZD` for a bank's ratings), takes the room layout as `ROOMS`, and prints a 95% interval next to each win share.

## [0.103.0.1] - 2026-11-19

### Added
- Tests for the lucky potion on a mage's fill-in: refused once the skill is cast or the answer is in (#345).

### Fixed
- The host page's 「選擇播放段落」 timeline now reaches the end of a long video: the big screen reports the video's length, so after the answer reveal the whole video can be scrubbed (before it, the timeline covers only the question clip). It used to stop at 10 minutes.

## [0.103.0.0] - 2026-11-19

### Added
- The host can hide the crit die for a whole game from the lobby (隱藏暴擊骰); a right choice or sort answer then scores at once.

### Changed
- 擲先攻 shows every team's die together once the last team has rolled; until then the screen and phones show only who has rolled.
- After a right answer the big screen first says the crit die comes next and waits for the host's 下一步; the crit result names its tier (大失敗, 小失敗, 小成功, 大成功) and what it changes, with no "20 是大成功" hint while it rolls.
- A passed persuasion check pauses on 「說服成功」 with a narrated line before the question shows.
- The 飽足感 an answer earns shows once its dish is served.
- A team that walks into the boss room eats the last room's dish first; the boss room and its announcement come after 下一題.
- The boss room never rolls a persuasion check, in any phase: boss fill-ins are typed and judged at once, and class abilities work without a check.
- The final blow first shows the defeated boss and the narrator's line, then the four kill dice roll.

## [0.102.0.0] - 2026-11-19

### Added
- The big screen gets its own song for each part of the night: a tavern-style lobby tune while teams join, and a victory fanfare that plays once and then loops a celebratory march through the awards and the epilogue (also when the host ends the game early). The raging boss's theme is rewritten to be tenser and grander.
- The home page plays a title song from the first tap on computers (off by default on phones), with a 🎵 switch at the title's top right that this browser remembers.

## [0.101.0.0] - 2026-11-19

### Added
- A multi-field music question's second buzz round has its own narration: the narrator says it is the second and last round for everyone, instead of the plain "same song again" line (#369).

### Fixed
- When the team picking the next category drops offline (during the wait, the reveal or a pause) and has not come back, the room no longer waits for the host: the next question comes in order, as with 「▶ 下一步」 (#370). A server restart, which reads every team offline until it reconnects, does not end the pick.
- A wrong buzz ends the last winner's category pick, so a pause before buzzing reopens can no longer swap a question everyone already heard (#362).
- The host's 指定題目 list in the buzzer phase no longer greys out the question queued for the boss room; picking it plays it now and uses the queue up (#362).

## [0.100.0.0] - 2026-11-19

### Fixed
- 隊伍手機暫離時保留回合，由主持人決定是否跳過；暫離期間作答倒數暫停，回來接著算。
- 相鄰兩隊遇到一般房怪物時避開上一隊的怪物，保留題目與獎勵。
- 逃跑與換題公布原題答案，已公布題目這場不再出現；題庫耗盡時推進階段或依分數結束。
- 頒獎的稱號與名次改由主持人逐步揭曉，重連及房間重開保留進度。

## [0.99.0.0] - 2026-11-19

### Changed
- The home page is now a game title screen: a stone-framed 致命答題 title plate, a parade of monsters and a blinking ▶ PRESS START (still under reduced motion). Under it sit two doors: 「我是玩家」 with the join form, and 「我是主持人」 with three how-to steps, the 主持遊戲 button and the bank-editor link. On a phone the player's door comes first. The title plate leaves a slot for the title music.

## [0.98.0.0] - 2026-11-19

### Added
- Have the narrator say a warrior's roll rules: a 7–19 hit pays 八成, a 20 doubles, and a 1 says how many points it took away (scripted lines and the AI narrator's facts).

### Fixed
- Stop the big screen's dialogue box from typing the served answer's result line again after 下一題; it goes on with the rest of the narration and the line naming the next team.
- Log a narration line dropped because the narration already holds the most lines a save allows.

## [0.97.0.1] - 2026-11-19

### Changed
- 沒設難度的首領題改算難度 3：打中一下 15 分（原本算難度 5、25 分），說服檢定 DC 12。

## [0.97.0.0] - 2026-11-19

### Added
- Give the boss rage phase its own chiptune melody and bass line.
- Show a timing song's name and YouTube artwork on the big screen.
- Let the host drag a timeline to play the big screen's video from any point.

### Fixed
- Let the host decide when to stop a YouTube answer reveal, instead of stopping at the question clip's end.
- Stop the big screen's YouTube player just before the video ends, so YouTube's end screen of other videos never shows, and turn off annotation cards.
- Allow longer complete AI narration lines (the prompt asks for 24 characters, lines may run to 34), so far fewer fall back to the scripted line, and guide the narrator away from gore and misleading retry or flee lines.
- Keep the narrator from naming a next team while a boss phase card or buzzer phase takes over.
- Keep answer reveals to a short result line and wait until the next step before speaking the narration.
- Show the narration line the voice is reading, so the words on screen match the words heard.
- Keep the big screen's narration up to date when its tab is in the background, and drop a stale voice line when the tab comes back.
- Restore background music after a replayed answer video ends in a buzzer phase.

## [0.96.0.0] - 2026-11-19

### Added
- The how-to-play intro grows from 4 to 7 pages: new pages teach the classes, the persuasion check (擲骰檢定) and the crit die, each with a small picture and a short owl line (#367).
- The bank can pin this game's boss: the bank editor's boss menu has 「🎲 每場隨機」 plus each boss, and works while room monsters are drawn. A new optional `randomBoss` field stores it; banks without it keep following `randomMonsters` (#367).

### Changed
- Player and big-screen text says 「擲骰檢定」 instead of 「DC」: the screen's chip reads 「🗣️ 說服擲骰檢定 12（+3）」, and the die's result line matches (#367).

### Fixed
- The boss room on the big screen's map strip draws this game's actual boss (drawn or the bank's), not a fixed slime king (#367).

## [0.95.0.0] - 2026-11-19

### Changed
- Multi-field music questions in the buzzer phase (for example song title and singer) now need every field right to count as a hit. A team that gets only part of it is out for the round, and the song stays open to the others until one team gets every field. If every team has answered and nobody got every field, all teams buzz again in a second round, which the big screen marks 「第二輪・最後一次搶」. If the second round also ends with nobody all right, the answer is revealed and the team with the most right fields over both rounds scores, the team that answered first on a tie. That team takes one heart per right field and a share of the reward. The other part-right teams take no hearts and score nothing. The host page shows the round and each part-right team's count. (#369)

## [0.94.0.0] - 2026-11-19

### Changed
- Buzzer phase: the team that answers right now picks only the next question's category on its phone (the type buttons moved to the host page). Every timing question counts as one category, 卡點題. (#370)
- Buzzer phase: when the host closes the reveal before the team has picked, the next question waits, hidden, until the team picks a category or the host presses 「▶ 下一步」. Nobody can buzz meanwhile, and the big screen says the team is picking. (#370)
- The host's 「指定題目」 list in a buzzer phase is grouped by category, with the team's category first. (#370)

## [0.93.0.0] - 2026-11-19

### Changed
- 首領題打中的分數改成照難度算：難度 1–5 各得 5／10／15／20／25 分（原本一律 10 分），沒設難度的首領題算難度 5。暴擊、偷襲、廚師和戰士擲到 1 的扣分都跟著這一下的分數算。題庫編輯器拿掉「每打中一下 N 分」，改寫這條規則。
- 節奏預設：內建題庫改成 6 間房、難度 1／2／2／3／3／4（加起來等於進王門檻 15），首領第 1 階段 8 顆心；新的空白題庫首領 8 顆心，編輯器新增的階段預設 20 顆心。

### Fixed
- 寶箱開出美味料理時，那道菜也記進隊伍的菜單，頒獎和後記不再少一道（#371）。

## [0.92.2.0] - 2026-11-19

### Fixed
- 聽歌排序題的 A、B、C、D 項目預設依字母排列，重答保留上次順序。
- 排序答錯時大螢幕明列隊伍送出的順序。
- 搶答隊伍送出的文字立即顯示在大螢幕，包含多欄位答案；同步更新中英文規則。
- 搶答隊伍送出打字後手機斷線，保留搶答權等主持人判定，別隊不能看著大螢幕上的答案再搶。

## [0.92.1.0] - 2026-11-19

### Changed
- The owner's reply checks (Traditional Chinese, no questions left in the reply text) now run as a fixed-rule Stop hook script, `scripts/stop-lint.mts`, instead of three model-judged prompt hooks that kept blocking on vague "not enough evidence" verdicts.

## [0.92.0.0] - 2026-11-18

### Added
- 魔王搶答階段：答對的隊伍在手機上選下一題的題型（聽歌、卡點、影片、看圖、填空，只列這個階段有的），沒有時間限制，主持人按 ▶ 前都能改；題目用完的題型變灰、不能選。大螢幕顯示「下一題：某題型」。手機只收到題型名稱和還有沒有題目，看不到題目或答案 (#321)
- 主持人頁看得到隊伍選了什麼，也能自己按題型，或按「指定題目」直接換成某一題；主持人選了之後隊伍就不能再改。主持人的題目清單每題多標題型 (#321)

## [0.91.0.0] - 2026-11-18

### Added
- In the lobby, each team picks its team colour on the phone (#320): eight swatches, each the team's own hero in that colour. A colour another team already took is locked and shows that team's name, and the first pick wins. A joining team gets the lowest free colour, so nobody has to pick, and the colour is fixed once the game starts. A team waiting to join late can pick too. The big-screen lobby, the map pawns, the turn ribbons, the timing screen, the fortune and award cards and the podium all draw each team in its own colour.

### Changed
- The boss is now wine (`--boss`, `#8e1f3a`) instead of red, so the red team never looks like the boss. This covers the boss buzz band, the host ribbon during the boss fight, the map's boss room and HP bar, the boss hearts, its name and 暴走 chip, the 「地城主」 tag in the boss room, the phase-card and 「首領出現！」 titles, the entrance band, the rage outline and the heartbeat and parry edges. Wrong answers, alarms, countdowns and the map's turn marker stay red. The hearts after a team eats a dish stay bright red.

### Fixed
- Removing a team in the lobby no longer changes the colour of every team after it: a team's colour is its own now, not its place in the list.

## [0.90.1.1] - 2026-11-18

### Fixed
- 法師擲到 20 公開整個答案（或刪光錯的選項）後，這題現在算已公布答案：之後通常不會再發給別隊（題庫很小時才可能再出現），下一場也排在沒公布過的題目後面。原本這題沒被答對就離開的話，可能再發給全場都看過答案的隊伍。
- 頒獎台冠軍是廚師時，王冠不再疊在白色高帽上，改戴高一點；其他職業的王冠位置不變。

## [0.90.1.0] - 2026-11-18

### Added
- Design for a read-only canary bank key, so the live canary could play a chosen bank without the owner key (`docs/designs/canary-bank.md`, #317). Not built yet.

### Changed
- `npm run canary:live` reports `CANARY BROKEN` when a round checked no question: every answering step was skipped by the host (`skipped:`) or was a card (`passed:`). The round prints `ROUND r<n> FAIL verified nothing`, which the Canary workflow copies into its issue comment. (#316)

### Fixed
- 主持人頁在大螢幕揭曉答案時，題目卡不再同時顯示下一隊的答案：答案欄等按「下一題」後才出現，題目卡標「⏭ 下一題（揭曉完才出題）」，主持人不會念錯答案。
- 說服成功（怪物讓路）不再算打倒：這隻怪物下次出場還是原本的樣子，不換造型、不加稱號 (#340)。
- 主持人把廚師在選擇題或排序題的答錯改成答對時，答對骰照現場算：擲到 20 先加暴擊的一半再 ×2，跟現場答對一樣是 3 倍。盜賊擲到 20 也照現場分開四捨五入 (#342)。
- 大螢幕：廚師或已偷襲的盜賊在選擇題、排序題擲暴擊骰時，跟填空題的答對骰一樣照段位上色、寫出段位，例如紅色的「4 小失敗：🍳 料理 ×0.8」(#346)。

## [0.90.0.1] - 2026-11-17

### Fixed
- 職業骰擲到 20 或 1 也算進 🎲 大成功王和占卜師的「擲出最多次 20／1」：法師的技能骰、牧師的祈禱骰、答對骰（填空題的、改成答對的）都算 (#341)。

## [0.90.0.0] - 2026-11-17

### Changed
- 職業技能改成擲骰：戰士、法師、牧師、盜賊、廚師用能力都擲一顆 d20，五個職業同一套四段：1 大失敗、2–6 小失敗、7–19 成功、20 大成功。骰子和其他骰子一樣在大螢幕滾 2 秒，結果列寫點數、段位和效果。
- 法師施法看骰子：選擇題刪 0／1／2／全部錯的選項，填空題給沒有／字數／第一個字／整個答案，排序題給沒有／沒有／第 1 個／整個順序；小失敗把次數退回。每隊每題只能施法一次，不管擲到幾點。
- 牧師祈禱擲骰：1–6 沒回應（次數照扣，換下一隊），7–19 這回合再答一次，20 再答一次而且次數不扣。
- 盜賊偷襲答對時看答對骰：1 和 2–6 沒有加成（2–6 退回次數），7–19 獎勵分 ×1.5，20 獎勵分 ×2、首領扣 3 顆心。
- 廚師不再每次多 20%：答對時看答對骰，整題獎勵分 ×0.1／×0.8／×1.3／×2，料理卡寫「（廚師 ±N）」。
- 戰士擲 7 以上算答對，拿八成；擲 20 雙倍；擲 1 答錯還扣掉這題整題的獎勵分（扣到 0 為止）。
- 每個職業一場都是 3 次（廚師沒有次數）。
- 幸運藥水也能用在法師的技能骰和牧師的祈禱骰。
- 主持人把廚師或已偷襲的盜賊改成答對時，房間當場擲一顆答對骰，照這顆骰子給分（只改分數，盜賊擲 2–6 也不退次數）；戰士只看骰子，改判不會動戰士的結果，抽屜那列也沒有改判鍵。

## [0.89.2.0] - 2026-11-17

### Fixed
- 正式站的定時健康檢查（canary）改版後一直失敗：大廳設定收進「修改 ▾」之後，它找不到「開始前播放玩法說明」。現在它會先展開設定再取消勾選；關 ⚙ 更多時只按抽屜裡的「關閉」；某一步失敗後收尾，也會先關掉沒關的抽屜再結束冒險（原本按 Esc，抽屜不吃 Esc）。遊戲本身沒有改。

## [0.89.1.0] - 2026-11-17

### Fixed
- After a correct answer, the owl no longer names the next team and its monster while the big screen still shows the answered room. That line now comes after 下一題, once the screen shows the next team's room. If the host sends that team to the boss room first, the line names the boss. A restart during the answer reveal still says the line.

## [0.89.0.0] - 2026-11-17

### Added
- 大廳的「⚙ 更多」多了「🎯 校正喇叭」：大螢幕放 8 聲嗶（只有聲音，畫面不閃），每支加入的手機出現一顆大按鈕跟著按，按下後大約 12 秒主持人頁顯示「建議延遲 N ms」。按「套用」才會寫進卡點題的喇叭延遲，「取消」什麼都不改。按的人太少會說「按的人太少，再試一次」，按得不齊或延遲超過 0.7 秒會說「量不出來」。
- 大螢幕還沒開聲音、🎵 關著，或「大螢幕試播影音」還在跑時不會開始，主持人頁會說要去點哪裡。兩台大螢幕都開著時只有一台會嗶。

## [0.88.0.0] - 2026-11-17

### Changed
- 主持人頁變清爽：手機一個畫面就看得到題目、答案、判題鍵和各隊狀態。少用的按鈕搬進 ⚙ 更多，抽屜分成隊伍、修正・改判、開局準備、節奏、地城主旁白、大螢幕和其他幾區。
- ⚙ 更多的「隊伍」區每隊都有自己的角色造型，指定下一題、給幸運藥水、交給新手機都在這裡。主頁只留下一隊的「指定下一題」。
- 計分板改成兩欄小卡，職業、叉路、偷襲、神諭、藥水和已指定的題目都縮成小圖示。
- 大螢幕加料（⚡👹🌑 等）收進頁首的「⚡ 加料 ▾」；螢幕變暗時加料列會一直開著，方便關掉。手動節奏開著時，頁首會標「⏸ 手動」。
- 大廳的遊戲設定收成一行摘要，按「修改 ▾」才展開；入場密碼和題庫檢查搬進 ⚙ 更多的「開局準備」。地城主旁白面板也搬進 ⚙ 更多。

## [0.87.0.0] - 2026-11-17

### Added
- 說服擲到 20 時，怪物沒倒下，而是分出一樣不傷身的食材下鍋：史萊姆分一塊果凍、蘑菇分一把孢子、不死火鳥給一顆溫熱的蛋。圖鑑每隻怪物都有自己的分享料理，料理卡和上菜旁白會寫「{怪物}送的{食材}」，飽足感和平常答對一樣。

### Fixed
- 填空題說服擲到 20 時，題目從沒出現，揭曉卻還公布答案。現在大螢幕、手機和主持人頁只寫「🗣️ {怪物}被說服，讓路了」和「✅ {隊名} 說服成功 +N」，不帶題目、答案、詳解或影片；剛好是打倒首領的最後一擊時，擲 4d20 的那幾秒也不會出題。主持人在擲骰前就判答對時，揭曉照舊公布題目和答案。

## [0.86.0.0] - 2026-11-17

### Added
- 大螢幕大廳右下角多了「🗣 旁白聲音」：列出這台電腦瀏覽器的所有中文語音，每個都能試聽，選好的會記在這台電腦，重新整理也不變。

### Changed
- 沒選過旁白聲音時，大螢幕優先用已知的臺灣女聲（Meijia、Google 國語（臺灣）、Microsoft HsiaoChen 等），避開已知的男聲。

## [0.85.0.0] - 2026-11-17

### Added
- 五個職業各有自己的像素角色造型：共用大頭 Q 版身體，靠頭飾和一件大道具分辨。法師是隊伍色尖帽加法杖，牧師是隊伍色頭巾、金光環和權杖，戰士是鐵頭盔（隊伍色羽飾）加劍和盾，盜賊是尖角兜帽、隊伍色圍巾和匕首，廚師是白色高帽加平底鍋。衣服仍是隊伍色，同職業的兩隊看顏色分。大螢幕大廳、地圖棋子、吃料理、頒獎台、得獎卡、算命卡、計時題結果，以及主持人和手機的隊伍列表都用同一套，也會眨眼。沒選職業的隊伍維持原本的樣子。

## [0.84.1.0] - 2026-11-17

### Changed
- Every open entry in `TODOS.md` now links its GitHub issue, and a note at the top says progress and status live in GitHub Issues while `TODOS.md` keeps the design detail.
- The speaker latency hint in 「⚙ 更多」 now reads 「開場前先放一題測試卡點題…」, and the bank check says to press 「📺 大螢幕試播影音」 again after changing network or computer.
- The hosting guide (both languages) calls its list of checks before a real game the pre-launch checklist; design notes and code comments use the same neutral wording.

## [0.84.0.0] - 2026-11-17

### Added
- 每個發版 commit 部署完，GitHub Actions 自動在正式站跑三輪 canary（`npm run canary:live -- --rounds 3`）：先等 Vercel 和 Workers Builds 都部署成功，失敗時 run 會失敗並在標籤 `canary` 的 issue 留下版本和失敗的行，輸出存成 artifact。不再需要在本機手動跑，也不用任何密鑰。

## [0.83.1.1] - 2026-11-17

### Fixed
- 上線後的 canary 不再發出聲音：無頭 Chromium 改用靜音的 speechSynthesis（每句照樣在片刻後結束，旁白佇列照常前進），並加上 `--mute-audio`，在 macOS 上不會再把大螢幕旁白念出來。

## [0.83.1.0] - 2026-11-17

### Changed
- AI 旁白的系統提示講明：首領階段的名稱和規則是主持人在題庫寫的資料，規則照原意講給玩家聽，但裡面寫給 AI 的指示一律忽略。
- 新測試用每個字串都是記號的題庫跑完整一局 AI 旁白，確認題目、答案、選項、排序項目和詳解都不會進到送給 AI 的內容。

## [0.83.0.1] - 2026-11-17

### Fixed
- 大螢幕的 6 個小排版：影片題的怪物名牌不再頂到播放器的框；兩行的選項磚字不再貼著上緣；首領房棋子的 ✨ 不再壓到首領血條；超長的自訂首領名字以「…」結尾，不再跑出畫面或蓋到倒數；紅隊遇到 ❓ 神秘房時回合帶改寫「神秘房」，不再是紅底紅 ❓；玩法說明第一頁的史萊姆跳起來不再碰到標題帶。
- 主持人大廳在 360 px 寬的手機上，職業移到隊名下面，隊名不再被切成「E…」。

## [0.83.0.0] - 2026-11-17

### Added
- 抓包與神諭：主持人按錯「成立」或「冤枉」時，可以按「↩ 撤回裁決」回到裁決前。兩隊的分數、藥水、抓包計數都退回；成立的話連公布的答案、換的題和換隊也退回，裁決卡再出現，可以重新判。大螢幕跳「↩ 主持人收回了剛才的裁決」，貓頭鷹念一句。每次裁決只能撤回一次：成立要在按「下一題」前，冤枉要在下一個判題或動作前。房間重開後不能撤回，裁決照舊。

## [0.82.6.0] - 2026-11-17

### Fixed
- 打中首領但沒打倒時，大螢幕的揭曉不再提早換成下一隊的房間：背景、怪物和名牌、樓層牌、受擊動畫和環境音都留在剛剛答題的地方（首領房就留在首領房），按「下一題」才換。沒有料理的房間怪物、🚨 抓包成立的揭曉也一樣。
- 頒獎的 AI 念名台詞：隊名很長（約 14 字以上）時不再一定改用腳本台詞；兩隊名字互相包含（例如「火龍」和「火龍隊」）時，念到本隊不再被誤判成提早念出別隊，念出後面名次的隊伍照樣會擋下。
- 頒獎時玩家取的隊名不再放進 AI 的系統指示，只放在事件資料裡，惡搞隊名比較難帶偏後記。

## [0.82.5.0] - 2026-11-17

### Fixed
- 上傳 HEVC（H.265）編碼的 MP4 影片時，伺服器直接退回並說明要轉成 H.264（附 iPhone 改成「最相容」的設定路徑），不再收下一支很多瀏覽器放不出來的影片。只認影片軌的編碼標記，標題或註解裡寫了 hvc1 不會被誤擋。
- 站長可以用 `GET /api/bank/media-sweep` 列出 R2 裡沒有任何題庫、舊版備份或待刪清單用到的檔，`POST` 把它們排進待刪清單，照常等寬限期後才刪；不直接刪檔，手動放進 bucket 的檔不動，有題庫讀不懂或清理正在跑時拒絕。
- 題庫編輯器：題庫在別處被刪、「另存成新題庫」建好了但存檔失敗時，再按一次會存進剛建的那份，不再多建一份空的題庫。

## [0.82.4.0] - 2026-11-17

### Fixed
- 手機鎖定答案被房間拒絕或連線斷掉時，立刻顯示「沒送出，再按一次」，不用再等 3 秒。
- 手機的題目橫條最多 5 行，更長的題目在橫條裡捲動，本機題庫的長題目不會把「鎖定答案」或「下輪再答／逃跑」推到螢幕外。
- 房間只剩 1 題時，答錯後逃跑又抽到同一題，上次刪掉的選項會清掉，從頭開始答。
- 房間重啟時先檢查存檔裡刪掉的選項和等待重答的資料，壞掉的存檔不會讓房間卡住。
- 大螢幕的選項方塊改成純顯示元素（不再是按不了的按鈕），字母塊放大到規格的 30px。
- 檢查前端程式有沒有洩漏答案時（`npm run check:bundle`），很短的選擇題答案（例如「6 個」）只比對完整字串，不會再把介面上剛好含有這幾個字的句子誤判成洩漏。

## [0.82.3.0] - 2026-11-17

### Security
- 加入密碼猜錯的限制改成按連線來源（IPv4 位址，或 IPv6 位址的前 64 位元）分開算：一個來源每分鐘猜錯 10 次只擋它自己，其他隊伍照樣能用正確密碼加入；整個房間另外每分鐘最多 20 次錯，很多來源一起猜也要 8 個多小時才猜得完 4 碼密碼。房間只在記憶體裡記加鹽雜湊過的 IP，不存原始 IP，也不寫進紀錄。現場共用同一個 Wi-Fi 的手機通常 IP 一樣，還是共用一個計數。

## [0.82.2.0] - 2026-11-17

### Changed
- 部署後檢查 `npm run canary:live` 現在每種題型都過得去：選擇、排序、填空（含說服骰）、圖片和影片題、記憶題、搶答題和多欄聽歌題都照答案答對；卡點題和放不出來的聽歌搶答題由主持人跳過，印 `note="skipped: ..."` 不算壞掉。神秘房、占卜師、叉路和首領階段卡也都會走過去，首領被打倒時剩下的步驟略過。
- 新選項 `--turns N`（每輪玩 N 個回合）和 `--boss`（開始後把 `CANARY-1` 送王房）。它仍然不帶金鑰、只玩預設題庫；部署指南寫了怎麼用測試金鑰在本機放進別的題庫來試。

## [0.82.1.1] - 2026-11-17

### Fixed
- 大螢幕首領階段卡上，16 到 20 顆心的首領名牌不再滑到旁白框的「地城主」標籤底下，首領名字完整露出；暴走中最寬的名牌也不會超出畫面右邊。

## [0.82.1.0] - 2026-11-17

### Fixed
- e2e 測試更穩：每個 spec 在每個測試開始前，都會關掉前面測試留下來的瀏覽器分頁（主持人、手機、大螢幕），不再一路累積拖慢後面的測試。
- 幸運藥水的「取消」檢查變確實：按取消後，確認主持人頁沒有送出給藥水的訊息，大螢幕和手機也都沒出現藥水；只有按確定的那一次真的給了藥水。
- 站長金鑰的 e2e 測試先等房間連上線再送金鑰，避免 CI 剛開機時連線慢、還在「連線中…」就判定失敗。

## [0.82.0.0] - 2026-11-17

### Added
- The big screen's question, the owl's narration box and the event-room and fortune panels sit in a stone frame with iron rivets, and every A–D option (on the big screen and on phones) is a wooden board with iron nails and an iron letter plate. Each option state still reads by its face colour plus its label (已選, 🔒, ✓, ✕), and a long question still shrinks to fit above the boards.
- `/screen?frames=0` takes the frames off one big screen without a deploy. To turn them off everywhere, delete `px-frames` from `<body>` in `app/layout.tsx`.

## [0.81.0.0] - 2026-11-17

### Added
- The big screen's dungeon is lit by torches. Two torches stand beside the question panel (and beside the lobby's campfire), and their light falls on the wall in banded steps; the rest of the room sits in a darker ambient that is about as bright as the old scene under 🌑, or brighter. The boss room is the darkest room.
- The room is built, not flat: rough stone in four shades with cracks, a deep stone arch with a raised iron portcullis, chains (vines in the water rooms), cobwebs in the corners and two skull niches beside the arch.
- The dungeon goes deeper floor by floor: rooms 1–2 are 入口石牆, 3–4 are 苔蘚水道 with a water channel, 5 on are the new cold blue-grey 幽暗深淵. During a question the panel shows a chip such as 「地下 3 樓・苔蘚水道」 next to the difficulty (none in the boss room).
- The live map is a cross-section of black rock: each reached room is lit in its own floor's stone, and the way not reached yet is solid dark instead of clouds. It lifts one step once the boss door opens.

### Changed
- To bring back the old look: set `DUNGEON_ART = false` in `lib/pixel-art.ts` and deploy, or, without a deploy, open the big screen as `/room/CODE/screen?art=classic#s=…` (that screen only; phones and the host page keep the new look). The host guide says the same under 出狀況時.

## [0.80.4.0] - 2026-11-17

### Fixed
- A connection that still looks open but is dead (the venue AP quietly dropped an idle link, or a laptop slept for a moment) is now noticed. After 15 seconds with no message from the room, the page sends a small ping. After 45 seconds with no answer, it reconnects by itself and shows 「連線中斷，重新連線中…」. The ping does not keep an idle room awake, and nothing runs while the page is hidden or resting.
- The big screen's 「畫面出錯了」 page now reloads by itself after 5 seconds, at most once a minute. A page that crashes on every load tries again about once a minute. Host and phone pages keep the 「重新載入」 button only. After the reload the big screen needs one tap for sound.
- The game-log download (`GET /api/game-logs`) takes `from` and `to` (inclusive dates or ISO time prefixes, UTC) and `before` (exclusive, for the next page). The owner can now get the 11/21 games even after more than 1000 newer games are stored. A value that is not a date gets 400.

## [0.80.3.0] - 2026-11-17

### Added
- e2e checks for this week's features: the big screen's 「⏸ 遊戲暫停中，等隊伍連回」 line, the 「主持人重新連線中」 banner on the big screen and a phone (and that it goes away when the host page is back), 🌑 螢幕變暗 dimming the big screen and turning off again, 「下一個是我們！」 while an answer is on show, the lobby's 進王門檻 menu (10/12/15) reaching the game, and 取消 on the 🧪 給藥水 confirm giving nothing.
- Unit tests for the ❓ room result line and for the join password kept in sessionStorage.

### Fixed
- The e2e test 「screen TTS: LOBBY (room reset) cancels in-progress speech」 no longer fails now and then on CI. Pages that earlier tests opened stayed open for the whole shard, still connected and busy, and the extra load could hold up the second phone's roster for more than 5 seconds. `narration-tts.spec.ts` now closes them before each test.
- `scripts/eslint-config.test.ts` gets 30 seconds per test, because loading the ESLint config can take longer than 5 seconds on a busy machine.
- The unit tests for the team-id fallback on insecure (http) pages now really reach that fallback. Before, an id kept by an earlier test answered for them, so they passed without running it.

## [0.80.2.0] - 2026-11-17

### Added
- **After a deploy, one command plays a real game on the live site.** `npm run canary:live` opens a room as a host, puts it on a big screen, joins two phone teams, answers one question, checks that the big screen and the other phone update, passes the turn and ends the game. It prints one line per step and page with timings and console errors, then `CANARY HEALTHY` or `CANARY BROKEN`, and exits non-zero when broken. `--rounds N` plays more games, and `--base URL` points it at a preview or local site. See the post-deploy check in the deployment guide.

## [0.80.1.0] - 2026-11-17

### Fixed
- When every team's phone is offline, the host page and the big screen now say 「⏸ 遊戲暫停中，等隊伍連回」 instead of going blank, and the host page points to 「交給新手機」.
- After a cleric prays on a multiple-choice question, the host page says the team prayed and is answering again, labels the button 「現在再答」, and no longer warns that the team looks stuck.
- A pairing code from 「交給新手機」 disappears from the host page once a new phone uses it, or once 5 wrong tries cancel it.
- The phone's correct-answer line and the thief's armed line use the same score word as the rest of the game (飽足感), not 「分」 or 獎勵分.
- The lobby's 「題庫：」 label is readable on the dark background.
- 「🧪 給藥水」 asks the host to confirm first, so a mistap does not give the potion to the wrong team.

## [0.80.0.0] - 2026-11-16

### Added
- The host page's effect pads gain a third button, 🌑 螢幕變暗. One press dims the big screen (a black layer at 40%), another press brings it back. It works only while a game is playing and no question clip plays: ▶ on a clip turns the dim off, and the game's end, the podium and 回大廳 turn it off too. A reloaded or reconnected big screen comes back dimmed. The dim hides while a transition (doors, boss entrance, last sprint) is on screen. The button has its own one-press-per-second limit, separate from ⚡ and 👹.

## [0.79.1.0] - 2026-11-16

### Changed
- Every scripted narration line now fits the 22-character dialogue box (with a 4-character team and a 3-character monster), so the big screen never wraps or cuts a line. 57 older lines were rewritten shorter with the same meaning, for example 「🚨 {caught}抓到{team}偷問 AI，換一題！」. Chest feasts and rotten food still say 飽足感, and halved rewards still say 一半. A new unit test checks every scripted line.

## [0.79.0.0] - 2026-11-16

### Added
- Player phones keep the screen awake (Screen Wake Lock, asked again when the page comes back), so a team that waits several turns no longer locks its phone, drops offline and has its turn skipped. A browser without it, or one that refuses, sleeps as before.
- A team's phone vibrates once the moment its turn opens and it can answer (where the browser can vibrate; Safari on iPhone cannot).

### Fixed
- While the last answer, an event room's result, a fortune's effect card or a boss phase card still holds the room, the next team's phone says 「下一個是我們！」 (we are next!) instead of 「輪到我們了！」 (our turn!), since it cannot answer yet.
- The lucky potion's small print names the die it doubles: 「答對時的暴擊骰擲兩次取高」 on a multiple-choice or sort question (a warrior also reads 「戰士的答題骰不算」, the warrior's answer die does not count), 「說服檢定擲兩次取高」 on a fill-in question. The drunk line on the team card says the same.

## [0.78.1.0] - 2026-11-16

### Fixed
- The big screen's smallest text is easier to read from the back of the room. The live map's team tags are 16px (were 12px), with wider pawn slots so tags never touch, and the 🔒 / ✕ team label on a multiple-choice tile is 20px (was 15px). On a video question's narrower tile the label gives up more of its width, so a long option still fits its two lines. The turn ribbon beside the map now stops at 360px, so a full 8-team map still fits on screen.

## [0.78.0.0] - 2026-11-16

### Added
- When the host page drops during a game, the big screen and every phone show 「⏳ 主持人重新連線中…請稍候」 after about 8 seconds, and clear it once the host is back, instead of silently freezing. A reload or a quick reconnect shows nothing; no timer stops and nothing moves on by itself.

## [0.77.0.0] - 2026-11-16

### Added
- The host picks the boss threshold in the lobby: 「進王門檻」 10, 12 or 15 progress points (15 stays the default). A lower one makes a game with many teams shorter. The room keeps it in the game, so a server restart keeps it, and it cannot change once the game starts. The host page's progress, its meter and the 「⚙ 更多」 send-to-boss line show the chosen threshold.
- Teams without a class get a reminder, never a forced pick: the host lobby marks them 「未選職業」, 開始遊戲 asks 「還有 N 隊沒選職業」 in the same confirm as the small-bank warning, and the phone lobby shows one line under 「不選」.

## [0.76.2.0] - 2026-11-16

### Changed
- **A changelog note can no longer cut the GitHub Release notes short.** CI now refuses any `## ` line in a `changelog.d/` note, not only a `## [x]` version heading, and asks for `### ` instead. Before, a `## Notes` line made the release notes drop it and everything after it in that version.
- **Release commits show the release app as their author.** The automatic release commit now uses the GitHub App's own bot name and user id, so GitHub shows its avatar and links to it. If that lookup fails, the commit keeps the old fixed name and the run prints a warning.
- **The health check also looks for unused code and shell script mistakes.** `npx knip` finds unused files and exports, and `shellcheck -S warning scripts/*.sh` checks the shell scripts. Two unused exported types were removed so knip starts clean.

## [0.76.1.0] - 2026-11-16

### Fixed
- The host's 「沒人答對，換下一題」 (nobody got it, next question) on a boss-phase timing question that is the phase's last unrevealed one now uses it up instead of bringing the same question back, so a question the big screen cannot play no longer traps the host. An earlier phase ends and its next phase starts, and the last phase moves on to questions already revealed. Before, the host could only end the game. A round that closes with no tap still brings the question back for a replay.

## [0.76.0.0] - 2026-11-16

### Added
- The host lobby has 「📺 大螢幕試播影音」: the keyed big screen loads every video and sound in the bank (YouTube, Instagram explanations, uploaded video and audio) once, muted and out of sight, and the host page shows progress, then lists the questions whose clip would not play there (YouTube refuses embedding, the video is gone, it failed to load, it has sound but no picture, or it did not load within 20 seconds). You find out before the event which clips the venue's big screen cannot play, not at rehearsal.

## [0.75.3.0] - 2026-11-16

### Fixed
- Big screen: a boss music question's reveal with two or three answer fields lists them beside the video, so the boss health bar no longer covers the video.
- Big screen: a narration line too long for two rows is set smaller while a video is up, so the monster nameplate and the 地城主 tag no longer cover the video's bottom edge.
- Big screen: an Instagram explanation's nameplate sits on the narration box like a YouTube one, and the embed ends above it, so its control bar stays visible.

## [0.75.2.0] - 2026-11-16

### Fixed
- On the big screen, a question video, a memory clip or an answer video is no longer covered at the bottom: the monster's nameplate (and the boss's health bar) steps down onto the narration box while a video is up, a reveal's 「答對」 line moves beside the video, and the YouTube controls stay visible.
- On a memory question the host no longer sees 「○○隊好像卡住了」 before pressing play: the stuck timer starts once the clip has ended and the teams can see the question.
- The host's team list shows a score past the boss threshold as 15/15 instead of 16/15.
- On the podium, 「最後一擊」 keeps the team name on one line; a long name gets smaller and ends with ….

## [0.75.1.0] - 2026-11-16

### Fixed
- On the big screen, a question three or more lines long no longer covers the top of option tiles A and B. The question's text shrinks (from 30 px down to 16 px) until its panel ends above the tiles, above the video between them on a video question, and above the persuasion or sneak-attack chip over the monster. A question too long to fit even at 16 px still reaches past them.

## [0.75.0.0] - 2026-11-15

### Added
- **戰士擲骰有自己的音效。** 戰士擲骰代替答題時，大螢幕播兩下戰鼓加一聲金屬撞擊聲，不再和暴擊骰、說服檢定共用同一個骰子聲。
- **記憶題出題時有提示音。** 記憶題的影片、聲音或圖片結束、題目出現的那一刻，大螢幕響一聲短鈴，在看手機的人也知道要看題目、倒數開始了（跟著 🎵 音樂開關）。

## [0.74.2.0] - 2026-11-15

### Fixed
- 題庫編輯器：儲存被擋下而跳到有問題的題目時，不會再被底部的儲存列擋住；題目很長時直接捲到空白的欄位，手機和電腦都一樣。
- 題庫編輯器：刪掉一題再按「復原」，題庫回到和存檔時一樣，就不再顯示「有還沒儲存的修改」。
- 題庫編輯器：題庫在別的分頁或裝置被刪掉而存不進去時，可以按「另存成新題庫」，把畫面上的修改存進一份新題庫，不會丟掉。

## [0.74.1.0] - 2026-11-15

### Fixed
- **The bank editor shows the times and link you are about to save.** With every question open, switching to a copied bank or pressing 還原草稿 used to leave a YouTube question's link and start/end times showing the bank before it, while the new values were what got saved.
- Saving into a bank someone deleted in another tab or device now says so in Chinese, instead of an English error with the bank's id.
- A page holding one question reads 「第 11 題」, not 「第 11–11 題」.

## [0.74.0.0] - 2026-11-15

### Added
- The bank editor lists each question as one line (number, kind, question, answer, media mark, ⚠ when a save is blocked); tap it to open the whole question, or use 「全部展開」. A search box finds questions anywhere in the bank and opens the one you pick.
- Each question has a ⋯ menu: move up or down, move to another difficulty or boss phase (places a save would refuse are greyed out with the reason), copy, and delete. A delete can be undone from the save bar (for example 「已刪除難度 2 第 5 題 · 復原」).

### Changed
- Changing a question's kind keeps its answer where it fits: a fill-in answer becomes the correct option, the correct option becomes the fill-in answer, options and sort items carry over. The editor asks first only when something typed, or the marked correct option, would be dropped.

## [0.73.0.0] - 2026-11-15

### Added
- Question bank editor: the save button sits in a save bar fixed to the bottom of the screen, which says whether there are unsaved changes; a tab with unsaved changes shows a 「●」.
- Question bank editor: a refused save opens the tab and page of the problem, outlines the question in red and shows the message above the save button and on the question; 「下一個 ▸」 walks through every problem, and a fixed one disappears without saving again.
- Question bank editor: unsaved edits are kept as a draft in the browser (never the owner key). The next load of the same bank offers 「還原草稿」 or 「捨棄」, and warns first when the bank was saved elsewhere after the draft started.

### Changed
- Question bank editor: messages name the group, number and start of a question (「難度 2 第 12 題「…」」, or 「（空白題）」), never an internal id or an upload key. Empty fill-in answers and boss phases with no questions are caught before the server, and a server refusal is shown in Chinese with the question's place.
- Question bank editor on a phone: the 「題目」/「詳解」 labels no longer wrap into a vertical column, the media buttons are one row that scrolls sideways, the correct option has a big radio and a green outline, and answer fields and their buttons wrap. The owner key box is labeled 「站長金鑰」 and shrinks to one row once a bank is loaded; the remaining English messages are in Chinese.

## [0.72.1.0] - 2026-11-15

### Changed
- The question bank editor shows each difficulty tab and each boss phase 10 questions at a time. Pager rows above and below the list show 「第 11–20 題，共 34 題」, the previous and next buttons and the page numbers. Each question carries its number in the group, adding a question opens its page, and a save error names the group and the number (for example 「難度 1 第 12 題」).
- A stored YouTube video shows in the editor as its full `https://www.youtube.com/watch?v=…` link. The bank still stores the id, and every paste form still works.

### Fixed
- The editor's question text and text explanation fields wrap long text over several lines in place of one long scrolling line. A pasted line break becomes a space, as before.
- The question type menu keeps its own height in place of stretching to the height of the row.

## [0.72.0.0] - 2026-11-14

### Changed
- 職業平衡（2026-11-13）：戰士擲骰 10 以上才算答對（原本 9），法師一場 3 次（原本 4 次），廚師每次拿分多 20%（每 10 分多 2 分，原本 15%）。
- 職業能力在魔王搶答階段都不能用：廚師在搶答階段（搶答答對、卡點題最接近的隊伍、尾刀的 4d20）也不再加分。手機選職業的說明一起改。
- `scripts/balance-sim.ts` 補上叉路兩扇門、逃跑・換房、排序題、卡點題、搶答階段的暈眩、拿著的藥水和搶錯，可以照活動題庫的比例跑（`TEXT=0.1 SORT=0.25 HP2=20 TAP=0.03`）。

## [0.71.0.0] - 2026-11-14

### Added
- 卡點題揭曉時，大螢幕在影片下面畫一條時間軸：標出目標那一拍和每隊按的位置（隊伍顏色、「早／晚 0.12」），最準的隊伍標記放大。時間軸自動放大到大家按的那一帶（目標前後 1～2 秒），太早的按釘在左端。
- 揭曉後一秒，大螢幕自己把歌跳回目標前 2.5 秒用正常速度重播一次，播放頭跟著走（扣掉喇叭延遲，配大家聽到的聲音），經過每隊的標記；主持人那時按著 ⏸ 就等 ▶ 才重播。原本蓋住影片的揭曉表改成放在影片旁邊。卡點題揭曉時大螢幕放不下詳解，文字、圖片、YouTube 詳解改在手機上看。

## [0.70.1.0] - 2026-11-13

### Fixed
- 卡點題：首領房裡在線的隊伍只要全部暈眩過一次，這一回合暈眩的隊伍就一直能按。以前唯一沒暈眩的隊伍短暫斷線又連回來時，暈眩隊伍已經按的會在收回合時被悄悄丟掉；現在照算，主持人按 ⟲ 或換題才重新算。手機的按鈕和伺服器改用同一條規則。

## [0.70.0.0] - 2026-11-13

### Added
- 首領的搶答階段可以放「卡點題」：大螢幕放歌，每隊手機按一次，按得最接近關鍵那一拍的隊伍打中首領，其他隊照誤差拿 +3／+2／+1，揭曉時大螢幕列出每隊早或晚幾秒。按的時間照大螢幕實際播到哪裡算（手機和大螢幕都跟房間對時），不是照誰的訊息先到。
- 主持人頁顯示卡點題已按幾隊、大螢幕播放時鐘有沒有，卡住超過 3 秒會提醒；揭曉後顯示誤差中位數和「把延遲改成 X ms」，「⚙ 更多」可以設喇叭延遲。
- 題庫編輯器的搶答階段多了「卡點題」題型：目標秒數、label、跟著按、±0.05 微調、從目標前 3 秒試聽。有卡點題的題庫存成格式 12；「檢查題庫」會對目標太靠近片段開頭和 YouTube 卡點題亮黃燈。
- 卡點題的規則：已按的隊伍收回合前斷線，那一下不算（主持人頁的已按數同時扣掉）；首領房裡的隊伍全部都被暈眩時，誰都可以按；開著第二個沒在放的大螢幕分頁，不會搶走播放時鐘。

## [0.69.0.0] - 2026-11-13

### Added
- 題目可以標成「🧠 記憶題」：先看再出題。題目的 YouTube、上傳影片、上傳聲音播放時，或圖片顯示題庫設的秒數（3–60 秒）時，大螢幕和手機都不顯示題幹、選項、排序項目或欄位名稱；播完才出題、開始作答倒數，影片或圖片收起來不能重播。填空題（含多欄位）、選擇題、排序題和首領搶答題都可以用。記憶中不能作答、用職業技能或搶答；手機不顯示記憶題的圖片。
- 主持人頁在記憶中有「⏭ 直接出題」：大螢幕放不出來或想提早出題時按。主持人頁看得到完整題目和答案，作答倒數寫「⏱ 記憶完後開始倒數」。
- 題庫編輯多了「🧠 記憶題（先看再出題）」勾選框，圖片多一格「顯示幾秒」；讀題庫時檢查記憶題的設定，錯誤訊息寫出怎麼改。「檢查題庫」把沒設結束秒數的 YouTube 記憶題列成黃色。用到記憶題的題庫格式版本是 11。

## [0.68.0.0] - 2026-11-13

### Added
- 主持人可以在開場前按大廳的「🩺 檢查題庫」：房間先重新載入目前的題庫，再檢查每一題，列出紅（現場會壞：YouTube 不給嵌入或被刪、上傳的檔案不見、大螢幕讀不到上傳檔、舊題庫存檔檢查不過）和黃（沒辦法確認、HEVC 影片），每列寫出是哪一題。只送給按的那個主持人頁，不帶答案、網址或影片 id。

## [0.67.1.0] - 2026-11-13

### Fixed
- 主持人在「⚙ 更多」的改判清單按剛判錯那一列的「改成答對」時，如果「↩ 改判答對」還能按，現在會照答對往前走（進度、能力、料理、旁白都算），按鍵寫著「改成答對（照答對往前走）」；以前只會加分，還把「改判答對」關掉。

## [0.67.0.0] - 2026-11-13

### Added
- 主持人「⚙ 更多」的「修正」可以直接設定分數：每隊「−5」和「+5」中間多了一格數字和「設定」，輸入 0 到 9999 的整數就把獎勵分（飽足感）設成這個數字，不動進度分；被拒絕時打的數字還在，修正區會顯示原因。
- 「修正」下面多了「改判（已判過的題目）」：列出這一局每一次判題（第幾題、題目、隊伍、答對 +N／答錯），每列一顆「改成答錯（−N）」或「改成答對（+N）」，可以再改回來。只加回或扣掉那一次的獎勵分，進度、王的血、輪到誰、能力和答對答錯次數都不動。判對的 N 是那次實際加的分；判錯的 N 是那裡答對的基本分（房間獎勵或王的每擊獎勵，廚師加分成）。分數最低到 0，扣掉多少改回來就加回多少；同一題後來答對的列會標「這題後來答對了」。每一下都記在旁白紀錄和對局紀錄（`fixes` 的 `set`、`rejudge`），伺服器重啟後還在，大螢幕和手機看不到清單。

## [0.66.0.0] - 2026-11-13

### Added
- 主持人頁「⚙ 更多」多了「修正」，判錯時用：每隊獎勵分「−5」「+5」（最低 0，不動進王房的進度分）、有次數的職業能力次數「−1」「+1」（0 到這個職業開局的次數加上事件房送的次數），拿著幸運藥水的隊伍可以「收回🧪」。同一顆鍵 0.4 秒內連按只算一下。大螢幕不播動畫也不出旁白，只換數字。每一下都記在旁白紀錄（`kind: "fix"`）和對局紀錄（每隊 `fixes`）裡，伺服器重啟後還在；修正會關掉「改判答對」，遊戲結束後不能再修正。

## [0.65.0.0] - 2026-11-13

### Added
- 房間氛圍：遊戲中大螢幕依舞台上的房間播程式合成的環境音，滴水、風聲、營火三種輪流，換房間時約 1.5 秒淡入淡出。首領房、玩法說明、擲先攻和大廳沒有。環境音照聲音分層表：🎵 關著時不響，影片題播放中和搶答後暫停時靜音，旁白念出來時壓低。
- 揭霧一刻：隊伍走進還沒有人到過的房間時，大螢幕地圖上那間房先蓋著雲，約 0.6 秒後（答對音效之後）雲被吹散、響一聲開門聲、房間亮一下。影片播放中、搶答等主持人判定時或有轉場橫幅時不播，出題不會等它。亮的那一下算在每秒最多 3 次的閃光上限裡；開了「減少動態效果」時沒有雲、不動，房間只靜態變亮。
- 主持人頁「⚙ 更多」多了「大螢幕聲音」三個開關：🎵 音樂、🔊 旁白語音、🌧 環境音，預設都開，每台大螢幕都跟著，大廳裡就能設。設定存在房間裡，大螢幕重新整理或重新連線後照樣套用。🌧 關掉只關環境音。

### Changed
- 大螢幕右下角的 🎵 音樂、語音開關拿掉了，改由主持人在「⚙ 更多」設定；大螢幕上只留開聲音的操作（大廳大鈕、「👆 開聲音」、第一次點擊）。第一次點擊也會預熱旁白語音，主持人之後打開 🔊 不用再去點電視。主持人關掉 🎵 時，主持人頁黃字改說「大螢幕的 🎵 音樂關著：到 ⚙ 更多 打開」。

## [0.64.0.0] - 2026-11-13

### Added
- 法師、牧師、盜賊用能力時，大螢幕有自己的一刻：邊緣亮一下職業顏色，怪物上方跳出「{隊名}・🔮 魔法！」「✝️ 祈禱！」或「🗝️ 偷襲！」，各有自己的音效；廚師的料理卡出現「（廚師 +N）」時有一個小音效。共用每秒 3 次的閃光預算，減少動態時只換靜態顏色，大螢幕播影片時不出聲，不延後出題也不動倒數。

## [0.63.0.0] - 2026-11-12

### Added
- 主持人加料鈕：主持人頁最上面多一排 ⚡ 雷聲、👹 低吼兩顆大鈕，往下捲也停在頂端。雷聲讓大螢幕邊緣白光一閃加一聲雷，低吼讓畫面震一下加一聲低吼；🎵 關著也會響，大廳裡就能按來試音。房間每秒最多算一次，只轉給用大螢幕網址開的大螢幕；影片題播放中兩顆鈕變灰，大螢幕也不會在自己播影片時插進效果。閃光和首領效果共用每秒 3 次的上限，開了減少動態就只有聲音和淡淡的邊緣顏色。🌑 螢幕變暗依站長決定先不做（TODOS.md）。

## [0.62.0.0] - 2026-11-12

### Added
- 首領戰自動多了四個氣氛效果，主持人不用按任何東西，也不改規則和計時：
  - 首領登場：畫面暗下 0.5 秒再轉淡，首領的黑色剪影亮起、名字砸下，加低音轟鳴。題目和倒數照常看得到，不延後出題。
  - 首領房答錯：首領蓄力、格擋、反擊，1.4 秒內演完（在紅格停的 2 秒內），不扣隊伍的血；答錯音效在反擊結束時才響。
  - 首領房有作答倒數時，最後 5 秒的滴答換成越來越快的心跳，畫面邊緣跟著泛紅。
  - 目前階段的血剩三分之一以下時首領暴走：音樂停半秒，換成更快、有鼓聲的版本，首領抖動、描紅邊，名牌旁出現「🔥 暴走！」。換階段時回到一般音樂。
- 大螢幕的閃光有共用上限：整個畫面任意 1 秒內最多閃 3 次；開了「減少動態效果」時不閃也不震，改成靜態顏色。

### Changed
- 首領第一次上大螢幕時，原本的黃黑警報橫幅換成新的首領登場畫面（警報聲照舊）。

## [0.61.0.0] - 2026-11-12

### Added
- 大螢幕大廳中央多了「點一下開啟音效與氣氛」大鈕：按一下就打開聲音，同時打開 🎵 音樂和語音並記住，會響一聲叮咚確認。遊戲中途大螢幕還沒被點過時，右下角出現「👆 開聲音」。
- 主持人頁在遊戲中，只要沒有一台大螢幕聲音就緒，頂端就顯示黃字「大螢幕還沒開聲音」；就緒時自動消失並短暫顯示「🔊 大螢幕聲音已就緒」。故意關 🎵 時可以按「知道了」收起。沒有大螢幕連著時也會提醒。

### Changed
- 大螢幕的聲音改成分層混音（音樂、王戰效果、主持人效果、環境音），各層在影片題、搶答暫停、旁白時的音量照設計的聲音分層表。關掉 🎵 不再關掉整個聲音引擎。判分音效只要聲音已打開、🎵 開著就會響，不必等背景音樂開始播。

## [0.60.0.0] - 2026-11-12

### Added
- 站長可以存多份題庫：題庫編輯器能新增（空白或複製預設題庫）、切換、改名、刪除自訂題庫，每份各自有版本衝突檢查。原本那份成為「預設題庫」，內容不變、不能刪。
- 主持人大廳「開始遊戲」上方多了「題庫：」選單。自訂題庫只給輸入過站長金鑰的主持人選，伺服器也會擋。

### Changed
- 等待刪除的媒體檔清單改存新的位置，清理時會看所有題庫，只要還有一份在用就不刪。回滾到舊版時，清單裡的檔不會被刪（可能留下沒刪的檔，見 TODOS.md）。

## [0.59.0.0] - 2026-11-12

### Added
- 題庫可以上傳影片和聲音：題目欄和詳解欄都能選「影片」（MP4，H.264／AAC）或「聲音」（M4A、MP3），每個檔案 25 MB 以內。上傳時有進度條和「取消」，上傳完在編輯器試播，瀏覽器放不出來會用紅字說明。
- 大螢幕用原生播放器從頭播到尾，主持人用 ▶ ⏸ ⟲ 控制；聲音題蓋著音樂卡，算聽歌題；影片或聲音詳解在公布答案後播放在題目影片的位置。檔案網址只送到主持人頁和帶金鑰的大螢幕，手機拿不到。
- 題庫格式升到 10，只有用到上傳影片或聲音的題庫才存成 10。

### Changed
- 上傳 API 的錯誤訊息改成中文並說明怎麼修；編輯器上傳中的按鈕改顯示「上傳中…」。

## [0.58.2.0] - 2026-11-12

### Added
- `.claude/rules/owner.md` holds the owner's rules for Claude Code sessions in this repo, in three groups: auto-blocked, AI-checked and guidance only.
- `.claude/settings.json` hooks: a PreToolUse hook (`scripts/rules-guard.mts`) blocks commands and file writes that match a section A rule (local e2e, bare `git stash`, claude-in-chrome tools, permissions edits, personal info in committed files, `VERSION`/`CHANGELOG.md` edits) and says which rule and why; three Stop prompt hooks send a reply back once when it is not in Traditional Chinese, asks a question without AskUserQuestion, or asks more than one thing.

## [0.58.1.1] - 2026-11-12

### Fixed
- 首領房輪流答題時，填空題答錯選「下輪換題」現在真的會換題（主持人預選的題目優先），跟選擇題、排序題一樣，不會再卡在同一題。選擇題或排序題沒鎖定、主持人從卡住列按「下輪換題」時也一樣會換題。搶答階段不變；戰士擲骰失敗和牧師祈禱後重答仍是同一題。

## [0.58.1.0] - 2026-11-12

### Changed
- 自動蓋版把多個 changelog 片段併成一段時，同名的 `### Added`、`### Fixed` 等小標題只出現一次，照 Keep a Changelog 順序排；CHANGELOG 和 GitHub Release 不再一段裡重複十幾次同一個小標題。

## [0.58.0.2] - 2026-11-12

### Changed
- Design docs and TODOS.md no longer point at files under the owner's home folder or carry the owner's local user name: the 62 local-only paths now read `[owner-local]/…`. A code comment uses the neutral `shortcut:` tag.

## [0.58.0.1] - 2026-11-12

### Changed
- TODOS.md lists two follow-ups for the automatic version stamp: merge repeated `###` headings inside one release section, and link the release commit's author to the stamp app.

## [0.58.0.0] - 2026-11-12

### Added
- 🚨 抓包與神諭 (catch and oracle), against players quietly asking an AI on their phones. Off by default; the host turns it on from 「⚙ 更多」, the big screen shows a red-and-black banner once and the owl reads the rules. Each team then gets 🔮 1 public oracle and 🚨 2 catches for the game; a late team let in while it is on gets them too.
- 🔮 公開問神諭: on its own turn, before sending or locking, a team may ask the oracle in public. A correct answer on that question pays half the base reward (like a persuasion natural 1 or a curse, never a quarter), and the question cannot be caught. The big screen and host page show 🔮 on the question; the oracle follows the question through 下輪再答.
- 🚨 抓包: a waiting team (one already in the boss room included) may report the answering team once per question per turn. Everything on that question is held and the countdown stops until the host rules on a ruling card (keys 7 / 8). 成立 (upheld): the question scores 0, the big screen shows its answer, the team is made to flee to a new question one difficulty lower, loses 10 (never below 0, not counted as a flee), and the reporter gains 15. 冤枉 (false alarm): the reporter loses 10 (never below 0) and the answering team gets a lucky potion, or 10 when it already holds one. Switching off, the game ending or sending the accused to the boss room cancels a catch and refunds it.
- The game log records each team's oracles and catches (filed, upheld, false alarms, cancelled) and how many times the switch went on. Rules in `docs/rules.md`, design in `docs/designs/anti-ai-cheating.md`.

### Changed
- The version now goes up by itself after every merge. Each pull request still adds a `changelog.d/` file, which must now open with `bump: micro`, `patch`, `minor` or `major`. When it lands on main, the new `stamp.yml` workflow folds the files into one CHANGELOG section, raises exactly that one part of the version (the parts after it reset to 0), and pushes the release commit as a dedicated GitHub App, the only actor allowed past main's rules. A `minor` or `major` release then gets its GitHub Release. Before, the version only moved when someone opened a release pull request by hand, so 36 entries waited unreleased after 0.57.0.0. The rules are in `changelog.d/README.md` and `docs/development.md`.
- Release runs no longer share one queue, so a newer run can't cancel a pending `X.Y.0.0` release.

### Fixed
- The ❓ fork browser test has 60 seconds, like the other long walkthroughs. When the fortune teller came up, her intro, pick and effect card pushed it past the 30-second default.

### Changed
- CI now runs on GitHub's `ubuntu-26.04` runners instead of `ubuntu-24.04` (all workflows; still a pinned label, not `ubuntu-latest`).

### Fixed
- Bank editor: while an image upload is in flight, the whole editor locks like it does during a load or save (fields, 載入題庫 and 儲存全部變更; the buttons read 圖片上傳中…). An upload that lands after a load no longer writes into the newly loaded bank, one that lands during a save no longer has its new image replaced by the old one (leaving the new file orphaned on R2), and a tab switch or a deleted phase or question during an upload can no longer misplace its image.
- Bank editor: a load that hangs gives up after 15 seconds and unlocks the editor with an error, instead of staying at 載入中… forever; an image upload gives up after 120 seconds (上傳逾時，請再試一次) so it can't lock the editor forever.

### Added
- Boss questions can each have their own difficulty (1–5). The bank editor shows a 難度 menu on every boss question; left alone it is 5, as before. A phase deals its questions easiest first (same difficulty keeps bank order; in a replay from the lobby, last game's questions go last within their difficulty), and the persuasion check's DC follows the question's difficulty. Questions in the ordinary banks have no menu, because their difficulty is the bank they sit in.

### Changed
- The bank format is now 9. A bank with a boss question marked with a difficulty is stored at 9, so a rollback to an older version makes the editor read-only and new rooms use the bundled default bank until the newer version is back, instead of dropping the difficulties; other banks keep their old format.

### Added
- The host page warns above 開始遊戲 when the bank may be too small for the teams in the lobby: a room difficulty has fewer questions than teams. The same game may then repeat questions or deal another difficulty's questions. 開始遊戲 then asks for one more confirmation. The bank editor shows the same warning above its save button, sized for 8 teams, and still saves. The room sends the host only question counts, never questions.

### Added
- 叉路 (a fork): where a team used to draw an event room, it now comes to a fork. On its next turn the big screen walls up the middle arch and shows a door in a doorway on each side, marked only 左門 and 右門, with a 15-second clock and a neutral fork opening line in the narration, and the team picks one with two big buttons on its phone that stay on screen. Which side hides ⚔️ 怪物房 and which ❓ 神秘房 is drawn by the server at every fork and sent to no screen, the host page included. ⚔️ is the room's monster and question as usual; ❓ draws an event and applies it at once, giving up the room's reward and progress. No pick in 15 seconds opens the ⚔️ door. The host cannot pick for the team. Every choice plays a 1.5-second door opening that names only the opened door's room; the other door dims unnamed, and a ❓ result shows only after the opening. Other phones read that the team is hesitating at the fork, the host page shows the seconds left, and the map marks a team waiting at a fork with 🚪. The game log records each fork's side, the room behind it, and whether time ran out. Rules in `docs/rules.md`, design in `docs/designs/branch-fork.md`.

### Removed
- The event room's single phone button and the host's 「替{隊名}按」 button: ❓ opens the event in the same press.

### Changed
- The host's bank-size warning no longer counts room questions against teams × 9; it warns, and 開始遊戲 asks for one more confirmation, only when a room difficulty has fewer questions than teams.
- The narration and the podium title call event rooms 神秘房.
- CLAUDE.md routes architecture questions to /autoplan.
- The title on the big screen and the phone reads 🔀 叉路！: the pixel font's 11-pixel 「岔」 read as a different character.

### Fixed
- A room whose last narration had more than three lines (a fork line, a potion, a buzzer reopening appended to it) no longer loses its save on restart; appended lines stop at 20, the most a save restores.

### Changed
- **Fill-in questions roll the persuasion check first, and the question comes after.** Until the team has pressed 「🎲 擲骰說服」 and the die has stopped, the big screen and the phones do not show the question, its picture or its video. The big screen says 「{隊名}：按手機上的「🎲 擲骰說服」，擲完才出題」 and the phone has only the roll button, with the line 「必擲・不花次數・過了給第一個字」. The host page still shows the question and the answer, and the host can still judge at once.
- The answer countdown for a fill-in question starts when the question appears, not when the turn starts. There is no clock during the check, so it no longer covers the 「擲骰說服」 sign on the big screen.
- The mage's 「看答案第一個字」 is offered only after the check, and only when the check gave no first character. The warrior's roll already waited for the check.
- In the boss room the wrong-answer choice 「下輪再答」 reads 「下輪換題」 (with 「先換下一隊」 on the phone), on the phone and on the host buttons: the boss brings a new question there. Other rooms keep 「下輪再答」.
- The narrator's lines after a wrong answer say the team answers again next round, to match 「下輪再答」. The rules use the same words.

### Added
- 逃跑・換房 (flee, switch room): after a wrong answer a team can now pick 「重答」, 「逃跑・同房」 (the old 逃跑, renamed) or 「逃跑・換房」. 換房 lowers the difficulty and deals a new question like 逃跑, and the team stays at the same room number with no points, but it faces another monster: a different room monster of this game at the same difficulty, or another room monster from the catalog when there is none. Beating it cooks its dish and counts it in the catalog; leaving the room brings the map's monster back. It is on the phone, the host's stuck row (key `4`), the host's 答錯 row and a cleric's fill-in wait (key `5`). The boss room keeps its one 逃跑. The narrator has its own lines for it, and a phone that still sends the old `flee` works as before. Guide in `docs/rules.md`.

### Added
- 美食節目／生物學家口吻 (foodie narration): about three narrator lines in ten now judge a monster as an ingredient, with a straight face, for example 「輪到紅隊。史萊姆看起來很有嚼勁。」 and 「貓頭鷹已經在翻食譜了。」. Food talk comes only when a monster or the boss comes on, when a monster is beaten and when a dish is eaten; a wrong answer, a flee and a die roll keep the adventure tone. Scripted narration does not say two food lines in a row, except when a chest dish follows a food line. The AI prompt asks for the same share and limits, and is told the catalog's edible part of a beaten monster (for example 「外膜」) so it can comment on it; the dish is still named only once it is served. Guide in `docs/hosting.md`, design in `docs/designs/monster-cuisine.md`.

### Changed
- A beaten monster that will be cooked now draws its scripted line from 10 lines (13 with the edible part) instead of 3, so a scripted game repeats itself less.

### Added
- 🔮 占卜師 (the fortune teller): a ❓ room can now bring the fortune teller. The big screen shows a crystal ball for about 3 seconds and names a condition (most natural 20s, most natural 1s, most flees, most potions, most wrong answers, most correct answers, most mystery rooms, most kinds of dish, most terrible dishes), then a fortune pizza with a 15-second clock. The drawing team picks an effect on its phone — ✨ blessing, 💀 curse, 🧪 potion, 🙇 tribute, 🎁 relief or 💫 stun — for every team the condition fits, itself included; time-out picks at random. The picked slice lights for a second, then an effect card names the matching teams until the host presses 下一題. Who matches is sent to no screen before the card, the host page included. The host can press 「立即隨機」 2 seconds past the deadline if the clock never fired. Manual pacing, restarts and a disconnected drawer are handled. Rules in `docs/rules.md`, design in `docs/designs/fortune-teller.md`.
- 💫 暈眩 (stun): a stunned team loses its next turn, or sits out the next buzz question (cannot buzz, counts as out), whichever comes first; the map shows 💫 and the narration says the skip.
- Per-team counts of natural 1s, correct answers and wrong answers (a wrong answer counts only when the team answers again next round), kept in the game log with each team's fortunes.

### Changed
- ❓ draws one of three scenes, one third each: the chest (feast or terrible dish, half each), the 神秘雕像 statue (blessing or curse, half each), or the fortune teller. The spring, the fairy and the old 大吉/中吉/凶 lot are no longer drawn.
- 女神的寵兒 and 詛咒磁鐵 count a fortune's blessing or curse for every team it hit.

### Added
- An answer's explanation can be an Instagram video (a public post or Reels link). At the reveal the big screen shows Instagram's official embed in a tall box of its own; someone at the screen clicks it to play, since the embed lets no page start or stop it. The host's ▶ asks for that click (「👆 點影片開始播放」 on the big screen), ⏹ and ⟲ reload it. Once it is clicked the background music goes silent, back after the optional length or at the next question. Phones say 「▶ 詳解影片請看大螢幕」, and the link goes only to the host page and the keyed big screen. The bank editor offers Instagram in the explanation slot only, with a length field, a preview and a note that the posting account's name shows. A bank with an Instagram explanation is saved as format 8. Design in `docs/designs/instagram-explanations.md`.

### Added
- 中途加入 (late join): a team that joins after the game started is no longer turned away. Its phone shows 「等主持人讓你們加入…」 and may pick a class meanwhile; the host page shows 「🚪 <隊名> 想中途加入」 with 「收這隊」 and 「不收」 under the team rows. A team let in starts in the first room, goes last in the turn order (no 擲先攻), and starts level with the team in last place: the lowest 飽足感 (reward) and the lowest progress any team has. 「不收」 tells the phone 「主持人這場沒有收你們的隊伍」. Once any team is in the boss room nobody is let in: waiting phones show 「這場快結束了，等下一場」, and 「回到大廳」 puts them in the next lobby. Waiting teams count toward the 8-team limit and survive a server restart. Guides in `docs/rules.md` and `docs/hosting.md`, design in `docs/designs/late-join.md`.

### Changed
- A new phone that opens the room after the start now finds the 「換了手機？輸入主持人給的配對碼」 input on the waiting screen, not on a refusal screen.

### Added
- 手動控制停頓 (manual pacing): the host page header has a 「自動｜⏸ 手動」 switch between the room code and 「⚙ 更多」, usable at any time. In 手動 the pauses the room used to time itself wait for the host: the 擲先攻 rolls and the order, the reveal after 公布答案, every die (crit, persuasion check, warrior, kill), a boss miss, the boss's phase card, a fork's 15 seconds and its door opening, and the start of the podium. The host page shows 「⏸ 停在這裡：…」 with what comes next, and 「▶ 下一步」 (keyboard `1` or Enter) moves on. At a fork the step is the same as time running out. The answer countdown still runs. Switching back to 自動 runs the held pause again from its start. The mode is saved with the room. Guide in `docs/hosting.md`, design in `docs/designs/manual-pacing.md`.

### Changed
- Every text on the phones, the host page, the narration and the rules now writes 叉路 and 叉路口 with 「叉」, as the big-screen title already did.

### Added
- The narrator now mentions the audience. When at least two different waiting teams react during one team's turn, with at least 3 taps in all and at least 2 of the same reaction, the next judged narration adds a middle line about the team that tapped it most, for example 「藍莓在後面噓聲四起……」. It never names the team up next, never comes on two judgments in a row, on the game's last line or in a buzzer phase, and a line the host queued takes its place. Scripted narration draws from 8 lines per reaction (each 22 characters or fewer), none naming the team on turn or hinting at the result; the AI prompt gets a short rule (no hint that the reaction is about a right or wrong answer) and the reacting team and mood as quoted data, nothing about the question. Reactions still score nothing, are not saved and never change whose turn it is. Design in `docs/designs/audience-reactions.md`.

### Added
- Players can add the phone page to their home screen. Opened from the icon, it runs full screen with no address bar, so it is harder to close by mistake. The site now has a web app manifest with the slime icon at 192px and 512px. An icon added from a room's phone page opens straight back into that room. On an iPhone the icon does not share data with Safari, so a team that joined in Safari counts as a new phone there; the hosting guide says how to recover. There is no service worker and no offline cache, so a phone always loads the current version.

### Added
- Videos played after the answer is revealed turn on Chinese captions: the question's video shown at the reveal on the big screen, and a video explanation on the big screen and on phones. A video's Traditional Chinese captions come first, then other Chinese captions, then YouTube's auto-translation to Traditional Chinese; a video with no captions shows none. Captions stay off while a question is being answered, so a music question cannot show its lyrics or title. This uses YouTube features that are not public: if they stop working, the video still plays without captions.

### Changed
- A room now closes 6 hours after the host first starts a game, even while a game is on (it used to be forgotten only after 24 hours with no action, and every action pushed that back). It closes the same way as before, with close code 4002; the notice on every screen now gives the reason as 「已到房間的使用時間」 instead of 「太久沒有動作」. The 2-hour idle rest is unchanged. The start time is saved with the room, so a server restart does not restart the clock; a save from before this dates the room from its last action.

### Added
- With 15 minutes left, the host page (only the host page) shows 「房間再 15 分鐘關閉」 and a 「延長 1 小時」 button. Each press moves the end 1 hour past the current one and the warning comes again before the new end; it can be pressed again and again up to 24 hours from the first start, then shows 「已達上限」. The extension is saved with the room. Guide in `docs/hosting.md`.

### Added
- The host page shows the big screen link as a QR code. Press 「顯示大螢幕 QR」 under the link and scan it with the device that drives the TV or projector, so nobody has to type the 36-character key with a TV remote. The QR holds the room's screen key and is for the big screen only, so it stays closed until you ask for it.

### Changed
- The room now listens only to a big screen that was opened with the host page's link or QR. A page opened with only the room code at `/room/<code>/screen` still shows the whole game, but the room ignores what it reports. It cannot start a video question's answer countdown, mark narration lines as read, raise the host's 「影片無法播放」 warning, or take one of the two places a full room keeps for big screens. Before, anyone with the room code could do all four from their phone.

### Fixed
- A big screen whose connection dropped just as a question video ended now tells the room again after it reconnects, so that question's answer countdown still starts.

### Fixed
- AI narration comes back by itself after an outage. Three timeouts in a row used to switch it off for the rest of the night; now it tries once a minute, and the host page's 「AI 旁白已暫停」 notice goes away when a line comes back. A refused key still stays off until the host applies a new one.
- The red 「伺服器重新啟動」 notice goes away after 10 seconds instead of staying on the TV for the rest of the night.
- The host page no longer shows the big-screen key in the link text, where a photo of the host's phone could read it. The link and the QR still carry it.
- A phone back from the lock screen (after 10 seconds or more), or back online, reconnects at once instead of possibly sitting on a dead connection.

### Fixed
- Image cleanup no longer deletes an image that a save put back into the question bank while the R2 delete was running: such a save is refused (400, upload the image again) instead of saving a bank whose image is about to disappear.
- A stored bank whose `version` is present but not an integer is now unreadable (read-only) instead of being read as version 1, which a save at version 1 would have overwritten. A missing `version` still reads as 1.
- Image cleanup that waits because the stored bank is unreadable or outdated now writes an `image_cleanup_deferred` log line.

### Fixed
- While a boss phase card is up, the host page no longer shows the next question's id (for example `題目 p2a`) with its answer. The question line reads 新階段的第一題（按「下一題」後出題）, and the answer appears once 下一題 deals the question.
- A boss phase name holds at most 12 characters and its rule at most 40, so the phase card on the big screen keeps to one title line and two rule lines and no longer covers the boss in its new look. The bank editor caps both fields and says why a longer one cannot be saved. The cap is checked on save only: a stored bank over it still loads and plays, and saves once the name and rule are shortened.

### Fixed
- **After 送王房, the narrator names the boss.** When the host sends the team on turn to the boss room, the big screen's narration adds a new 「輪到…」 line naming the boss. Before, the last line still named the monster of the room the team had left. Sending a team that is not on turn adds no line.

### Fixed
- If the team on turn has not rolled its fill-in persuasion check after 15 seconds, the host page shows the stuck row with 「🎲 替{隊名}擲骰」, and the room rolls the check for that team.
- A fill-in that ends before its question is shown (a natural 20, or the host judging early) now shows the question next to 「正解：…」 on the screen and on the phones, so players learn what they answered.
- The thief's 偷襲 on a fill-in waits until the question is up: the phone hides the button before the check, and the room refuses a crafted press with check_needed.
- A cleric's prayer retry now gets its own narration line (聖光降臨, answer again now) instead of the 「下一輪再答」 line. The LLM narrator is told the same.

### Fixed
- Host page on a narrow phone (360px): a team's row no longer cuts the team name to two characters. The name and scores take the first row, and 指定下一題, 給藥水 and 交給新手機 fit the second.
- Host page: the manual-pacing panel 「⏸ 停在這裡：…」 no longer leaves one character alone on the last line. What comes next drops to its own line whole. 「大螢幕正在揭曉：…」 and the fork card break the same way, and the 「替…選・重答」 / 「逃跑」 buttons wrap into even lines instead of leaving one character on the last.
- Host page: the AI key fields stop at 256 characters, the longest key the room accepts.
- Host page: the 地城主旁白 row shows its whole summary (「3 句・念到第 2 句」) instead of cutting it off, and the question picker's 關閉 button no longer breaks into two lines under a long title.
- Host and player pages: the turn ribbon is a little smaller on a phone, so the boss fight's 「首領戰　輪到：」 no longer leaves room for only one character of the team name.
- Big screen: the result bar under the dice (擲先攻's order, the boss kill's sum, the warrior's and crit rolls) has space at its sides, so the text no longer touches the outline.

### Security
- The room now drops any WebSocket message over 4096 bytes before parsing it. The largest real message is about 2.5 KB, so players and hosts are not affected. A dropped message gets no reply and the connection stays open, the same as a message over the rate limit.

### Fixed
- After a dish is eaten, a dish served without a plate of its own (a bowl, a glass, a skewer) now leaves an empty plate at least 120px wide on stage, about as wide as the other dishes' plates. The squid's plate grows from 84px to 140px, and the ice, cotton candy and smoothie plates from 96px to 120px. Every other empty plate keeps its size.

### Fixed
- A room can no longer be used to test stolen Anthropic keys one after another. The room now checks at most 3 pasted keys a minute and 10 over its life (a server restart does not reset the count). Past that it refuses the key as "could not check this key" without asking Anthropic, so the reply says nothing about whether the key works. A host pasting a key once or twice is not affected: a mistyped key, a resend of the key in use, and the host page resending the key still being checked after a reconnect do not count.

### Fixed
- A reconnect no longer swaps the room back to the host's old AI key. When the host pasted a new key and the connection dropped before the room's answer arrived, the host page resent the old saved key, and every later reconnect flipped between the two. The page now resends the key it is still waiting on, under the same id, so the room keeps the new key, and a key whose check a reconnect interrupted is checked again instead of leaving the panel waiting with no message. The room now tells the host page which pasted key it refused (only the host page gets this, never the key itself), and the page stops resending that key. If a restarted room was left with no key, the page sends it the saved key back.
- A reconnect no longer restarts AI narration that stopped after repeated failures (for example, no credit left). Only pasting the key again restarts it.
- Pasting a bad key after a room restart no longer deletes the good key the host page remembered. The page forgets its saved key only when the room drops the key it was using.

### Fixed
- The question bank editor now says once, at the top of each bank tab and each boss phase, that the mage and a passed persuasion check show everyone a fill-in answer's first character or number (spaces, punctuation and symbols are skipped, a minus sign too; with fewer than two there is no hint), and to put a note such as 「約」 or 「（皆可）」 after the answer, not at its start, where it would become the hint. Screen readers read the line with each fill-in answer box. Buzzer phases, where neither can be used, do not show it. Judging and the bank format are unchanged.

### Fixed
- While a fork's ⚔️ door opens, the host page no longer shows the coming question's answer under the fork card. The answer appears with the question, once the door has opened.
- The bank editor says 「✓ 已儲存」 under the save button after a save that worked. Before, a successful save showed nothing. The line goes away on the next edit or load.
- A title shared by three or more teams reads 「等 N 隊」 with N as every team that holds it, as the narration does. The big screen's card used to count only the teams it did not name (「甲隊 乙隊 等 1 隊」 for three teams).

### Changed
- The room's 6-hour limit now counts from the host's first 「開始遊戲」, not from the room's first connection. Going back to the lobby and starting another game does not restart it, and the 24-hour cap on extensions also counts from the first start. A lobby that has never started a game has no 6-hour limit: it rests after 2 idle hours as before and is wiped after 6 hours with no action. Rooms already open under the first-connection rule keep the time they have, so nothing closes early at deploy.

### Changed
- The wrong-answer choice 「重答」 is now 「下輪再答」, with the line 「先換下一隊」 on the phone, so a team knows the next team goes first. This covers the phone, the host buttons, multiple-choice, fill-in, sort and the 逃跑・換房 choice. The cleric's 祈禱 says 「現在再答一次・剩 N 次」. Nothing about how the turn works changes.

### Fixed
- Host page on a phone: the judge buttons sit right under the question card, so the host no longer scrolls past the teams to judge. Once the game starts, the big-screen link and QR code move into 「⚙ 更多」.
- Host page: with the answer countdown on, 「好像卡住了／替○○選」 waits until the countdown reaches 0. With the countdown off, or while a clip has not ended, it still comes after 15 seconds.
- Phone: while another team's 神秘房 result is showing, the next team's ribbon says 「下一個是我們！」. It goes back to 「輪到我們了！」 once the host presses 下一題.
- Big screen: under 正解, one line says who scored: 「✅ 隊名 答對 +N 飽足感」.
- Phone: the potion button says 「下一顆骰子擲兩次取高」, and a sort question says 「按住 ☰ 拖曳排順序」.
- Phone game over: the old 正解 card is gone. Every team sees its place (🥇/🥈/🥉 第 N 名！, then 第 N 名・謝謝參與) and its score. The big-screen podium still shows the top 3.

### Fixed
- A player can no longer find the answer to a music question by looking up its video on YouTube. The room used to send every YouTube question's video id to every phone and to any page opened at `/room/<code>/screen`. It now sends the id only to the host page and to a big screen opened with the big screen link on the host page, which carries a new per-room screen key (`#s=…`).

### Changed
- Open the big screen with the full link shown on the host page. A big screen opened with only the room code still shows the game, but it says 「請用主持人頁上的大螢幕網址開啟」 at the top of the lobby and in place of a question video. The big screen remembers the key and removes it from its address bar, which the room can see. The link stays the same when the host page reloads and after a server restart; 回到大廳 keeps it too, and a room that expired and was opened again gets a new one.

### Fixed
- In a custom bank with fewer questions than teams, two teams that start on the same question no longer stay on it until one of them answers. Whenever a question may have come free (an answer, a flee, an event room, or a team walking or being sent into the boss room), one of the two moves at once to a free question whose answer nobody has seen. The team that answered that question wrong and chose 重答 keeps it; otherwise the later team in turn order moves. The team on turn, a team waiting on its 重答 / 逃跑 choice or on the host's judgment, and a team in an event room are never moved, and the host's queued pick for a team is kept for its next room. A freed question whose answer was already shown is not handed over, so the two stay together then. Banks with enough questions for every team are unchanged. The big screen and phones show only the question of the team on turn, so a moved team sees its new question on its next turn.

### Fixed
- A natural 20 on a persuasion check that a restart cut off is no longer won by a team in the next game after 回到大廳. One whose win failed (`roll_failed`), whose turn moved on during the beat, or that the host ruled on first is marked `dropped`, so a later restart no longer wins it.
- A lost natural 20 now waits 4 seconds after the last sound cue, so it no longer replaces that cue in the same moment.
- A phone that JOINs with a team id holding a colon now sees 「加入失敗」 (`invalid_team_id`) instead of nothing.
- A 下一句這樣說 typed in the game that ended and sent late, after 回到大廳, is refused (`stale_game`, shown on the host page) instead of being said in the next game.

### Fixed
- On the big screen, a multiple-choice or sort question with an image no longer covers its option tiles: the image stands over the monster, between the two tile columns.
- A multiple-choice or sort question with a YouTube video no longer covers its tiles: the tiles narrow and the 356×200 player stands between them. (At the reveal the player moves into the question panel and starts again from the clip's start, paused.)
- A correct reveal whose answer brings a video, an image or an Instagram clip hides the option and sort tiles, so the panel no longer grows over them. 「正解：…」 still names the answer.
- An Instagram explanation stands beside the answer instead of under it, so its play button no longer runs off the stage under the dialogue box.
- The answer clock no longer stays on 「⏰ 時間到」 when the next turn starts with the same time (host page, phone and big screen).
- A bank save refuses an image that is neither in the current bank nor waiting in the cleanup queue (it may already be deleted from storage), with 「圖片已過期，請重新上傳」.
- The bank editor's save conflict message is in Chinese: 「題庫在你載入後被別人存過了：先按「載入題庫」拿最新版，再改一次存檔。」

## [0.57.0.0] - 2026-11-09

### Added
- Waiting teams can react. A team whose turn it is not has four buttons above the narration box on its phone: 👏 鼓掌, 😱 好險, 😂 笑死 and 👎 噓～. A tap makes the emoji, with the team's name, rise on the big screen up the side walls for about 2 seconds, drawn behind the question, the options, the countdown and the narration box, so it never covers them. There is no free text. Each team can send one every 2 seconds, and the room passes at most 7 at once, so with 8 teams the other 7 can all react together. There are no buttons on a team's own turn, in a buzzer phase, during the intro or initiative, or while the phone is offline, and the server refuses reactions at those times too. Reactions score nothing and are not saved. `docs/rules.md` and `docs/designs/audience-reactions.md` have the details.

### Changed
- Pull requests no longer change `VERSION` or `CHANGELOG.md`. Each one adds a short file in `changelog.d/`, so two open pull requests never conflict on the version, and a green pull request can merge on its own (GitHub auto-merge). A release pull request sets the version and folds those files into the CHANGELOG. The rules are in `.gstack/ship-policy.json`, `changelog.d/README.md` and `docs/development.md`.

### Changed
- CI runs the browser tests in three parallel parts instead of two, so a pull request's checks finish in about 6 minutes instead of about 10. Every test still runs on every pull request and every push to main.

### Fixed
- The browser test for a returning monster's title no longer times out at random. It walks three rooms and took 25–29 seconds on CI, right under the 30-second limit, so it once ran out of time. It now has 60 seconds, like the other long walkthrough tests. A missing title still fails the test within 5 seconds.

### Fixed
- One connection can no longer slow a live game with a flood of messages. Each connection may send 30 messages at once and 10 more every second; the rest are dropped without a reply, which normal tapping never reaches. A refused message no longer makes the room serialize its whole state (question bank included) to save it.
- A script can no longer guess a short join password in minutes. The room takes at most 10 wrong passwords a minute; past that, every join that needs the password waits for the next minute, and the phone says 「密碼猜錯太多次，請等一分鐘再試」. An empty password (a phone that has not asked for it yet) does not count, and setting a new password lifts the lock at once.
- A connection the room closed, or one a reconnect replaced, can no longer keep acting if its client ignores the close; a reconnecting host page claims the host role again before it gets host-only messages; and a connection that errors without closing is now closed and cleaned up, so the phone or TV reconnects.

### Added
- **Boss music buzzer, part 2.** When every online team gets a song wrong, the same song opens again for everyone instead of moving on; only the host's 「沒人答對，換下一題」 changes it. The narrator says so (「都沒答對！同一首再搶一次！」).
- The team that buzzed can type its answer on the phone if it wants; the text shows on the host page next to 「搶到了」. Answering out loud still works, and the host still judges.
- The big screen's background music stays quiet from a buzz until the host judges, so the room hears the answer.
- When the big screen cannot play a YouTube clip, the host page shows a red warning and a 「🎤 現場放歌，開放搶答」 button: the host plays the song from their own phone or speaker and buzzing opens without the clip.
- Questions can carry an optional 「類別」 (category). In a buzzer phase the editor shows the field; after a right answer, the winning team's phone offers the categories that still have songs left, and the next song comes from the one it picks (it can change its mind until the host presses ▶). The big screen shows 「下一題：{類別}」. A bank with a category saves as bank format 6. Design: `docs/designs/boss-music-buzzer.md`.

### Added
- 🍲 The team now eats its dish on the big screen. A second after the dish is served, the eating team's hero hard-cuts in beside it and takes three bites, 0.4 s apart: 「啊嗚！」, then 「嚼嚼」 while it chews. At 3.8 s only an empty plate is left, with two hearts and a 「嗝～」 and one short rising sound (only with 🎵 on). Each bite is cut out of the dish's own pixels (`biteCells`) and never touches the plate or the steam. Reduced motion, and a screen opened or refreshed after the serve, show the empty plate at once. The boss's final dish is not eaten, and the podium timing is unchanged. See `docs/designs/eat-dish.md`.

### Changed
- After 🍲 上菜, 下一題 now unlocks after 4.8 s instead of 2.6 s (`SERVE_HOLD_MS`), so the meal finishes before the next question.

### Added
- The trailing team gets a comeback push when the boss door opens (⚔️ 最後衝刺). The first time any team enters the boss room, on a correct answer or sent in by the host, the team with the lowest 飽足感 still outside it gets a ✨ blessing (tied teams all get one): its next correct answer pays half the base reward extra, the same as the event room's blessing. It replaces a curse, does not stack on a blessing already held, and happens once per game. The big screen plays a purple 「⚔️ 魔王門開了！」 banner naming the blessed teams, with a fanfare when 🎵 music is on; the owl adds a line saying who walked in and who was blessed (not when the host sent the team in); the blessed team's phone shows 「✨ 你們拿到祝福！」 for 3 seconds and vibrates once. A screen or phone that connects later does not replay it. The boss alarm, if due at the same moment, waits for the banner to finish.
- The live map marks a team that holds a blessing or a curse with a small ✨ or 💀 on its pawn's name tag.
- The game log records which teams the sprint blessed (`sprintBlessed`).

### Added
- 🧪 幸運藥水：主持人頁每隊有「🧪 給藥水」，任何時候都能給，一隊一次一瓶（有了就變灰「🧪 已有」）。給的時候貓頭鷹多念一句「🧪 {隊名}拿到一瓶幸運藥水！」，地圖上的名牌角落出現 🧪，手機隊伍卡寫「🧪 有一瓶幸運藥水」。
- 輪到自己時，手機在「鎖定答案」或「🎲 擲骰說服」上方有「🧪 喝下幸運藥水」。喝下後，這題的下一顆暴擊骰或說服檢定擲兩次取高：大螢幕兩顆骰子一起滾，高的那顆亮起來。戰士的答題骰和首領的 4d20 不受影響。這一輪沒擲到骰時藥水會還回來。
- 對局紀錄每隊多記 `potionsGiven` 和 `potionsDrunk`；頒獎時喝最多藥水的隊拿「🧪 藥水成癮」（排在 🏃 逃跑大師後面）。設計見 `docs/designs/lucky-potion.md`。

### Added
- **Music questions can ask for 2–3 answers at once.** In a buzzer phase, a sound-only YouTube question can split its answer into named fields, such as 「歌名」 and 「歌手」. The bank editor shows 「+ 加答案欄位」 on those questions only. The buzzing team's phone shows one box per field; boxes may stay blank, but at least one needs text before 送出 (or the team just answers out loud).
- The host judges each field with ✓/✗ and then presses 送出判定. Each right field takes 1 HP off the boss, and the hit reward is paid in proportion to the fields right; the kill's 4d20 bonus is not scaled. Judge keyboard shortcuts are off on these questions, and 「↩ 重新逐欄判定」 reopens the per-field panel after a wrong call.
- The big screen marks each field ✓ or ✗ in the reveal and, on a partial answer, adds 「{隊名} 對 k/n：打掉 k 格血、獎勵拿 X%」.
- A boss phase can now have up to 60 HP. Above 20 the big screen draws an HP bar with the number instead of hearts. Raise a phase's HP when it holds multi-field questions.
- A bank with answer fields saves as bank format 7. Design: `docs/designs/multi-field.md`.

### Changed
- In a buzzer phase, what a team types goes to the host only; other teams' phones no longer receive it.
- The `minimatch` used by the TypeScript lint tooling is pinned to 11.0.1 or later.

### Changed
- **The narrator talks less on ordinary turns.** A plain correct answer, wrong answer or flee is now two lines: what happened, then whose turn it is. The atmosphere line is kept for the opening, boss hits, a new boss phase, the boss kill, event rooms, a natural 20 or 1, and the game's last line. A turn with a host-queued 「下一句這樣說」 line still has three lines, with the host's line second. The AI is also asked for shorter lines (22 characters, down from 28).
- **Scripted lines repeat less.** Each kind of event now has 10 atmosphere lines instead of 4, and a room monster has 10 handoff lines instead of 5. Every line of a set plays once before any repeats, and the same line never plays twice in a row. A few lines that said one thing twice are gone.

### Fixed
- When the AI writes more lines than a turn needs, its last line is used as the handoff, so the next team is still called.

### Added
- Every team is named at the podium. Before the places are called, the narrator hands out honor titles, one 2.5-second beat each, with a yellow card in the middle of the big screen showing the title, the heroes, the team names and the reason: 🗺️ 探險家, ✨ 女神的寵兒, 💀 詛咒磁鐵 (the fortune teller's 凶 counts), 🤢 腐肉品嚐家, 🏃 逃跑大師, 🍲 大胃王, ⚡ 閃電突擊 (fewest turns to reach the boss room by the team's own correct answer) and 🎲 大成功王 last. Each title goes to every team tied on the best value, in team order, never for a value of 0. A team with no title gets a 🌟 title the AI makes up from its own play (no score, no place, no other team's name; a line that hints at a place falls back), or 🛡️ 堅持到最後的冒險者 when the AI is off or fails. Each title beat opens on the 🎵 correct chime (🎲 on the crit chime), and emoji are not read aloud. Titles add no points and do not change the places. Under reduced motion the end screen lists each team's title icons in a still card instead. The game log records each team's data titles by id (`teams[].titles`), and teams now count their flees. `docs/rules.md` and `docs/designs/podium-titles.md` have the details.

### Removed
- The separate 本場大成功王 beat and its card on the right of the end screen: 🎲 大成功王 is now one of the titles.

### Fixed
- After the team eats the dish, 「嗝～」 now sits beside the eater, below the dish card. It no longer covers the card, even when the dish name and comment each wrap to two lines. The two hearts sit 20px lower, under the card.
- The empty plate is the dish's own plate, at the same size and in the same place. Only the food goes at the last cut. A dish served without a plate leaves a plate as wide as the dish.
- The steam stops at the third bite. Before, it kept rising over a nearly empty plate.
- The eater stands a little further left, clear of the doorway's left pillar.
- The first bite is now the biggest, so the audience can see from the back of the room that eating has started.
- While the team eats, the host's button counts down the seconds until 下一題 unlocks: 「🍲 上菜中… 3」.

### Fixed
- 魔王音樂搶答: on the answer reveal, the big screen's 「下一題：{類別}」 chip now sits at the top right of the panel. Before, the boss nameplate and the narrator box covered it at 1280x720.
- 「👆 點一下大螢幕才能播放聲音」 is now opaque over a 聽歌題's cover, so the cover's ♪ / 聽歌猜題 / 暫停 text no longer shows through it.
- Host page on a clip error: the 「按 ▶ 播放後開放搶答」 line is gone, so the red warning and its 🎤 button are the only instruction. ▶ ⏸ ⟲ stay (▶ retries the clip).
- Host page after the 🎤 live open: the status says 「大螢幕：現場放歌中」, not 「已暫停」.
- Bank editor: the 名稱, 規則 and 類別 labels no longer wrap one character per line. The buzzer-phase checkbox says 「搶到的隊伍口頭或打字作答」, since typing is optional.

### Fixed
- 魔王音樂搶答: when the last team still in drops (holding the buzz or not), the same song reopens to everyone as after all-wrong. The music now pauses and waits for the host's ▶ instead of playing on, and the narrator says 「最後一隊斷線了！同一首再搶一次！」.
- 魔王音樂搶答: when the winner's category pick lands on the boss question the host queued with 指定下一題, the queue entry is cleared. Before, the host page kept showing a pick that would never be used.
- The big screen reports 影片無法播放 again after it reconnects, unless the host pressed ▶ meanwhile, so the host's red warning and 🎤 現場放歌 button come back after the room restarts.

### Fixed
- Narration: the AI line that names the next team always plays last as the handoff, even when the AI writes one line too few or too many. A middle line never calls the next team, so the owl no longer says 「輪到X」 twice on a boss hit, and never drops the handoff on an ordinary turn. If no AI line names the next team, the scripted handoff plays.
- Narration: every AI result, atmosphere and handoff line is held to 22 characters in code, not just in the prompt. A longer line is cut at a sentence break when that fits and keeps every team it named; otherwise that one slot uses the scripted line (the other AI lines still play). The host's queued line keeps its 50-character limit.
- The scripted result lines for a correct answer, a wrong answer and a flee grow from 5 to 10 each, so six teams hear the same line less often.
- Fixed the idiom 「磨牙霍霍」 → 「磨刀霍霍」 in a handoff line.

### Added
- CI now checks every pull request against the release flow: it must add a `changelog.d/` file and must not change `VERSION`, the `package.json` or `package-lock.json` version, or `CHANGELOG.md` (`scripts/check-fragment.ts`). A `release/*` branch skips the check, and a Dependabot pull request needs no `changelog.d/` file.

### Changed
- AI narration repeats itself less. Each request now carries the room's last 8 AI lines that reached the screens (as data, in the user turn) and asks the model not to reuse those sentences or their pet phrases. The prompt also gains two rules. Each line is worded differently, and a line has at most one exclamation mark. The list is kept per room, skips the epilogue, and is cleared on a server restart or when the room code passes to the next host.

## [0.56.0.2] - 2026-11-08

**Deploy note:** deploy the room server (`wrangler deploy`) and the website together. A big screen from an older website never announces itself, so a newer room server ignores its "clip ended" and narration messages. No migration.

### Fixed
- One phone connection can join only one team. Before, one connection could fill all 8 team slots.
- A full room no longer locks out the host or the TV. When all 60 connections are taken, the room closes the oldest spare one (a second phone of a team, a third screen, a connection in no team) to let the new one in. The host, the first two big screens and each team's only phone are never closed.
- A TV or phone that reconnects after a Wi-Fi blip keeps getting the room's updates. Before, the old connection's late close could cut the new one off.
- Only a big screen that has announced itself can tell the room that a clip ended or how far the narration has read.
- The room server opens a room only for a valid 4-letter room code. Any other name gets 404 instead of a new empty room.
- On the home page, a wrong room code says 「房間代碼不對，請照電視上的 4 個字母輸入」.

## [0.56.0.1] - 2026-11-08

### Fixed
- A long epilogue no longer covers the podium at the end. When it is too long for one page on the big screen, it is split into pages of at most three lines. The host page shows 「◀ 上一頁」, 「後記 1／2」 and 「下一頁 ▶」, and the host turns the pages. With the big screen's voice on, each page is read aloud as it turns, and a restart keeps the page on show.

## [0.56.0.0] - 2026-11-08

### Changed
- Class balance for the two-phase boss. A warrior's roll now counts as a correct answer on 9 or higher (60%), down from 6 or higher (75%). Persuasion check bonuses are now mage +4, thief +3, cleric +2, chef +1, no class +1, warrior +0 (were mage +2, thief +4, cleric +3). The DCs are unchanged. In two independent simulations the warrior led at 34–37% before; now the five classes land within about 2–4 points of each other. `docs/rules.md` and `docs/designs/class-abilities.md` have the details.

## [0.55.0.3] - 2026-11-08

### Fixed
- The big screen's answer countdown no longer covers options B and D. On a multiple-choice or sort question it becomes a small 「⏱ 42」 pill under the tiles; a fill-in question keeps the round clock.
- The podium stays readable at the end. A long epilogue no longer covers the 2nd and 3rd place names and scores, and 「最後一擊」 moves off the winner's crown into the result card on the left.
- Two-digit numbers (10–20) fit inside the d20 on initiative, crits, kills and ties.
- On a phone, a long team name on the buzz button wraps inside the circle instead of running out of it.
- Small outlined titles (an event room's result, a boss phase card) use a thinner outline, so their strokes no longer fill in.
- In the big screen's lobby, team nameplates are wider, so names like 「EventTeam」 are no longer cut to 「Event…」.

## [0.55.0.2] - 2026-11-08

### Fixed
- An event room no longer flashes on screen just before a boss phase card. When a wrong answer used up a boss phase, the card opens a moment later, and during that moment the next team's event room showed on the TV, the phone and the host page, though its button was refused. Now the room tells every screen that the card is coming, and the event waits behind it.

## [0.55.0.1] - 2026-11-08

### Added
- The narrator says what the warrior rolled. When a warrior rolls instead of answering, the line opens with 「戰士擲出 17 點，命中！」 or 「戰士擲出 3 點，沒打中。」, then the usual hit or retry line. The AI narration is told the number too and asked to say it. A 20 or a 1 on a multiple-choice or sort question keeps its 大成功 or 手滑 line, which already says the number. After a persuasion check of 1, the warrior's line replaces the check's line, which said the team had answered.
- The site has an icon. It is the green slime, drawn pixel for pixel from the game's own sprite. Browser tabs show it at 64px, and an iPhone home-screen shortcut shows it at 180px on the game's dark purple. Every page now links the icon, so browsers stop asking for the missing `/favicon.ico`.

## [0.55.0.0] - 2026-11-08

**Deploy note:** deploy the room server (`wrangler deploy`) before the website, and save a bank with a buzzer phase only after both are live. The bank format goes up to 5 for a bank with a buzzer phase; an older version opens such a bank read-only instead of dropping the phase. No migration. Do not roll back while a game is in a buzzer phase: an older room server would restore it as an ordinary turn-based phase.

### Added
- A buzzer phase for the boss (搶答). In the bank editor's 首領 tab, any phase from the second on can be ticked 「搶答階段」. When its card opens, every team still in an ordinary room walks into the boss room and turns stop: on each question all online teams race to press one big 「搶答！」 button on their phones. A music question opens only after the host presses ▶; any other question opens at once. The first buzz to reach the room wins: the big screen pauses the music and shows 「乙隊 搶到了！」, with a row of the teams below. The team answers out loud and the host presses 答對 or 答錯. A right answer is an ordinary boss hit (one heart, the hit reward, the chef's 15%, and the last blow still rolls 4d20). A wrong answer costs nothing, but that team cannot buzz on this question again, and the music plays on for the others. When every online team has missed, or the host presses 「沒人答對，換下一題」, the next question comes up without its answer, so it can come back later. A team that drops while holding the buzz lets it go without being shut out, and the music plays on. If the host paused the music by hand, a wrong buzz leaves it paused. When the phase's last question comes round again, every team may buzz it again. Class abilities, persuasion checks and prayers are off in a buzzer phase; a thief's 偷襲 armed in the phase before is given back, and the answer countdown does not run. A buzzer phase holds fill-in questions only, and phase 1 cannot be one. The buzz is saved with the game, so a room restart keeps who is shut out. Design in `docs/designs/boss-buzzer.md`.

## [0.54.0.0] - 2026-11-08

**Deploy note:** deploy the room server (`wrangler deploy`) before the website. Until it is, the lobby's 每題作答時間 does nothing and no countdown shows.

### Added
- 每題作答倒數 (answer countdown). In the lobby the host picks 每題作答時間: off, 30, 45, 60 or 90 seconds, 60 by default. Once a question is up, the big screen shows a large round clock right of the monster, and the turn's phone and the host page show 「⏱ 42」. The last 5 seconds turn red, the big screen ticks each second, and at 0 it buzzes and shows 「⏰ 時間到」. It is only a nudge: the host still judges. Locking, sending a typed answer, a warrior's roll or the host's judgment stops it; 重答, 逃跑 and the next team start it again. A video or music question starts counting once the big screen has played its clip. The room holds the deadline, so every page shows the same time, and a server restart keeps the time left.

## [0.53.0.0] - 2026-11-08

### Added
- Event rooms. When a correct answer walks a team into its next room, there is a 25% chance the room holds an event instead of a monster. There is no draw on entering the boss room or the last room, or on leaving an event room. The team's phone shows one button, and pressing it is the team's whole turn: the big screen acts the event out, and the host presses 下一題 to pass the turn. The six events, drawn evenly: a chest with a delicious dish (+20 satiety) or a terrible one (−10, never below 0); a spring (one more class ability use, or +10 for a chef or a team with no class); a skull idol (curse: the next correct answer pays half its base reward); a fairy (blessing: the next correct answer pays an extra half); and a fortune teller whose lot is 大吉 (+25), 中吉 (the spring) or 凶 (the curse). The curse or blessing lasts until the team's next correct answer, and the big screen and the phone show it over the team's question. After 15 seconds without a press, the host page offers 「替{隊名}按」. Scripted and AI narration set the scene without spoiling it and read the outcome. The game record lists each team's events. A room restart keeps a drawn event; nothing is redrawn.

## [0.52.0.1] - 2026-11-08

### Fixed
- When 5 to 8 teams roll a podium tie-break together, every die now stays on the big screen. Each name under a die is cut to the die's width, so 8 teams with long names no longer push the outer dice off the stage. The result bar now says 「點數最高的 N 隊上台」 instead of listing every team and roll again; with 8 teams that list ran to 2–4 lines. When a tie on the podium has to roll again, it says 「同點的重擲！」. A tie of 4 teams or fewer looks the same as before.
- A tie-break result no longer says 「同點的重擲」 when the tied teams are all below third place. Nobody rerolls there, so the big screen promised a roll that never came.
- When the host presses 結束冒險 while the big screen is still reading the last narration, the podium waits for it. The first place call starts 1 second after the screen reports the last line read, or after 20 seconds at most if no screen reports. While it waits, the big screen keeps that narration up instead of 「…」 and goes on from the line it had reached, rather than typing it again from the top. Before, the reveal started 4 seconds after 結束冒險, and the first call cut the narration off.

## [0.52.0.0] - 2026-11-08

**Deploy note:** deploy the room server (`wrangler deploy`) before the website. Until it is, a game started from the new host page starts as before, in lobby order.

### Added
- 擲先攻 (initiative roll) at the start of every game. After the stone doors open, each team presses 「🎲 擲骰」 on its phone to roll a d20, and the big screen shows every team's die in a row, with a countdown. The highest roll goes first; tied teams are rerolled by the room until the tie is broken, and the big screen shows each reroll. A team that has not rolled after 15 seconds is rolled for. An offline team gets the same 15 seconds, so a phone that locked during the intro can still come back and roll. The host page has 「🎲 全部代擲」 to roll for everyone left at once. The order holds on the big screen for about 4 seconds, then the first team plays. The opening narration introduces the teams in this order. The order and the rolls survive a server restart. The doors and page 1 of the how-to-play picture no longer name the first team, because it is not known yet.

## [0.51.0.1] - 2026-11-08

**Deploy note:** deploy the room server (`wrangler deploy`) before the website. A new host page talking to an old room server never sees its key confirmed, so 記住這台電腦 saves nothing until the server is updated. No migration.

### Fixed
- The host now keeps seeing why a key was refused. A refused key's error (`invalid_key`, `wrong_owner_key`, `owner_unavailable`, `check_failed`) went out once; the next AI narration's status had no error and replaced it. The room now keeps the last key's error and sends it with every AI status until the host sends another key. A newer failure of the key in use (AI stopped, or the key refused mid-game) replaces it.
- With the owner key already in use, a wrong OWNER_KEY counted as applied on the host page. With 記住這台電腦 ticked it was saved in the browser and resent after every reconnect. The page guessed from what the status looked like, so a narration's status, a reconnect, or an own key with the same last 4 characters could also make a refused key count. Each key the host sends now carries an id, and the room's status names the id of the key in use; the page saves a key only when its own id comes back.

## [0.51.0.0] - 2026-11-08

### Changed
- The five classes are closer to even. In a simulation of 4 teams with random classes, the thief used to win 35–46% of games, while the warrior and the mage did no better than a team with no class. Now every class wins 21–32% at low, normal and high accuracy (a team with no class: about 14%).
  - Thief: a correct answer after 偷襲 gives 1.5× the reward points (was 2×), rounded half up. The boss still loses 2 hearts.
  - Warrior: 4 rolls per game (was 2), and 6 or higher on the d20 counts as correct (was 12).
  - Mage: 4 uses per game (was 2).
  - The cleric and the chef are unchanged.

## [0.50.0.0] - 2026-11-08

### Changed
- Narration tells the first team into the boss room from the teams that come after. The first team still gets the door-opening lines. The 2nd and later teams get new 「加入戰局」 lines, because on the big screen the door is already open. Teams the host sent with 送去魔王 count in the order. The line for a team that walks in after phase 2 has started no longer says it pushed the door open. The AI narration prompt now says whether this team opened the door or is the Nth team to join the fight. The line that hands the turn to a team in the boss room no longer says the boss 「擋在最後一道門前」.

## [0.49.0.0] - 2026-11-08

**Deploy note:** deploy the room server (`wrangler deploy`) before the website. Until it is, the bank editor's download link returns 404. No migration: the records live in the existing bank Durable Object.

### Added
- Every finished game leaves a record, for tuning the boss HP and the boss-entry score: how many rounds each team took to reach the boss room, how many rounds the boss fight took, the boss's HP per phase and the HP left, each team's class and score, the entry score, the rewards, and the start and end time. No question or answer text. It is stored next to the question bank and also printed to the Worker log. A failed store never stops the game. A game ended before anyone answered is not recorded, the download has the newest 1000 games, and a game already running at deploy time is marked `partial`.
- In the bank editor, 「⬇ 下載對局紀錄（JSON）」 under 「載入題庫」 downloads the newest games' records (owner key only, `GET /api/game-logs`).

## [0.48.0.1] - 2026-11-08

### Fixed
- In the bank editor, an edit made right after the bank appeared could be lost. If the owner key was typed before the page was ready, the page also loaded the bank on its own. That load could land first, and the 載入題庫 click's load then replaced the edit. The questions are now locked while a load or a save is in flight. This was why the bank-editor multiple-choice test failed now and then in CI (on main, after #150).

## [0.48.0.0] - 2026-11-08

### Added
- The host can turn a mistaken 答錯 on a fill-in question into 答對. After 答錯 (also 答錯・重答, 答錯・逃跑, or a cleric's wait and the 重答 or 逃跑 after it), a white button 「↩ 剛才的〇〇改判答對」 appears under the judge buttons, with key 0 as its shortcut. Pressing it ends the turn exactly as if the host had judged it right: score, reward, class abilities, the dish and the narration all follow the correct path. The button stays until the game's next move; a phone going offline or coming back does not close it. A 祈禱, a multiple-choice or sort question and a warrior's roll cannot be changed. The button waits half a second before it takes a press, so a double tap on 答錯 cannot land on it.

## [0.47.0.1] - 2026-11-08

### Added
- Two e2e tests for the cleric in the boss room. After a wrong lock the phone offers 祈禱 and 不用. 祈禱 spends a use and gives the team a new boss question in the same turn. 不用 spends nothing, and the boss moves on to a new question.
- A lint rule rejects reading `e.target` or `event.target` inside a function passed to a `set*`, `update*` or `onUpdate` updater in `app/`, `components/` and `lib/`. React can run that updater after the input was reset, so the typed value is lost (the bug fixed in 0.44.0.1). The rule checks names only: a destructured `target` or an alias gets past it.

### Fixed
- A bank-editor read-only test could end while an older load was still inside its route handler. Its `route.fetch` then threw "Test ended", and the next spec file did not run (CI on PR #146). The test now waits for every route handler before it ends.

## [0.47.0.0] - 2026-11-08

### Added
- The big screen opens the game with stone doors: 冒險開始！ and the first team's name, then the doors part to show the first room (about 2 seconds).
- The first time the boss room comes up, a 首領出現！ alarm banner sweeps across the big screen with the boss's name (about 2.5 seconds), with a siren when 🎵 music is on.
- With the computer's reduce-motion setting on, each transition shows one still frame instead. A big screen opened or reconnected mid-game never replays either one. The question and narration underneath carry on as usual.

## [0.46.0.0] - 2026-11-08

**Deploy note:** deploy the room server (`wrangler deploy`) before the website. Then reload every phone, big screen, host page and bank-editor tab before you save or play a bank with a sort question. An old tab does not know sort questions. A bank without a sort question is still saved at format 3, so a rollback reads it as before. After a sort question is saved, rolling the room server back makes it load the bundled bank instead and resets the rooms that are running.

### Added
- A new question type, 排序題 (sort question). The team gets four items in a shuffled order. On the phone, they drag each row by its ☰ handle (or move it with the arrow keys) into the order the question asks for, then lock. The host taps 公布答案 and the room judges it. Only a fully correct order counts.
- After a wrong lock, the phone and the big screen mark each place ✓ or ✕ and never show the answer. The team may 重答 from the same order or flee, as for a multiple-choice question.
- When the answer is right, the big screen shows the correct order, numbered 1 to 4. The host page shows the locked order and the answer.
- Classes work on sort questions as on multiple choice. The warrior's 20 counts as correct, a correct answer can crit, the cleric can pray, and the chef adds its share. The mage shows the first item to everyone (「🔮 第 1 個：…」), once per question.
- The bank editor can write sort questions: four items, entered in the correct order. It refuses an empty or repeated item.

## [0.45.0.0] - 2026-11-07

**Deploy note:** deploy the room server (`wrangler deploy`) before the website, then reload the host page, the big screen and the phones. An old room server refuses the new class, so a phone that taps 🍳 廚師 before the room server is updated gets nothing. Do not roll the room server back to an older version while a game with a chef is running: the older version cannot read that room and starts it over.

### Added
- A 5th class, 🍳 廚師. It has no button: every time the team scores, it gets 15% more, rounded, at least +1. The 15% is on the whole score, after the thief's sneak, a critical hit and the boss's 4d20.
- The big screen's dish card shows the chef's share, for example 「+23 飽足感（🍳 廚師 +3）」. The phone's correct-answer line shows 「答對了！＋23 分（廚師 +3）」.
- On the phone's class picker the chef card spans both columns. The phone and the host page show 「被動」 for a chef instead of the uses left.
- `node scripts/balance-sim.ts [games]` plays many 4-team games and prints each class's average score and win share.

## [0.44.0.1] - 2026-11-07

### Fixed
- In the bank editor, a question's 題幹 (prompt), a fill-in answer, a multiple-choice option or a new question type could now and then be lost right after typing, and the save then went out without it. The editor now keeps what was typed. This was also why three bank-editor tests failed now and then in CI.

## [0.44.0.0] - 2026-11-07

**Deploy note:** no reseed is needed. Deploy the room server and the website. The live bank was saved before this change, so it keeps its own monsters: to turn the draw on, open /bank-editor, tick 「每場隨機抽怪」 and save. If you roll back the room server after saving, the older server drops the setting on its next save.

### Added
- A bank can draw its monsters fresh each game. With 「每場隨機抽怪」 ticked in the bank editor, every room gets a different room monster (no repeat until all 20 have appeared) and the boss is any of the 3 bosses. Over many games, each monster comes up about as often as the others.
- The default bank has the draw on.

### Changed
- With the draw on, the bank editor greys out the room and boss monster pickers, because the game does not use them.

## [0.43.0.1] - 2026-11-07

### Changed
- New tests check that a page meeting a monster it does not know still draws a slime and serves the slime's dish. They also check that every monster keeps its own dish picture. Test-only; the game itself is unchanged.

## [0.43.0.0] - 2026-11-07

**Deploy note:** no reseed is needed. Deploy the room server (`wrangler deploy`) and the website, then reload the big screen and the phones. Until both are deployed, the end screen shows the full podium at once, as before. Do not deploy during an event.

### Added
- Before the final scores, the narrator calls the podium from third place to first, and the big screen shows each team as it is called. The scores, the crown and the epilogue come up only after first place.
- First the narrator names 「本場大成功王」, the team that rolled the most natural 20s, with its own card on the big screen. Nobody rolled a 20? This part is skipped.
- With AI narration on, the AI writes the calls; with it off, or when an AI line would give away a higher place, the calls are scripted.
- A tie that changes the top three is settled with d20 rolls, shown on the big screen just before the place it decides. Teams that roll the same number roll again.
- After a boss kill, the reveal starts once the boss is cooked and served.

### Changed
- Tied teams no longer share first place. The tie-break dice decide the podium.
- Phones show the places about 1 second after the big screen, so a phone never gives away first place. Until then they show 「冒險結束！看大螢幕 📺」.

### Fixed
- A big screen that reloads or reconnects during the reveal picks up at the current place instead of starting over. A room server that restarts keeps the reveal's timing.
- Under reduced motion, the big screen shows the final podium at once.

## [0.42.0.0] - 2026-11-07

**Deploy note:** no reseed is needed. Before you save a bank that uses one of the new monsters, wait until both the room server and the website have finished deploying, then reload the host page, the big screen and the phones. A page opened before the deploy does not know the new monsters.

### Added
- 17 new room monsters to pick in the bank editor, each with its own picture and dish: 碎碎蘑菇, 倒掛蝙蝠, 喀啦骷髏兵, 寶箱怪, 毛毛蜘蛛, 慢吞吞蝸牛, 鬼火精, 小石魔像, 地底水母, 沼澤胖蛙, 蠟燭精, 尖叫曼德拉草, 浮游眼球, 鐵殼螃蟹, 骰子怪, 南瓜頭 and 刺刺仙人掌. With the 3 existing ones, there are now 20.
- 2 new bosses: 深海大王烏賊 (cooked into 大王烤魷魚) and 不死火鳥 (cooked into 不死鳥烤全雞).

### Changed
- The default bank's 8 rooms now meet 8 different monsters.

### Fixed
- A page that meets a monster it does not know draws a slime instead of showing 「畫面出錯了」.

## [0.41.0.0] - 2026-11-07

**Deploy note:** deploy the room server (`wrangler deploy`) before the website, then reload the host page, the big screen and the phones. Edits now name a line and a revision, so an old website's edits are refused until it is reloaded. Do not deploy during an event.

### Added
- A 「地城主旁白」 panel sits right above the host's judge buttons. Collapsed, it is one row with a summary such as 「3 句・念到第 2 句」; opened, it lists every line the big screen will say for the next team.
- The host can rewrite any line the big screen has not read yet. Tap 「改」 on that line, type, and press Enter or 「換上大螢幕」. The big screen and the phones pick up the new text from that line on, and the voice reads it.
- The big screen tells the host how far it has read. Lines already read show 「✓ 已念完」 and can no longer be changed; the line being read shows 「▶ 念到這」.
- While the AI narration is being written, the panel shows 「旁白生成中…」.
- If a line was read or replaced while the host was typing, the draft is kept with a red note, and 「改排進下一句」 queues it for the next narration instead.

### Changed
- 「下一句這樣說」 moved from ⚙ 更多 into the narration panel.
- The big screen speaks one line at a time, and moves on even if the browser never reports that a line finished.

### Removed
- 導演筆記 is gone from ⚙ 更多, and the AI prompt no longer has a notes section.
- 「改寫旁白」 is gone from ⚙ 更多; the narration panel replaces it.

## [0.40.0.0] - 2026-11-07

**Deploy note:** back up the live bank first (`curl` in docs/question-bank.md, rescue item 4), before this merges: after the deploy, the server no longer hands out the old bank. Then deploy the room server (`wrangler deploy`) and the website, reload the bank editor, the host page, the big screen and the phones, and save the bank once in the editor (or convert the backup and save it). Rooms in play when the server restarts are reset. Do not deploy during an event.

### Added
- A monster catalog: each room and the boss now pick their monster from a list (軟趴趴史萊姆, 害羞幽靈, 愛哭幽靈 for rooms, 深淵小黑龍 for the boss). The bank editor shows a picker with each monster's sprite and dish instead of name, sprite, colour and dish fields.
- A monster met again looks a little different each time it is defeated. It gets a new colour, a hat (crown, party hat, flower, headband, bow or pirate hat) and a matching title before its name, such as 「戴王冠的軟趴趴史萊姆」. The first meeting is plain, and the boss never changes. A team keeps the look it walked into the room with, whatever other teams defeat meanwhile.

### Changed
- Banks are now format 3, and a room or the boss names its monster by catalog id. The editor refuses a monster that is not in the catalog, a room monster on the boss or the boss in a room.
- A stored bank in an older format no longer goes read-only. The editor shows a yellow notice with its format, loads the default bank, and saving replaces the old one. The server keeps a copy of the old bank, and holds the old bank's pictures for 14 days before deleting them.
- A dish now comes from the catalog with its monster, so the editor has no dish fields.
- If the bank editor opens while the room server is still the old version, it says so in red and does not let you save.

## [0.39.0.0] - 2026-11-07

**Deploy note:** deploy the room server (`wrangler deploy`) before the website, then reload the host page, the big screen and the phones. This release adds a new host message (🍲 上菜) and makes 下一題 wait for it. A host page from before it only sends 下一題, so it gets stuck on a reveal with a dish until it is reloaded. Do not deploy during an event.

### Added
- After a correct answer, the big screen shows the monster the team just defeated, and its dish waits for the host. The host's button reads 「🍲 上菜」: the monster goes into the pot, bubbles 「咕嘟咕嘟」, vanishes in a puff of smoke with 「砰！」, and 1.6 s later the dish appears with its card. The button reads 「🍲 上菜中…」 until the cooking is over, then 「下一題」.
- Each kind of monster has its own pixel dish, drawn in the monster's colour.
- A short cooking sound (two bubbles and a 砰) plays with it, and a playing video pauses when the host serves.
- When the boss falls, the end screen cooks the boss first. Only 冒險結束 and 最後一擊 show until the big dish is served, and the podium, the winner and the epilogue appear about 4.6 s later. Phones say 「冒險結束！看大螢幕 📺」 until then.
- Phones show 「🍲 今晚的菜：{dish}」 once the dish is served.

### Changed
- The narration no longer names the dish before it is served. The big screen says 「上菜！」, then reads the dish line aloud once it appears.
- The ribbon over the stage names the team that eats the dish: 「🍲 {team}」.
- With reduced motion turned on, the big screen skips the frames and shows the dish at once, and the end screen goes straight to the podium. A screen or phone that reloads or reconnects also skips the cooking and goes straight to the dish or the podium.

### Fixed
- The bundle leak check now also reads each question's text content and 題幹, not only the old text field, and no longer crashes on a question with no content.

## [0.38.0.0] - 2026-11-07

**Deploy note:** deploy the room server (`wrangler deploy`) before the website, then reload the big screen and the host page. This release adds a new host message (▶ ⏸ ⟲) and a new field in the room state. A host page from before it shows no play buttons, and an old big screen cannot play the video. Do not deploy during an event.

### Added
- YouTube questions now play on the big screen under the host's control: ▶ ⏸ ⟲ on the host page start, pause and restart the video. Each question can set a start and end time (for example 1:05 to 1:20), so only that part plays.
- Music questions: tick 「只放聲音」 and the big screen covers the video with a pixel music card that reads 「聽歌猜題」. Its equalizer moves while the song plays, and the card shows how long the clip is. The title and the picture stay off the big screen and the phones while the question is open.
- An image or YouTube question can have a short 題幹 (up to 200 characters) above the video, for example 「這首歌的歌手是誰？」.
- Phones no longer play the video. They show the 題幹 and 「看大螢幕 ▶」 or 「聽大螢幕 🎵」, so the sound does not echo from every phone.
- When a team answers, the video pauses. The answer reveal keeps the same video beside the dish card, and the host can play it again.
- The background music goes quiet and the narration stops while a video plays, then the music comes back when it pauses or ends.
- If the video cannot load (blocked, removed, no network), the big screen says 「影片無法播放」, and pressing ▶ again tries once more. Until someone taps the big screen, it says 「👆 點一下大螢幕 才能播放聲音」, because browsers block sound before a tap.
- The bank editor has fields for the 題幹, the start and end times and 「只放聲音」, plus a 「▶ 試聽片段」 preview. It refuses to save a time it cannot read or an end before the start.

### Changed
- The question-bank and hosting guides (Chinese and English) explain video and music questions, the time format and the ▶ ⏸ ⟲ controls.

## [0.37.0.0] - 2026-11-06

**Deploy note:** reload the big screen after this release deploys. A big screen from before this release draws the kill's four dice as a single warrior roll for that one beat. Do not deploy during an event. A restart inside the 4 s kill beat drops the kill, and the team answers the final blow again.

### Added
- The killing blow on the boss now rolls its 4d20 kill bonus on the big screen first. Four dice tumble and land one by one, half a second apart, while the total adds up below them: 「9 + 14 + 3 + 17 = 43 分」. A thief's sneak attack shows the doubling: 「43 × 2 = 86 分」. The points are added and the podium appears only after the dice land, about 4 s later.
- Phones show a 「?」 die and 「最後一擊！擲 4d20 擊殺獎勵，看大螢幕 ▶」 during the roll. The host page says 「大螢幕擲 4d20 擊殺獎勵後結算」.

### Changed
- The rules guide now says the kill bonus dice roll on the big screen before the points are added, and the hosting guide says the podium waits for them.
- The README's "install it with an AI" step no longer points the AI at AGENTS.md. It points at CLAUDE.md.

## [0.36.0.0] - 2026-11-06

### Added
- The README, SECURITY.md and the five guides in `docs/` now have English versions (`README.en.md`, `docs/rules.en.md` and so on). The first line of every doc switches between 繁體中文 and English.
- CI now checks that each Chinese doc has its English version, that both open with the switch line and have the same headings, and that no English doc is left without a Chinese one.

### Fixed
- The room-lifecycle end-to-end test no longer fails at random. Its idle time was as short as one beat of a correct answer's reveal, so the room could close before the judgment arrived.

## [0.35.2.0] - 2026-11-06

### Changed
- The README now fits on one screen. It covers what you need, how to install it yourself or hand the install to an AI, how to let phones join, and a table of who does what on the day. A screenshot shows the host page, big screen and a phone side by side.
- The rest moved into five guides under `docs/`: full rules, a hosting guide, a deployment guide for your own Vercel and Cloudflare accounts, a question-bank guide and a development guide.
- The bank editor's read-only warning now points to the question-bank guide's 「題庫卡住時怎麼救」 section.
- The docs now say Node.js 22.18 or later is needed.

### Added
- CI now checks that every relative link and `#` anchor in the README, SECURITY.md and the `docs/` guides still resolves.

## [0.35.1.0] - 2026-11-06

**Deploy note:** reload open phones after this release deploys to see the new check label. Phones from 0.35.0.0 keep working without a reload.

### Fixed
- A natural 20 on a persuasion check now wins even when the room restarts during the 2 s roll. Before, the restart dropped the win and the team had to answer normally. The room now gives the win once that team is on turn again, after any judgment, reveal or phase card in progress has finished.
- A passed check with no hint now says why. The phone shows 「過了！提示法師已經給了」 when the mage already gave the first character, and 「過了！答案太短，沒有提示」 only when the answer is too short. Before, both cases showed the short-answer line.
- The room now refuses a team id that contains a colon, so two teams' checks can never share one record.

## [0.35.0.0] - 2026-11-06

**Deploy note:** reload every open phone and big screen after this release deploys. A phone from before this release has no 擲骰說服 button, so the room refuses its fill-in answers until the page is reloaded.

### Added
- A fill-in question now starts with a persuasion check. Before typing, the team presses 擲骰說服 on the phone and rolls a d20 plus its class bonus (thief +4, cleric +3, mage +2, no class +1, warrior +0). The big screen shows the roll against the monster's DC: 8, 10, 12, 14 or 16 by difficulty, and 16 for the boss.
- A pass gives the team the first character of the answer. A natural 20 wins the question outright. A natural 1 fails, and a right answer on that question pays only half its base reward.
- The big screen has sounds for a passed and a failed check, and the narrator has lines for a 20 and a 1 on a check.
- The bank editor warns when a difficulty or the boss has no fill-in question, because those rooms then never roll a check.
- How-to-play page 2 explains the check.

### Changed
- A team must roll its check before it can type an answer or use the warrior's roll on a fill-in question. A mage's hint is not offered once the check has shown the first character.

## [0.34.0.0] - 2026-11-06

**Deploy note:** reload every open big screen after this release deploys. A big screen from before this release has no sound for the new 20 and 1 results, and it can show a correct answer's crit die as a warrior roll that missed.

### Added
- A correct multiple-choice answer now rolls a d20 crit die. After the host reveals a right answer, the big screen shows the die for 2 s. On a 20 (大成功) the team gets half its reward again, and in the boss room the boss loses one more heart. On a 1 (大失敗) the answer still counts, with a fumble line and sound. The 4d20 boss-kill bonus does not change.
- The die has sounds on the big screen: a roll, a rising run for a 20 and a slide down for a 1.
- The scripted narrator has its own lines for a 20 and a 1, and the AI narrator is told about them.
- A warrior's 20 on a multiple-choice question is a crit too: it pays half again, and the big screen and the phone say 大成功.
- How-to-play page 2 explains the crit die.

### Changed
- A correct multiple-choice answer now takes about 4 s before it is scored: 2 s for the reveal, then 2 s for the die. The phone shows the number it rolled.
- A team whose phone closes during the die keeps its right answer. It shows offline once the die lands.

## [0.33.2.0] - 2026-11-06

### Fixed
- When the host enters an AI key the room refuses, the AI panel now keeps showing why (for example 這把 key 無效). Before, the panel could clear the message right away. This happened when the key was sent before the room had answered the page, or together with a new AI limit, so the host saw no reason for the refusal.
- A key entered before the room answered no longer resets a restored room's AI limit to the default.

## [0.33.1.0] - 2026-11-05

### Changed
- The README now opens with a one-screen guide. It says what the game is, how to run it at an event (host page, big screen, phones), how to run it locally and deploy, and which tests to run. The full original guide is still there, folded under 細節.

## [0.33.0.0] - 2026-11-05

**Deploy note:** reload every open host page after this release deploys, and do not merge it during an event. A host page from before this release has no 公布答案 button, so a multiple-choice lock would wait until the page is reloaded.

### Added
- The host now reveals every multiple-choice answer. When a team locks its option, the host page shows a green 公布答案 button (key 1). The big screen pauses 2 s, then shows the result. A multiple-choice question now runs at the same pace as a fill-in one.

### Changed
- A correct multiple-choice answer, and a warrior's successful roll on one, stay on the big screen until the host presses 下一題. Before, the screen moved on by itself after about 8 s.
- While a lock waits, the host's 答對 / 答錯 buttons are disabled, and the lock line names the team that locked.
- A team that locks and then puts its phone down (the phone sleeps) keeps its turn and its lock. It shows offline once the answer is revealed.

## [0.32.0.0] - 2026-11-05

### Added
- A team whose phone died or changed browser can get back into a running game. On the host page, every team row has a 交給新手機 button. It shows a 4-digit pairing code. On the new phone, open the room address and type the code under 「換了手機？輸入主持人給的配對碼：」, then press 接手隊伍. The phone plays as that team again, with its score and turn.
- A code works once and lasts 5 minutes. Pressing the button again replaces the team's old code. After 5 wrong codes in the room, every open code stops working, and the host presses the button again.
- If the team's old phone is still online, the host is asked to confirm first.

### Fixed
- When every team's phone is offline, the host page still lists the teams with their 交給新手機 buttons. Before, the host page went blank until a phone came back.

## [0.31.4.0] - 2026-11-05

### Fixed
- An AI key or AI limit the host sets before the room has accepted the host page (right after opening it, or while it reconnects) now goes through once the room accepts it. Before, the room refused it and the host saw `not_host`.
- Changing the join password while a new AI key is being checked no longer puts the old key back.

## [0.31.3.0] - 2026-11-05

**Rollback floor:** do not roll the Worker back below v0.31.3.0. Older Workers cannot read the rooms this one saves, so every live room would reset to a new game.

### Changed
- A room saves its question bank once, under its own storage key, instead of inside every save of the game. A room saved before this release still restores with its bank.
- The host page's QR code for joining the lobby waits until the page knows its own address, so it never points at the wrong place.

### Removed
- The branch choice (「冒險出現岔路」) is gone from the room and the narration too. The phone buttons were already removed on 2026-11-04.
- Support for very old saves and for Workers from before boss phases. A save from before boss phases is now discarded and the room starts fresh, instead of crashing on the first boss question.

## [0.31.2.0] - 2026-11-05

### Changed
- CI now runs the end-to-end tests in two parallel halves, so a pull request no longer runs into the 15-minute limit. The required `check` status passes only when the static checks and both halves passed.
- Slower or duplicate end-to-end tests are gone or shorter. The 10-second "can't reach the server" wait uses a fake clock, the "no reconnect by itself" wait runs once instead of on every page, and tests already covered by unit tests were removed.
- A committed `test.only` now fails CI instead of quietly running a few tests.

## [0.31.1.0] - 2026-11-05

### Fixed
- Two teams can no longer join the lobby with the same name. The second phone sees 「這個隊名已經有人用了，請換一個名字」. Names that differ only by letter case or full-width letters also count as the same name. Before this fix, the epilogue dropped one of the two teams and gave its dishes to the other.
- When the host page cannot reach the server at all, it now shows 「連不上伺服器」 with a 重試 button, like the phones and the big screen do, instead of 「重新連線中…」 forever.
- On the big screen, music that was turned off no longer starts again on the next key press.
- In ⚙ 更多, the 改寫第一句旁白 box now follows a new narration line, so 送出 never puts an older line back on the big screen.
- A phone with blocked browser storage (some private modes) can now join a room.
- The question-bank editor refuses to save a question id longer than 64 characters, because phones could never answer that question.
- 下載旁白紀錄 works in Safari.

## [0.31.0.0] - 2026-11-05

### Changed
- Attack narration now fits each team's class. A mage team casts spells (火球、冰箭、閃電), a warrior team swings a sword or an axe, a cleric team calls down holy light, and a thief team throws knives or strikes from the shadows. This holds for both the AI narrator and the scripted lines for correct answers and boss hits.
- A team that picked no class hears neutral attack lines that name no weapon.
- Ordinary hits never use the words 偷襲 or 祈禱, so nobody thinks a thief's or cleric's ability fired when it did not.

## [0.30.0.0] - 2026-11-05

### Added
- Before the first question, the big screen can play a four-page 「怎麼玩？」 intro: taking turns, answering on the phone, what to do after a wrong answer, and how to win. Each page has a picture, a big line of text and the owl's line. With 語音 on, the screen reads the owl's line aloud.
- The host turns the pages with 「下一頁 ▶」 and 「◀ 上一頁」, or with the right arrow key or Enter and the left arrow key. Each page shows a script hint for the host. 「開始冒險 ▶」 on the last page deals the first question.
- During the intro, the phones show 「看大螢幕 👀」 and the page the host is on.
- The lobby has a 「開始前播放玩法說明」 checkbox. It is checked in a new room and unchecked after 「回到大廳，再玩一場」, since the same group has already heard the rules.

## [0.29.0.3] - 2026-11-04

### Changed
- The plan now includes a how-to-play intro, with text and pictures, that players see before the game starts. It also includes a shorter README.

## [0.29.0.2] - 2026-11-04

### Changed
- The older design plans under `docs/designs/` that list `npm run e2e` in their Verify steps now open with a note that those steps run only in GitHub CI, so nobody follows them and runs Playwright locally.

## [0.29.0.1] - 2026-11-04

### Changed
- The Playwright end-to-end tests now run only in GitHub CI, on every pull request and every push to main. The local pre-ship check (`scripts/pregate-runner.sh`) runs only the unit tests, so shipping no longer overloads the developer's machine.

## [0.29.0.0] - 2026-11-04

### Added
- After a game, the host page has 「回到大廳，再玩一場」. It takes the phones, the host page and the big screen back to the lobby with the same teams, so nobody joins again. Names, classes, the join password, the AI narration settings and the director notes stay. Scores and progress start from zero, and teams can still change class in the lobby.
- The next game deals the questions whose answers the last game showed only after every other question has been used, so the same group does not get a question they already know the answer to.

## [0.28.0.0] - 2026-11-04

### Added
- The host can end the game early. In ⚙ 更多, tap 「結束冒險」, then 「確定結束？」. The game ends at once and teams are ranked by their current score. The big screen shows the podium and the epilogue as usual. The 最後一擊 line is left out, and the epilogue does not say anyone slew the boss.
- Before the game starts, each team in the host's list has 「改名」 and 「移除」 buttons. Renaming uses the same rules as joining and refuses a name another team already has.
- A removed team's phone shows 「主持人把你們的隊伍移除了」 and a link home. The phone does not rejoin by itself, even after it reconnects. Opening the room from the home page again joins as a new team.

## [0.27.1.0] - 2026-11-04

### Added
- The bank editor has a 「← 回首頁」 link at the top. With unsaved edits it asks 「還沒儲存的修改會不見，確定回首頁？」 first, and with nothing unsaved it goes straight home.
- With unsaved edits in the bank editor, reloading the page, closing the tab or pressing back now asks first. So does pressing 載入題庫, which used to replace the edits without a word.

### Changed
- The big-screen URL now sits at the top of the host page, so the host no longer has to open ⚙ 更多 to find it. It still opens in a new tab.

### Removed
- Phones no longer show 「冒險出現岔路，你們要怎麼做？」. It will come back once the way the game plays is settled.

## [0.27.0.0] - 2026-10-31

### Added
- Defeated monsters are now cooked. When a team answers right and beats a monster, the big screen shows a small 「🍲 今晚的菜」 card under the answer: the dish's name, which part of the monster it uses, how it was cooked, a one-line review, and 「+N 飽足感」. Killing the boss serves 今晚的大菜.
- When the bank has any dishes, scores are called 飽足感 instead of 獎勵分 on the phones, the host page and the podium. The narrator mentions each dish, and the epilogue is a feast that says what each team ate and who ate the most.
- The default bank gives every monster a dish, each made from the monster itself (for example, the slime's outer membrane becomes 史萊姆寒天涼拌).
- In the bank editor's 房間 tab, each room's monster and the boss have four boxes for a dish: 部位, 做法, 菜名 and 評語. Leave all four empty for no dish. Saving with only some filled in says which box is missing.
- A dish whose name contains a question's answer still appears on the big screen, but the narrator never says it.

## [0.26.0.0] - 2026-10-31

### Added
- The big screen and the host's phone now stay on during a game. Before, they could go dark after a minute or two untouched, in the middle of a turn. When the page comes back to the front, it asks to stay on again. A browser that cannot do this, or refuses on low battery, works as before.
- When the page crashes, it now shows 「畫面出錯了」 with a 重新載入 button, instead of a blank white page. Reloading takes you back into the game, and scores and progress are kept.
- Each crash now sends a short report to the server log, so a crash at a party no longer goes unnoticed.

## [0.25.0.0] - 2026-10-31

### Added
- The host can now line up what the narrator says next. In ⚙ 更多, under 「下一句這樣說（最多 40 字）」, type a line and press 排進下一句. The next narration's second line says it on the big screen. The AI may add a few words around it, and with no AI the line is said as typed.
- The drawer shows 「已排入：…」 with a 取消 button until the line is said. Queuing another line replaces the one waiting.
- A queued line survives a server restart. It is dropped when the game ends without saying it, and the section is hidden after the game ends.
- If the line contains a question's answer, it is still shown on the big screen as typed, but the AI never sees it.

### Fixed
- The live AI narration checks now test each narration line on its own, as the game does. Before, they failed on every multi-line narration.

## [0.24.1.0] - 2026-10-31

### Added
- A phone or big screen that cannot reach the server says so after 10 seconds: 「連不上伺服器：請檢查網路，或稍後再試。」 with a 重試 button. Before, the phone sat on 「連線中…」 and the big screen on an empty lobby, with no sign anything was wrong. If a retry also fails, the notice comes back after another 10 seconds.
- A phone the room turns away now says why, with a link back to the home page:
  - 「遊戲已經開始了，新隊伍不能再加入」 when the game has already started.
  - 「隊伍名稱不能用，請換一個名字」 when the team name is empty or unusable.
  - 「房間已滿（最多 8 隊）」 when the room is full.
  - 「加入失敗，請換一個瀏覽器再加入」 when the browser's saved team data no longer matches the room.

### Changed
- A phone turned away while a game is running no longer shows that game as if it were a team in it. It shows only the reason.

## [0.24.0.0] - 2026-10-30

### Added
- A cleric team can now pray on a fill-in question. When the host presses 答錯, the turn waits: the team's phone shows 「答錯了！要怎麼辦？」 with three buttons, 祈禱 (再答一次・剩 N 次), 重答 (換下一隊) and 逃跑 (換一題). The host page shows the same three buttons (keys 2 / 3 / 4) and can choose for the team. Whoever presses first wins.
- 祈禱 spends one of the cleric's 2 uses and gives the same team a fresh try at the same question, with an empty answer box. 重答 and 逃跑 spend nothing. A prayed try cannot pray again.
- The boss room works the same way: 祈禱 and 重答 keep the shared question, and only 逃跑 deals a new one.

### Changed
- While a cleric can still pray, the host page judges its fill-in answers with 答對！(1) and a single 答錯 (2) that waits for the team's choice, instead of 答錯・重答 / 答錯・逃跑.
- The host's buttons and keys ignore presses for half a second after the wait appears, and after a prayer, so a double-tap of 答錯 or 祈禱 never lands on the next button.
- The cleric's lobby card now reads 「答錯後，這回合再答一次」.

## [0.23.0.0] - 2026-10-30

### Added
- A mage team can now use its ability on a fill-in question. 看答案第一個字 shows the answer's first letter or number, as 「🔮 第一個字：{hint}」, on the team's phone, the host page and the big screen. It spends one of the mage's 2 uses, and works once per question.
- The hint skips leading spaces, quotes and punctuation, so 〈萬家福〉 gives 萬.
- On an answer with only one letter or number, pressing the button turns it into 「這題答案太短，不能看第一個字」, and no use is spent.

### Changed
- The mage's lobby card now reads 「選擇題刪 2 個錯的選項；填空題看答案第一個字」.

## [0.22.0.0] - 2026-10-30

### Added
- Spoken questions are now fill-in questions (填空題). On its turn, the team types one answer on its phone, up to 40 characters, and presses 送出. The phone then shows 「已送出：{answer}・等主持人判」.
- The host page shows 「隊伍答：{answer}」 under the question, or 「（還沒送出）」 before anything is sent. The big screen shows 「⚔️ {team}：{answer}」 so the whole room sees what was answered.
- The host still judges with 答對 / 答錯, and can judge before anything is sent, so a team whose phone has trouble can still answer aloud.
- A send the room never confirms gives the box back after 3 seconds, with the text kept and the hint 「沒送出，再按一次，或直接唸給主持人聽」.

### Changed
- Once a team has sent its answer, the turn stays with it until the host judges, even if the phone goes to sleep or drops offline.
- After sending, the team can no longer roll the warrior's d20 or arm the thief's Sneak Attack on that question.
- A typed answer keeps its quotes (Don't Stop stays as typed). Control characters, direction-override characters and answers with nothing visible are dropped, and the 送出 button stays off for an answer that would be dropped.
- A send that arrives after the host already judged that attempt is ignored, so it never lands on the team's retry.
- The question-bank editor calls this question type 填空 instead of 問答.

## [0.21.0.0] - 2026-10-30

### Added
- The host picks who pays for AI narration in the lobby's 「AI 旁白」 panel: 不用 AI (scripted lines, free, the default), 用我自己的 Anthropic API key, or 站長金鑰. A pasted key is checked with Anthropic before the room uses it, and the host sees only its last 4 characters.
- 「記住這台電腦」 keeps the host's key in that browser only, so a reload or a room restart picks it up again. Without the tick, nothing is stored.
- Each room has a limit on AI narration lines, 300 by default and up to 5000. The host sees 已用 N / 上限 and can change the limit. When it runs out, the host is asked to raise it or carry on with scripted lines. Players and the big screen see no difference.
- The host can switch keys or forget the key from 「⚙ 更多」 during a game. If Anthropic refuses the key, or AI stops after repeated failures (for example no credit left), the host page says so. Pasting a key again brings AI back.

### Changed
- AI narration no longer turns on by itself because the server has a key. A room uses the server's key only for someone who enters `OWNER_KEY`, so an open room can no longer spend the owner's credit.
- The host's key lives only in the room's memory. It is never saved, logged or sent to any screen. After a server restart the host page sends it again.

## [0.20.0.0] - 2026-10-30

### Added
- 法師 (mage): on a multiple-choice turn the team presses 「🔮 刪掉 2 個錯的選項」, twice per game. Two wrong options turn grey for everyone, on the phones and the big screen, with no 「✕ 答錯」 label so they read differently from a real wrong lock. When only one wrong option is left it removes one. The correct option is never removed.
- 牧師 (cleric): after a wrong lock on a multiple-choice turn, the phone shows 「✝️ 祈禱：這回合再答一次」 above 重答 / 逃跑. Praying keeps the turn, so the team answers again right away, once per turn. In the boss room a wrong lock waits for 祈禱 / 不用 instead of the 2-second miss beat. Praying brings a new boss question and keeps the turn.
- 盜賊 (thief), Sneak Attack: press 「🗝️ 偷襲：這題答對加倍」 before answering. A correct answer doubles the reward, and in the boss room it takes 2 HP and doubles the hit reward and the kill bonus. A wrong answer uses it up. The big screen hangs a red 「🗝️ 偷襲！這題答對加倍」 chip over the monster until the answer is judged, and the host row shows 🗝️×2.
- The big screen tells other teams when a cleric is deciding (「牧師祈禱中」) and after it prays (「祈禱了！這回合再答一次」).

### Changed
- All four classes can be picked in the lobby. The 「下次更新」 lock is gone.
- The thief's ability is Sneak Attack instead of peeking at the answer's first letter, which only helped on spoken questions.

### Fixed
- A thief that armed Sneak Attack and was then sent to the boss room by the host, before its answer was judged, gets the use back instead of carrying the bonus into the boss room.
- A cleric cannot get a second prayer in the same turn by reloading its phone.

## [0.19.0.0] - 2026-10-29

### Added
- Teams can pick a class in the lobby. The phone shows four class cards plus 「不選（普通冒險者）」. Only 戰士 (warrior) works in this version; 法師, 牧師 and 盜賊 show locked as 「下次更新」. The host's lobby and team rows show each team's class.
- A warrior team can roll a d20 instead of answering, twice per game. The 擲骰代替答題 button sits under 鎖定答案, and on text turns too. A 12 or higher counts as a correct answer; lower counts as wrong.
- The big screen shows the roll: the scene dims, a big d20 tumbles and lands on the room's number, then reads 命中！ or 差一點. With reduced motion turned on, the die shows its number at once.
- During the 2-second roll, the phone reads 「擲出 N！看大螢幕 ▶」, the team card counts down the uses left (「⚔️ 戰士・剩 1 次」), and the host sees 「{隊名}擲出了骰子…」 and cannot judge until the roll lands.
- A roll's use is spent the moment the room rolls. A team that drops out or reloads during the 2 seconds keeps the roll spent, so it cannot throw a bad roll away and try again.
- The room refuses a class that is not built yet, even when a phone sends it directly.
- `docs/designs/class-abilities.md` covers all four classes, with the design and engineering review decisions. This release ships the warrior. Mage, cleric and thief come in a later update.

## [0.18.0.3] - 2026-10-29

### Added
- `TODOS.md` has a P3 idea to cap a room at 6 hours from creation. Today a room lasts 24 hours, and activity keeps pushing that back.

## [0.18.0.2] - 2026-10-29

### Fixed
- The e2e test for the picture's place on the phone now passes in CI. The 0.18.0.1 fix had the wrong cause. In e2e the picture points at the real image bucket, where the test's upload does not exist, so the picture fails to load and hides itself. The test measured the picture, which read no position once it was hidden. It now measures the picture's frame, which keeps its place whether or not the picture loads.

## [0.18.0.1] - 2026-10-29

### Added
- `TODOS.md` has a P3 idea for a mobile version of the player page: compare a PWA, a Capacitor wrapper, and a native app before publishing to the App Store or Google Play.

### Changed
- The two P3 ideas for turn actions and team classes in `TODOS.md` moved out of the Completed section, where they had been added by mistake.

### Fixed
- The e2e test for the picture's place on the phone no longer fails at random in CI. It measured the picture while the turn change was remounting it, so it read a position of 0. It now retries until the picture has a layout position.

## [0.18.0.0] - 2026-10-29

### Added
- The answering team's phone now shows the question, not just the options. On a multiple-choice turn it sits in a dark strip at the top of the answer panel, and it stays there after a wrong lock, through 重答, and in the boss room until the boss brings a new question.
- After a correct lock, the team's phone keeps the question it just answered above the green tile.
- On a host-judged text turn (the team answers aloud), the answering phone shows the question too. Waiting phones do not.
- Screen readers hear the question as a heading, and the options as a group named after it (or 「選項」 for a picture question).

### Changed
- On a picture or YouTube turn, the media now sits right under the 輪到我們了！ ribbon on the answering phone, with the team cards below it. Waiting phones keep the cards on top.
- When the game ends, the team's own 答對了 panel gives way to 遊戲結束, so the result is near the top of the screen.

## [0.17.0.1] - 2026-10-28

### Added
- `TODOS.md` has three new P3 ideas for a dungeon-cooking style: monsters drop ingredients from their own bodies and become a dish, points are renamed 「飽足感」 (fullness), the dungeon art turns warm and lived-in, and the narration speaks like a food show or a biologist. They borrow only the theme, never another work's characters or art.

## [0.17.0.0] - 2026-10-28

### Added
- Every new feature version (`X.Y.0.0`) merged to `main` now becomes a Git tag and a GitHub Release automatically. The release notes are every CHANGELOG section since the previous release, so hotfixes in between are listed too.
- A hotfix can get its own release by hand: Actions → Release → Run workflow releases the version currently on `main`.
- The README explains the versioning rule under 版本與 Release.

## [0.16.1.2] - 2026-10-28

### Added
- Dependabot's minor and patch PRs now merge themselves once CI's `check` passes, so dependency updates stop piling up. Major updates still wait for the maintainer. Dependabot waits 5 days after a release before proposing it; security fixes are not delayed.
- `SECURITY.md` explains how to report a vulnerability privately, and the README links to it.

## [0.16.1.1] - 2026-10-28

### Changed
- The repository is now public. `docs/going-public.md` marks every pre-public and post-public step as done: webhooks checked, CI artifacts deleted, fork pull requests need the owner's approval to run CI, a ruleset protects `main`, and secret scanning with push protection is on.

## [0.16.1.0] - 2026-10-28

### Added
- The project is now MIT licensed, so anyone can use, change and redeploy it. The README ends with a 授權 section.
- `docs/going-public.md` lists what was checked before the repository goes public (no secrets anywhere in the history, CI and deploy behaviour on outside pull requests, personal data) and the settings the owner still has to change.

### Changed
- `wrangler.jsonc` now tells a fork to put its own R2 bucket URL and its own frontend origins there before deploying.
- The design docs refer to local mockups by `~/` paths instead of a full home-folder path.

## [0.16.0.0] - 2026-10-28

### Added
- A boss fight can now have phases, each with its own name, rule, HP bar and questions. In the bank editor's boss tab, 「新增階段」 adds one. From phase 2 on a phase needs a name and a rule: the editor marks the empty field and won't save until it is filled. Deleting a phase that has questions asks 「刪除第 N 階段和它的 M 題？」 first.
- When a phase's bar empties, the big screen shows the answer as usual and the boss does not fall. On 下一題 a phase card opens: 「還沒結束！」, the new phase's name and rule. The boss flashes to a new colour and its hearts refill one by one. A phase that runs out of questions moves on the same way. After a wrong answer, the card waits until the retry line has been read.
- The phones show the same card, then keep the phase's rule on screen during its boss turns. The host page shows 「第 n/N 階段・下一階段：…」 or 「最後階段」, so only the host knows how many phases are left.
- The narration never says the boss fell when only a phase's bar emptied, and the card has its own line and sound. A team that walks into the boss room from phase 2 on hears which phase is under way.

### Changed
- The bank format number goes from 1 to 2. Banks saved before this release load as a boss with one phase. An older Worker or editor treats a format-2 bank as unreadable and refuses to save it, rather than drop its phases. Deploy the Worker and the site together.
- A boss phase's HP must be a whole number from 1 to 20 to save (the big screen draws one heart per HP).
- The boss tab no longer warns when there are fewer than HP + 10 questions.

## [0.15.4.0] - 2026-10-28

### Fixed
- With the question picker or the ⚙ 更多 drawer open, the keys 1, 2, 3 and Enter no longer judge the turn hidden behind it or close an answer reveal. Before, pressing Enter on a picker row while an answer was on show moved to the next question instead of picking.
- When the host page goes back to the lobby while the question picker is open, the picker no longer pops back up by itself once the next game starts.
- A host page that reloads or reconnects mid-game still gets every later change to the question picker.

### Changed
- The host page receives the question picker, which carries the whole bank, only when something in it changed. Before, it came again with every update, including each option a team tapped on its phone.
- In the question picker, questions that can't be picked are greyed in the game's own colours, and the reason (已公布, 正在答, 已排給…) is easier to read. The 指定下一題, 指定 and 取消 buttons are taller and easier to tap on a phone.

## [0.15.3.0] - 2026-10-28

### Added
- The host can pick a team's next question. Each team's row on the host page has 「指定下一題」, which lists the questions at the difficulty of that team's next room, with their answers. Questions whose answer was already revealed, that another team is answering, or that are already picked for someone else can't be chosen. The team gets the pick the next time it is dealt a question of that difficulty, usually when it answers right and moves to the next room. A retry keeps the same question, so the pick waits. Tap 取消 to drop a pick.
- While any team is in the boss room, the host page also has 「首領房下一題」: the boss's next question change uses the host's pick instead of the next one in order.

## [0.15.2.4] - 2026-10-28

### Changed
- `local-banks/` (local question-bank drafts, which hold answers) is now in `.gitignore`, so a draft can't be committed by accident.
- The ordering-question and multi-phase-boss backlog items now say the bank format number (`BANK_FORMAT`) must go up, and the host-picks-the-question item no longer points at backlog items that don't exist.

## [0.15.2.3] - 2026-10-28

### Changed
- TODOS.md has three new backlog items: the host picks which bank question comes next, an ordering question type, and a boss fight split into phases with their own questions.

## [0.15.2.2] - 2026-10-28

### Fixed
- The big-screen lobby now fits 8 teams. From 5 teams on, each side of the campfire stacks its teams in two rows, with the hero beside its name, so no name hides under the room-code panel or the 地城主 tag of the dialogue box. A name too long for its nameplate ends in "…" instead of running into the next team.
- At 4 or fewer teams, the first name no longer sits under the 地城主 tag.

## [0.15.2.0] - 2026-10-28

### Added
- When the saved question bank can't be read by the deployed version (usually after rolling back to an older one), the bank editor now says so the moment it loads: a red notice explains that the questions shown are the defaults, that your bank is still saved, and that nothing can be saved until a version that reads it is deployed. The save button is disabled.
- README has a new 「題庫卡住時怎麼救」 section: how to get the bank readable again, which versions are safe to roll back to, and what to do if the stored data itself is damaged.

### Changed
- Image uploads are refused while the saved bank can't be read (409), since no save could keep them. They are also refused while the bank store can't be reached (503), instead of failing with an unexplained error.

## [0.15.1.3] - 2026-10-28

### Fixed
- Clicking 🎵 twice quickly on the big screen no longer starts two music loops, one of which could never be stopped. Turning music off while it is still starting no longer throws an error and leaves music and sound effects stuck off.
- When the big screen tab comes back from the background, the music no longer plays every note it missed at once. Those notes are skipped and the song carries on from where it is.

## [0.15.1.2] - 2026-10-28

### Changed
- The big-screen URL in the host's ⚙ 更多 panel is now a link that opens the big screen in a new tab, so a host whose laptop drives the TV no longer has to copy it. The host page stays where it is.

## [0.15.1.1] - 2026-10-28

### Fixed
- A host key press (1/2/3) right as the turn moved on could judge the previous team's turn, which the room then rejected with a raw error. `HOST_JUDGE` now carries the eventId of the STATE the host judged from, and the room silently drops an older one, the same way it already treats a stale 下一題. The host page's keyboard listener is now registered in a layout effect, so it already has the new turn when that turn is drawn.
- The host lobby's 目前密碼 line now changes only when the room confirms the new join password, and every open host page gets the update. Before, it changed as soon as 設定 was pressed, so it could show a password the room never received.

## [0.15.1.0] - 2026-10-27

### Added
- Optional join password for rooms. The host sets it in the lobby (the 加入密碼 panel). A new team then has to enter it in the home page's join form, and a phone that arrives without it, or with the wrong one, sees a message and a link back to the form. The password goes from the join form to the game page in sessionStorage, never in the URL. Teams that have already joined rejoin with their team key alone. The password is saved with the room, so it still applies after a restart. The game is publicly deployed, so this item (a P1 before a public deploy) is now done.

## [0.15.0.2] - 2026-10-27

### Added
- The stored question bank now records a format number (`BANK_FORMAT` in `lib/bank-store.ts`). Code that finds a newer format treats the stored bank as unreadable, so it refuses to save over it. Before this change, a newer format that only added fields would still parse in older code, and the next save would drop those fields. When you change the bank format in a way older code would lose data, increase `BANK_FORMAT` by 1. Only v0.15.0.2 and later check the number: once the format has been raised, do not roll back below v0.15.0.2, because older versions will still save over a newer bank.

## [0.15.0.1] - 2026-10-26

### Changed
- Dependabot no longer opens TypeScript 7+ or ESLint 10+ upgrade PRs. Both fail CI lint because `eslint-config-next` is not ready for them yet (typescript-eslint rejects TS 6.1 and later, eslint-plugin-react crashes on ESLint 10). TypeScript 6.0 upgrades still come through. TODOS.md says to remove the rule once upstream catches up.

## [0.15.0.0] - 2026-10-26

### Changed
- In the boss room, a wrong multiple-choice answer always brings a new boss question, so the next team never gets a question with options already crossed out. The team no longer chooses 重答 or 逃跑 there: the red option shows for 2 seconds, then the boss swaps the question and the turn moves on. The phone shows 「首領要換題了 ▶」, the big screen 「X答錯了！首領換一題……」 and the host 「答錯！首領換一題…」.
- The narrator says the boss brought a new question instead of offering the team another try.
- The default boss bank has 20 questions instead of 8, because every hit and every miss now uses one up. When a boss bank runs out, it repeats questions whose answers were already shown.

### Added
- The bank editor's 首領 tab suggests at least boss HP + 10 questions when the boss bank is smaller. A bank saved in the editor keeps its own boss questions, so a saved bank does not get the 12 new ones on its own.

### Fixed
- After a restart in the middle of a boss miss, the room still swaps the question on its own.
- A broken saved game whose waiting wrong answer names no team, or a question the team no longer faces, no longer freezes the room.

## [0.14.0.0] - 2026-10-26

### Changed
- Questions now live in five pools by difficulty (1 to 5) instead of inside rooms. Each room has a difficulty and deals from that pool, and rooms with the same difficulty share one pool. If a pool has no questions, the team gets one from the nearest lower pool, then a higher one. If every question in it is held by another team, the team gets a free one from the nearest pool (the lower one on a tie). When every answer left in a pool has already been shown, a question nobody has seen comes from the nearest pool before any repeat. A correct answer scores the difficulty of the pool the question came from. The big screen shows that difficulty too.
- Each game shuffles the options of every multiple-choice question, so the right answer is not always in the same spot. The phones, the host page and the big screen all show the same order.
- The default bank has 8 rooms (difficulty 1, 2, 2, 3, 4, 4, 5, 5 and reward 10, 20, 20, 30, 40, 40, 50, 50) and 72 questions: 12 in each pool except 16 at difficulty 2, plus 8 for the boss. 20 of the questions and 3 of the monsters are new.
- A bank saved before this version still loads. Each room's questions move into the pool of that room's difficulty.

### Added
- The question-bank editor has tabs: 房間 (each room's difficulty and reward, and the boss hit reward), one tab for each pool from 1 to 5, and 首領.
- The editor will not save a bank where a room's pool has no questions, for example 「第 8 房是難度 5，但難度 5 題庫沒有題目」.

### Removed
- A room saved by an older version cannot be resumed after a server restart. A game in progress during the deploy starts over.
- Once the bank editor saves in this version, older versions cannot read the stored bank. Rolling back below 0.14.0.0 then runs games on the default questions and refuses saves, but keeps the stored bank, so rolling forward again brings it back.

## [0.13.1.0] - 2026-10-25

### Fixed
- When the server cannot read the stored question bank (for example after rolling back below a newer bank format), saving in the bank editor is refused with an error instead of replacing every custom question with the default bank. The stored bank is kept as it is.
- In the same state, image cleanup waits and retries later instead of deleting images by the default bank, so pictures the stored bank still uses are not lost.
- Do not roll back below this version once a newer bank format has been saved.

## [0.13.0.0] - 2026-10-25

### Changed
- The winner is the team with the most reward points, and teams tied on reward share the win. Landing the final blow on the boss ends the game but no longer wins it by itself.
- Beating a room's monster pays that room's reward: 10, 20, 20, 30 and 40 for rooms 1 to 5. Each boss hit pays 10, and the final blow also pays a 4d20 roll (4 to 80). A flee costs no reward.
- Progress points (the difficulty of each question answered right) still decide when a team enters the boss room at 15, but only the host page shows them, as `9/15`, next to each team's reward.
- The phone shows the team's reward points (for example `120 獎勵分`) instead of `x / 15` and the progress bar. The big screen still shows no scores during play.
- The end screen ranks teams by reward and adds a 「最後一擊：隊名」 line for the team that killed the boss.
- A correct answer shows the reward it paid (for example ＋20), not the question's difficulty.

### Added
- The host can send a team straight into the boss room from 更多 → 送王房, before it reaches 15 progress. The first tap changes the button to 確定送？; a second tap within 3 seconds sends the team. It cannot be undone.
- A question bank can set each room's `reward` and the boss's `hitReward`. Banks that leave them out (including every bank saved before this version) get difficulty × 10 per room and 10 per boss hit.

### Removed
- A room saved by an older version cannot be resumed after a server restart. A game in progress during the deploy starts over.

## [0.12.0.0] - 2026-10-25

### Changed
- The default question bank is now 52 four-option multiple-choice questions: 12 in room 1, 8 in each of rooms 2 to 5, and 8 for the boss. They mix Taiwan general knowledge, 2026 news, pop culture and history, and get harder room by room. Every question is answered on the teams' phones and judged by the game, so the host never has to press 答對. The old text questions and the 6 sample multiple-choice questions are gone.
- Room 1 has 12 questions, so even with 8 teams there, a team that flees always gets a question nobody else is holding.
- No question's text names another question's answer, and no two questions share a question or an answer, so a reveal on the big screen never gives another team a free answer.
- A bank already saved in the question-bank editor stays as it is. The new default bank is used only where no bank has been saved yet.

## [0.11.1.0] - 2026-10-25

### Fixed
- In the question-bank editor, when two loads overlap, only the newest one counts. An older load that finishes late no longer overwrites the bank on screen, wipes it with "Owner key rejected.", or shows "Could not reach the server." over a load that worked.
- 載入題庫 stays 載入中… until the newest load is back, even if an older one finishes first.

### Changed
- In the question-bank editor, 儲存全部變更 cannot be pressed while a load is in progress, and 載入題庫 cannot be pressed while a save is in progress.

## [0.11.0.0] - 2026-10-25

### Added
- Teams answer multiple-choice questions on their own phones. A team taps an option, then 鎖定答案. The big screen shows the lock, holds it for 2 seconds, then reveals the result. The host no longer presses 答對 for these questions.
- A wrong lock turns only the picked option red on the big screen. The right answer stays hidden. The team then chooses 重答 (the wrong option is greyed out on its next try) or 逃跑 (a different question).
- After a correct multiple-choice answer, the game moves on to the next turn by itself, 8 to 15 seconds after the reveal, depending on how long the narration is. 下一題 on the host page still moves on at once.
- When a team has not locked an answer for 15 seconds, or has not chosen 重答 or 逃跑 15 seconds after a wrong lock, the host page offers 替{隊名}選・重答 / 逃跑, and keys 2 and 3 press them.
- When a lock gets no answer from the room within 3 seconds, the phone shows 沒送出，再按一次 and the team can lock again.
- Room 1 of the bundled question bank has 6 sample multiple-choice questions.

### Changed
- A multiple-choice question can have at most 4 options, the number of tiles on the big screen. The editor stops adding options at 4. A saved bank with more still loads and plays, but cannot be saved until those questions are cut down to 4.
- Long option text on the big screen wraps to two lines and ends with "…" instead of spilling out of its tile.
- A question a team fled after a wrong lock is not dealt again, because its wrong option was already shown to the room.

## [0.10.0.1] - 2026-10-24

### Changed
- The rooms on the big-screen map no longer show room numbers. When the map is too long to fit and the first rooms fold together, that folded block still shows "…".

## [0.10.0.0] - 2026-10-23

### Added
- The big screen shows a live dungeon map in place of the team cards. Each team is a pawn with a short name tag, moving from room to room as it answers. Rooms past the furthest team are fog. The boss room stays a closed door until the first team walks in, then opens with the boss and its HP bar. The team whose turn it is has a ▼ over its pawn, and offline teams show "zz".
- A pawn that moves hops into its new room (or charges into the boss room), and that room flashes once. Reloading the screen does not replay it. With reduced motion turned on, only the room flash stays.

### Changed
- Once any team is in the boss room, every other team joins the fight on its next correct answer, whatever its score.
- Joining the boss room no longer uses up a question from the next room, and no longer offers a branch choice for a room the team will never enter.
- A very long team name is cut short with "…" in the turn ribbon on the big screen, so the map always fits on screen.
- A room that was in progress when this version deploys starts over, and phones show the existing "game reset" notice.

## [0.9.15.1] - 2026-10-07

### Fixed
- The big screen's background music plays its bass line in time with the melody. Before, you heard only the melody for about 16 seconds, then every bass note of the loop at once.

## [0.9.15.0] - 2026-10-07

### Fixed
- The scripted end-of-game epilogue now shows team names exactly as typed. Before, a team named something like `{score}隊` got its name replaced by a number, and a name containing `$'` or `$&` was garbled.

### Changed
- About 170 fewer lines of code, with the game behaving the same. Narration errors are one error type with a reason, the room pages read the server's STATE message directly, the question-bank save returns a version conflict instead of throwing it, and several one-use helpers and unused options are gone.
- `npm run dev` starts the room server and Next.js with plain `sh`. Stopping it (Ctrl-C, or Next.js exiting on its own) also stops the room server, so port 8787 is not left taken.

### Removed
- The `concurrently` dev dependency. `npm run dev` no longer prefixes or colors each server's output.

### Added
- An e2e test that a big screen opened after the game ends shows the epilogue but does not read it aloud again, and a unit test that team names stay verbatim in every epilogue template.

## [0.9.14.10] - 2026-10-03

### Changed
- Two open items in TODOS.md pointed to `party/index.ts`, which no longer exists. They now point to `lib/room/dungeon-room.ts`.
- The comment in `scripts/check-bundle.sh` now names the current rule (server-only code may import the bank). It also states the scope of the check. Questions saved in the bank editor stay on the server and never go into the build.

## [0.9.14.9] - 2026-10-03

### Changed
- The `check:bundle` rule in CLAUDE.md is easier for agents to read. It now uses short sentences, no semicolons, and a list of the server-only files that may import the question bank. The rule itself did not change.

## [0.9.14.8] - 2026-10-03

### Changed
- The README now matches what is live. It covers the host keyboard keys, the campfire lobby, boss-room narration, background music and sound effects, disconnect notices, question media and explanations, automatic cleanup of unsaved images, and the room-expired notice. It also says Node 22 is required, and that the game runs on Vercel and Cloudflare with automatic deploys. A new cost note explains that AI narration has no call limit, so production needs an Anthropic spend limit.
- TODOS.md cleaned up: the localStorage item is marked done, and the ESLint 10 / TypeScript 7 blockers were rechecked (still blocked). Newly recorded: frontend e2e coverage, the 5 lint-tool advisories with no upstream fix, adding dead-code and shell checks to `/health`, and why the room still fetches the bank on every wake.
- `/health` has a fixed tool list in CLAUDE.md. The first baseline is 10/10 on the 3 categories it can check (types, lint, tests).

## [0.9.14.7] - 2026-10-03

### Added
- Unit tests for the 「伺服器重新啟動，遊戲已重置」 notice. The room-message parsing and the restart check behind it moved into a small `readRoomMessage` function that the shared room connection calls, so it can be tested without a browser. Before this, no test covered the notice at all. No behavior change.

## [0.9.14.6] - 2026-10-03

### Changed
- The end-of-game epilogue is now written by Claude Sonnet 5.5 instead of Claude Sonnet 5, at the same price. Thinking is switched off with `between_tools`, which is how this model does it (the old `disabled` setting is rejected by Sonnet 5.5). Narration during the game is unchanged (Claude Haiku 4.5). If the new model fails or is slow, the epilogue still falls back to the built-in one.

## [0.9.14.5] - 2026-10-03

### Security
- First `/cso` security audit (static, partial coverage within its time budget). One supported finding, medium: anyone can open a room, become its host and keep triggering paid AI narration calls, since there is no cap on how many a room makes. Decision for now: cap spend with an Anthropic account spend limit instead of changing the game; a per-room narration budget is recorded as a TODO with the trigger for doing it.
- Confirmed during the audit: question text and answers never go into the AI narration prompt, the question-bank API fails closed without the owner key, and the room server only routes the room binding. The prompt-moderation TODO drops to P4.
## [0.9.14.4] - 2026-10-03

### Changed
- Patch upgrades: Next.js 16.3.6 → 16.3.8 (and `eslint-config-next` with it), wrangler 4.137 → 4.147, vitest 5.0.1 → 5.0.3, and the latest Cloudflare Workers types. No game behavior changes.

### Fixed
- `npm audit` drops from 8 findings to 5. The 3 fixed ones came in through wrangler's bundled `undici` (now 7.29.1). The 5 left are one chain inside the lint tooling (`eslint-config-next` → `fast-glob@3.3.1` → `micromatch` → `braces`), where even the newest `braces` has no fixed release yet. It only touches lint runs over the project's own files, never the deployed app.

## [0.9.14.3] - 2026-10-03

### Changed
- CI now runs on a pinned Ubuntu 24.04 runner instead of `ubuntu-latest`, which GitHub switches to Ubuntu 26 on 2026-10-19. Moving to 26 is a deliberate step later (see TODOS.md), not a surprise red build.
- The Node version is pinned to 22 in a new `.nvmrc`, and CI reads it from there, so CI and Cloudflare's Worker build use the same version.

### Fixed
- The full unit test suite now also passes on Node 26. One bank-image upload test built its fake request in a way Node 26 rejects.

## [0.9.14.2] - 2026-10-02

### Added
- Test coverage for two things the host can do from the ⚙ 更多 drawer: saving the director notes, and downloading the narration transcript (the downloaded file must contain the saved notes and a real narration line).
- Unit tests for the browser-storage helper and for how a browser remembers a room's host token (a `#k=` link wins and is kept, one token per room, a newer link replaces an older one). No game behavior changed.

## [0.9.14.1] - 2026-10-01

### Fixed
- A flaky end-to-end test of the bank editor no longer fails the CI check on slow runners. Every save in the test now waits for the request to finish before reloading the page, so a reload can't cancel a save that is still in flight. Test-only; the editor itself is unchanged.

## [0.9.14.0] - 2026-10-01

### Changed
- Internal cleanup with no change to how the game plays: the host, phone and big-screen pages now share one room-connection hook instead of three copies, and duplicated logic in the narration picker, turn order, room server, music player and bank editor was folded together. About 200 fewer lines.
- A phone now sends its JOIN once per connection. It used to send a second, redundant one right after connecting.

### Removed
- Unused pieces: the `vite` runtime dependency, `next.config.ts` (a dev-only LAN origin the playtest flow never used), the `typecheck:worker` script, and the separate R2 image-cleanup wrapper (the bank store already logs a failed delete).

## [0.9.13.1] - 2026-10-01

### Changed
- The room server (Cloudflare Worker) now deploys through Cloudflare's own GitHub connection (Workers Builds) on every merge to `main`, the same way Vercel deploys the frontend. No deploy secret is stored in GitHub any more.

### Removed
- The GitHub Actions `deploy-worker` job. Without repository secrets it skipped every deploy while still showing green, which left the live Worker at v0.9.0.0 while `main` reached v0.9.13.0.

## [0.9.13.0] - 2026-09-29

### Added
- Rooms 3 to 5 now have their own monsters instead of recoloured copies: a blue lost slime with a question mark over its head, a crying ghost, and a crowned slime king standing guard with a spear. The live question bank keeps its current monsters until it's re-seeded, since the bank editor doesn't offer a monster picker yet.

## [0.9.12.0] - 2026-09-29

### Added
- The big screen's lobby has a flickering campfire in the middle, and each team's adventurer runs in to gather around it as the team joins. With five or more teams the characters shrink and long names are shortened, so all eight fit.

## [0.9.11.0] - 2026-09-29

### Added
- When a team's answer takes it into the boss room, the narrator now says so. With AI narration on, it also calls back the choices the team made at the forks on the way; the scripted fallback just announces the entrance.

## [0.9.10.0] - 2026-09-29

### Added
- The host can judge from a laptop keyboard: 1 for correct, 2 for wrong (retry), 3 for wrong (flee), and 1 or Enter for 下一題 while the answer is on show. The buttons show the key on devices with a mouse. The keys do nothing while typing in the notes box or when combined with Ctrl/⌘/Alt.

## [0.9.9.0] - 2026-09-29

### Added
- Phones and the big screen now say 「連線中斷，重新連線中…」 while their connection is down, instead of just freezing. When a phone reconnects, it tells the team if its turn was skipped while it was offline, or how many answers were judged in the meantime.

## [0.9.8.0] - 2026-09-29

### Added
- Sound effects on the big screen: a fanfare when the game starts, a chime for a correct answer, a buzz for a wrong one, a swoop when a team flees, a thud when the boss is hit and a victory run when it falls. Like the music, they're generated in the browser and play when the 🎵 music toggle is on.

## [0.9.7.0] - 2026-09-29

### Fixed
- On browsers that load their voices a moment after the page opens, the first narration after turning the big screen's voice on could be silently skipped. It's now read out as soon as the voice is ready.

## [0.9.6.0] - 2026-09-29

### Fixed
- When a room had been idle long enough to be deleted, the host page, phones and big screen still said "resting, your progress is saved". They now say the room has expired and the last game is gone; reconnecting opens a fresh room.
- A phone or computer that kept reconnecting on its own in the background (a flaky network, the system waking it) kept the room from ever resting. Only reconnects a person asks for (opening or reloading the page, or tapping 重新連線) count as activity now.

## [0.9.5.0] - 2026-09-29

### Added
- The big screen can play background music: an 8-bit dungeon loop, generated in the browser, so there are no music files to download or license. Turn it on with the 🎵 button next to the voice toggle; the setting is remembered. The music gets quieter whenever the narrator is speaking.

## [0.9.4.0] - 2026-09-29

### Fixed
- If the big screen reconnected in the few seconds between the boss falling and the epilogue arriving, the epilogue appeared on screen but was never read aloud. It's now read aloud; reloading a finished game still doesn't repeat it.

## [0.9.3.0] - 2026-09-29

### Fixed
- An image uploaded in the bank editor but never saved (tab closed, browser crash, a save that hit a conflict) used to stay in storage forever. It's now deleted after the same wait as any other image the bank stopped using; an image that does get saved is kept.

## [0.9.2.0] - 2026-09-29

### Fixed
- When two narrations were being written at once and the older one finished last, it replaced the newer line on every screen, and a phone that reconnected afterwards was shown the out-of-date line. The older line is now dropped.

## [0.9.1.0] - 2026-09-29

### Changed
- The home page has a new backdrop: you're standing in a dungeon corridor, with brick walls running off into the dark, a beamed ceiling hung with chains and cobwebs, flickering torches on both walls, and an iron-banded door at the far end. A skull, bones, a treasure chest and a barrel lie on the floor. Like the rest of the art, it's drawn in code, so the page doesn't download any images.
- The home backdrop now keeps its pixels square at any screen size, instead of stretching one fixed grid to fill the window.

### Fixed
- Replacing or removing a question's image in the bank editor while a game was running deleted that image straight away, so the running game's question or explanation image vanished. Removed images now stay available until every game that could still be using them has ended (a room's 24-hour expiry plus an hour), and one that's put back in the meantime is never deleted.

## [0.9.0.0] - 2026-09-24

### Added
- A question (or multiple-choice question) can now show its prompt as text, an uploaded image, or a YouTube video — the same slot, not three separate question types. The standalone "image question" type is gone; images are just one of the three ways any question can look.
- Any question can also carry an optional "詳解" (detailed explanation) — its own text/image/video, independent of the question's own content — shown to everyone right after a team answers correctly.
- When a team answers correctly, the correct answer (and its explanation, if there is one) now appears on the big screen and every phone, not just the host's own screen — since everyone at the party already watches the shared screen together, there was nothing being protected by keeping it host-only.
- The host decides when the room moves on: after a correct answer, the big screen and every phone show the answer in place of the next question until the host presses 「下一題」, so an explanation video can play as long as the room wants. A phone that reconnects mid-reveal still sees it, and the answer that wins the game shows on the podium screen. With two host devices, a late 「下一題」 tap from one can't close a newer reveal the room hasn't seen yet.
- The host's own screen shows a YouTube question as 「影片題（看大螢幕）」 instead of a thumbnail-sized video that YouTube refuses to play.
- A question whose answer was already shown this way won't come back around for a team who hasn't faced it yet, even after a room or boss question pool reshuffles.
- The host's own screen now shows a small preview of a question's image or video too, so judging doesn't mean squinting at the big screen from across the room.

### Fixed
- The bank editor's image-upload button could collide between two image questions in the same room, sending an upload to the wrong question's slot.
- Switching a question between 問答/選擇 in the bank editor silently discarded its explanation.
- The boss could ask the question whose answer was still on screen right after a team got it right, handing the next team a free hit. Fleeing the last unanswered boss question now keeps it (and the teams' picks) instead of rotating to one whose answer everyone has seen.
- A room could re-show an already-revealed question while one that had only been fled was still unanswered.
- Pasting a YouTube link from a phone's share button (`watch?feature=share&v=…`) or a `/live/` link is now recognized.
- Switching an image slot to another media type while its upload was still in flight could let the finished upload overwrite what you switched to; the media tabs now wait for the upload.
- Clicking a media-type tab that was already selected in the bank editor asked to discard — and, on confirm, actually discarded — content that hadn't changed at all.
- A game already in progress when this version deployed would have had every correctly-answered question wrongly rejected after the next server restart, due to a missing field on old saves. Fixed before it shipped.

## [0.8.0.0] - 2026-09-23

### Added
- Narration now runs longer: events where the story moves on to another team get 3 lines instead of 2 (what just happened, a bit of atmosphere, then who's up next), and events that end there (a boss kill, the last judged event) get 2 instead of 1. Same per-line length as before, just more of it.

### Fixed
- **Data safety:** a saved room's narration field changed shape in this release, but the version marker that tells the server "this old save is unreadable" wasn't bumped to match — every room mid-game at deploy time would have had its progress silently wiped on the next restart. Fixed before it shipped.
- A narration line the AI wrote that got rejected (too long, contained markup) could, in rare cases, cause a later valid line to land in the wrong spot on screen — e.g. the "who's up next" line appearing where the atmosphere line should be. Fixed.

## [0.7.3.0] - 2026-09-23

### Changed
- Dev-tooling upgrades, no user-facing change: React/react-dom 19.2.4 → 19.3.0, Vitest 4.1.11 → 5.0.1 (with Vite and `@types/node` bumped to match), `concurrently` 9.2.4 → 10.0.5. ESLint 10 and TypeScript 7 were attempted and reverted — both broke on `eslint-config-next`'s bundled plugins not yet supporting them; revisit once upstream catches up.

## [0.7.2.0] - 2026-09-23

### Fixed
- Patched a critical and two high-severity dependency vulnerabilities (Next.js unauthenticated RCE on Windows-hosted servers, Next.js unauthenticated RCE in the AVIF image-optimization path, a postcss XSS/path-traversal chain) by bumping Next.js 16.2.4 → 16.3.6. Neither RCE's precondition applies to this app today, but the fix was free.
- Replaced a deprecated partyserver API (`lobby.party`) in the Worker's room-vs-other-bindings security gate with its typed replacement (`lobby.className`), pre-empting a behavior change partyserver's own deprecation notice says is coming in its next major version.

## [0.7.1.0] - 2026-09-23

### Added
- The homepage now links to the question-bank editor (previously reachable only by typing `/bank-editor` directly).

### Fixed
- The question-bank editor's multiple-choice questions had their question-text field squeezed down to about 20px wide by a CSS conflict with the type dropdown next to it — present and editable, but effectively invisible. Fixed; the field now takes up its proper share of the row.

## [0.7.0.0] - 2026-09-22

### Added
- The big screen can now narrate the game out loud using the browser's built-in text-to-speech: narration lines and turn-transition prompts, plus the ending epilogue. Off by default — a toggle button (bottom-right of the screen) turns it on, and the choice is remembered on that device. Prefers a Traditional Chinese (Taiwan) voice when one is available; the toggle is hidden entirely on browsers without speech support.

## [0.6.0.1] - 2026-09-23

### Fixed
- **Security:** the whole question bank — every question and answer — was shipping inside the question-bank editor page's public JavaScript file, readable by anyone who opened it, regardless of the owner key. Fixed by moving the bank data out of the file the editor page imports; the editor's own code never needed the actual answers to begin with.

## [0.6.0.0] - 2026-09-23

### Added
- Questions can now include an uploaded picture: authors pick "圖片" in the question-bank editor, choose an image file, and write the answer — same as a text question, but with a picture to look at.
- Teams and the big screen both show the question's picture, sized to fit without cropping. If a picture ever fails to load, it just quietly disappears — the question text and judging keep working either way.

### Changed
- Uploaded pictures are stored in Cloudflare's object storage and served from a stable, long-lived URL. Removing or replacing a picture (deleting its question, swapping the image, or switching a question away from the picture type) cleans up the old file automatically.

## [0.5.0.0] - 2026-09-22

### Added
- Questions can now be multiple choice: authors pick this in the question-bank editor, add options, and mark the correct one. Text questions still work exactly as before.
- Teams see the options on their own phone during their turn and can tap one — and change their mind and re-tap right up until the host judges the answer.
- The host sees which option a team currently has picked, highlighted next to the question, before deciding correct or incorrect. The host still makes the final call either way — a team's tap is never auto-scored.

### Changed
- The question-bank editor now shows a "問答"/"選擇" (text/multiple choice) switcher per question, with dynamic add/remove for options and a radio to mark the correct one. Switching a question's type clears its old content rather than trying to convert it.

## [0.4.0.0] - 2026-09-22

### Added
- A question-bank editor at `/bank-editor`, gated by an owner key: load the whole question bank, add, edit, or delete questions per room and the boss, and save. Text questions only for now.
- The question bank now lives in its own cloud storage (a Durable Object) instead of only the file bundled into the app, so it can be edited without a redeploy. If that storage is ever unreachable, new games fall back to the bundled bank automatically — a game is never blocked from starting.
- Saves are conflict-checked: if the bank changed since you loaded it (another tab, another device), your save is rejected with a clear message instead of silently overwriting someone else's edit.

### Fixed
- The size limit on saving the bank now checks the actual data sent, not just a header a request could lie about or omit.

## [0.3.0.0] - 2026-09-22

### Added
- Teams now hit a DM-style branching choice each time they clear a room: two fixed options ("fight" / "negotiate") appear right on their own phone, don't block the game for anyone else, and can be answered whenever — even after the team has moved on to a later room.

### Fixed
- A rare corrupted save (from before this feature existed, or otherwise malformed) could crash a room on restart instead of just discarding the bad entry.

## [0.2.0.0] - 2026-09-22

### Added
- Rooms nobody is using now rest and are eventually forgotten. Two hours with no real activity (someone joining, starting, judging, taking notes) closes every connection and shows a "resting" notice with a reconnect button — the game itself stays saved. Twenty-four hours with no activity forgets the room entirely and frees its 4-letter code for reuse.
- Creating a room whose code happens to already belong to someone else's room no longer fails silently — the host page automatically tries a new code, up to five times, before showing an error.

### Fixed
- A room watched only on the big screen, with nobody ever actually playing, now still eventually rests — closing a gap where an unattended TV could keep a room (and its Cloudflare usage) alive indefinitely.
- A rare timing window during room cleanup could let a connection arriving at exactly the wrong moment write stale data back into storage that was being cleared; that window is now closed.
- The room's own wake-up alarm could be silently lost if the server was recycled at just the wrong moment; the fix waits for the alarm to be durably scheduled before considering the check complete.
- At very short idle/expiry settings (used by the automated tests, not real play), the room's saved "last active" time could round away enough precision to make a just-active room look idle; the rounding now scales with the configured duration instead of always rounding to the minute.
- A rare case where the host's browser lost its saved key at exactly the wrong moment could leave the screen stuck with no error message; it now shows the normal error instead.

### Changed
- The README now explains the resting/forgetting behavior and its Cloudflare usage protection.
