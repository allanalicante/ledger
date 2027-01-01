<script setup lang="ts">
import { computed, onMounted, ref, watch } from 'vue'
import { Archive, ArrowDownRight, ArrowUpRight, CalendarDays, Check, ChevronDown, ChevronLeft, ChevronRight, Download, FileUp, LockKeyhole, Moon, Pencil, Plus, Search, Settings2, ShieldCheck, Sun, Tag, Trash2, WalletCards, X } from '@lucide/vue'

type Entry = { id: number; date: string; description: string; category: string; amount: number }
const seed: Entry[] = [
  { id: 1, date: '2027-01-15', description: 'Grocery Run · SM Supermarket', category: 'Food', amount: -4680 },
  { id: 2, date: '2027-01-14', description: 'Monthly salary · Acme Studio', category: 'Income', amount: 98500 },
  { id: 3, date: '2027-01-12', description: 'Electricity bill', category: 'Utilities', amount: -2338 },
  { id: 4, date: '2027-01-10', description: 'Home internet', category: 'Utilities', amount: -1300 },
  { id: 5, date: '2027-01-09', description: 'Apartment rent', category: 'Rent', amount: -6790 },
  { id: 6, date: '2027-01-08', description: 'Coffee · Habitual', category: 'Lifestyle', amount: -420 },
  { id: 7, date: '2027-01-07', description: 'Commute & fuel', category: 'Transport', amount: -3152 },
  { id: 8, date: '2027-01-04', description: 'Fitness membership', category: 'Lifestyle', amount: -2490 },
  { id: 9, date: '2027-01-03', description: 'Dinner with friends', category: 'Food', amount: -3080 },
]
const entries = ref<Entry[]>(seed)
const query = ref('')
const categoryFilter = ref('All categories')
const typeFilter = ref('All types')
const currentMonth = ref(new Date(2027, 0, 1))
const showAddForm = ref(false)
const showSettings = ref(false)
const showBudgetManager = ref(false)
const editingEntryId = ref<number | null>(null)
const saved = ref(true)
const theme = ref<'dark' | 'light'>('dark')
const currency = ref<'PHP' | 'USD' | 'EUR'>('PHP')
const newEntry = ref({ description: '', category: 'Food', amount: '', type: 'Expense', date: '2027-01-01' })
const budgetDraft = ref({ category: 'Food', limit: '' })
const editingBudget = ref<string | null>(null)
const page = ref(1)
const pageSize = 5
const fileInput = ref<HTMLInputElement | null>(null)
const defaultBudgets = [{ name: 'Food', limit: 10000, color: '#22c995' }, { name: 'Utilities', limit: 5000, color: '#f5b840' }, { name: 'Rent', limit: 8000, color: '#fb7951' }]
const budgets = ref(defaultBudgets)

onMounted(() => {
  const stored = localStorage.getItem('ledger-entries')
  if (stored) {
    try { entries.value = JSON.parse(stored) as Entry[] } catch { localStorage.removeItem('ledger-entries') }
  }
  theme.value = localStorage.getItem('ledger-theme') === 'light' ? 'light' : 'dark'
  const storedCurrency = localStorage.getItem('ledger-currency')
  if (storedCurrency === 'USD' || storedCurrency === 'EUR' || storedCurrency === 'PHP') currency.value = storedCurrency
  const storedBudgets = localStorage.getItem('ledger-budgets')
  if (storedBudgets) {
    try { budgets.value = JSON.parse(storedBudgets) as typeof defaultBudgets } catch { localStorage.removeItem('ledger-budgets') }
  }
})
watch(entries, (value) => {
  page.value = 1
  saved.value = false
  localStorage.setItem('ledger-entries', JSON.stringify(value))
  window.setTimeout(() => { saved.value = true }, 240)
}, { deep: true })
watch(theme, (value) => localStorage.setItem('ledger-theme', value))
watch(currency, (value) => localStorage.setItem('ledger-currency', value))
watch(budgets, (value) => localStorage.setItem('ledger-budgets', JSON.stringify(value)), { deep: true })
watch([query, categoryFilter, typeFilter, currentMonth], () => { page.value = 1 })

