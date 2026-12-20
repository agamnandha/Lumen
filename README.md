# Lumen

A personal manifestation app. Describe the life you want and Lumen writes a short present-tense story with your name and the people you love in it, then reads it aloud over a generated soundscape (rain, ocean, fireplace or café).

## Features

- Personalised story writing (Claude)
- Narration with four voices and paragraph highlighting
- Ambient soundscapes generated with the Web Audio API
- Swipeable affirmation cards
- Private library with a "Came true" list

## Running it

A single `index.html` with no build step, so it runs on GitHub Pages as is.

Stories are written in one of three ways, in this order:

1. As a Claude artifact on claude.ai, Claude writes them directly.
2. Anywhere else, if you paste a Claude API key under "Claude API key", the page calls the Anthropic API from your browser. The key is kept in that browser's local storage only.
3. With no key, a built-in writer creates the story offline.

Narration uses Claude voices inside claude.ai and the browser's own speech voice elsewhere. Saved stories sync inside claude.ai and stay in local storage elsewhere.
