# Testing
Good native support for Runes in tests (unit, e2e)
  * [Excellent Vitest integration](https://svelte.dev/docs/svelte/testing#Unit-and-integration-testing-using-Vitest-Using-runes-inside-your-test-files) with Svelte
  * And [Playwright](https://svelte.dev/docs/svelte/testing#E2E-tests-using-Playwright)
  * As well as component testing with [Storybook](https://svelte.dev/docs/svelte/testing#Unit-and-integration-testing-using-Vitest-Component-testing-with-Storybook)

<br>
<v-click>

Suprisingly: **[@testing-library/svelte](https://testing-library.com/docs/svelte-testing-library/intro/)** support
  * Very familiar testing patterns from React ecosystem
  * Comprehensive testing utilities for components and user interactions built in

</v-click>

---

# UI Libraries

## Component Solutions

**[shadcn-svelte](https://www.shadcn-svelte.com/docs/components)** - Comprehensive component library with excellent design system

**[bits-ui](https://bits-ui.com/)** - Headless accessible components for building custom design systems

---

# Forms & Validation

**[Superforms](https://superforms.rocks/) + [Formsnap](https://formsnap.dev/docs) + Zod**

Superforms provides action-based, SSR-first progressive enhancement by default, with a more limited fallback SPA mode for client-only scenarios.

* Excellent for SSR applications with SvelteKit
* [First-party shadcn integration](https://shadcn-svelte.com/docs/components/form) available
* Type-safe validation and form handling
* Works in SPA mode with some limitations

---

# Data Tables

## Complex Table Solutions

**[TanStack Table](https://tanstack.com/table/v8/docs/framework/svelte/svelte-table)** - Framework agnostic table solution
* Excellent performance and feature set
* Works seamlessly with Svelte's reactivity

---

# Redux Toolkit Replacements

## API State Management

**[TanStack Query](https://tanstack.com/query/v5/docs/framework/svelte/overview)** - Server state management
* Replaces Redux Toolkit Query for API calls
* [Simple implementation examples](https://tanstack.com/query/v5/docs/framework/svelte/examples/simple)
* Excellent caching and synchronization

## Global State Management

**Context + Svelte stores** - Built-in solutions
* Svelte's reactivity makes global state simpler
* No additional framework needed for most cases
* Context API sufficient for component communication

---

# Observability
## Integrated telemetry

Wasn't there, but a [very recent](https://svelte.dev/blog/sveltekit-integrated-observability) SvelteKit addition
* Built-in performance monitoring and error tracking
* Native integration without external dependencies


---

# Ecosystem
<span class="text-gray-400 text-xl"> Other benefits </span>

<div class="grid grid-cols-2 gap-8">

<div>

### Advantage over React
* Easier to integrate even vanilla JavaScript libraries
* Less wrapper complexity <span v-click="1" class="text-sm text-gray-600 mt-4">(no <code>ref</code> only <code>:bind</code>)</span>
* Can more readily mix and match different frameworks

</div>

<div v-click="2" class="flex flex-col justify-center ml-8 mt-10">
    <img src="https://i.imgur.com/fTeecTK.png" alt="Svelte bind example" class="w-64 h-auto rounded-lg shadow-md">
</div>

</div>
