# Maya's Magical Word Adventure

This is a reading game for a first grader learning high-frequency words. Ollie the owl reads every direction aloud, so she can play without a grown-up reading to her.

It has 100 words in 20 levels, on an adventure map with 10 magical places, and 10 kinds of games. It runs in the browser on iPads, tablets, phones, Chromebooks and computers, with nothing to install and no account.

## How to play

1. Open the page and tap **▶️ Start**. One tap is needed to turn on sound on tablets.
2. Tap **🌈 Start Today's Adventure** for a 10–15 minute session:
   - a quick review of earlier words that are due or tricky
   - meeting the new words
   - a word game (a different one each day)
   - a spelling game
   - a sentence game
   - a Star Check, or a read-aloud round on the day the words are new
3. Everything else is on the home menu:
   - Adventure Map
   - Learn My Words
   - Play Word Games
   - Practice Spelling
   - Read a Story
   - Review Tricky Words
   - My Rewards
   - My Magical Castle
   - Parent Dashboard

Progress saves automatically. If she comes back the same day, Start takes her straight back to where she left off.

## The 10 activities

1. **Meet the Words:** a big flashcard with Hear the Word, Hear the Letters (each letter lights up as it is spoken), Hear a Sentence, and Hear It Slowly (sound groups light up). A ♥ marks the tricky part to remember by heart, for example the **ai** in *said*.
2. **Listen and Find:** Ollie says a word and she picks it from four choices. A wrong pick is read aloud with a gentle "Let's try again!", and a hint appears after two misses.
3. **Pop the Balloons:** five slow-floating balloons. They can also be stopped so they stay still. There is no time limit.
4. **Build the Word:** she drags or taps letter tiles into boxes. There are Hear it, Undo, Reset, Hint and Peek buttons. Extra letters appear as her spelling improves.
5. **Missing Letter:** she picks one of three letters. No choice spells a different word from the list.
6. **Feed the Word Monster:** she drags or taps the right word cookie to the monster.
7. **Complete the Sentence:** a picture, a sentence with a blank, and three choices, where only one word fits. The full sentence is then read with each word lit up.
8. **Word Detective:** she finds every copy of a word in that level's short story, with a counter. Then the story is read aloud.
9. **Memory Match:** ten cards, five pairs, and each word is read when its card flips.
10. **Read It Aloud:** she reads a word, then taps ⭐ I Read It, or 🔊 to hear the answer. The microphone is optional and must be allowed by a parent. It only cheers her on and never marks her wrong. When it is used, the browser sends her speech to its own speech service (for example Google, Apple or Microsoft) to recognize the word; this app never records or saves audio. No audio is recorded or saved.

**Star Check (end of each level):** 5 word-recognition questions, 3 spelling questions and 2 sentence questions. Hints appear only after a first try.

| Score | Result | What happens |
|---|---|---|
| 10/10 | ⭐⭐⭐ Word Superstar | The next level unlocks |
| 8–9 | ⭐⭐ Great Reader | The next level unlocks, then she reviews missed words |
| 6–7 | ⭐ Growing Reader | She practices missed words |
| 0–5 | 🌱 Keep Practicing | Guided review |

First-try answers and corrected answers are recorded separately.

## Remembering tricky words

- **Separate tracking:** each word's recognition and spelling are tracked separately.
- **Word stages:** 🌱 New → 🌷 Learning → 🌻 Growing → ⭐ Mastered. A word counts as mastered only after she reads it correctly on the first try in **three separate sessions**.
- **Review schedule:** words come back after about 1, 3, 7, 14 and 30 days. Missed words come back sooner, and the daily session mixes review words in with new ones.

## Rewards (never taken away)

- **⭐ Stars:** one for each correct answer.
- **💎 Gems:** earned by finishing activities and sessions.
- **🏆 Trophies:** one for each level passed, and each trophy brings a 🦄 collectible magical animal (20 in all).
- **👑 Crowns:** one for each completed map location.
- **🎁 Treasure chests:** for star, mastery and practice-day milestones.
- **Castle shop:** gems buy decorations for her 🏰 castle, outfits for Ollie, and pets.

## Parent Dashboard (4-digit PIN)

**Progress:**
- Words introduced and mastered
- Words that need practice
- Recognition and spelling accuracy
- Practice time today and for the week
- Completed levels and Star Check history
- A color-and-emoji table for every word
- Recommended words for the next session

**Settings:**
- Child's name
- New words per session
- Difficulty
- Narration speed
- Music and sound effects
- Floating or still balloons
- Reduced motion
- Microphone permission
- Which activities appear

**Word lists:**
- Add, remove or restore the words in any level (custom words can include a sentence)
- Enter the teacher's weekly words (they appear on the map)
- Enter a custom spelling list

**Printables:** flashcards (with ♥ marks) and worksheets (read/trace/write, missing letter, fill-in-the-blank with a word bank).

**Data:**
- Export or import progress (JSON)
- Reset progress (asks twice)
- Change the PIN. If the PIN is forgotten, a grown-up question resets it.

## Privacy and technical notes

- **Storage:** everything is saved only on this device, in localStorage. There are no accounts, ads, trackers or purchases, and the app itself makes no outside requests. If the browser blocks storage, the app says so and the parent can use Export.
- **Imports:** an imported progress file is checked field by field before it replaces anything, and the previous progress is kept as a backup on the device.
- **Microphone (optional, off by default):** the browser's speech recognition may send her voice to the browser maker's speech service. The app never records or stores audio.
- **Voice:** the device's own voice reads aloud (the Web Speech API), preferring an on-device US English voice. Each device's voice sounds a little different.
- **Offline:** after the first visit, `sw.js` keeps the app working offline; when online, the newest version always loads first.
- **Files:** a single `index.html` with the Andika font embedded (SIL Open Font License), plus `sw.js`, `manifest.webmanifest`, `icon.svg` and PNG home-screen icons (180, 192 and 512 px).
