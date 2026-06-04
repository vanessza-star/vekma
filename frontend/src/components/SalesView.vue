<script setup lang="ts">
import { ref, computed, onMounted } from "vue";
import { api } from "../api";
import BarcodeScanner from "./BarcodeScanner.vue";
import type { UserSession, Product, Sale, CustomerOrder, Customer, Cashbox, CurrencyCode, SaleItem } from "../types";

const props = defineProps<{ session: UserSession }>();
const emit = defineEmits<{ (e: "session-expired"): void }>();

const token = computed(() => props.session.token);
const can = (p: string) => props.session.permissions?.includes(p) ?? false;

const products = ref<Product[]>([]);
const sales = ref<Sale[]>([]);
const orders = ref<CustomerOrder[]>([]);
const customers = ref<Customer[]>([]);
const cashboxes = ref<Cashbox[]>([]);
const loading = ref(false);
const error = ref("");
const subTab = ref<"pos" | "sales" | "orders" | "customers">("pos");

// POS / cart
const cartItems = ref<Array<{ product: Product; quantity: number; price: number }>>([]);
const posSearch = ref("");
const posCurrency = ref<CurrencyCode>("UAH");
const posOrderId = ref<number | undefined>(undefined);
const saleSaving = ref(false);
const saleSuccess = ref("");

// Order form
const showNewOrder = ref(false);
const orderForm = ref({ customerName: "", currency: "UAH" as CurrencyCode, items: [] as SaleItem[], dueDate: "" });
const orderFormItems = ref<Array<{ productId: number; quantity: number; price: number }>>([]);

function addOrderItem() {
  orderFormItems.value.push({ productId: 0, quantity: 1, price: 0 });
}
function removeOrderItem(idx: number) {
  orderFormItems.value.splice(idx, 1);
}
function onOrderItemProduct(idx: number) {
  const item = orderFormItems.value[idx];
  const p = products.value.find(p => p.id === item.productId);
  if (p) item.price = p.retailPrice;
}

// Customer form
const showNewCustomer = ref(false);
const custForm = ref({ name: "", phone: "", email: "", comment: "" });

// Payment modal
const showPayment = ref(false);
const paymentForm = ref({ entityType: "sale" as "sale" | "order", entityId: 0, cashboxId: 0, amount: 0, currency: "UAH" as CurrencyCode, method: "cash" as any, note: "" });

const saving = ref(false);

async function load() {
  loading.value = true; error.value = "";
  try {
    [products.value, sales.value, orders.value, customers.value, cashboxes.value] = await Promise.all([
      api.products(token.value),
      api.sales(token.value),
      api.orders(token.value),
      api.customers(token.value),
      api.cashboxes(token.value),
    ]);
  } catch (e: any) {
    if (e.message === "SESSION_EXPIRED") { emit("session-expired"); return; }
    error.value = e.message;
  } finally { loading.value = false; }
}

const posProducts = computed(() => {
  if (!posSearch.value) return products.value.filter(p => !p.archived);
  const s = posSearch.value.toLowerCase();
  return products.value.filter(p => !p.archived && (p.name.toLowerCase().includes(s) || p.sku.toLowerCase().includes(s) || (p.barcode||"").includes(s)));
});

function addToCart(p: Product) {
  const existing = cartItems.value.find(c => c.product.id === p.id);
  if (existing) { existing.quantity++; }
  else { cartItems.value.push({ product: p, quantity: 1, price: p.retailPrice }); }
}

function scanToCart(barcode: string) {
  const product = products.value.find(p =>
    !p.archived && (p.barcode === barcode || p.sku === barcode || String(p.id) === barcode)
  );
  if (product) {
    addToCart(product);
    posSearch.value = "";
  } else {
    posSearch.value = barcode;
  }
}

function removeFromCart(idx: number) { cartItems.value.splice(idx, 1); }

const cartTotal = computed(() => cartItems.value.reduce((a, c) => a + c.price * c.quantity, 0));

const fiscalResult = ref<Record<number, string>>({});

// pagination
const SALES_PAGE_SIZE = 30;
const salesPage = ref(1);
const pagedSales = computed(() => {
  const start = (salesPage.value - 1) * SALES_PAGE_SIZE;
  return sales.value.slice(start, start + SALES_PAGE_SIZE);
});
const salesTotalPages = computed(() => Math.max(1, Math.ceil(sales.value.length / SALES_PAGE_SIZE)));
const salesPageNums = computed(() => {
  const pages = []; const t = salesTotalPages.value; const c = salesPage.value;
  for (let i = Math.max(1,c-2); i <= Math.min(t,c+2); i++) pages.push(i);
  return pages;
});

