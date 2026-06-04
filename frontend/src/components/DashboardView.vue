<script setup lang="ts">
import { computed, onMounted, ref } from "vue";
import { SESSION_EXPIRED, api } from "../api";
import type { Product, ProfitabilityReport, Summary, UserSession } from "../types";
import KpiCard from "./KpiCard.vue";

const props = defineProps<{
  session: UserSession;
}>();

const emit = defineEmits<{
  sessionExpired: [];
  navigate: [tab: string];
}>();

const products = ref<Product[]>([]);
const summary = ref<Summary>({
  productCount: 0,
  lowStock: 0,
  totalStock: 0,
  salesCount: 0,
  revenue: 0
});
const profitability = ref<ProfitabilityReport>({
  items: [],
  totalRevenue: 0,
  totalCost: 0,
  totalProfit: 0,
  marginPct: 0
});
const errorText = ref("");
const saleResultText = ref("");
const saleResultClass = ref("subtle");
const isLoading = ref(false);

const newProduct = ref({
  name: "",
  sku: "",
  category: "electronics",
  supplier: "Основний постачальник",
  retailPrice: 0,
  purchasePrice: 0,
  stock: 0,
  minStock: 1
});

const movement = ref({
  productId: 0,
  type: "incoming",
  quantity: 1,
  note: "Ручне коригування"
});

const sale = ref({
  productId: 0,
  quantity: 1
});

const lowStockProducts = computed(() => products.value.filter((product) => product.stock <= product.minStock));

function handleError(error: unknown, fallback: string) {
  if (error instanceof Error && error.message === SESSION_EXPIRED) {
    emit("sessionExpired");
    return;
  }
  errorText.value = error instanceof Error ? error.message : fallback;
}

async function loadData() {
  try {
    isLoading.value = true;
    errorText.value = "";
    const [loadedProducts, loadedSummary, loadedProfitability] = await Promise.all([
      api.products(props.session.token),
      api.summary(props.session.token),
      api.profitability(props.session.token)
    ]);
    products.value = loadedProducts;
    summary.value = loadedSummary;
    profitability.value = loadedProfitability;
  } catch (error) {
    handleError(error, "Не вдалося завантажити дані");
  } finally {
    isLoading.value = false;
  }
}

async function createProduct() {
  try {
    await api.createProduct(props.session.token, newProduct.value);
    await loadData();
    newProduct.value.name = "";
    newProduct.value.sku = "";
  } catch (error) {
    handleError(error, "Помилка створення товару");
  }
}

async function createMovement() {
  if (!movement.value.productId) {
    errorText.value = "Оберіть товар для руху";
    return;
  }
  try {
    await api.createMovement(props.session.token, movement.value);
    await loadData();
  } catch (error) {
    handleError(error, "Помилка руху товару");
  }
}

async function createSale() {
  const current = products.value.find((product) => product.id === sale.value.productId);
  if (!current) {
    errorText.value = "Оберіть товар для продажу";
    return;
  }
  try {
    errorText.value = "";
    saleResultText.value = "";
    const createdSale = await api.createSale(props.session.token, {
      items: [
        {
          productId: current.id,
          quantity: sale.value.quantity,
          price: current.retailPrice
        }
      ]
    });

    const relatedReceipts = await api.receipts(props.session.token, { saleId: createdSale.id });
    const receipt = relatedReceipts[0];
    if (!receipt) {
      saleResultClass.value = "subtle";
      saleResultText.value = `Продаж #${createdSale.id} створено. Чек ще не сформовано.`;
    } else if (receipt.status === "sent") {
      saleResultClass.value = "ok-text";
      const fiscal = receipt.fiscalNumber ? `, fiscal ${receipt.fiscalNumber}` : "";
      saleResultText.value = `Продаж #${createdSale.id} проведено. Чек sent${fiscal}.`;
    } else if (receipt.status === "failed") {
      saleResultClass.value = "warn-text";
      saleResultText.value = `Продаж #${createdSale.id} проведено. Чек failed: ${receipt.errorMessage || "невідома помилка"}.`;
    } else {
      saleResultClass.value = "subtle";
      saleResultText.value = `Продаж #${createdSale.id} проведено. Чек pending.`;
    }

    await loadData();
  } catch (error) {
    handleError(error, "Помилка проведення продажу");
  }
}

