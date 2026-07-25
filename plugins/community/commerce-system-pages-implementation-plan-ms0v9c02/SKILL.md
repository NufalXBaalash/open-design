# Commerce System Pages Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Login, signup, checkout, and cart as system pages with locked sections, layout variants, and builder/canvas support (PDP pattern).

**Architecture:** Seed four `StorePage` kinds; each has a locked `*_form`/`cart_panel` section. Builder edits like PDP. Live routes/`CartDrawer` resolve the page and render `StoreBlocks` / panel with variant styles.

**Tech stack:** Existing storefront builder (`page-migration`, `section-registry`, `edit-canvas`, `StoreBlocks`).

---

### Task 1: Types + migration + registry

**Files:** `types.ts`, `page-migration.ts`, `section-registry.ts`, tests

- Extend `StorePageKind`, `SectionType`, `previewView`
- Seed pages + `ensureCommerceLockedSections`
- Register locked sections + variants + allowlists
- Tests for migration seeding and lock ensure

### Task 2: Auth layout variants + public login/signup

**Files:** `commerce-auth-shell.tsx` (refactor), new variant layouts, `login/page.tsx`, `signup/page.tsx`, `store-blocks.tsx`

### Task 3: Checkout layout variants + public checkout

**Files:** checkout page refactor, checkout form section renderer

### Task 4: Cart panel variants + drawer wiring

**Files:** `cart-drawer.tsx`, store pages that open cart

### Task 5: Builder UX

**Files:** `page-list.tsx`, `edit-canvas.tsx`, builder context `SET_ACTIVE_PAGE`, section settings, remove/redirect Style Extras copy

### Task 6: Verify

- Migration tests, smoke builder page switch, visual check of variants

## Provenance

Formalized by Open Design from candidate cd660403-4a0f-438c-9424-7218bb103401.
