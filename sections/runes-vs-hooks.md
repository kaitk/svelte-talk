---
layout: default
---

# Svelte File Structure

<div class="grid grid-cols-2 gap-8">

<div>

```svelte {all|1-8|9-15|16-24}
<script lang="ts">
  // Component logic
  let count = $state(0)
  
  function increment() {
    count++
  }
</script>

<div class="card">
  <h1>Count: {count}</h1>
  <button onclick={increment}>
    Click me
  </button>
</div>

<style>
  .card {
    padding: 1rem;
    border: 1px solid #ccc;
    border-radius: 8px;
  }
</style>
```

</div>

<div class="text-sm">



## Blocks

**Script Block**
- Import statements, Event handlers
- Component state and logic

**Template (HTML)**
- Reactive expressions `{value}`
- Event bindings `onclick={handler}`
- Control flow `{#if}` `{#each}`

**Style Block**
- Scoped by default
- CSS/SCSS/PostCSS support
- `:global()` for global styles

</div>

</div>

<!--
[click] Script block - TypeScript support and reactive state

[click] Template - reactive expressions and Svelte syntax

[click] Styles - scoped CSS by default
-->


---
layout: section
---
# Hooks vs Runes

<v-click>

## A great source for comparison:
https://component-party.dev/?f=react-svelte5

</v-click>

---
layout: default
---
## Props & Typescript

<div class="grid grid-cols-2 gap-8">

<div>

## React 18
 
```tsx {all}
import { ReactNode } from 'react'

interface ButtonProps {
  variant?: 'primary' | 'secondary'
  children: ReactNode
  onClick: () => void
}

function Button({ 
  variant = 'primary',
  disabled = false,
  children,
  onClick 
}: ButtonProps) {
  return (
    <button 
      className={`btn btn-${variant}`}
      onClick={onClick}
    >
      {children}
    </button>
  )
}
```

</div>

<div>

## Svelte 5

```svelte {all} twoslash
<script lang="ts">
  interface Props {
    variant?: 'primary' | 'secondary'
    children?: import('svelte').Snippet
    onclick: () => void
  }
  
  let { 
    variant = 'primary',
    children,
    onclick
  }: Props = $props()
</script>

<button 
  class="btn btn-{variant}"
  {disabled}
  {onclick}
>
  {#if children}
    {@render children()}
  {/if}
</button>
```

</div>

</div>

<!--
[click] Props interface - similar TypeScript definitions

[click] Props destructuring - Svelte uses $props() rune

[click] Default values - both support defaults in destructuring

[click] Children handling - Svelte uses Snippet type and @render
-->

---
layout: default
---
# State Hooks Comparison

<div class="grid grid-cols-2 gap-8">

<div>

## React 18

```tsx {all}
import { useState, useMemo } from 'react'

function Counter() {
  const [count, setCount] = useState(0)
  
  const doubled = useMemo(() => 
    count * 2, [count]
  )

  return (
    <div>
      <p>Count: {count}</p>
      <p>Doubled: {doubled}</p>
      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>
    </div>
  )
}
```

</div>

<div>

## Svelte 5

```svelte {all} twoslash
import { writable, derived } from 'svelte/store'

<script lang="ts">
  let count = $state(0)
  
  let doubled = $derived(count * 2)
</script>

<div>
  <p>Count: {count}</p>
  <p>Doubled: {doubled}</p>
  <button onclick={() => count++}>
    Increment
  </button>
</div>
```

</div>

</div>

<!--
[click] Import statements - React needs more imports

[click] State declaration - Svelte is more concise 

[click] Computed values - React needs useMemo with dependencies

[click] Template/JSX - Svelte template is cleaner

[click] See the full picture - less boilerplate in Svelte
-->

---
layout: default
---

# Advanced State Example

<div class="grid grid-cols-2 gap-8">

<div>

## React 18

```tsx {all}
import { useState, useMemo, useCallback } from 'react'

function TodoApp() {
  const [todos, setTodos] = useState<Todo[]>([])
  const [filter, setFilter] = useState<'all' | 'done'>('all')
  
  const filteredTodos = useMemo(() => 
    todos.filter(todo => 
      filter === 'all' || todo.completed
    ), [todos, filter])
  
  const addTodo = useCallback((text: string) => {
    setTodos(prev => [...prev, { 
      id: Date.now(), text, completed: false 
    }])
  }, [])

  return (
    <div>
      <p>Total: {filteredTodos.length}</p>
      {/* render todos */}
    </div>
  )
}
```

</div>

<div>

## Svelte 5

```svelte {all} twoslash
<script lang="ts">
  let todos = $state<Todo[]>([])
  let filter = $state<'all' | 'done'>('all')
  
  let filteredTodos = $derived(
    todos.filter(todo => 
      filter === 'all' || todo.completed
    ))
  
  function addTodo(text: string) {
    todos.push({ 
      id: Date.now(), text, completed: false 
    })
  }
</script>

<div>
  <p>Total: {filteredTodos.length}</p>
  <!-- render todos -->
</div>
```

</div>

</div>

<!--
[click] State declarations - multiple state variables

[click] Derived state - automatic reactivity vs manual dependencies

[click] Functions - no useCallback needed in Svelte

[click] Overall - Svelte eliminates much of the React boilerplate
-->

---
layout: default
---
<h2 class="text-center text-orange-500 mb-6">Cheatsheet</h2>

<div class="flex justify-center">
<div class="max-w-lg">

**Core State Management**
* `useState` → `$state`
* `useMemo` → `$derived`
* `useEffect` → `$effect`
* `useCallback` → not needed

**Advanced Hooks**
* <span class="text-red-400">`useContext`</span> → `setContext/getContext`
* <span class="text-red-400">`useRef`</span> → `bind:this`
* <span class="text-red-400">`use` (React 19*)</span> → `#await` in templates

</div>
</div>

<!--
Speaker notes:
- React 19's compilation will help with dependency arrays and some closure issues
- But refs might break in some cases, not ideal for existing large projects
- #await exists in Svelte templates for async handling, similar to React 19's use()
- Svelte's automatic reactivity eliminates many React patterns entirely
- Both approaches have their merits - React's explicitness vs Svelte's magic
-->

---
layout: default
---

# Key Differences Summary

<div class="grid grid-cols-2 gap-8 mt-8">

<div>
<h2 class="text-orange-500">React 18</h2>

* `useState` + `useMemo` + `useCallback`
* Manual dependency arrays
* Hook rules and closures
* More verbose imports
* Component function wrapper

</div>

<div>  
<h2 class="text-green-500">Svelte 5</h2>

* `$state` + `$derived`
* Automatic reactivity
* No closure concerns
* Minimal imports
* Direct script block

</div>

</div>

<div v-click="1" class="mt-8 p-4 bg-blue-100 dark:bg-blue-900/30 rounded">
<strong>Opinion:</strong> Svelte 5's runes feel more intuitive and require less mental overhead
</div>

<!--
- React: More explicit but verbose
- Svelte: More magical but cleaner
- Both are TypeScript-first in modern versions
- Performance is comparable, DX is different
-->
