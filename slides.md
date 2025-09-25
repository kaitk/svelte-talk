---
theme: apple-basic
colorSchema: dark
background: img/DSCF0459-EDIT.JPG
# some information about your slides (markdown enabled)
title: On Svelte
info: From a React Developer's Perspective

drawings:
  persist: false
transition: slide-left
mdc: true

layout: intro-image
image: 'img/DSCF0459-EDIT.jpg'
hideInToc: true
---

<div class="absolute top-10 left-20  opacity-90">
  <span class="text-lg">Kait Kasak</span> 
   <div class="text-sm text-gray-300">2025-09-25</div>
</div>


<div class="absolute bottom-10">
  <h1 class="text-orange-500">On Svelte</h1>
  <p class="opacity-80">From a React Developer's Perspective</p>
</div>


<!--
   Good evening, my name is Kait and today my plan was to talk a little bit about Svelte (svelt)
-->


---
layout: two-cols
hideInToc: true
---

# About
## <span class="text-gray-400">Myself</span>

* Full Stack Developer at <span class="text-gray-400">[Snowhound](https://snowhound.eu/)</span>
* 17 years of coding experience <span v-click="1">(can legally order its own beer next month! 🍺)</span>

* <span class="text-gray-400">**2007-2014:**</span> 
    * <span class="text-gray-400">BE:</span> PL/SQL (Oracle), Java (JSF → Spring)
    * <span class="text-gray-400">FE:</span> jQuery -> Backbone, AngularJS
* <span class="text-gray-400">**2014-2019:**</span>
    * <span class="text-gray-400">BE:</span> Spring Boot, Ruby (Rails), Node.js (Express)
    * <span class="text-gray-400">FE:</span> React (Redux, Mobx), Angular (+Typescript)
* <span class="text-gray-400">**2020+:**</span> Go, Next.js

::right::
<div v-click="1">
  <img src="http://localhost:3030/img/pawel-kadysz-MYxvETrYabg-unsplash.jpg" 
       class="w-full h-[35svh] object-cover" alt="Beer glass" />
  <div class="absolute bottom-10 right-15 text-xs opacity-70">
    Photo by <a href="https://unsplash.com/@pawelkadysz" target="_blank">Pawel Kadysz</a>
  </div>
</div>




<!--
Speaker notes:   

-->


---
layout: image-right
image: 'img/hunt-sh.png'
hideInToc: true
---
# About
## <span class="text-gray-400">Snowhound</span>

* Software Development & Consulting
* 11 years of experience across multiple sectors:
* <span class="text-gray-400">**Telecom:**</span> Telia
* <span class="text-gray-400">**Government:**</span> Tehik, RIA, Transport Authority
* <span class="text-gray-400">**Banking:**</span> COOP Bank, Luminor, HOLM
* <span class="text-gray-400">**Product companies:**</span> eAgronom (agtech/climate), Telema (e-invoicing), Hotelbuddy
* <span class="text-gray-400">**Industry:**</span> Puidukoda, Estiko

<!--
We have unique experience working on both sides of the aisle - large corporations and smaller product-focused companies.
Speaker notes: We serve both agile product-focused companies and large enterprise clients, 
adapting our approach to match client needs.

Strong track record across multiple sectors in Estonia.

These require radically different approaches even for similar systems. 
Large enterprises need robust, compliant, scalable solutions with extensive documentation and governance.
Product companies need agile, fast-to-market solutions that can pivot quickly. 

This dual competency allows us to understand different business contexts and adapt our methodology accordingly.

-->

---
layout: image-right
image: 'img/annie-spratt-kZy1nlnf9Z8-unsplash.webp'
hideInToc: true
disabled: true
---

# Table of contents

<Toc text-sm minDepth="1" maxDepth="2" />

<div class="absolute bottom-10 right-15 text-xs opacity-70">
  Photo by <a href="https://unsplash.com/@anniespratt" target="_blank">Annie Spratt</a>
</div>

<!-- Project Stack! -->

---
src: ./sections/project-stack.md
---

---
layout: section
---

# <span class="text-orange-500">Svelte</span> Syntax
## Svelte File Structure
## Hooks vs Runes

---
src: ./sections/runes-vs-hooks.md
---

---
layout: section
---
# <span class="text-orange-500">Svelte</span> Templates
## Template syntax and limitations

---
src: ./sections/template-basics.md
---

---
src: ./sections/template-limits.md
---

---
layout: image-right
image: 'https://svelte.dev/_app/immutable/assets/svelte-machine-mobile.B0w2rScM.png'
---
# SvelteKit
## The Meta-Framework

---
src: ./sections/sveltekit.md
---

---
layout: section
---
# Svelte Ecosystem
## Libraries, Testing, AI usage

---
src: ./sections/svelte-ecosystem.md
---

---
src: ./sections/svelte-ai.md
---

---
src: ./sections/svelte-outro.md
---

---
layout: image
image: 'img/DSCF0177.JPG'
---

<div class="flex flex-row items-start justify-center w-full h-full">
    <h1 class="pt-10 opacity-90">Questions?</h1>
</div>


