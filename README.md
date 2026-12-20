# Lumen

A personal manifestation app. Describe the life you want and Lumen writes a short present-tense story with your name and the people you love in it, then reads it aloud over a generated soundscape (rain, ocean, fireplace or café).

## Features

- Personalised story writing (Claude)
- Narration with four voices and paragraph highlighting
- Ambient soundscapes generated with the Web Audio API
- Swipeable affirmation cards
- Private library with a "Came true" list

## Running it

It is a single `index.html` with no build step. Story writing, narration voices and the synced library use claude.ai artifact capabilities, so they work when the page runs as a Claude artifact. Opened elsewhere, the soundscapes and browser speech still work and saved stories fall back to local storage.