async function sendFiscal(saleId: number) {
  try {
    const receipt = await api.sendReceiptForSale(token.value, saleId);
    fiscalResult.value[saleId] = receipt.status === "sent"
      ? `✓ Фіскальний #${receipt.fiscalNumber}`
      : `⏳ ${receipt.status}`;
  } catch (e: any) {
    if (e.message === "SESSION_EXPIRED") { emit("session-expired"); return; }
    fiscalResult.value[saleId] = `✗ ${e.message}`;
  }
}

async function completeSale() {
  if (!cartItems.value.length) return;
  saleSaving.value = true; error.value = ""; saleSuccess.value = "";
  try {
    const sale = await api.createSale(token.value, {
      items: cartItems.value.map(c => ({ productId: c.product.id, quantity: c.quantity, price: c.price })),
      orderId: posOrderId.value,
      currency: posCurrency.value
    });
    saleSuccess.value = `Продаж #${sale.id} на ${sale.total} ${sale.currency} — проведено!`;
    cartItems.value = [];
    posOrderId.value = undefined;
    await load();
  } catch (e: any) {
    if (e.message === "SESSION_EXPIRED") { emit("session-expired"); return; }
    error.value = e.message;
  } finally { saleSaving.value = false; }
}

async function createOrder() {
  saving.value = true; error.value = "";
  try {
    await api.createOrder(token.value, { ...orderForm.value, reserve: true, items: orderFormItems.value.filter(i => i.productId > 0) });
    showNewOrder.value = false;
    orderForm.value = { customerName: "", currency: "UAH", items: [], dueDate: "" };
    orderFormItems.value = [];
    await load();
  } catch (e: any) {
    if (e.message === "SESSION_EXPIRED") { emit("session-expired"); return; }
    error.value = e.message;
  } finally { saving.value = false; }
}

async function updateOrderStatus(orderId: number, status: any) {
  try {
    await api.updateOrderStatus(token.value, orderId, status);
    await load();
  } catch (e: any) {
    if (e.message === "SESSION_EXPIRED") emit("session-expired");
  }
}

async function createCustomer() {
  saving.value = true; error.value = "";
  try {
    await api.createCustomer(token.value, custForm.value);
    showNewCustomer.value = false;
    custForm.value = { name: "", phone: "", email: "", comment: "" };
    await load();
  } catch (e: any) {
    if (e.message === "SESSION_EXPIRED") { emit("session-expired"); return; }
    error.value = e.message;
  } finally { saving.value = false; }
}

async function doPayment() {
  saving.value = true; error.value = "";
  try {
    const payload: any = {
      cashboxId: paymentForm.value.cashboxId || undefined,
      amount: paymentForm.value.amount,
      currency: paymentForm.value.currency,
      method: paymentForm.value.method,
      note: paymentForm.value.note,
    };
    if (paymentForm.value.entityType === "sale") payload.saleId = paymentForm.value.entityId;
    else payload.orderId = paymentForm.value.entityId;
    await api.createPayment(token.value, payload);
    showPayment.value = false;
    await load();
  } catch (e: any) {
    if (e.message === "SESSION_EXPIRED") { emit("session-expired"); return; }
    error.value = e.message;
  } finally { saving.value = false; }
}

function openPaymentFor(type: "sale" | "order", id: number, total: number, currency: CurrencyCode) {
  paymentForm.value = { entityType: type, entityId: id, cashboxId: cashboxes.value[0]?.id || 0, amount: total, currency, method: "cash", note: "" };
  showPayment.value = true;
}

const statusLabel: Record<string, string> = {
  draft: "Чернетка", confirmed: "Підтверджено", processing: "В обробці",
  paid: "Оплачено", completed: "Завершено", cancelled: "Скасовано"
};

onMounted(load);
</script>

