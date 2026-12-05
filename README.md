# Birthday Quest: a phone scavenger hunt for kids

A bright, animated scavenger hunt that runs in a phone browser. The birthday kid
follows clues around the house, answers fun trivia, collects 9 secret-letter
crystals, and unlocks the GRAND GIFT at the end. It has silly sound effects and a
map of your home that fills in as they explore.

It's a single file (`index.html`) with no install and no account.

## Try it

Open `index.html` on a phone, or serve the folder and open it from your phone:

    python3 -m http.server 8000

It starts with a sample hunt for a made-up kid called Sam in a made-up apartment,
so you can play it right away.

## Make it yours

Tap the 🔒 lock and enter the parents PIN (`1234` by default; change it in setup). In Parents mode you can:

- set your kid's name and age, and the message they'll see at the end
- upload a picture of your own floor plan for **Home** and **Garage**
- add places by tapping the map, then drag them to move
- write each clue, hint, and multiple-choice question
- pick a place type: **gift** (a small present), **crystal** (gives one secret letter),
  or **grand** (the big finale)
- pick a color palette
- undo, skip, or reset progress while you test

Themes are built in for Minecraft, Pokémon, LEGO, Dog Man, Wings of Fire, and Warrior Cats.
You can write your own questions for anything your kid loves.

## Good to know

- Everything is saved in the phone's browser (`localStorage`). Set up the hunt on
  the same phone your kid will use.
- Animations use GSAP from a CDN. Without internet the hunt still works, just with fewer animations.
- Don't hide anything in your kid's own room. They'll find it too early!
- If you publish your own copy, think twice before uploading your real floor plan.
