# Derinin Malikanesi

## Project Overview
Interactive study platform for a 6th grade Turkish student (Derin) preparing for 2nd semester exams.
Built as a single-page HTML application with no build tools or dependencies needed.

## Tech Stack
- **Single HTML file** with embedded CSS and JavaScript
- **No framework** — vanilla HTML/CSS/JS
- **Google Fonts** — Nunito, Baloo 2, Caveat
- **Hosting** — Surge.sh (https://derinin-malikanesi.surge.sh)
- **No build step** — open index.html directly or serve with any static server

## Architecture
Everything lives in `index.html`:
- CSS styles are in a `<style>` block in `<head>`
- All lesson data is in JavaScript objects (`lessons` array)
- App logic (routing, progress, gamification) is in a `<script>` block at the bottom
- Progress is stored in `localStorage` under key `derin_state`

## Content Structure
- **Türkçe (5 rooms):** Zamirler → Edatlar/Bağlaçlar → Fiiller → Yazım Kuralları → Paragraf Analizi
- **İngilizce (5 rooms):** Occupations → Holidays → Bookworms → Saving the Planet → Democracy
- Each room has 3-5 steps: teach → exercise → teach → exercise → challenge
- All exercises are open-ended (textarea, no multiple choice)
- Curriculum follows MEB 2025-2026 Türkiye Yüzyılı Maarif Modeli

## Key Features
- Step-by-step micro-lessons (Duolingo-style progression)
- XP system (+15 per exercise, +50 per room completion)
- Level system (every 200 XP = new level)
- Streak tracking (daily login)
- Room locking (must complete previous room to unlock next)
- Confetti celebration on room completion
- Fully responsive (mobile-friendly)

## Deployment
```bash
# Deploy to surge.sh
cd derinin-malikanesi
surge . derinin-malikanesi.surge.sh

# After updates, redeploy with same command
surge . derinin-malikanesi.surge.sh
```

## Coding Conventions
- Turkish content uses ASCII-friendly spelling (no special chars like ş, ç, ğ, ı, ö, ü in the code)
- CSS uses custom properties (variables) defined in `:root`
- Colors follow a mansion theme: gold (#D4A853), burgundy (#8B2252)
- Türkçe cards use red tones, İngilizce cards use teal tones
- All animations use CSS transitions/keyframes (no JS animation libraries)

## Adding New Content
To add a new lesson room, add an object to the `lessons` array:
```js
{
  id: 'unique_id',
  floor: 'turkce' or 'ingilizce',
  title: 'Room Title',
  sub: 'Short description',
  steps: [
    {
      tag: 'teach' | 'practice' | 'challenge',
      title: 'Step Title',
      content: '<p>HTML explanation content</p>',
      exercise: {
        q: 'Question text',
        hint: 'Optional hint',
        answer: 'Sample answer shown after student submits'
      }
    }
  ]
}
```

## Important Notes
- Do NOT split into multiple files — single HTML is intentional for easy sharing
- Progress resets if localStorage is cleared
- The site works offline once loaded (except Google Fonts)
- Target audience is a 12-year-old, keep language simple and encouraging
