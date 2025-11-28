---
theme: seriph
title: '2,983 Files Changed: A Vue 3 Migration Retrospective'
info: |
  ## Vue 3 Migration Retrospective
author: Damian Dulisz
keywords: vue,migration,vue3,retrospective
transition: slide-left
colorSchema: dark
highlighter: shiki
drawings:
  persist: false
mdc: true
themeConfig:
  primary: '#4e80ff'
---

# 2,983 Files Changed

## A Vue 3 Migration Retrospective

<div class="abs-br m-6 flex gap-2 items-center text-gray-400">
  <span>Damian Dulisz</span>
  <span class="opacity-50">·</span>
  <span>Engineering Manager</span>
  <span class="opacity-50">·</span>
  <span>Coursedog</span>
</div>


---
layout: fact
class: text-center
---

# 🙋
# Who's using Vue?

---
layout: fact
class: text-center
---

# 🙋
# Still on Vue 2?


---
layout: fact
class: text-center
---

# Our migration in numbers


---
layout: fact
---

# 2,983
files changed

<div class="grid grid-cols-3 gap-8 mt-8">
  <div class="text-center">
    <div class="text-4xl font-bold text-green-400">+82,223</div>
    <div class="text-gray-400">lines added</div>
  </div>
  <div class="text-center">
    <div class="text-4xl font-bold text-red-400">-67,190</div>
    <div class="text-gray-400">lines removed</div>
  </div>
  <div class="text-center">
    <div class="text-4xl font-bold text-blue-400">723</div>
    <div class="text-gray-400">commits</div>
  </div>
</div>

<v-click>

<div class="mt-8">
  <img src="/github-pr.png" class="w-full rounded-lg shadow-xl" alt="GitHub PR showing 2,983 files changed" />
</div>

</v-click>


---
layout: default
---

# Coursedog's Codebase

<div class="grid grid-cols-2 gap-12 mt-8">
<div>

## By the Numbers

- **7+ years** of accumulated code
- **2,000+** Vue components
- **380,000** LoC (frontend only)
- **1.3M** LoC (full monolith)
- **~30 engineers** daily

</div>
<div>

## Architecture

- Monolith in a homegrown monorepo
- Each team maintains 1-2 modules/products
- Node + Vue stack
- My team: **Platform**

</div>
</div>


---
layout: default
---

# Why We Had to Do This

<div class="text-xl text-gray-400 mb-8">a.k.a. "How to sell a massive migration to leadership"</div>

<div class="grid grid-cols-2 gap-8">
<div>
<v-clicks every="2">

### 1. Vue 2 EOL
Pretty obvious

### 2. Unblocking Design System Work
Baked-in accessibility in Reka UI is a big win

### 3. Library Lock-in
New libraries don't support Vue 2. Old ones need increasingly creative hacks.

</v-clicks>
</div>
<div>

<v-clicks every="2">

### 4. Performance
Vue 2's getter/setter reactivity has known traps. Vue 3 is faster.

### 5. **Developer Experience and Productivity**
Easier to work when you don't need to browse through git branches to find the old docs

### 6. Also applies to AI Agents
For those bullish on AI

</v-clicks>
</div>
</div>


---
layout: fact
class: text-center
---

# PoC Day 3


<v-click>

<div class="text-6xl mt-8">🎉</div>
<div class="mt-8 text-3xl text-green-400 font-bold">It Works!</div>
</v-click>


---
layout: center
class: text-center
---

# Except tests aren't working

<div class="mt-8 text-8xl">😬</div>


---
layout: section
---

# Migration Challenges
## The Real Problems


---
layout: default
---

# Migration Challenges

<div class="grid grid-cols-2 gap-8 mt-8">
<div>

- **Third-Party Libraries**
  - No upgrade path: Vue 2 components need recompiling
  - Upgraded? Might still need need workarounds to work with compat mode

- **Test Setup**
  - Inconsistent setup across 2,000+ components
  - Multiple testing patterns
  - Cypress+webpack stability issues

</div>
<div>

- **Legacy Code Modernization**
  - Heavy use of `$listeners` (removed in Vue 3)
  - Vue internal API usage
  - Deprecated filters still in use

</div>
</div>


---
layout: default
---

# Challenge #1: Third-Party Libraries

<div class="text-xl text-gray-400 mb-8">Vue Migration Build: Great on paper, gotchas apply.</div>