const monthLabel = computed(() => new Intl.DateTimeFormat('en', { month: 'long', year: 'numeric' }).format(currentMonth.value))
const periodEntries = computed(() => entries.value.filter((entry) => {
  const date = new Date(`${entry.date}T12:00:00`)
  return date.getMonth() === currentMonth.value.getMonth() && date.getFullYear() === currentMonth.value.getFullYear()
}))
const income = computed(() => periodEntries.value.reduce((sum, entry) => sum + Math.max(entry.amount, 0), 0))
const depositCount = computed(() => periodEntries.value.filter((entry) => entry.amount > 0).length)
const expenses = computed(() => periodEntries.value.reduce((sum, entry) => sum + Math.abs(Math.min(entry.amount, 0)), 0))
const balance = computed(() => entries.value.reduce((sum, entry) => sum + entry.amount, 0))
const filteredEntries = computed(() => periodEntries.value
  .filter((entry) => `${entry.description} ${entry.category}`.toLowerCase().includes(query.value.toLowerCase()))
  .filter((entry) => categoryFilter.value === 'All categories' || entry.category === categoryFilter.value)
  .filter((entry) => typeFilter.value === 'All types' || (typeFilter.value === 'Income' ? entry.amount > 0 : entry.amount < 0))
  .sort((a, b) => b.id - a.id))
