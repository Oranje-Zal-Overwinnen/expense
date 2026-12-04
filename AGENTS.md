# AGENTS.md — Expense Tracker

## Goal

Vue 3 + TypeScript app voor persoonlijke uitgaven: CRUD, filteren, sorteren,
samenvatting en localStorage.

## Types

- Expense: { id: string; description: string; amount: number; category:
  Category; date: string } (ISO yyyy-mm-dd)
- Category enum: Food | Transport | Entertainment | Other
- SortOrder: 'asc' | 'desc'; SortField: 'date' | 'amount'
- FilterOptions: { category?: Category; sortField: SortField;
  sortOrder: SortOrder }
- useExpenses(): { expenses, total, byCategory, add, update, remove,
  loading, error }

## Architectuur / verantwoordelijkheden

- composables/useExpenses.ts — single source of truth: CRUD, filters,
  derived totals, localStorage sync
- composables/useExpenseValidation.ts — pure validators, geen state
- components/ExpenseForm.vue — create/edit + inline validatie
- components/ExpenseList.vue / ExpenseItem.vue — rendering + edit/delete-acties
- components/FilterBar.vue — categorie-filter + sortering
- components/SummaryDashboard.vue — totaal + breakdown per categorie
- App.vue — orkestreert state; kinderen emitten events naar de composable

## CRUD patterns

- Alle mutaties via composable; kinderen schrijven nooit direct naar state
- Optimistic updates: state direct bijwerken vóór localStorage-schrijven
  (betere UX)
- Bij schrijffout (quota): rollback naar vorige state + foutmelding
- update: replace by id in de array (immutabel), id blijft stabiel
- delete: remove by id; totalen volgen automatisch via computed

## Validatie regels

- description: verplicht, 1–100 characters, niet alleen whitespace
- amount: verplicht, > 0, max 2 decimalen, max 1.000.000
- category: verplicht, moet in Category enum zitten
- date: verplicht, geldige ISO-datum, niet in de toekomst

## Edge cases

- Geen expenses: lege staat "Nog geen uitgaven", totaal € 0,00, breakdown leeg
- localStorage: try/catch bij lezen én schrijven
- QuotaExceededError: melding tonen + rollback naar vorige state, data
  blijft in memory
- Corrupt data: schema-validatie bij laden, sla ongeldige records over
- Negatieve/0 bedragen: afwijzen met veldfout
- Filter zonder resultaten: "Geen resultaten" + reset-knop

## UX regels

- Opslaan-knop disabled zolang form invalide of loading
- Confirmation modal bij delete: "Weet je zeker…?" → bevestigen vóór
  remove by id
- Inline veldfouten na blur/submit; duidelijke foutmeldingen, geen stille
  failures
- loading-state tonen bij opslag; totaal/breakdown direct bijwerken na mutatie

## GitHub workflow

- Branch per fase: `phase/<n>-<korte-naam>` vanaf `master`.
- Eén PR per fase; merge alleen als alle quality gates groen zijn.
- Tracking: milestone "Expense Tracker v1", 1 issue per fase
  (label `tracking`), met task-checklist uit `tasks.md`.
- Werk in fase-commitjes: `feat(phase-n): ...`,
  `test(phase-n): ...`, `docs(phase-n): ...`.
- AGENTS.md bijwerken met nieuwe patterns vóór elke PR-merge.
- Gebruik `--body-file` (UTF-8) voor issue/PR bodies; geen
  multiline strings via PowerShell (backtick-escapes, CP1252).
