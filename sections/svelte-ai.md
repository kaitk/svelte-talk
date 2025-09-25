# AI Development with Svelte

### Do Models Understand Svelte?
* Svelte 5 is an issue!
* Most models still trained on Svelte 4 patterns

<div v-click="1">

### Model Performance
* **Anthropic models** - Pretty great overall
* **Other models** - Require more guidance and examples
* Luckily there's 🔗 [Svelte LLM](https://svelte-llm.stanislav.garden/)
    * connects AI assistants directly to up-to-date Svelte 5/SvelteKit docs via MCP server
    * (trades context window for accuracy)

</div>

<div v-click="2">

### "Lifehack" for UI components
* Generate React code first
* Convert that to Svelte with Anthropic models

</div>

<div class="absolute top-25 right-30">
<img src="/img/img-ai.png"
class="w-80 object-cover"  />
</div>


<!--

# AI Development Tools

## Agentic Coding
* **Limited experience** - Not really needed for most Svelte development
* Traditional AI assistance usually sufficient

## UX & Design Tools

**v0 (Vercel)** - Excellent for component generation
* Great at creating React components
* Easy conversion to Svelte afterwards

**Claude** - Great at UX patterns and component logic

**Figma Integration**
* No native Figma-to-Svelte tools
* Manual conversion from Figma designs
-->