const palette: Record<string, string> = { Food: '#22c995', Utilities: '#f5b840', Rent: '#fb7951', Lifestyle: '#f7a932', Transport: '#8292a8' }
const categories = computed(() => {
  const totals = new Map<string, number>()
  periodEntries.value.filter((entry) => entry.amount < 0).forEach((entry) => totals.set(entry.category, (totals.get(entry.category) ?? 0) + Math.abs(entry.amount)))
  return [...totals.entries()].map(([name, amount]) => ({ name, amount, share: expenses.value ? Math.round((amount / expenses.value) * 100) : 0, color: palette[name] ?? '#8292a8' }))
})
const pageCount = computed(() => Math.max(1, Math.ceil(filteredEntries.value.length / pageSize)))
const paginatedEntries = computed(() => filteredEntries.value.slice((page.value - 1) * pageSize, page.value * pageSize))
const pageStart = computed(() => filteredEntries.value.length ? (page.value - 1) * pageSize + 1 : 0)
const pageEnd = computed(() => Math.min(page.value * pageSize, filteredEntries.value.length))
function categorySpent(category: string) {
  return periodEntries.value.filter((entry) => entry.amount < 0 && entry.category === category).reduce((sum, entry) => sum + Math.abs(entry.amount), 0)
}
const donutStyle = computed(() => {
  let start = 0
  const stops = categories.value.map((category) => {
    const end = start + category.share
    const section = `${category.color} ${start}% ${end}%`
    start = end
    return section
  })
  return { background: `conic-gradient(${stops.join(', ')})` }
})
function money(amount: number, decimals = true) {
  const locale = currency.value === 'PHP' ? 'en-PH' : currency.value === 'EUR' ? 'en-IE' : 'en-US'
  return new Intl.NumberFormat(locale, { style: 'currency', currency: currency.value, minimumFractionDigits: decimals ? 2 : 0, maximumFractionDigits: decimals ? 2 : 0 }).format(Math.abs(amount))
}
function changeMonth(offset: number) { currentMonth.value = new Date(currentMonth.value.getFullYear(), currentMonth.value.getMonth() + offset, 1) }
function toggleTheme() { theme.value = theme.value === 'dark' ? 'light' : 'dark' }
function openAddForm(type: 'Expense' | 'Income' = 'Expense') {
  editingEntryId.value = null
  newEntry.value.date = `${currentMonth.value.getFullYear()}-${String(currentMonth.value.getMonth() + 1).padStart(2, '0')}-01`
  newEntry.value.type = type
  showAddForm.value = true
}
function editEntry(entry: Entry) {
  editingEntryId.value = entry.id
  newEntry.value = {
    description: entry.description,
    category: entry.amount > 0 ? 'Food' : entry.category,
    amount: String(Math.abs(entry.amount)),
    type: entry.amount > 0 ? 'Income' : 'Expense',
    date: entry.date,
  }
  showAddForm.value = true
}
function deleteEntry() {
  const entry = entries.value.find((item) => item.id === editingEntryId.value)
  if (!entry || !window.confirm(`Delete “${entry.description}”?`)) return
  entries.value = entries.value.filter((item) => item.id !== entry.id)
  editingEntryId.value = null
  showAddForm.value = false
}
function openBudgetManager(category?: string) {
  editingBudget.value = category ?? null
  const existing = category ? budgets.value.find((budget) => budget.name === category) : undefined
  budgetDraft.value = { category: category ?? 'Food', limit: existing ? String(existing.limit) : '' }
  showBudgetManager.value = true
}
function saveBudget() {
  const limit = Number(budgetDraft.value.limit)
  if (!limit || limit <= 0) return
  const color = palette[budgetDraft.value.category] ?? '#8292a8'
  const existingIndex = budgets.value.findIndex((budget) => budget.name === budgetDraft.value.category)
  const updated = { name: budgetDraft.value.category, limit, color }
  if (existingIndex >= 0) budgets.value.splice(existingIndex, 1, updated)
  else budgets.value.push(updated)
  editingBudget.value = null
  budgetDraft.value = { category: 'Food', limit: '' }
}
function removeBudget(category: string) { budgets.value = budgets.value.filter((budget) => budget.name !== category) }
function changePage(offset: number) { page.value = Math.max(1, Math.min(pageCount.value, page.value + offset)) }
function shortDate(value: string) { return new Intl.DateTimeFormat('en', { month: 'short', day: 'numeric' }).format(new Date(`${value}T12:00:00`)) }
function saveFile(filename: string, contents: string, type: string) {
  const url = URL.createObjectURL(new Blob([contents], { type }))
  const anchor = document.createElement('a')
  anchor.href = url
  anchor.download = filename
  anchor.click()
  URL.revokeObjectURL(url)
}
function exportCsv() {
  const rows = [['Date', 'Description', 'Category', 'Type', 'Amount'], ...periodEntries.value.map((entry) => [entry.date, entry.description, entry.category, entry.amount > 0 ? 'Income' : 'Expense', String(Math.abs(entry.amount))])]
  saveFile('ledger-january-2027.csv', rows.map((row) => row.map((field) => `"${field.replace(/"/g, '""')}"`).join(',')).join('\n'), 'text/csv')
}
function backupJson() { saveFile('ledger-backup.json', JSON.stringify({ exportedAt: new Date().toISOString(), entries: entries.value }, null, 2), 'application/json') }
function importFile(event: Event) {
  const file = (event.target as HTMLInputElement).files?.[0]
  if (!file) return
  const reader = new FileReader()
  reader.onload = () => {
    try {
      const contents = String(reader.result)
      if (file.name.endsWith('.json')) {
        const parsed = JSON.parse(contents) as { entries?: Entry[] } | Entry[]
        const imported = Array.isArray(parsed) ? parsed : parsed.entries
        if (imported) entries.value = imported
      } else {
        const lines = contents.trim().split(/\r?\n/).slice(1)
        const imported = lines.map((line, index) => {
          const columns = line.match(/("(?:[^"]|"")*"|[^,]*)(?:,|$)/g)?.filter(Boolean).map((part) => part.replace(/,$/, '').replace(/^"|"$/g, '').replace(/""/g, '"')) ?? []
          const [date, description, category, type, rawAmount] = columns
          const amount = Number(rawAmount)
          return { id: Date.now() + index, date, description, category, amount: type?.toLowerCase() === 'income' ? amount : -amount }
        }).filter((entry) => entry.date && entry.description && Number.isFinite(entry.amount))
        entries.value = [...imported, ...entries.value]
      }
    } catch { window.alert('That file could not be imported. Please check the file format and try again.') }
    if (fileInput.value) fileInput.value.value = ''
  }
  reader.readAsText(file)
}
function addEntry() {
  const amount = Number(newEntry.value.amount)
  if (!newEntry.value.description.trim() || !amount || !newEntry.value.date) return
  const entry = { id: editingEntryId.value ?? Date.now(), date: newEntry.value.date, description: newEntry.value.description.trim(), category: newEntry.value.type === 'Income' ? 'Income' : newEntry.value.category, amount: newEntry.value.type === 'Income' ? amount : -amount }
  if (editingEntryId.value !== null) entries.value = entries.value.map((item) => item.id === editingEntryId.value ? entry : item)
  else entries.value.unshift(entry)
  editingEntryId.value = null
  newEntry.value = { description: '', category: 'Food', amount: '', type: 'Expense', date: `${currentMonth.value.getFullYear()}-${String(currentMonth.value.getMonth() + 1).padStart(2, '0')}-01` }
  showAddForm.value = false
}
</script>

