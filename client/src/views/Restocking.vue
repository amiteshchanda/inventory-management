<script setup>
import { ref, computed, onMounted, onBeforeUnmount, watch } from 'vue'
import { api } from '../api'
import { useI18n } from '../composables/useI18n'
import { formatCurrency, formatCurrencyWithDecimals } from '../utils/currency'

const { t, currentCurrency } = useI18n()

const budget = ref(10000)
const recommendation = ref(null)
const loading = ref(true)
const error = ref(null)
const submitting = ref(false)
const submitError = ref(null)
const confirmation = ref(null)

const items = computed(() => recommendation.value?.items ?? [])
const totalCost = computed(() => recommendation.value?.total_cost ?? 0)
const remainingBudget = computed(() => recommendation.value?.remaining_budget ?? budget.value)
const leadTime = computed(() => recommendation.value?.lead_time_days ?? 0)
const canSubmit = computed(() => items.value.length > 0 && !submitting.value && !loading.value)

const money = (v) => formatCurrency(v, currentCurrency.value)
const moneyExact = (v) => formatCurrencyWithDecimals(v, currentCurrency.value, 2)

let requestId = 0
let timer = null

const loadRecommendations = async () => {
  const id = ++requestId
  loading.value = true
  error.value = null
  try {
    const data = await api.getRestockRecommendations(budget.value)
    if (id !== requestId) return
    recommendation.value = data
  } catch (err) {
    if (id !== requestId) return
    error.value = t('restocking.loadFailed') + ': ' + (err.response?.data?.detail || err.message)
    console.error(err)
  } finally {
    if (id === requestId) loading.value = false
  }
}

watch(budget, () => {
  confirmation.value = null
  clearTimeout(timer)
  timer = setTimeout(loadRecommendations, 250)
})

const placeOrder = async () => {
  if (!canSubmit.value) return
  submitting.value = true
  submitError.value = null
  try {
    const order = await api.createRestockOrder(
      items.value.map(i => ({ sku: i.sku, quantity: i.quantity }))
    )
    confirmation.value = { orderNumber: order.order_number, days: order.lead_time_days }
    await loadRecommendations()
  } catch (err) {
    const detail = err.response?.data?.detail
    submitError.value = t('restocking.orderFailed') + ': ' +
      (typeof detail === 'string' ? detail : (detail ? JSON.stringify(detail) : err.message))
    console.error(err)
  } finally {
    submitting.value = false
  }
}

onMounted(loadRecommendations)
onBeforeUnmount(() => clearTimeout(timer))
</script>

