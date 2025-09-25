---
layout: default
---

# Why Svelte?
## <span class="text-gray-400">Our decision factors</span>

<br>

* Greenfield project opportunity in late 2024
* Chance to experiment with modern stack choices
* Small team, fast iteration requirements

<!--
- Every ~5 years we turn it around and put (parts) of the stack before the product
- Set the context: this isn't theoretical, it's based on real project experience
- Mention that you had the luxury of greenfield - not always possible
- Small team meant we could move fast and try new things
   - Replace on friction
   - ..
-->

---
layout: default
---
# Our Project Stack

<div v-click="1">

## Frontend: [SvelteKit](https://svelte.dev/docs/kit/introduction)
<ul class="list-disc list-inside ml-4">
<li><strong>Static content</strong>: Landing pages and documentation</li>
<li><strong>SSR application</strong>: Customer-facing pages (with forms & auth)</li>
<li><strong>Private SPA</strong>: Internal worker dashboard</li>
</ul>

</div>

<div v-click="2">

## Backend: [Bun](https://bun.sh/) + [Elysia](https://elysiajs.com/)
<ul class="list-disc list-inside ml-4">
<li>Microservices running in Docker containers</li>
<li>Compiled to native binaries for performance</li>
<li>Served behind Caddy reverse proxy</li>
</ul>

</div>

<!--
- Emphasize the hybrid approach - not everything has to be SSR or SPA
- The backend choice was equally experimental
- Native binaries = fast cold starts, less memory usage
-->

---
layout: default
---

# The Rest of the Stack
<div class="grid grid-cols-2 gap-12">

<div class="text-center">
<div class="flex justify-center items-center mb-2">
    <img src="https://bun.sh/logo.svg" width="50" height="50" />
</div>
<h3>Bun</h3>
<div v-click="1">
<ul class="text-sm text-left list-disc list-inside">
<li>JavaScript runtime (really fast)</li>
<li>Package manager (npm/pnpm/yarn alternative)</li>
<li>Bundler & transpiler</li>
<li>Test runner</li>
</ul>
<div class="mt-6 p-1 bg-gray-800 border border-gray-600 rounded">
<p class="text-xs font-semibold text-yellow-400">Production Readiness:</p>
<p class="text-xs text-gray-200">• Runtime, bundler, compiler: Excellent ✅</p>
<p class="text-xs text-gray-200">• Testing: Great (but nuances) ✅*️</p>
<p class="text-xs text-gray-200">• PostgreSQL driver: Not ready ⚠️</p>
<p class="text-xs text-gray-200">• S3, etc... : Works but Why? ⚠️</p>
</div>
</div>
</div>

<div v-click="2" class="text-center">
<div class="flex justify-center items-center mb-2">
    <img src="https://elysiajs.com/assets/elysia.svg" width="50" height="50" />
</div>
<h3>Elysia Backend</h3>
<div v-click="3">
<ul class="text-sm text-left list-disc list-inside">
<li>TypeScript-first web framework</li>
<li>Type-safe API development</li>
<li>Built for Bun runtime</li>
<li>High performance HTTP server</li>
</ul>
<div class="mt-4 p-1 bg-gray-800 border border-gray-600 rounded">
<p class="text-xs font-semibold text-green-400">Production Readiness:</p>
<p class="text-xs text-gray-200">• Core framework: Production ready ✅</p>
<p class="text-xs text-gray-200">• Extremely fast, *everything* is TypeScript ✅</p>
<p class="text-xs text-gray-200">• Integration Testing: really good (Eden) ✅</p>
<p class="text-xs text-gray-200">• Corporate infra level usage: Rather not ❌</p>
</div>
</div>
</div>

</div>

<!--
- Set expectations clearly - this keeps audience focused
- But we'll give quick summaries because they're part of the story
- The emojis make it more visual and memorable
- This slide also builds anticipation for what IS coming
-->

---

# Fair Warning
## <span class="text-gray-400">Opinionated takes ahead</span>

<div v-click="1">

FE stack choices shape opinions
### Component Library Approach
<ul class="list-disc list-inside ml-4 text-sm">
<li><strong><span class="text-orange-500">Shadcn</span> & <span class="text-orange-500">Tailwind</span></strong>: Direct UX/UI development patterns</li>
<li><strong>No custom component library</strong>: Avoided building from scratch</li>
</ul>

</div>

<div v-click="2">

### SvelteKit Usage Scope
<ul class="list-disc list-inside ml-4 text-sm">
<li><strong>Full SvelteKit features</strong>: Only on public-facing side</li>
<li><strong>Private/internal tools</strong>: Simpler SPA approach</li>
</ul>
</div>

<div v-click="3">
<img 
   src="http://localhost:3030/img/shadcn-dark.png" 
   alt="Shadcn UI" 
   class="absolute top-15 right-25 w-96 h-auto mx-auto rounded-lg shadow-md">
</div>

<div v-click="4">
<br/>

### Tailwind Example
```html
<button class="bg-blue-500 hover:bg-blue-700 text-white font-bold py-2 px-4 rounded">
  Click me
</button>
```
</div>

<!--
shadcn/ui:

* Copy-paste React components
* Radix UI primitives + Tailwind styling
* Full ownership, no library dependency
* Accessible, customizable UI elements

Tailwind CSS:

* Utility-first CSS framework
* Pre-built classes (bg-blue-500, text-center)
* Consistent design systems
* Small bundle sizes
-->
