# Coming from React

<div class="grid grid-cols-2 gap-8 pt-2">

<div>

## <span class="text-green-400">Easy parts</span>

<br>

<div v-click="1">

### Pleasant surprises
* Testing is a breeze (Vitest, Testing Library, Playwright)
* TanStack Query/Table work well
* shadcn-svelte mirrors React's version

</div>

<br>

<div v-click="2">

### Familiar Concepts
* Runes feel super natural (coming from hooks)
* SvelteKit is intuitive (compared to Next.js)

</div>

</div>

<div>

## <span class="text-orange-400">Pain points</span>
<br>

<div v-click="3">

### Less pleasant surprises
* No client-side only SPA lib - most are deprecated!
    * [There is one](https://github.com/mateothegreat/svelte5-router) - but with limited usage
    * SvelteKit routing is OK even for SPAs, but the full data-loading pipeline is overkill

</div>

<div v-click="4">

### Other issues

* Fewer packages available
* Less content available online (for AI to scrape)
* Old tutorials and docs become outdated instantly
    * (v4 documentation was replaced on v5 launch)

</div>

</div>

</div>

---

# Summary

<div>

## Is Svelte Production Ready?
<div v-click="1">

✅ **Yes** - Both it an SvelteKit Even for Corporate Clients
</div>
</div>

<div v-click="2">

## What's the Learning Curve?

</div>

<div v-click="3">

✅ **Minimal** - Mid/junior React developers were productive almost immediately

</div>

<div v-click="4">

## Should You Use It?

</div>

<div v-click="5">

🤔 **Does it solve a problem you're having?**

</div>

<div v-click="6">

## Are You "Missing Out"?

</div>

<div v-click="7">

😌 **No**. While Svelte is excellent, React 19 with modern tooling is still great

</div>

<!--
Speaker notes:
- jQuery, AngularJS, React were all born out of necessity - solving real problems
- Svelte solves different problems (bundle size, developer complexity)
- Not a requirement for modern web development
- You could make similar greenfield projects with React 19 + shadcn
- Add Remix or Next.js if needed
- Choose tools that solve your actual problems, not because they're trendy
- The web development world won't leave you behind if you stick with React
-->
