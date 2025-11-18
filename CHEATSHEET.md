# 📝 Svelte Quick Reference Cheat Sheet

## Svelte File Structure

```svelte
<script lang="ts">
  // JavaScript/TypeScript code
  let count = 0;
  function increment() {
    count++;  // Automatically updates UI!
  }
</script>

<!-- HTML markup -->
<button on:click={increment}>
  Clicks: {count}
</button>

<style>
  /* Scoped CSS - only affects this component */
  button {
    background: blue;
    color: white;
  }
</style>
```

## Variables & Reactivity

```typescript
// Simple reactive variable
let name = "Alex";

// Update automatically triggers re-render
name = "Jordan";

// Objects & arrays are reactive too
let scores = { player: 0, cpu: 0 };
scores.player++;  // UI updates!

// Arrays
let items = [1, 2, 3];
items.push(4);  // UI updates!
items = items;  // Force update if needed
```

## Displaying Data

```svelte
<p>Hello {name}!</p>
<p>Score: {scores.player}</p>
<p>Result: {2 + 2}</p>
```

## Conditional Rendering

```svelte
{#if score > 10}
  <p>You win!</p>
{:else if score > 5}
  <p>Almost there!</p>
{:else}
  <p>Keep trying!</p>
{/if}
```

## Loops

```svelte
<script>
  let fruits = ['apple', 'banana', 'cherry'];
</script>

{#each fruits as fruit}
  <p>{fruit}</p>
{/each}

<!-- With index -->
{#each fruits as fruit, index}
  <p>{index + 1}. {fruit}</p>
{/each}
```

## Event Handling

```svelte
<script>
  function handleClick() {
    alert('Clicked!');
  }
  
  function handleWithParam(value) {
    alert(value);
  }
</script>

<!-- Simple function -->
<button on:click={handleClick}>Click me</button>

<!-- With parameter (arrow function) -->
<button on:click={() => handleWithParam('Hello')}>Say hello</button>

<!-- Other events -->
<input on:input={handleInput} />
<form on:submit={handleSubmit} />
<div on:mouseenter={handleHover} />
```

## Type Definitions (TypeScript)

```typescript
// Simple type
type Choice = 'rock' | 'paper' | 'scissors';

// Type for objects
type Player = {
  name: string;
  score: number;
};

// Use types
let choice: Choice = 'rock';
let player: Player = { name: 'Alex', score: 0 };
```

## Navigation (SvelteKit)

```svelte
<script>
  import { goto } from '$app/navigation';
  
  function goToPage() {
    goto('/about');
  }
</script>

<button on:click={goToPage}>Go to About</button>
<button on:click={() => goto('/contact')}>Contact</button>
```

## Special Elements

```svelte
<!-- Set page title -->
<svelte:head>
  <title>My Page</title>
</svelte:head>

<!-- Await promises -->
{#await promise}
  <p>Loading...</p>
{:then data}
  <p>Data: {data}</p>
{:catch error}
  <p>Error: {error.message}</p>
{/await}
```

## Common Patterns

### Toggle Boolean

```svelte
<script>
  let isOpen = false;
  
  function toggle() {
    isOpen = !isOpen;
  }
</script>

<button on:click={toggle}>Toggle</button>
{#if isOpen}
  <p>I'm visible!</p>
{/if}
```

### Update Object Property

```svelte
<script>
  let user = { name: 'Alex', age: 25 };
  
  function updateName() {
    user.name = 'Jordan';
  }
</script>
```

### Filter Array

```svelte
<script>
  let numbers = [1, 2, 3, 4, 5];
  let evenNumbers = numbers.filter(n => n % 2 === 0);
</script>

{#each evenNumbers as num}
  <p>{num}</p>
{/each}
```

### Delayed Action (setTimeout)

```svelte
<script>
  let message = '';
  
  function showMessage() {
    message = 'Loading...';
    
    setTimeout(() => {
      message = 'Done!';
    }, 2000);  // Wait 2 seconds
  }
</script>
```

### Random Number

```typescript
// Random from 0 to 2 (for array index)
let index = Math.floor(Math.random() * 3);

// Random from 1 to 10
let num = Math.floor(Math.random() * 10) + 1;

// Random from array
let choices = ['rock', 'paper', 'scissors'];
let random = choices[Math.floor(Math.random() * choices.length)];
```

## CSS Animations

```css
/* Define animation */
@keyframes fadeIn {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}

/* Use animation */
.element {
  animation: fadeIn 0.5s ease-in-out;
}

/* Bounce animation */
@keyframes bounce {
  0%, 100% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-10px);
  }
}
```

## Common CSS Properties

```css
/* Colors */
color: #333;
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);

/* Spacing */
margin: 1rem;
padding: 2rem;
gap: 1rem;

/* Layout */
display: flex;
flex-direction: column;
justify-content: center;
align-items: center;

/* Borders & Shadows */
border-radius: 10px;
box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);

/* Transitions */
transition: all 0.2s ease;

/* Transform */
transform: translateY(-3px);
transform: scale(1.1);
```

## Debugging Tips

```svelte
<script>
  let value = 'test';
  
  // Log to console
  console.log('Value is:', value);
  
  // Log in template
</script>

<p>Debug: {value}</p>
<p>Debug object: {JSON.stringify(scores)}</p>
```

## File Naming (SvelteKit)

```
routes/
├── +page.svelte          → /
├── about/+page.svelte    → /about
├── blog/
│   ├── +page.svelte      → /blog
│   └── [slug]/
│       └── +page.svelte  → /blog/:slug
```

## Quick Commands

```bash
bun run dev       # Start development server
bun run build     # Build for production
bun run preview   # Preview production build
bun run check     # Type check TypeScript
```

## Common Mistakes to Avoid

❌ **Don't** forget to use `let` for reactive variables
✅ **Do** use `let` for values that change

❌ **Don't** forget closing tags: `{/if}`, `{/each}`
✅ **Do** close all Svelte blocks

❌ **Don't** forget to reassign arrays after mutations
✅ **Do** `items = items` after `items.push()`

❌ **Don't** use `onclick="..."` in HTML
✅ **Do** use `on:click={...}` in Svelte

❌ **Don't** forget `lang="ts"` if using TypeScript
✅ **Do** add `lang="ts"` to `<script>` tag

## Getting Help

1. Check the [Svelte Tutorial](https://svelte.dev/tutorial)
2. Read [SvelteKit Docs](https://kit.svelte.dev/docs)
3. Search [Svelte Discord](https://svelte.dev/chat)
4. Look at [Svelte Examples](https://svelte.dev/examples)

---

**Keep this handy while coding!** 📌