<template>
  <div class="page-content">
    <div class="page-header" style="margin-bottom:1rem">
      <h2 style="margin:0">Продажі</h2>
    </div>

    <div class="tab-row" style="margin-bottom:1rem">
      <button :class="['tab-button', subTab==='pos'&&'tab-button--active']" @click="subTab='pos'">Каса / POS</button>
      <button :class="['tab-button', subTab==='sales'&&'tab-button--active']" @click="subTab='sales'">Продажі</button>
      <button :class="['tab-button', subTab==='orders'&&'tab-button--active']" @click="subTab='orders'">Замовлення</button>
      <button :class="['tab-button', subTab==='customers'&&'tab-button--active']" @click="subTab='customers'">Клієнти</button>
    </div>

    <p v-if="error" class="error-text">{{ error }}</p>
    <p v-if="loading" class="subtle">Завантаження...</p>

    <!-- POS -->
    <div v-if="subTab==='pos'" style="display:grid;grid-template-columns:1fr 320px;gap:1rem">
      <div>
        <BarcodeScanner
          placeholder="Штрихкод або назва товару..."
          :autofocus="true"
          style="margin-bottom:0.8rem"
          @scanned="scanToCart"
        />
        <input v-if="posSearch" v-model="posSearch" placeholder="Уточнити пошук..." style="width:100%;margin-bottom:0.8rem">
        <div style="display:grid;grid-template-columns:repeat(auto-fill,minmax(160px,1fr));gap:0.5rem;max-height:60vh;overflow-y:auto">
          <div v-for="p in posProducts" :key="p.id"
            class="panel" style="padding:0.8rem;cursor:pointer;transition:border-color 0.15s"
            @click="addToCart(p)">
            <div style="font-weight:600;font-size:0.9rem">{{ p.name }}</div>
            <div class="subtle" style="font-size:0.8rem">{{ p.sku }}</div>
            <div style="margin-top:0.4rem;color:#6dd4a0;font-weight:700">{{ p.retailPrice }} {{ p.currency||'UAH' }}</div>
            <div class="subtle" style="font-size:0.78rem">Залишок: {{ p.stock }}</div>
          </div>
        </div>
      </div>
      <div>
        <div class="panel" style="padding:1rem">
          <h3 style="margin-top:0">Кошик</h3>
          <div v-if="!cartItems.length" class="subtle">Додайте товари</div>
          <div v-for="(c, i) in cartItems" :key="i" style="display:flex;align-items:center;gap:0.4rem;margin-bottom:0.5rem">
            <div style="flex:1;font-size:0.88rem">{{ c.product.name }}</div>
            <input type="number" min="1" v-model.number="c.quantity" style="width:52px;padding:0.3rem">
            <input type="number" min="0" v-model.number="c.price" style="width:72px;padding:0.3rem">
            <button class="ghost-button" style="padding:0.3rem 0.6rem" @click="removeFromCart(i)">✕</button>
          </div>
          <hr style="border-color:rgba(100,200,140,0.22);margin:0.8rem 0">
          <div style="display:flex;justify-content:space-between;font-weight:700;margin-bottom:0.8rem">
            <span>Разом:</span>
            <span>{{ cartTotal.toFixed(2) }}</span>
          </div>
          <div style="display:grid;gap:0.4rem;margin-bottom:0.8rem">
            <label style="font-size:0.85rem">Валюта
              <select v-model="posCurrency" style="width:100%">
                <option value="UAH">UAH (грн)</option><option value="USD">USD ($)</option><option value="EUR">EUR (€)</option>
              </select>
            </label>
            <label style="font-size:0.85rem">Замовлення (якщо є)
              <select v-model="posOrderId" style="width:100%">
                <option :value="undefined">— Без замовлення —</option>
                <option v-for="o in orders.filter(o=>o.status!=='completed'&&o.status!=='cancelled')" :key="o.id" :value="o.id">
                  #{{ o.id }} {{ o.customerName }}
                </option>
              </select>
            </label>
          </div>
          <button style="width:100%" :disabled="saleSaving||!cartItems.length" @click="completeSale">
            {{ saleSaving ? 'Проводимо...' : '✓ Продати' }}
          </button>
          <p v-if="saleSuccess" class="ok-text" style="margin-top:0.5rem;font-size:0.88rem">{{ saleSuccess }}</p>
        </div>
      </div>
    </div>

    <!-- SALES LIST -->
    <div v-if="subTab==='sales'">
      <table>
        <thead><tr><th>#</th><th>Дата</th><th>Сума</th><th>Валюта</th><th>Статус</th><th>Дії</th></tr></thead>
        <tbody>
          <tr v-for="s in pagedSales" :key="s.id">
            <td>{{ s.id }}</td>
            <td>{{ new Date(s.createdAt).toLocaleString('uk') }}</td>
            <td>{{ s.total }}</td>
            <td>{{ s.currency }}</td>
            <td>{{ s.status }}</td>
            <td>
              <div style="display:flex;gap:0.4rem;flex-wrap:wrap;align-items:center">
                <button class="ghost-button" style="padding:0.3rem 0.6rem;font-size:0.8rem"
                  @click="openPaymentFor('sale', s.id, s.total, s.currency)">
                  Оплата
                </button>
                <button v-if="session.features?.checkboxEnabled" class="ghost-button" style="padding:0.3rem 0.6rem;font-size:0.8rem"
                  @click="sendFiscal(s.id)" title="Надіслати фіскальний чек до Checkbox">Чек
                </button>
                <span v-if="fiscalResult[s.id]" :style="'font-size:0.78rem;color:' + (fiscalResult[s.id].startsWith('✓') ? '#6dd4a0' : '#e07070')">
                  {{ fiscalResult[s.id] }}
                </span>
              </div>
            </td>
          </tr>
        </tbody>
      </table>
      <div class="pagination" v-if="salesTotalPages > 1">
        <button class="pagination__btn" :disabled="salesPage===1" @click="salesPage=1">«</button>
        <button class="pagination__btn" :disabled="salesPage===1" @click="salesPage--">‹</button>
        <button v-for="n in salesPageNums" :key="n"
          :class="['pagination__btn', n===salesPage && 'pagination__btn--active']"
          @click="salesPage=n">{{ n }}</button>
        <button class="pagination__btn" :disabled="salesPage===salesTotalPages" @click="salesPage++">›</button>
        <button class="pagination__btn" :disabled="salesPage===salesTotalPages" @click="salesPage=salesTotalPages">»</button>
        <span class="subtle" style="font-size:0.82rem;margin-left:0.3rem">
          {{ (salesPage-1)*SALES_PAGE_SIZE+1 }}–{{ Math.min(salesPage*SALES_PAGE_SIZE, sales.length) }} з {{ sales.length }}
        </span>
      </div>
    </div>

    <!-- ORDERS -->
    <div v-if="subTab==='orders'">
      <button class="ghost-button" style="margin-bottom:1rem" @click="showNewOrder=true">+ Замовлення</button>
      <table>
        <thead><tr><th>#</th><th>Клієнт</th><th>Статус</th><th>Сума</th><th>Термін</th><th>Дії</th></tr></thead>
        <tbody>
          <tr v-for="o in orders" :key="o.id">
            <td>{{ o.id }}</td>
            <td>{{ o.customerName }}</td>
            <td><span class="chip chip--required" style="font-size:0.78rem">{{ statusLabel[o.status]||o.status }}</span></td>
            <td>{{ o.total }} {{ o.currency }}</td>
            <td>{{ o.dueDate ? new Date(o.dueDate).toLocaleDateString('uk') : '—' }}</td>
            <td>
              <div style="display:flex;gap:0.3rem">
                <select style="padding:0.25rem;font-size:0.8rem" :value="o.status" @change="updateOrderStatus(o.id, ($event.target as HTMLSelectElement).value)">
                  <option v-for="s in ['draft','confirmed','processing','paid','completed','cancelled']" :key="s" :value="s">{{ statusLabel[s]||s }}</option>
                </select>
                <button class="ghost-button" style="padding:0.3rem 0.6rem;font-size:0.8rem"
                  @click="openPaymentFor('order', o.id, o.total, o.currency)">Оплата</button>
              </div>
            </td>
          </tr>
        </tbody>
      </table>
    </div>

    <!-- CUSTOMERS -->
    <div v-if="subTab==='customers'">
      <button class="ghost-button" style="margin-bottom:1rem" @click="showNewCustomer=true">+ Клієнт</button>
      <table>
        <thead><tr><th>Ім'я</th><th>Телефон</th><th>Email</th><th>Коментар</th></tr></thead>
        <tbody>
          <tr v-for="c in customers" :key="c.id">
            <td>{{ c.name }}</td><td>{{ c.phone }}</td><td>{{ c.email }}</td><td>{{ c.comment }}</td>
          </tr>
        </tbody>
      </table>
    </div>

    <!-- MODAL: New Order -->
    <div v-if="showNewOrder" class="modal-backdrop" @click.self="showNewOrder=false">
      <div class="panel modal-box">
        <h3>Нове замовлення</h3>
        <div class="grid">
          <label>Ім'я клієнта <input v-model="orderForm.customerName"></label>
          <label>Валюта
            <select v-model="orderForm.currency"><option value="UAH">UAH (грн)</option><option value="USD">USD ($)</option><option value="EUR">EUR (€)</option></select>
          </label>
          <label>Термін виконання <input type="date" v-model="orderForm.dueDate"></label>
        </div>

        <!-- Items -->
        <div style="margin-top:1rem">
          <div style="font-size:0.85rem;font-weight:600;margin-bottom:0.5rem;color:#7ab99a">Товари</div>
          <div v-for="(item, idx) in orderFormItems" :key="idx" style="display:grid;grid-template-columns:2fr 80px 100px 32px;gap:0.4rem;margin-bottom:0.4rem;align-items:center">
            <select v-model.number="item.productId" @change="onOrderItemProduct(idx)">
              <option :value="0" disabled>— Оберіть товар —</option>
              <option v-for="p in products.filter(p=>!p.archived)" :key="p.id" :value="p.id">{{ p.name }}</option>
            </select>
            <input type="number" v-model.number="item.quantity" min="1" placeholder="К-сть">
            <input type="number" v-model.number="item.price" min="0" placeholder="Ціна">
            <button class="ghost-button" @click="removeOrderItem(idx)" style="padding:0.3rem 0.5rem">✕</button>
          </div>
          <button class="ghost-button" @click="addOrderItem" style="margin-top:0.3rem;font-size:0.85rem">+ Додати товар</button>
        </div>

        <div style="display:flex;gap:0.5rem;margin-top:1rem">
          <button @click="createOrder" :disabled="saving||!orderForm.customerName||orderFormItems.filter(i=>i.productId>0).length===0">{{ saving?'..':'Створити' }}</button>
          <button class="ghost-button" @click="showNewOrder=false">Скасувати</button>
        </div>
        <p v-if="error" class="error-text">{{ error }}</p>
      </div>
    </div>

    <!-- MODAL: New Customer -->
    <div v-if="showNewCustomer" class="modal-backdrop" @click.self="showNewCustomer=false">
      <div class="panel modal-box">
        <h3>Новий клієнт</h3>
        <div class="grid">
          <label>Ім'я <input v-model="custForm.name"></label>
          <label>Телефон <input v-model="custForm.phone"></label>
          <label>Email <input type="email" v-model="custForm.email"></label>
          <label>Коментар <textarea v-model="custForm.comment" rows="2"></textarea></label>
        </div>
        <div style="display:flex;gap:0.5rem;margin-top:1rem">
          <button @click="createCustomer" :disabled="saving||!custForm.name">{{ saving?'..':'Зберегти' }}</button>
          <button class="ghost-button" @click="showNewCustomer=false">Скасувати</button>
        </div>
        <p v-if="error" class="error-text">{{ error }}</p>
      </div>
    </div>

    <!-- MODAL: Payment -->
    <div v-if="showPayment" class="modal-backdrop" @click.self="showPayment=false">
      <div class="panel modal-box">
        <h3>Оплата</h3>
        <div class="grid">
          <label>Каса
            <select v-model.number="paymentForm.cashboxId">
              <option v-for="c in cashboxes" :key="c.id" :value="c.id">{{ c.name }} ({{ c.currency }})</option>
            </select>
          </label>
          <label>Сума <input type="number" min="0" v-model.number="paymentForm.amount"></label>
          <label>Валюта
            <select v-model="paymentForm.currency"><option value="UAH">UAH (грн)</option><option value="USD">USD ($)</option><option value="EUR">EUR (€)</option></select>
          </label>
          <label>Метод
            <select v-model="paymentForm.method">
              <option value="cash">Готівка</option>
              <option value="card">Картка</option>
              <option value="bank">Банк</option>
            </select>
          </label>
          <label>Примітка <input v-model="paymentForm.note"></label>
        </div>
        <div style="display:flex;gap:0.5rem;margin-top:1rem">
          <button @click="doPayment" :disabled="saving">{{ saving?'..':'Провести' }}</button>
          <button class="ghost-button" @click="showPayment=false">Скасувати</button>
        </div>
        <p v-if="error" class="error-text">{{ error }}</p>
      </div>
    </div>
  </div>
</template>