onMounted(loadData);
</script>

<template>
  <main class="layout page-content">
    <section class="kpi-grid">
      <KpiCard title="Товарів" :value="summary.productCount" hint="Активна номенклатура" />
      <KpiCard title="Склад (шт)" :value="summary.totalStock" hint="Загальний залишок" />
      <KpiCard title="Продажі" :value="summary.salesCount" hint="Закриті чеки" />
      <KpiCard title="Виторг" :value="`${summary.revenue.toFixed(2)} грн`" hint="Сума продажів" />
      <KpiCard title="Валовий прибуток" :value="`${profitability.totalProfit.toFixed(2)} грн`" hint="Revenue - собівартість" />
      <KpiCard
        v-if="summary.lowStock > 0"
        title="⚠ Мало на складі"
        :value="summary.lowStock"
        hint="Нижче мінімуму"
        style="border-color:rgba(255,156,160,0.5)"
      />
    </section>

    <!-- Quick actions -->
    <section style="margin-top:1.2rem">
      <div style="font-size:0.8rem;font-weight:600;color:var(--text-muted);text-transform:uppercase;letter-spacing:0.05em;margin-bottom:0.6rem">
        Швидкі дії
      </div>
      <div style="display:flex;gap:0.6rem;flex-wrap:wrap">
        <button class="ghost-button" style="padding:0.7rem 1.1rem;font-size:0.95rem;display:flex;align-items:center;gap:0.4rem"
          @click="emit('navigate','sales')">Відкрити касу
        </button>
        <button class="ghost-button" style="padding:0.7rem 1.1rem;font-size:0.95rem;display:flex;align-items:center;gap:0.4rem"
          @click="emit('navigate','products')">Товари
        </button>
        <button class="ghost-button" style="padding:0.7rem 1.1rem;font-size:0.95rem;display:flex;align-items:center;gap:0.4rem"
          @click="emit('navigate','repairs')">Нове замовлення на ремонт
        </button>
        <button class="ghost-button" style="padding:0.7rem 1.1rem;font-size:0.95rem;display:flex;align-items:center;gap:0.4rem"
          @click="emit('navigate','procurement')">Закупівлі
        </button>
        <button class="ghost-button" style="padding:0.7rem 1.1rem;font-size:0.95rem;display:flex;align-items:center;gap:0.4rem"
          @click="emit('navigate','analytics')">Аналітика
        </button>
        <button class="ghost-button" style="padding:0.7rem 1.1rem;font-size:0.95rem;display:flex;align-items:center;gap:0.4rem"
          @click="emit('navigate','cashbox')">Каса
        </button>
      </div>
    </section>

    <p v-if="errorText" class="error-text">{{ errorText }}</p>
    <p v-if="isLoading" class="subtle">Оновлення даних...</p>

    <section class="panel-grid">
      <article class="panel">
        <h2>Новий товар</h2>
        <form class="grid" @submit.prevent="createProduct">
          <label>Назва <input v-model="newProduct.name" required /></label>
          <label>SKU <input v-model="newProduct.sku" required /></label>
          <label>Категорія <input v-model="newProduct.category" /></label>
          <label>Постачальник <input v-model="newProduct.supplier" /></label>
          <label>Закупка <input v-model.number="newProduct.purchasePrice" type="number" min="0" /></label>
          <label>Роздріб <input v-model.number="newProduct.retailPrice" type="number" min="0" /></label>
          <label>Залишок <input v-model.number="newProduct.stock" type="number" min="0" /></label>
          <label>Мін. залишок <input v-model.number="newProduct.minStock" type="number" min="0" /></label>
          <button type="submit">Додати товар</button>
        </form>
      </article>

      <article class="panel">
        <h2>Рух товару</h2>
        <form class="grid" @submit.prevent="createMovement">
          <label>
            Товар
            <select v-model.number="movement.productId">
              <option :value="0">Оберіть товар</option>
              <option v-for="product in products" :key="product.id" :value="product.id">
                {{ product.name }} ({{ product.stock }})
              </option>
            </select>
          </label>
          <label>
            Тип
            <select v-model="movement.type">
              <option value="incoming">Надходження</option>
              <option value="write_off">Списання</option>
            </select>
          </label>
          <label>Кількість <input v-model.number="movement.quantity" type="number" min="1" /></label>
          <label>Коментар <input v-model="movement.note" /></label>
          <button type="submit">Провести рух</button>
        </form>
      </article>

      <article class="panel">
        <h2>Продаж</h2>
        <form class="grid" @submit.prevent="createSale">
          <label>
            Товар
            <select v-model.number="sale.productId">
              <option :value="0">Оберіть товар</option>
              <option v-for="product in products" :key="product.id" :value="product.id">
                {{ product.name }} ({{ product.retailPrice }} грн)
              </option>
            </select>
          </label>
          <label>Кількість <input v-model.number="sale.quantity" type="number" min="1" /></label>
          <button type="submit">Провести продаж</button>
        </form>
        <p v-if="saleResultText" :class="saleResultClass">{{ saleResultText }}</p>
      </article>
    </section>

    <section class="panel">
      <h2>Прибутковість (маржа)</h2>
      <div class="chip-row">
        <span class="chip chip--ok">Revenue: {{ profitability.totalRevenue.toFixed(2) }} грн</span>
        <span class="chip chip--required">Cost: {{ profitability.totalCost.toFixed(2) }} грн</span>
        <span class="chip" :class="profitability.totalProfit >= 0 ? 'chip--ok' : 'chip--warn'">
          Profit: {{ profitability.totalProfit.toFixed(2) }} грн
        </span>
        <span class="chip">Margin: {{ profitability.marginPct.toFixed(2) }}%</span>
      </div>
      <table>
        <thead>
          <tr>
            <th>Товар</th>
            <th>SKU</th>
            <th>Продано</th>
            <th>Виторг, UAH</th>
            <th>Собівартість, UAH</th>
            <th>Прибуток, UAH</th>
            <th>Margin %</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="item in profitability.items.slice(0, 10)" :key="`profit-${item.productId}`">
            <td>{{ item.productName }}</td>
            <td>{{ item.sku }}</td>
            <td>{{ item.quantitySold }}</td>
            <td>{{ item.revenueUah.toFixed(2) }}</td>
            <td>{{ item.costUah.toFixed(2) }}</td>
            <td>{{ item.profitUah.toFixed(2) }}</td>
            <td>{{ item.marginPct.toFixed(2) }}%</td>
          </tr>
        </tbody>
      </table>
      <p v-if="profitability.items.length === 0" class="subtle">Немає продажів для розрахунку прибутковості.</p>
    </section>

    <section class="panel">
      <h2>Низький залишок</h2>
      <div class="chip-row">
        <span v-if="lowStockProducts.length === 0" class="subtle">Критичних позицій немає</span>
        <span v-for="item in lowStockProducts" :key="item.id" class="chip">
          {{ item.name }}: {{ item.stock }} / min {{ item.minStock }}
        </span>
      </div>
    </section>

    <section class="panel">
      <h2>Товари</h2>
      <table>
        <thead>
          <tr>
            <th>ID</th>
            <th>Назва</th>
            <th>SKU</th>
            <th>Склад</th>
            <th>Ціна</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="product in products" :key="product.id">
            <td>{{ product.id }}</td>
            <td>{{ product.name }}</td>
            <td>{{ product.sku }}</td>
            <td>{{ product.stock }}</td>
            <td>{{ product.retailPrice }} грн</td>
          </tr>
        </tbody>
      </table>
    </section>
  </main>
</template>
