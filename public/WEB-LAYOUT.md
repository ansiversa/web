# Ansiversa Web Layout – Final Spec

> File: `src/layouts/WebLayout.astro`  
> Purpose: Public-facing layout for **ansiversa.com** with header, main content, and footer.  
> Tech: **Astro**, **Tailwind CSS**, **Alpine.js** (for mobile nav).

This layout will be reused across all public pages in **ansiversa.com** and mini-app entry pages.

---

## 1. Design Tokens (Layout Styles & Spacing)

We are using Tailwind utility classes consistently.  
These are the **base values Codex must follow** and should not change without instruction.

### 1.1 Page Width & Container

- Main content width: `max-w-6xl` (≈ 72rem)
- Outer container:  
  - Desktop: `mx-auto max-w-6xl px-4 sm:px-6 lg:px-8`
  - Mobile horizontal padding: `px-4` → **1rem**
  - Small screens: `sm:px-6` → **1.5rem**
  - Large screens: `lg:px-8` → **2rem**

### 1.2 Spacing & Padding

- Header height: ~`h-16` (64px)
- Header vertical padding: `py-3`
- Main vertical padding: `py-8 sm:py-12`
- Section padding (common):  
  - Outer section: `py-8 sm:py-12`
  - Cards / blocks: usually `p-4 sm:p-6`
- Footer padding: `py-6` (top/bottom), container same as header.

### 1.3 Radius & Corners

- Cards & panels: `rounded-2xl`
- Buttons / pills: `rounded-xl`
- Small tags / badges: `rounded-full` or `rounded-lg`

### 1.4 Shadows & Borders

- Cards / key sections: `shadow-sm` or `shadow-md` with `ring-1 ring-slate-100`
- Borders:  
  - Soft dividers: `border-slate-200`  
  - Header bottom border: `border-b border-slate-200` (on scroll pages if needed)  
  - Footer top border (optional): `border-t border-slate-200`

### 1.5 Colors (Tailwind Defaults – Web Theme)

Use Tailwind default palette, **light and clean**:

- Global background: `bg-slate-50`
- Card background: `bg-white`
- Primary text: `text-slate-900`
- Secondary text: `text-slate-600`
- Muted text: `text-slate-500`
- Links / accents: `text-indigo-600`, `hover:text-indigo-700`
- Small accent pills / brand chip: `bg-indigo-50 text-indigo-700`

Buttons (default idea):

- Primary: `bg-slate-900 text-white hover:bg-slate-800`
- Secondary: `bg-white text-slate-900 border border-slate-200 hover:bg-slate-50`

---

## 2. Astro Layout Component

> Create this file: `src/layouts/WebLayout.astro`