<div class="grid grid-cols-2 gap-8">
<div>

## The Vue 2 Component Problem

Libraries compiled with Vue 2's template compiler break.

Compat Mode can't bridge that gap.

<div class="mt-4 p-4 bg-red-900/30 rounded border border-red-700 mb-4">
  <strong>"Solution:"</strong> Fork the library. Recompile with the new template compiler.

⚠️ Remove once migrated away.
</div>

</div>
<v-click>
<div>

## The Vue 3 Component Problem

Vue 3 components break when they conflict with enabled compat flags.

They expect Vue 3's API, get compat's behavior.

<div class="mt-4 p-4 bg-yellow-900/30 rounded border border-yellow-700">
  <strong>Solution:</strong> Per-component opt-in
</div>

```vue
const CompatVDropdown = {
  ...VDropdown,
  compatConfig: {
    MODE: 3, // opt-in to Vue 3 behavior
  },
}
```

</div>
</v-click>

</div>


---
layout: default
---

# When It Gets Worse

<div class="mt-8">

## The nested component problem

That `compatConfig` trick works for individual components.

But libraries have internal imports. Component A imports Component B imports Component C...

</div>

<v-click>

<div class="mt-8 p-6 bg-gray-800 rounded-lg">

## Solution: `patch-package`

```bash
npx patch-package some-vue3-library
```

- Surgically patch files inside `node_modules`
- Changes are committed, reproducible, versioned
- Apply automatically on `npm install`

<div class="mt-4 text-yellow-400">
  ⚠️ It's a temporary solution. Remove once the blocking flags are disabled.
</div>

</div>

</v-click>


---
layout: default
---

# Challenge #2: Component and Unit Tests

<div class="mt-8">

## The Problem

- 2,000+ components with inconsistent test setup
- Existing `ComponentTestWrapper` helper had multiple exposed functions
- Direct usage of Cypress' `cy.mount`, ignoring the helper altogether
- Developers doing things their own way
- `@vue/test-utils` v2 has breaking changes too

</div>


---
layout: default
---

# Challenge #3: Legacy Code

<div class="mt-8">

- Heavy use of `$listeners` and `$attrs`
- Vue's internal APIs used in "creative" ways
- "Brilliant" hacks from the past

- Filters still in the codebase
- Extremely dated 3rd-party libraries
- Mixins obfuscating the code

</div>


---
layout: section
---

# The Journey
## March → July


---
layout: default
---

# The Timeline

```mermaid {scale: 0.65}
timeline
    title Vue 3 Migration Timeline
    late-March to mid-April : Solo work on PoC & RFC
                            : 🟢 Light from Leadership 
                            : Things are getting real
    mid-April to early May : Honeymoon in Japan 🇯🇵
                           : (highly recommended)
                           : (best part)
    May-June : More solo work
             : Other work getting in the way
             : Panic
             : Actually getting there
    July : Code Freeze
                      : Tiger team swarm
                      : Hope for the best
```


---
layout: center
---

# The Code Drift Problem

<div class="grid grid-cols-2 gap-8 mt-8">
<div>

## The Challenge

- ~29 engineers shipping code daily
- Every commit = potential merge conflict
- Every new feature = more code to migrate
- **1 person cannot realistically keep up**

<div class="mt-8 p-4 bg-red-900/30 rounded border border-red-700">
  <strong>Race condition:</strong> You migrate Component A. Someone else adds code to Component A. Your migration is now potentially incomplete.
</div>

</div>
<v-click>
<div>

## The Solution

### 🧊 Frontend Code Freeze

- 2 weeks strict freeze
- Urgent FE changes allowed after extra review step
- Tiger team made of 1-2 engineers from each product swarming the problem

</div>
</v-click>
</div>


---
layout: default
---

# How We Actually Worked

<div class="mt-8">

## The Approach

- Divide and conquer
- Pushes directly to one massive PR
- No formal code review
  - GitHub couldn't render it anyway
- I reviewed commits daily
- Course-corrected as needed

## Goal
- ✅ Get 100% of tests to pass
- Verify each product along the way
</div>



---
layout: image
image: /test-tracker.png
backgroundSize: contain
---


---
layout: center
---

# The Release Strategy

