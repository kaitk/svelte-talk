# JSX vs Templates

<div class="grid grid-cols-2 gap-8">

<div>

## JSX (React)

```tsx
function TodoList({ todos }) {
  return (
    <div>
      {todos.length > 0 ? (
        <ul>
          {todos.map(todo => (
            <li key={todo.id}>{todo.text}</li>
          ))}
        </ul>
      ) : (
        <p>No todos yet</p>
      )}
    </div>
  )
}
```

</div>

<div>

## Templates (Svelte)

```svelte
<script>
  export let todos
</script>

{#if todos.length > 0}
  <ul>
    {#each todos as todo (todo.id)}
      <li>{todo.text}</li>
    {/each}
  </ul>
{:else}
  <p>No todos yet</p>
{/if}
```

</div>

</div>

---
---

# Template Syntax: Control Flow

<div class="grid grid-cols-2 gap-8">

<div>

## Control Flow

<div class="text-sm"></div>
```svelte {all|2-7|10-15|16-25|all}
<!-- Conditionals, Loops, await -->
{#if user.role === 'admin'}
  <AdminPanel />
{:else if user.role === 'user'}
  <UserDashboard />
{:else}
  <LoginForm />
{/if}

{#each todos as todo (todo.id)}
  {@const isComplete = todo.status === 'done'}
  <div class:completed={isComplete}>
    {todo.text}
  </div>
{/each}

{#await fetchUser(id)}
  <Loading />
{:then user}
  <Profile {user} />
{:catch error}
  <Error message={error.message} />
{/await}
```

</div>

<div>

## Snippets & Render

```svelte {all|1-14|14-25|all}
<!-- Define reusable snippets -->
{#snippet card(title, content)}
  <div class="card">
    <h3>{title}</h3>
    <p>{content}</p>
  </div>
{/snippet}

<!-- Render snippets -->
{#each users as user}
  {@render userCard(user)}
{/each}

<!-- Optional children render -->
<script>
  let { children } = $props();
</script>

<div>
  {@render children?.()}
</div>
```

</div>

</div>

<!--
[click] Control flow - if/else, each with keys, @const for derived values

[click] Async - await blocks replace React's use() hook

[click] Snippets - reusable template fragments with render directive
-->

---

# Template Syntax: Binding

<div class="grid grid-cols-2 gap-8">

<div>

## Input Binding

```svelte {all}
<script>
  let name = $state('')
  let age = $state(0)
  let agreed = $state(false)
  let color = $state('red')
  let message = $state('')
</script>

<!-- Two-way binding -->
<input bind:value={name} placeholder="Name" />
<input bind:value={age} type="number" />
<input bind:checked={agreed} type="checkbox" />

<select bind:value={color}>
  <option value="red">Red</option>
  <option value="blue">Blue</option>
</select>

<textarea bind:value={message}></textarea>
```

</div>

<div>

## Component Binding

```svelte {all}
<script>
  let modal
  let form
  let isValid = $state(false)
</script>

<!-- Bind to component instances -->
<Modal bind:this={modal} />
<CustomForm bind:this={form} bind:valid={isValid} />

<!-- Use bound references -->
<button onclick={() => modal.open()}>
  Open Modal
</button>

<button disabled={!isValid} onclick={() => form.submit()}>
  Submit {isValid ? '✓' : '✗'}
</button>
```

</div>

</div>

<!--
[click] Input binding - automatic two-way data binding

[click] Component binding - bind to component instances and props

[click] Usage - call methods and access reactive component state
-->
