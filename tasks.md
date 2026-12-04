# tasks.md — Expense Tracker

Kwaliteitsregels (gelden voor alle taken):
- Geen `any`: expliciete interfaces, `Category` enum, generics
  waar herbruikbare logica dat vraagt.
- Één verantwoordelijkheid per composable/component; duidelijke
  namen; geen duplication (deel via utils/composables).
- Elke taak levert een concreet, testbaar resultaat op.

## Quality Gates (check vóór elke fase-overgang)

- [ ] TypeScript compileert zonder warnings (`vue-tsc --noEmit`)
- [ ] Alle edge cases afgevangen (geen crashes)
- [ ] Form validatie werkt (client-side)
- [ ] Data persistence werkt na refresh
- [ ] UI feedback duidelijk (errors, success, loading)
- [ ] Code type-safe (geen `any`, interfaces gebruikt)
- [ ] AGENTS.md up-to-date (nieuwe patterns/keuzes toegevoegd)

## Fase 1 — Setup, types & kwaliteit

- [ ] **1.1 Scaffold Vite + Vue 3 + TypeScript** (1–2u)
  - `npm create vite@latest . -- --template vue-ts`
  - Installeer `vitest`, `@vue/test-utils`, `jsdom`.
  - Test: `npm run dev` start, `npm run build` slaagt.
- [ ] **1.2 Definieer types zonder `any`** (1–2u)
  - `Expense` interface, `Category` enum, `SortOrder`,
    `SortField`, `FilterOptions`, `ExpenseFormState`.
  - Generieke `Stored<T>`-vorm voor localStorage.
  - Test: `vue-tsc --noEmit` → 0 errors, geen `any` in `src`.
- [ ] **1.3 Test: types & build** (1u)
  - Test: type-check en build exitcode 0.
- [ ] **Gate 1**: alle 7 quality gates ✅ vóór Fase 2

## Fase 2 — State (composable basis)

- [ ] **2.1 Maak `useExpenses.ts` met reactive state** (1–2u)
  - `expenses: Ref<Expense[]>`, `loading: Ref<boolean>`,
    `error: Ref<string | null>`; exporteer de publieke API.
  - Test: lege array, `loading = false`, `error = null`.
- [ ] **2.2 Centraliseer alle mutaties in de composable** (1u)
  - Componenten sturen events omhoog, schrijven nooit direct.
  - Test: grep `expenses.value =` buiten composable → 0.
- [ ] **2.3 Test: composable initial state** (1u)
  - Vitest: state, refs en API-shape vastleggen.
  - Test: `npm run test` groen.
- [ ] **Gate 2**: alle 7 quality gates ✅ vóór Fase 3

## Fase 3 — CRUD: 5 kleine taken

- [ ] **3.1 `add(expense)`: create met UUID** (1–2u)
  - `crypto.randomUUID()`, immutable toevoegen aan array.
  - Test: lengte +1, uniek id, velden behouden.
- [ ] **3.2 `update(id, patch)`: edit by id** (1–2u)
  - Vervang via `map`, id stabiel, array niet gemuteerd.
  - Test: alleen doelitem gewijzigd.
- [ ] **3.3 `remove(id)`: delete by id** (1u)
  - Filter uit array; onbekend id = no-op.
  - Test: item verdwenen, lengte -1, geen error.
- [ ] **3.4 Optimistic updates + rollback** (2u)
  - State direct bijwerken, dan schrijven via injectable
    save-functie; bij fout vorige state herstellen.
  - Test: fout herstelt state + vult `error`.
- [ ] **3.5 Type-safe opslaghelper (generics)** (1–2u)
  - `readStore<T>()` / `writeStore<T>()` zonder `any`.
  - Test: helper geeft `T` terug in de type-check.
- [ ] **3.6 Test: CRUD unit tests** (2u)
  - Test: add/edit/delete/rollback in Vitest, groen.
- [ ] **3.7 Test handmatig in browser** (1u)
  - Voeg 5 expenses toe, edit één, delete één.
  - Test: lijst en totalen kloppen na elke actie.
- [ ] **Gate 3**: alle 7 quality gates ✅ vóór Fase 4

## Fase 4 — Form state & validatie

- [ ] **4.1 `description`-validator** (1u)
  - Verplicht, 1–100 characters, niet alleen whitespace.
  - Test: `""`, `"   "`, 101 → fout; 100 → ok.
- [ ] **4.2 `amount`-validator** (1u)
  - `> 0`, max 2 decimalen, max 1.000.000.
  - Test: `0`, `-5`, `1.234`, `1.000.000,01` → fout.
- [ ] **4.3 `category` + `date` validators** (1–2u)
  - Category in enum; ISO `yyyy-mm-dd`, niet in toekomst.
  - Test: ongeldige enum/datum/toekomst → fout.
- [ ] **4.4 Form state: create vs edit** (1–2u)
  - `ExpenseFormState` met `mode: 'create' | 'edit'`,
    `editingId?: string`, `dirty: boolean`.
  - Test: edit voorvult; submit kiest `add` of `update`.
- [ ] **4.5 Real-time validatie + reset na submit** (1–2u)
  - Valideer bij `input`/`blur`; wis fouten na succes.
  - Test: fout verdwijnt bij correcte waarde; form leeg
    na submit.
- [ ] **4.6 Test: validatie & form-state** (1–2u)
  - Test: alle validators en mode-overgangen groen.
- [ ] **Gate 4**: alle 7 quality gates ✅ vóór Fase 5

## Fase 5 — Filteren & sorteren (computed)