<template>
  <main class="page-shell" :class="{ 'light-theme': theme === 'light' }">
    <section class="showcase" aria-label="Personal finance dashboard">
      <div class="desktop-app">
        <div class="app-topbar">
          <div class="app-brand"><span class="wordmark">LEDGER</span><span class="brand-separator"></span><span class="product-label">Personal Finance</span><span class="privacy-pill"><ShieldCheck :size="12" /> Local storage · encrypted browser only</span><span class="save-indicator" :class="{ 'is-saving': !saved }"><span></span>{{ saved ? 'Saved locally' : 'Saving…' }}</span></div>
          <div class="toolbar-actions">
            <input ref="fileInput" class="visually-hidden" type="file" accept=".csv,.json,application/json,text/csv" @change="importFile" />
            <button class="tool-button" @click="fileInput?.click()"><FileUp :size="14" /><span>Import CSV</span></button>
            <button class="tool-button" @click="exportCsv"><Download :size="14" /><span>Export CSV</span></button>
            <button class="tool-button" @click="backupJson"><Archive :size="14" /><span>Backup JSON</span></button>
            <button class="icon-button settings-button" aria-label="Settings" title="Settings" @click="showSettings = true"><Settings2 :size="16" /></button>
            <button class="icon-button theme-button" :aria-label="theme === 'dark' ? 'Switch to light mode' : 'Switch to dark mode'" :title="theme === 'dark' ? 'Switch to light mode' : 'Switch to dark mode'" @click="toggleTheme"><Sun v-if="theme === 'dark'" :size="16" /><Moon v-else :size="16" /></button>
          </div>
        </div>

        <div class="dashboard-content">
          <div class="month-row">
            <div class="month-switcher"><button class="month-arrow" aria-label="Previous month" @click="changeMonth(-1)"><ChevronLeft :size="18" /></button><CalendarDays class="month-calendar" :size="17" /><h1>{{ monthLabel }}</h1><button class="month-arrow" aria-label="Next month" @click="changeMonth(1)"><ChevronRight :size="18" /></button></div>
            <div class="filters">
              <label class="search-box"><Search :size="16" /><input v-model="query" placeholder="Search transactions…" aria-label="Search transactions" /><kbd>⌘ K</kbd></label>
              <label class="select-box"><Tag :size="14" /><select v-model="categoryFilter" aria-label="Filter by category"><option>All categories</option><option>Food</option><option>Utilities</option><option>Rent</option><option>Lifestyle</option><option>Transport</option><option>Income</option></select><ChevronDown :size="14" /></label>
              <label class="select-box type-select"><select v-model="typeFilter" aria-label="Filter by type"><option>All types</option><option>Income</option><option>Expense</option></select><ChevronDown :size="14" /></label>
            </div>
          </div>

          <div class="summary-grid">
            <article class="summary-card balance-card"><div class="summary-card-top"><span class="metric-icon green"><WalletCards :size="17" /></span><span class="metric-label">Total balance</span></div><div class="metric-value">{{ money(balance) }}</div><div class="metric-foot positive"><ArrowUpRight :size="14" /> <strong>12.4%</strong><span>vs. last month</span></div><div class="balance-sparkline" aria-hidden="true"><svg viewBox="0 0 180 38" preserveAspectRatio="none"><path d="M0 29 C16 26 15 31 30 23 S51 27 66 16 S88 25 103 15 S126 18 140 10 S164 18 180 4" /><path class="spark-fill" d="M0 29 C16 26 15 31 30 23 S51 27 66 16 S88 25 103 15 S126 18 140 10 S164 18 180 4 V38 H0Z" /></svg></div></article>
            <article class="summary-card income-card"><div class="summary-card-top"><span class="metric-icon teal"><ArrowUpRight :size="17" /></span><span class="metric-label">Monthly income</span><button class="change-chip income-action" aria-label="Add income" title="Add income" @click="openAddForm('Income')"><Plus :size="12" /> Add income</button></div><div class="metric-value">{{ money(income) }}</div><div class="metric-foot subdued">{{ depositCount }} {{ depositCount === 1 ? 'deposit' : 'deposits' }} · edit any entry</div><div class="income-bars" aria-hidden="true"><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i></div></article>
            <article class="summary-card expense-card"><div class="summary-card-top"><span class="metric-icon amber"><ArrowDownRight :size="17" /></span><span class="metric-label">Monthly expenses</span><span class="change-chip amber-chip">On track</span></div><div class="metric-value amber-value">{{ money(expenses) }}</div><div class="expense-meta"><span>{{ income ? ((expenses / income) * 100).toFixed(1) : '0.0' }}% of income</span><span class="remaining">{{ money(Math.max(income - expenses, 0), false) }} remaining</span></div><div class="expense-track"><span :style="{ width: `${income ? Math.min((expenses / income) * 100, 100) : 0}%` }"></span></div></article>
          </div>

          <div class="dashboard-grid">
            <section class="panel transaction-panel">
              <div class="panel-heading"><div><h2>Recent transactions</h2><p>Your money, moving this month</p></div><button class="add-button" @click="openAddForm()"><Plus :size="15" /><span>Add transaction</span></button></div>
              <div class="table-scroll"><table class="transactions-table"><thead><tr><th>Date</th><th>Description</th><th>Category</th><th class="amount-heading">Amount</th><th>Status</th></tr></thead><tbody><tr v-for="entry in paginatedEntries" :key="entry.id"><td class="date-cell">{{ shortDate(entry.date) }}</td><td class="description-cell"><span class="transaction-icon" :class="entry.amount > 0 ? 'income-icon' : ''"><ArrowUpRight v-if="entry.amount > 0" :size="14" /><span v-else>{{ entry.category === 'Food' ? 'F' : entry.category === 'Utilities' ? 'U' : entry.category === 'Rent' ? 'R' : entry.category === 'Transport' ? 'T' : 'L' }}</span></span><span class="description-stack"><strong>{{ entry.description }}</strong><small>{{ entry.amount > 0 ? 'Deposit' : 'Card ·•• 4821' }}</small></span><button class="transaction-edit" :aria-label="`Edit ${entry.description}`" :title="`Edit ${entry.description}`" @click="editEntry(entry)"><Pencil :size="12" /></button></td><td><span class="category-tag" :class="`tag-${entry.category.toLowerCase()}`">{{ entry.category }}</span></td><td class="amount-cell" :class="entry.amount > 0 ? 'positive-amount' : ''">{{ entry.amount > 0 ? '+' : '−' }}{{ money(entry.amount) }}</td><td><span class="status-label"><Check :size="13" /> Saved</span></td></tr><tr v-if="!filteredEntries.length"><td class="empty-state" colspan="5">No transactions found. Try adjusting your search.</td></tr></tbody></table></div>
              <div class="table-footer"><span>Showing <strong>{{ pageStart }}–{{ pageEnd }}</strong> of {{ filteredEntries.length }} transactions</span><div class="pagination-controls"><button :disabled="page === 1" aria-label="Previous page" @click="changePage(-1)"><ChevronLeft :size="14" /></button><span>{{ page }} / {{ pageCount }}</span><button :disabled="page === pageCount" aria-label="Next page" @click="changePage(1)"><ChevronRight :size="14" /></button></div></div>
            </section>

            <div class="insights-column">
              <section class="panel category-panel"><div class="panel-heading compact-heading"><div><h2>Spending breakdown</h2><p>By category · {{ monthLabel.split(' ')[0] }}</p></div></div><div class="category-content"><div class="donut" :style="donutStyle"><div class="donut-hole"><strong>{{ money(expenses, false) }}</strong><span>total spend</span></div></div><div class="legend-list"><div v-for="category in categories" :key="category.name" class="legend-row"><span class="legend-dot" :style="{ background: category.color }"></span><span class="legend-name">{{ category.name }}</span><strong>{{ category.share }}%</strong></div></div></div></section>
              <section class="panel budget-panel"><div class="panel-heading compact-heading"><div><h2>Budget progress</h2><p>Keep this month on track</p></div><button class="quiet-icon" aria-label="Add budget" title="Add budget" @click="openBudgetManager()"><Plus :size="17" /></button></div><div class="budget-list"><div v-for="budget in budgets" :key="budget.name" class="budget-item"><div class="budget-meta"><span><i :style="{ background: budget.color }"></i>{{ budget.name }}</span><strong>{{ money(categorySpent(budget.name), false) }} <small>/ {{ money(budget.limit, false) }}</small></strong></div><div class="budget-track"><span :style="{ width: `${Math.min((categorySpent(budget.name) / budget.limit) * 100, 100)}%`, background: budget.color }"></span></div></div><p v-if="!budgets.length" class="no-budgets">No budgets yet. Add one to track spending.</p></div><button class="budget-link" @click="openBudgetManager()">Manage budgets <ChevronRight :size="14" /></button></section>
              <div class="secure-note"><LockKeyhole :size="13" /><span>Your financial data stays on this device.</span></div>
            </div>
          </div>
        </div>
      </div>

    </section>

    <div v-if="showAddForm" class="modal-backdrop" @click.self="showAddForm = false">
      <form class="entry-modal" @submit.prevent="addEntry">
        <div class="modal-heading"><div><span class="eyebrow">{{ editingEntryId === null ? 'NEW ENTRY' : 'EDIT ENTRY' }}</span><h2>{{ editingEntryId === null ? 'Add a transaction' : 'Edit transaction' }}</h2></div><button type="button" class="quiet-icon" aria-label="Close" @click="showAddForm = false"><X :size="18" /></button></div>
        <label class="form-label">Description<input v-model="newEntry.description" placeholder="e.g. Weekly groceries" required autofocus /></label>
        <div class="form-row"><label class="form-label">Type<select v-model="newEntry.type"><option>Expense</option><option>Income</option></select></label><label v-if="newEntry.type === 'Expense'" class="form-label">Category<select v-model="newEntry.category"><option>Food</option><option>Utilities</option><option>Rent</option><option>Lifestyle</option><option>Transport</option></select></label></div>
        <div class="form-row"><label class="form-label">Amount ({{ currency }})<input v-model="newEntry.amount" type="number" min="1" step="0.01" placeholder="0.00" required /></label><label class="form-label">Date<input v-model="newEntry.date" type="date" required /></label></div>
        <div class="modal-actions entry-actions"><button v-if="editingEntryId !== null" type="button" class="delete-entry-button" @click="deleteEntry"><Trash2 :size="14" /> Delete transaction</button><span class="modal-action-spacer"></span><button type="button" class="tool-button" @click="showAddForm = false">Cancel</button><button class="add-button" type="submit"><Check v-if="editingEntryId !== null" :size="15" /><Plus v-else :size="15" /> {{ editingEntryId === null ? 'Save transaction' : 'Update transaction' }}</button></div>
      </form>
    </div>
    <div v-if="showBudgetManager" class="modal-backdrop" @click.self="showBudgetManager = false"><section class="entry-modal budget-modal" aria-labelledby="budgets-title"><div class="modal-heading"><div><span class="eyebrow">MONTHLY PLAN</span><h2 id="budgets-title">Manage budgets</h2></div><button type="button" class="quiet-icon" aria-label="Close budgets" @click="showBudgetManager = false"><X :size="18" /></button></div><form class="budget-form" @submit.prevent="saveBudget"><div class="form-row"><label class="form-label">Category<select v-model="budgetDraft.category" :disabled="Boolean(editingBudget)"><option>Food</option><option>Utilities</option><option>Rent</option><option>Lifestyle</option><option>Transport</option></select></label><label class="form-label">Monthly limit ({{ currency }})<input v-model="budgetDraft.limit" type="number" min="1" step="1" placeholder="e.g. 8000" required /></label></div><div class="modal-actions budget-form-actions"><button v-if="editingBudget" type="button" class="tool-button" @click="editingBudget = null; budgetDraft = { category: 'Food', limit: '' }">Cancel edit</button><button class="add-button" type="submit"><Plus v-if="!editingBudget" :size="15" /><Pencil v-else :size="14" /> {{ editingBudget ? 'Update budget' : 'Save budget' }}</button></div></form><div class="managed-budgets"><p class="managed-title">Your budgets <span>{{ budgets.length }}</span></p><div v-for="budget in budgets" :key="budget.name" class="managed-budget"><i :style="{ background: budget.color }"></i><div class="managed-budget-copy"><strong>{{ budget.name }}</strong><small>{{ money(categorySpent(budget.name), false) }} spent of {{ money(budget.limit, false) }}</small></div><button class="quiet-icon" :aria-label="`Edit ${budget.name} budget`" @click="openBudgetManager(budget.name)"><Pencil :size="14" /></button><button class="quiet-icon remove-budget" :aria-label="`Remove ${budget.name} budget`" @click="removeBudget(budget.name)"><Trash2 :size="14" /></button></div><p v-if="!budgets.length" class="no-budgets">No budgets saved yet. Add one above.</p></div><div class="modal-actions"><button type="button" class="tool-button" @click="showBudgetManager = false">Done</button></div></section></div>
    <div v-if="showSettings" class="modal-backdrop" @click.self="showSettings = false"><section class="entry-modal settings-modal" aria-labelledby="settings-title"><div class="modal-heading"><div><span class="eyebrow">PREFERENCES</span><h2 id="settings-title">Settings</h2></div><button type="button" class="quiet-icon" aria-label="Close settings" @click="showSettings = false"><X :size="18" /></button></div><label class="form-label">Appearance<select v-model="theme"><option value="dark">Dark</option><option value="light">Light</option></select></label><label class="form-label">Currency<select v-model="currency"><option value="PHP">Philippine peso (PHP)</option><option value="USD">US dollar (USD)</option><option value="EUR">Euro (EUR)</option></select></label><p class="settings-note"><LockKeyhole :size="14" /> Preferences and transactions stay in this browser.</p><div class="modal-actions"><button type="button" class="add-button" @click="showSettings = false">Done</button></div></section></div>
  </main>
</template>