<div class="grid grid-cols-4 gap-6 mt-12">
  <div class="text-center p-6 bg-gray-800 rounded-lg">
    <div class="text-4xl mb-4">🧪</div>
    <div class="text-xl font-bold">Tests Fixed</div>
    <div class="text-gray-400 mt-2">All unit, component & e2e tests passing</div>
  </div>
  <div class="text-center p-6 bg-gray-800 rounded-lg">
    <div class="text-4xl mb-4">🔀</div>
    <div class="text-xl font-bold">Merge to Develop</div>
    <div class="text-gray-400 mt-2">2-3 days exploratory testing</div>
  </div>
  <div class="text-center p-6 bg-gray-800 rounded-lg">
    <div class="text-4xl mb-4">🏗️</div>
    <div class="text-xl font-bold">Staging</div>
    <div class="text-gray-400 mt-2">~7 days bake time</div>
  </div>
  <div class="text-center p-6 bg-gray-800 rounded-lg">
    <div class="text-4xl mb-4">🚀</div>
    <div class="text-xl font-bold">Production</div>
    <div class="text-gray-400 mt-2">The big moment</div>
  </div>
</div>


---
layout: fact
---

# The Results

<div class="grid grid-cols-2 gap-16 mt-12">
  <div class="text-center">
    <div class="text-8xl font-bold text-green-400">~7</div>
    <div class="text-2xl text-gray-300">low priority bugs</div>
  </div>
  <div class="text-center">
    <div class="text-8xl font-bold text-yellow-400">1</div>
    <div class="text-2xl text-gray-300">known issue<br/><span class="text-lg">(shipped anyway)</span></div>
  </div>
</div>

---
layout: center
---

<div class="mt-text-center">
  <img src="/not-bad.png" class="rounded-lg shadow-lg" alt="Not bad meme" />
</div>

---
layout: center
---

# What Broke

<div class="mt-12">

## The Issues

- **Native click events** not working on certain components (icons, custom elements)
- **Tooltips** that didn't use an adapter

- **Route query params watchers** behaving differently
- **One Tiptap Extension** misconfigured during migration

</div>

---
layout: section
---

# Lessons Learned
## What Would Have Made This Easier



---
layout: default
---

# Lesson #1: Tests Are Everything

<div class="mt-8">
<div>

## Have Lots of Tests

Then have some more.

<div class="mb-4 text-gray-400">
  Seriously.
</div>

</div>
<div>

### But More Importantly: **Consistency**

<div class="p-4 bg-gray-800 rounded-lg">

```javascript
export function mountWrapper (component: Component, {
  components = {}, slots = {},
  stubs = [], props = {},
  provide = {}, mocks = {},
  on = {}, attrs = {},
  plugins = [], children = '',
}: MountWrapperOptions = {}): Cypress.Chainable<{
  wrapper: VueWrapper<ComponentPublicInstance<{}>>;
  component: ComponentPublicInstance<{}>;
}> {
```

</div>

</div>
</div>


---
layout: default
---

# Lesson #2: Build More Adapters

<div class="grid grid-cols-2 gap-8 mt-8">
<div class="flex items-center justify-center">

<img src="./adapters.png" class="h-64 rounded-lg shadow-xl" alt="Stacked adapters meme" />

</div>
<div>

Libraries will have breaking changes when you upgrade.
Adapters limit the blast radius.

<div class="mt-4 p-4 bg-gray-800 rounded-lg">

```vue
<!-- AppTooltip.vue wrapper component -->
<template>
  <component :is="tooltipComponent">
    <span>
      <slot name="default" />
    </span>
    <template #popper>
      <slot name="tooltip" />
    </template>
  </component>
</template>
```

</div>

<div class="mt-4 text-yellow-400">
  ⚠️ Discourage direct component usage without an adapter.
</div>

</div>
</div>



---
layout: section
---

# Lesson #3: Refactor legacy code & modernize dependencies


## You should be doing it anyway.

---
layout: section
---

# Lesson #4: Start while still on Vue 2.x


## You don't need the migration build to get started.


---
layout: section
---

# Lesson #5: Look again and repeat

## Because you probably missed something that will bite you in the butt later



---
layout: section
---

# Did we do all of this before starting?

<v-click>

<div class="text-4xl mt-4">Of course not. 🙃</div>

<div class="mt-4 text-gray-400">
  10/10 would recommend doing all the prep work. We didn't.
