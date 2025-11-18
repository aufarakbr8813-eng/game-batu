# 👨‍🏫 Teacher's Guide

## Overview

This Rock Paper Scissors game is designed as an educational project for junior high school students (ages 12-15) who are learning web development. It introduces core concepts of modern web development through a fun, interactive game.

## Prerequisites for Students

### Required Knowledge
- ✅ Basic HTML (tags, elements, attributes)
- ✅ Basic CSS (selectors, properties)
- ✅ Basic JavaScript (variables, functions, if/else)

### Not Required (Will Be Taught)
- ❌ Svelte or SvelteKit
- ❌ TypeScript (we'll explain as we go)
- ❌ Build tools
- ❌ Component-based architecture

## Lesson Plan Suggestions

### Session 1: Introduction (1 hour)
**Goal**: Get the project running and understand the basics

1. **Setup (15 min)**
   - Install Bun
   - Clone/download project
   - Run `bun install` and `bun run dev`
   - Open in browser

2. **Tour of the App (15 min)**
   - Play both game modes
   - Discuss what happens when
   - Identify the different "screens"

3. **File Structure (15 min)**
   - Show `src/routes/` folder
   - Explain `+page.svelte` convention
   - Open home page in editor

4. **The Three Sections (15 min)**
   - Point out `<script>`, HTML, `<style>`
   - Make a simple change (e.g., title text)
   - Save and see hot reload

### Session 2: Understanding Reactivity (1-1.5 hours)
**Goal**: Learn how Svelte's magic works

1. **Read README sections 1-4** (20 min)
2. **Examine Home Page** (20 min)
   - Trace button click
   - Understand `goto()`
   - Modify button text
3. **Simple Exercise** (30 min)
   - Add a third button (e.g., "Rules")
   - Create `/rules/+page.svelte`
   - Show game rules
   - Link back to home

### Session 3: Game Logic (1.5 hours)
**Goal**: Understand the PvP mode

1. **Read README section 5** (20 min)
2. **Walkthrough PvP Code** (30 min)
   - Trace Player 1 selection
   - Trace Player 2 selection
   - Walk through `determineWinner()`
3. **Exercises** (40 min)
   - Change win message text
   - Add a tie counter
   - Modify the emojis used

### Session 4: Advanced Features (1.5 hours)
**Goal**: Understand CPU mode and async code

1. **Read README section 6** (20 min)
2. **Discuss `setTimeout`** (15 min)
   - Why we wait 1 second
   - What `isThinking` does
3. **Random Numbers** (15 min)
   - How `Math.random()` works
   - Practice in console
4. **Exercises** (40 min)
   - Change CPU thinking time
   - Show CPU's choice before revealing result
   - Make CPU always pick rock (easy mode)

### Session 5: Styling & Polish (1 hour)
**Goal**: Learn CSS in Svelte and animations

1. **Scoped Styles** (15 min)
   - Why styles don't leak
   - How to share styles
2. **Animations** (20 min)
   - Examine `@keyframes bounce`
   - Modify animation speed
   - Create new animation
3. **Exercises** (25 min)
   - Change color scheme
   - Add hover effects
   - Create custom animation

### Session 6: Challenges (1-2 hours)
**Goal**: Independent practice

Choose from beginner/intermediate challenges in README:
- Best of 5 mode
- Sound effects
- LocalStorage for high scores
- New game variations (Rock-Paper-Scissors-Lizard-Spock)

## Teaching Tips

### 1. Start Simple
- Don't explain everything at once
- Focus on one concept per session
- Let students explore between sessions

### 2. Encourage Experimentation
- Breaking things is learning!
- Use version control (git) to revert
- "What happens if we change X?"

### 3. Live Coding
- Type code in front of students
- Make mistakes intentionally
- Show debugging process

### 4. Pair Programming
- Have students work in pairs
- One types, one navigates
- Switch roles regularly

### 5. Show, Don't Just Tell
- Always demonstrate in browser
- Use developer tools
- Inspect the DOM together

## Common Questions & Answers

### "Why Svelte instead of React?"
- Simpler syntax (no JSX complexity)
- Less boilerplate
- Easier for beginners
- Built-in reactivity
- Smaller learning curve

### "Why TypeScript?"
- Catches errors early
- Better editor support
- Industry standard
- Not much harder for beginners

### "Why Bun instead of npm?"
- Faster
- Simpler
- Modern
- Better error messages

### "Do students need to know this for the web?"
- Yes! Component-based thinking is universal
- Svelte concepts apply to React, Vue, etc.
- Modern web development standard

## Troubleshooting

### Port Already in Use
```bash
# Kill process on port
lsof -ti:5173 | xargs kill -9
```

### Hot Reload Not Working
1. Save the file
2. Check terminal for errors
3. Refresh browser
4. Restart dev server

### TypeScript Errors
```bash
# Check for errors
bun run check

# Often fixed by restarting dev server
```

### Styles Not Applying
1. Check selector spelling
2. Verify `<style>` tag is closed
3. Check browser DevTools

## Assessment Ideas

### Knowledge Check (Verbal/Written)
1. What are the three sections of a Svelte file?
2. How does Svelte know when to update the page?
3. What does `{#each}` do?
4. How is `on:click` different from `onclick`?

### Practical Assessment
1. Add a "Best of 3" mode
2. Create a new game mode
3. Add a settings page
4. Style the game differently

### Project Extension
Students create their own game:
- Tic-Tac-Toe
- Memory/Matching game
- Number guessing game
- Quiz app

## Additional Resources for Teachers

### Official Docs
- [Svelte Tutorial](https://svelte.dev/tutorial)
- [SvelteKit Docs](https://kit.svelte.dev/docs)

### Video Tutorials
- [Svelte Tutorial for Beginners (YouTube)](https://www.youtube.com/results?search_query=svelte+tutorial)

### Community
- [Svelte Discord](https://svelte.dev/chat)
- [Svelte Reddit](https://www.reddit.com/r/sveltejs/)

## Extension Projects (Advanced)

Once students master this project:

1. **Add Database** (Supabase)
   - Save high scores
   - User accounts
   - Leaderboard

2. **Multiplayer** (WebSockets)
   - Play against remote opponent
   - Real-time updates
   - Lobby system

3. **Mobile App** (Capacitor)
   - Turn into mobile app
   - Use device features
   - App store deployment

---

## Quick Reference

### Running Commands
```bash
bun install          # Install dependencies
bun run dev          # Start dev server
bun run build        # Build for production
bun run check        # Type check
```

### File Locations
- Home page: `src/routes/+page.svelte`
- PvP mode: `src/routes/pvp/+page.svelte`
- CPU mode: `src/routes/cpu/+page.svelte`

### Making Changes
1. Edit file in `src/routes/`
2. Save (Ctrl+S / Cmd+S)
3. Browser auto-refreshes
4. Check for errors in terminal

---

**Good luck teaching! 🎓**