```astro
---
interface NavItem {
  label: string;
  href: string;
}

interface Props {
  title?: string;
  description?: string;
  nav?: NavItem[];
  showFooterTop?: boolean;
}

const {
  title = "Ansiversa – Advanced Next-Gen Software Innovation",
  description = "Ansiversa is a growing ecosystem of 100+ focused mini-apps for productivity, learning, and everyday tasks.",
  nav = [
    { label: "Home", href: "/" },
    { label: "Mini Apps", href: "/apps" },
    { label: "Pricing", href: "/pricing" },
    { label: "About", href: "/about" },
  ],
  showFooterTop = true,
} = Astro.props;
---

<html lang="en">
  <head>
    <meta charset="utf-8" />
    <title>{title}</title>
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    {description && <meta name="description" content={description} />}
    <!-- Extra per-page <head> content -->
    <slot name="head" />
  </head>

  <body class="min-h-screen bg-slate-50 text-slate-900 antialiased">
    <div
      class="flex min-h-screen flex-col"
      x-data="{ mobileNavOpen: false }"
    >
      <!-- Site header -->
      <header class="border-b border-slate-200 bg-white/90 backdrop-blur">
        <div class="mx-auto flex h-16 max-w-6xl items-center justify-between px-4 sm:px-6 lg:px-8">
          <!-- Left: logo + brand -->
          <div class="flex items-center gap-3">
            <a href="/" class="flex items-center gap-2">
              <div class="inline-flex h-9 w-9 items-center justify-center rounded-2xl bg-slate-900 text-sm font-semibold text-white">
                A
              </div>
              <div class="hidden sm:block">
                <div class="text-sm font-semibold tracking-tight">
                  Ansiversa
                </div>
                <div class="text-xs text-slate-500">
                  100+ mini apps. One brain.
                </div>
              </div>
            </a>
          </div>

          <!-- Desktop nav -->
          <nav class="hidden items-center gap-6 text-sm font-medium text-slate-700 sm:flex">
            {nav.map((item) => (
              <a
                href={item.href}
                class="transition hover:text-slate-900"
              >
                {item.label}
              </a>
            ))}
          </nav>

          <!-- Right actions -->
          <div class="hidden items-center gap-3 sm:flex">
            <!-- Header actions slot (e.g., theme toggle, language, etc.) -->
            <slot name="header-actions" />
            <a
              href="/login"
              class="text-sm font-medium text-slate-700 hover:text-slate-900"
            >
              Log in
            </a>
            <a
              href="/signup"
              class="inline-flex items-center rounded-xl bg-slate-900 px-3 py-1.5 text-xs font-medium text-white shadow-sm hover:bg-slate-800"
            >
              Get started
            </a>
          </div>

          <!-- Mobile menu button -->
          <button
            type="button"
            class="inline-flex items-center justify-center rounded-xl border border-slate-200 bg-white p-2 text-slate-700 shadow-sm sm:hidden"
            @click="mobileNavOpen = !mobileNavOpen"
          >
            <span class="sr-only">Toggle navigation</span>
            <svg x-show="!mobileNavOpen" xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8">
              <path stroke-linecap="round" stroke-linejoin="round" d="M4 7h16M4 12h16M4 17h10" />
            </svg>
            <svg x-show="mobileNavOpen" x-cloak xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8">
              <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
            </svg>
          </button>
        </div>

        <!-- Mobile navigation panel -->
        <div
          class="border-t border-slate-200 bg-white sm:hidden"
          x-show="mobileNavOpen"
          x-transition.origin.top
          x-cloak
        >
          <div class="space-y-1 px-4 py-3 text-sm font-medium text-slate-700">
            {nav.map((item) => (
              <a
                href={item.href}
                class="block rounded-lg px-2 py-1.5 hover:bg-slate-100 hover:text-slate-900"
                @click="mobileNavOpen = false"
              >
                {item.label}
              </a>
            ))}
          </div>
          <div class="border-t border-slate-200 px-4 py-3 flex items-center gap-3">
            <a
              href="/login"
              class="flex-1 rounded-xl border border-slate-200 bg-white px-3 py-1.5 text-center text-xs font-medium text-slate-700 hover:bg-slate-50"
              @click="mobileNavOpen = false"
            >
              Log in
            </a>
            <a
              href="/signup"
              class="flex-1 rounded-xl bg-slate-900 px-3 py-1.5 text-center text-xs font-medium text-white hover:bg-slate-800"
              @click="mobileNavOpen = false"
            >
              Get started
            </a>
          </div>
        </div>
      </header>

      <!-- Main content -->
      <main class="flex-1">
        <!-- Optional hero slot (full-width, above constrained container) -->
        <section class="border-b border-slate-200 bg-gradient-to-b from-slate-50 to-white">
          <div class="mx-auto max-w-6xl px-4 py-10 sm:px-6 sm:py-14 lg:px-8">
            <slot name="hero" />
          </div>
        </section>

        <!-- Standard page content container -->
        <section class="py-8 sm:py-12">
          <div class="mx-auto max-w-6xl px-4 sm:px-6 lg:px-8 space-y-8">
            <!-- Optional page header inside main -->
            <div class="space-y-2">
              <slot name="page-header" />
            </div>

            <!-- Actual page content -->
            <div class="space-y-8">
              <slot />
            </div>
          </div>
        </section>
      </main>

      <!-- Footer -->
      <footer class="border-t border-slate-200 bg-white">
        {showFooterTop && (
          <div class="mx-auto max-w-6xl px-4 py-6 sm:px-6 lg:px-8">
            <slot name="footer-top">
              <div class="flex flex-col gap-4 sm:flex-row sm:items-center sm:justify-between">
                <div>
                  <p class="text-sm font-semibold text-slate-900">
                    Ready to explore the Ansiversa mini apps?
                  </p>
                  <p class="text-sm text-slate-500">
                    Start with Quiz Institute, Resume Builder, or Price Checker — more apps are coming soon.
                  </p>
                </div>
                <div class="flex flex-wrap gap-3">
                  <a
                    href="/apps"
                    class="inline-flex items-center rounded-xl bg-slate-900 px-3 py-1.5 text-xs font-medium text-white hover:bg-slate-800"
                  >
                    View mini apps
                  </a>
                  <a
                    href="/contact"
                    class="inline-flex items-center rounded-xl border border-slate-200 bg-white px-3 py-1.5 text-xs font-medium text-slate-700 hover:bg-slate-50"
                  >
                    Talk to us
                  </a>
                </div>
              </div>
            </slot>
          </div>
        )}

        <div class="border-t border-slate-200">
          <div class="mx-auto flex max-w-6xl flex-col gap-3 px-4 py-4 text-xs text-slate-500 sm:flex-row sm:items-center sm:justify-between sm:px-6 lg:px-8">
            <div class="flex flex-wrap items-center gap-2">
              <span>© {new Date().getFullYear()} Ansiversa. All rights reserved.</span>
              <span class="hidden sm:inline">•</span>
              <a href="/privacy" class="hover:text-slate-700">Privacy</a>
              <span>·</span>
              <a href="/terms" class="hover:text-slate-700">Terms</a>
            </div>
            <div class="flex items-center gap-2">
              <span>Built with ❤️ by Karthik & Astra</span>
            </div>
          </div>
        </div>
      </footer>
    </div>
  </body>
</html>