<template>
  <div class="restocking">
    <div class="page-header">
      <h2>{{ t('restocking.title') }}</h2>
      <p>{{ t('restocking.description') }}</p>
    </div>

    <div class="card budget-card">
      <div class="budget-row">
        <label for="budget-slider" class="budget-label">{{ t('restocking.budget') }}</label>
        <span class="budget-value">{{ money(budget) }}</span>
      </div>
      <input
        id="budget-slider"
        v-model.number="budget"
        type="range"
        min="0"
        max="50000"
        step="500"
        class="budget-slider"
      />
      <div class="budget-scale">
        <span>{{ money(0) }}</span>
        <span>{{ money(50000) }}</span>
      </div>
    </div>

    <div v-if="confirmation" class="success-banner" role="status">
      {{ t('restocking.orderPlaced', { orderNumber: confirmation.orderNumber, days: confirmation.days }) }}
    </div>
    <div v-if="submitError" class="error" role="alert">{{ submitError }}</div>

    <div v-if="error" class="error">{{ error }}</div>
    <div v-else-if="loading && !recommendation" class="loading">{{ t('common.loading') }}</div>
    <div v-else>
      <div class="stats-grid">
        <div class="stat-card info">
          <div class="stat-label">{{ t('restocking.totalCost') }}</div>
          <div class="stat-value">{{ moneyExact(totalCost) }}</div>
        </div>
        <div class="stat-card success">
          <div class="stat-label">{{ t('restocking.remainingBudget') }}</div>
          <div class="stat-value">{{ moneyExact(remainingBudget) }}</div>
        </div>
        <div class="stat-card warning">
          <div class="stat-label">{{ t('restocking.leadTime') }}</div>
          <div class="stat-value">{{ t('restocking.days', { days: leadTime }) }}</div>
        </div>
      </div>

      <div class="card" :class="{ stale: loading }">
        <div class="card-header table-header">
          <h3 class="card-title">{{ t('restocking.recommendations') }} ({{ items.length }})</h3>
          <button class="place-order" :disabled="!canSubmit" @click="placeOrder">
            {{ submitting ? t('restocking.placingOrder') : t('restocking.placeOrder') }}
          </button>
        </div>

        <div v-if="items.length === 0" class="empty">
          {{ budget === 0 ? t('restocking.zeroBudget') : t('restocking.empty') }}
        </div>
        <div v-else class="table-container">
          <table>
            <thead>
              <tr>
                <th>{{ t('restocking.table.sku') }}</th>
                <th>{{ t('restocking.table.name') }}</th>
                <th>{{ t('restocking.table.trend') }}</th>
                <th class="num">{{ t('restocking.table.shortfall') }}</th>
                <th class="num">{{ t('restocking.table.quantity') }}</th>
                <th class="num">{{ t('restocking.table.unitCost') }}</th>
                <th class="num">{{ t('restocking.table.lineCost') }}</th>
                <th class="num">{{ t('restocking.table.leadTime') }}</th>
                <th>{{ t('restocking.table.funding') }}</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="item in items" :key="item.sku">
                <td><strong>{{ item.sku }}</strong></td>
                <td>{{ item.name }}</td>
                <td>
                  <span :class="['badge', item.trend]">{{ t(`trends.${item.trend}`) }}</span>
                </td>
                <td class="num">{{ item.shortfall.toLocaleString() }}</td>
                <td class="num"><strong>{{ item.quantity.toLocaleString() }}</strong></td>
                <td class="num">{{ moneyExact(item.unit_cost) }}</td>
                <td class="num">{{ moneyExact(item.total_cost) }}</td>
                <td class="num">{{ t('restocking.days', { days: item.lead_time_days }) }}</td>
                <td>
                  <span :class="['badge', item.fully_funded ? 'success' : 'warning']">
                    {{ item.fully_funded ? t('restocking.full') : t('restocking.partial') }}
                  </span>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.budget-card {
  padding: 1.25rem 1.5rem;
  margin-bottom: 1.5rem;
}

.budget-row {
  display: flex;
  justify-content: space-between;
  align-items: baseline;
  margin-bottom: 0.75rem;
}

.budget-label {
  font-weight: 600;
  color: #0f172a;
}

.budget-value {
  font-size: 1.5rem;
  font-weight: 700;
  color: #0f172a;
}

.budget-slider {
  width: 100%;
  accent-color: #3b82f6;
}

.budget-scale {
  display: flex;
  justify-content: space-between;
  font-size: 0.813rem;
  color: #64748b;
}

.table-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.place-order {
  background: #0f172a;
  color: white;
  border: none;
  border-radius: 6px;
  padding: 0.5rem 1.25rem;
  font-weight: 600;
  cursor: pointer;
}

.place-order:hover:not(:disabled) {
  background: #1e293b;
}

.place-order:disabled {
  background: #cbd5e1;
  cursor: not-allowed;
}

.success-banner {
  background: #f0fdf4;
  border: 1px solid #bbf7d0;
  color: #166534;
  border-radius: 8px;
  padding: 0.75rem 1rem;
  margin-bottom: 1rem;
  font-weight: 500;
}

.num {
  text-align: right;
}

.empty {
  padding: 2rem;
  text-align: center;
  color: #64748b;
}

.stale {
  opacity: 0.6;
  transition: opacity 0.15s;
}
</style>