- [ ] **5.1 FilterOptions-state in composable** (1u)
  - `category?`, `sortField`, `sortOrder` met defaults.
  - Test: default = alles, `date` + `asc`.
- [ ] **5.2 Category-filter via `computed`** (1–2u)
  - Food/Transport/Entertainment/Other; `undefined` = alles.
  - Test: elke categorie geeft alleen eigen items.
- [ ] **5.3 Sortering via `computed`** (1–2u)
  - `sortField` + `sortOrder`, niet-muterend sorteren.
  - Test: volgorde klopt voor datum en bedrag, asc/desc.
- [ ] **5.4 Performance-check (1000 expenses)** (1–2u)
  - `computed` herrekent alleen bij dependency-wijziging;
    geen sortering in de template.
  - Test: filter+sort < 50ms bij 1000 items.
- [ ] **5.5 `hasResults` voor lege filterstaat** (1u)
  - Test: `false` bij geen matches, reset → `true`.
- [ ] **5.6 Test: filter/sort unit tests** (1–2u)
  - Test: filter + sort + reset gecombineerd, groen.
- [ ] **Gate 5**: alle 7 quality gates ✅ vóór Fase 6

## Fase 6 — Summary data

- [ ] **6.1 `total: computed<number>`** (1u)
  - Som, afgerond op 2 decimalen.
  - Test: `0` bij lege state; klopt na add.
- [ ] **6.2 `byCategory` breakdown** (1–2u)
  - Alle 4 categorieën, ook met waarde `0`.
  - Test: som van categorieën = `total`.
- [ ] **6.3 Test: summary unit tests** (1u)
  - Test: totalen volgen direct na mutatie.
- [ ] **Gate 6**: alle 7 quality gates ✅ vóór Fase 7

## Fase 7 — Edge cases & persistence

- [ ] **7.1 Lezen met try/catch + corrupt data** (2u)
  - Parse + schema-validatie; ongeldige records overslaan.
  - Test: 1 corrupt + 2 geldig → 2 expenses.
- [ ] **7.2 Geen expenses: lege staat** (1u)
  - "Nog geen uitgaven", totalen `0`, breakdown leeg.
  - Test: lege state rendert zonder errors.
- [ ] **7.3 Handle localStorage quota exceeded error** (2u)
  - Vang `QuotaExceededError`: melding + rollback,
    data blijft in memory.
  - Test: gemockte quotafout → error + state hersteld.
- [ ] **7.4 Test: edge cases in browser** (1–2u)
  - Geen expenses, negatief bedrag, lege description.
  - Test: foutmeldingen zichtbaar, geen crashes.
- [ ] **7.5 Test: persistence tests** (2u)
  - Mock localStorage in jsdom; alle cases groen.
  - Test: `npm run test` exitcode 0.
- [ ] **Gate 7**: alle 7 quality gates ✅ vóór Fase 8

## Fase 8 — UI componenten

- [ ] **8.1 `App.vue` layout + wiring** (1–2u)
  - Composable aanroepen; props/events naar kinderen.
  - Test: rendering zonder errors; kinderen aanwezig.
- [ ] **8.2 `ExpenseForm.vue` create-mode** (2u)
  - Velden + opslaan-knop disabled bij invalide/loading.
  - Test: disabled toggelt per ongeldig veld.
- [ ] **8.3 `ExpenseForm.vue` edit-mode + reset** (1–2u)
  - Voorvullen, `update` emitten, form wissen na submit.
  - Test: submit levert id + gewijzigde velden.
- [ ] **8.4 `ExpenseList.vue` + `ExpenseItem.vue`** (2u)
  - Lijst met rijen, edit- en delete-events.
  - Test: N expenses → N rijen; events bevatten id.
- [ ] **8.5 `FilterBar.vue`** (1–2u)
  - Category-select + sortvelden; emits `change`.
  - Test: wijziging levert `FilterOptions`.
- [ ] **8.6 `SummaryDashboard.vue`** (1–2u)
  - Toon totaal + breakdown per categorie.
  - Test: 4 categorieën + totaal in DOM.
- [ ] **8.7 Test: component tests** (2u)
  - `@vue/test-utils`: render, props, events.
  - Test: `npm run test` groen.
- [ ] **Gate 8**: alle 7 quality gates ✅ vóór Fase 9

## Fase 9 — UX feedback & acceptatie

- [ ] **9.1 Confirmation modal bij delete** (1–2u)
  - "Weet je zeker…?" → bevestig vóór `remove`.
  - Test: annuleren → geen delete; bevestigen → delete.
- [ ] **9.2 Error messages + loading states** (1–2u)
  - Inline fouten na blur/submit; spinner bij opslag;
    geen stille failures.
  - Test: fout en spinner zichtbaar in DOM.
- [ ] **9.3 Empty states** (1u)
  - "Geen resultaten" + reset-knop bij lege filteruitslag.
  - Test: reset herstelt volledige lijst.
- [ ] **9.4 Test: e2e acceptance flow** (2–3u)
  - Create → filter → sort → edit → delete → reload.
  - Test: data blijft na reload; totalen kloppen.
- [ ] **9.5 Code quality review** (1–2u)
  - SRP, duidelijke namen, geen duplication, geen `any`.
  - Test: review-checklist afgevinkt; diff bekeken.
- [ ] **9.6 Finale check** (1u)
  - `npm run test`, `vue-tsc --noEmit`, `npm run build`.
  - Test: alles groen.
- [ ] **Gate 9**: alle 7 quality gates ✅ vóór release
