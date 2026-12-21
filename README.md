# Lumen

A personal manifestation app. A short, gentle conversation gets to know you: your goals, why they matter, the people you love and your dream life. Lumen then writes personalised stories set on the day those dreams have come true and reads them aloud over a soundscape.

## Features

- Conversational onboarding, one question per screen, with warm replies to your answers
- Three personalised stories made from your answers: your main goal, your dream life, and your relationship or work
- Manifest on demand: type anything and get a new story
- Narration with paragraph highlighting, plus rain, ocean, fire and café soundscapes made with the Web Audio API
- Swipeable affirmations
- Wall of Manifestations for stories that came true

## Running it

A single `index.html` with no build step, so it runs on GitHub Pages as is. Everything you enter is saved in your browser's local storage.

Stories and replies are written in one of three ways:

1. As a Claude artifact on claude.ai, Claude writes them.
2. Anywhere else, with a Claude API key added in Settings, the page calls the Anthropic API from your browser. The key stays in that browser.
3. With no key, a built-in writer creates them offline from your answers.
