# Template Limits
## Multiple Components per File

❌ **Not possible** (unlike React) &nbsp;&nbsp;
✅ **But we have Snippets!**
```svelte {all}
<script>
  let name = "World"
  
  // Reusable template snippets
  const greeting = (name) => `Hello ${name}!`
</script>

<div>
  <h1>{greeting(name)}</h1>
  <!-- Snippets for reusable template parts -->
  {#snippet card(title, content)}
    <div class="card">
      <h2>{title}</h2>
      <p>{content}</p>
    </div>
  {/snippet}
  
  {@render card("Welcome", greeting(name))}
</div>
```

---

# TypeScript in Svelte

<div class="grid grid-cols-2 gap-8">

<div>

## ✅ Great in Code

```svelte
<script lang="ts">
  interface User {
    id: number
    name: string
    email: string
  }
  
  let users: User[] = $state([])
  
  function addUser(user: User) {
    users.push(user)
  }
</script>
```

</div>

<div>

## ❌ But Limited in Template
```svelte
<script lang="ts">
  type Status = 'pending' | 'complete' | 'failed'
  let status: Status = 'pending'
  
  function updateStatus(newStatus: Status) {
    status = newStatus
  }
</script>

<!-- This won't work - no type assertions -->
<select onchange={(e) => updateStatus(e.target.value as Status)}>
  <option value="pending">Pending</option>
  <option value="complete">Complete</option>
</select>
```

</div>
</div>

<!--
- TypeScript works great in script blocks, not in templates
- Common issue: can't cast string values to union types in templates
- Need to handle type assertions in script functions
- Generics support is work in progress but functional
-->

---

# Typescript in Svelte - Generics

<div class="grid grid-cols-2 gap-8">

<div>

## Supported

```svelte{3|all}
<script 
  lang="ts" 
  generics="Item extends { text: string }"
>
	interface Props {
		items: Item[];
		select(item: Item): void;
	}

	let { items, select }: Props = $props();
</script>

{#each items as item}
	<button onclick={() => select(item)}>
		{item.text}
	</button>
{/each}
```


</div>
<v-click>
<div>

## But... 

**IDE Support Limited**
- IDEA / WebStorm doesn't work well, has errors
- VSCode is better, but can be spotty:
- Issues with compelx and nested generics
- Refactoring tools struggle


<p class="text-sm mt-4">
🔗 <a href="https://svelte.dev/docs/svelte/typescript#Generic-$props" target="_blank">Generic $props documentation</a>
</p>

</div>
</v-click>

</div>

<!--
- Generics work but tooling support is still catching up
- Simple generic components are fine, complex ones may struggle
- Worth using but be prepared for IDE quirks
-->