</div>
<div class="mt-4 text-gray-400">
  Not all of it. It still worked. Your mileage may vary.
</div>

</v-click>


---
layout: section
---

# The AI Part
## You came to an AI meetup, after all


---
layout: default
---

# Where AI Struggled

<div class="grid grid-cols-2 gap-8 mt-8">
<div>

## The Bad

- **Library upgrades**: Models get confused between API versions.
- **Hallucinations**: Makes up APIs that don't exist.
- **Long feedback loops**: Frontend verification is slow. Puppetteer/Playwright MCPs are not worth the tokens.
- **Going off rails**: Left alone, will try to refactor your entire app eventually.

</div>
<div>

<div class="p-6 bg-red-900/30 rounded-lg border border-red-700">

## The Gaslighting

Will tell you it did something, but it didn't. 

<div class="mt-4 text-yellow-400">
  ⚠️ Always. Make. Lists.
</div>

</div>

</div>
</div>


---
layout: default
---

# Where AI Excelled

<div class="mt-8">
<div>

## The Good: Mundane, Repeatable Work

<div class="p-4 bg-gray-800 rounded-lg mt-4">

### CSS Selectors
```css
/* Before */
.component /deep/ .child { }

/* After */
.component :deep(.child) { }
```

</div>

<div class="mt-8 text-green-400 text-xl">
  Anything where the pattern is clear and the creativity is low.
</div>

</div>
</div>


---
layout: default
---

# How to Make AI Work

<div class="grid grid-cols-2 gap-8">
<div>

1. **Plan first**
   - Always have it produce an .md file with the plan before any code changes based on a few examples you wrote
2. **You refine the plan**
   - Fix all kind of gibberish it produced
   - Ensure it stays in line and doesn't change something it shouldn't
3. **Confidence scoring**
   - Have it list and rate confidence per file (in the same markdown plan file)
   - Low confidence? Leave for humans
4. **Parallelize**
   - Split across subagents/directories

</div>
<div>

<div class="p-6 bg-gray-800 rounded-lg">

<div class="text-4xl text-center my-8">
  🔍
</div>

<div class="text-2xl text-center text-yellow-400">
  Verify. Always verify.
</div>

</div>

</div>
</div>



---
layout: default
---

# Where We Are Now

<div class="grid grid-cols-2 gap-8 mt-8">
<div>

## Current State

- ✅ Stable on Vue 3 Compat Build
- ✅ Most critical flags disabled
- ⏳ Not fully "Vue 3 native" yet
- ⏳ Still locked out of some ecosystem

</div>
<div>

</div>
</div>


---
layout: default
---

# Tip: Finding Flag Usage

<div class="mt-8 p-6 bg-gray-800 rounded-lg">

## Console.warn Interception

```javascript {*|5-9|10-13|*}
beforeEach(() => {
  const originalWarn = console.warn
  const detectDeprecationSpy = cy.spy().as('detectDeprecationSpy')

  cy.stub(console, 'warn').callsFake((message) => {
    for (const flag of Object.keys(COMPAT_FLAGS_CONFIG)) {
      if (message.includes(flag)) {
        detectDeprecationSpy(`DETECTED ${flag}`)
      }
    }
  })
})

afterEach(() => {
  for (const flag of Object.keys(COMPAT_FLAGS_CONFIG)) {
    cy.get('@detectDeprecationSpy')
      .should('not.have.been.calledWith', `DETECTED ${flag}`)
  }
})
```

<div class="mt-4 text-gray-400">
  Works when flag is ON. Run tests, get a list of components to fix.
</div>

</div>



---
layout: center
class: text-center
---

# Thank You

<div class="mt-8 text-2xl">
  Damian Dulisz
</div>

<div class="mt-4 text-gray-400">
  Platform Engineering Manager @ Coursedog
</div>

<div class="mt-4 text-gray-400">
  ex-Core Team @ Vue
</div>

<div class="mt-12 grid grid-cols-2 gap-8 text-gray-400">
  <div>
    <div class="text-sm">GitHub</div>
    <div>@shentao</div>
  </div>
  <div>
    <div class="text-sm">Slides</div>
    <div class="text-blue-400">github.com/shentao/vue-3-migration-slides</div>
  </div>
</div>

<div class="mt-16 text-3xl">
  Questions?
</div>
