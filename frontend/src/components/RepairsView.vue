<script setup lang="ts">
import { ref, computed, onMounted } from "vue";
import { api } from "../api";
import type { UserSession, ServiceOrder, ServiceOrderStatus, Customer, Product, CurrencyCode } from "../types";

const props = defineProps<{ session: UserSession }>();
const emit = defineEmits<{ (e: "session-expired"): void }>();

const token = computed(() => props.session.token);

const orders = ref<ServiceOrder[]>([]);
const customers = ref<Customer[]>([]);
const products = ref<Product[]>([]);
const loading = ref(false);
const error = ref("");
const saving = ref(false);

const filterStatus = ref<ServiceOrderStatus | "">("");
const selectedOrder = ref<ServiceOrder | null>(null);

const showNewOrder = ref(false);
const newOrder = ref({
  customerId: 0, productId: undefined as number | undefined,
  title: "", description: "", technician: "",
  laborMin: 0, price: 0, currency: "UAH" as CurrencyCode
});

const showAddPart = ref(false);
const partForm = ref({ productId: 0, quantity: 1, price: 0 });

const showPayment = ref(false);
const paymentAmount = ref(0);

const statusFlow: ServiceOrderStatus[] = ["new", "in_progress", "done", "cancelled"];
const statusLabel: Record<string, string> = {
  new: "Нове", in_progress: "В роботі", done: "Готово", cancelled: "Скасовано"
};
const statusColor: Record<string, string> = {
  new: "#9fe8c4", in_progress: "#fad07a", done: "#7cf2b5", cancelled: "#ff9ca0"
};

async function load() {
  loading.value = true; error.value = "";
  try {
    const params: any = {};
    if (filterStatus.value) params.status = filterStatus.value;
    [orders.value, customers.value, products.value] = await Promise.all([
      api.serviceOrders(token.value, params),
      api.customers(token.value),
      api.products(token.value),
    ]);
  } catch (e: any) {
    if (e.message === "SESSION_EXPIRED") { emit("session-expired"); return; }
    error.value = e.message;
  } finally { loading.value = false; }
}

async function createOrder() {
  saving.value = true; error.value = "";
  try {
    await api.createServiceOrder(token.value, newOrder.value);
    showNewOrder.value = false;
    newOrder.value = { customerId: 0, productId: undefined, title: "", description: "", technician: "", laborMin: 0, price: 0, currency: "UAH" };
    await load();
  } catch (e: any) {
    if (e.message === "SESSION_EXPIRED") { emit("session-expired"); return; }
    error.value = e.message;
  } finally { saving.value = false; }
}

async function updateStatus(order: ServiceOrder, status: ServiceOrderStatus) {
  try {
    const updated = await api.updateServiceOrderStatus(token.value, order.id, status);
    const idx = orders.value.findIndex(o => o.id === order.id);
    if (idx >= 0) orders.value[idx] = updated;
    if (selectedOrder.value?.id === order.id) selectedOrder.value = updated;
  } catch (e: any) {
    if (e.message === "SESSION_EXPIRED") emit("session-expired");
    else error.value = e.message;
  }
}

async function addPart() {
  if (!selectedOrder.value) return;
  saving.value = true; error.value = "";
  try {
    const updated = await api.addServiceOrderPart(token.value, selectedOrder.value.id, partForm.value);
    selectedOrder.value = updated;
    const idx = orders.value.findIndex(o => o.id === updated.id);
    if (idx >= 0) orders.value[idx] = updated;
    showAddPart.value = false;
    partForm.value = { productId: 0, quantity: 1, price: 0 };
  } catch (e: any) {
    if (e.message === "SESSION_EXPIRED") { emit("session-expired"); return; }
    error.value = e.message;
  } finally { saving.value = false; }
}

async function downloadPdf() {
  if (!selectedOrder.value) return;
  try {
    const blob = await api.serviceOrderActPdf(token.value, selectedOrder.value.id);
    const url = URL.createObjectURL(blob);
    const a = document.createElement("a"); a.href = url; a.download = `act-${selectedOrder.value.id}.pdf`; a.click();
    URL.revokeObjectURL(url);
  } catch (e: any) {
    if (e.message === "SESSION_EXPIRED") emit("session-expired");
    else if (e.message?.includes("акт виконаних робіт не знайдено") || e.message?.includes("act not found"))
      error.value = "Акт ще не створено. Натисніть «Акт (PDF)», щоб створити його.";
    else error.value = e.message;
  }
}

async function createAct() {
  if (!selectedOrder.value) return;
  saving.value = true;
  try {
    await api.createServiceOrderActDocument(token.value, selectedOrder.value.id, { note: "", autoPost: true });
    alert("Акт створено і проведено");
  } catch (e: any) {
    if (e.message === "SESSION_EXPIRED") { emit("session-expired"); return; }
    error.value = e.message;
  } finally { saving.value = false; }
}

function customerName(id: number) {
  return customers.value.find(c => c.id === id)?.name ?? `#${id}`;
}
function productName(id?: number) {
  if (!id) return "—";
  return products.value.find(p => p.id === id)?.name ?? `#${id}`;
}

const filteredOrders = computed(() => {
  if (!filterStatus.value) return orders.value;
  return orders.value.filter(o => o.status === filterStatus.value);
});

onMounted(load);
</script>

<template>
  <div class="page-content">
    <div class="page-header" style="margin-bottom:1rem">
      <h2 style="margin:0">Сервіс та ремонти</h2>
      <button class="ghost-button" @click="showNewOrder=true">+ Нове замовлення</button>
    </div>

    <div style="display:grid;grid-template-columns:280px 1fr;gap:1rem;align-items:start">
      <!-- Left: list -->
      <div>
        <div style="margin-bottom:0.7rem">
          <select v-model="filterStatus" style="width:100%" @change="load">
            <option value="">Всі статуси</option>
            <option v-for="s in statusFlow" :key="s" :value="s">{{ statusLabel[s] }}</option>
          </select>
        </div>
        <p v-if="loading" class="subtle">Завантаження...</p>
        <div v-for="o in filteredOrders" :key="o.id"
          class="panel" style="padding:0.7rem;cursor:pointer;margin-bottom:0.5rem"
          :style="selectedOrder?.id === o.id ? 'border-color:rgba(72,187,120,0.6)' : ''"
          @click="selectedOrder=o">
          <div style="display:flex;justify-content:space-between;align-items:center">
            <span style="font-weight:600">#{{ o.id }} {{ o.title }}</span>
            <span class="chip" :style="`background:${statusColor[o.status]}22;color:${statusColor[o.status]};font-size:0.75rem;padding:0.2rem 0.5rem`">
              {{ statusLabel[o.status] }}
            </span>
          </div>
          <div class="subtle" style="font-size:0.82rem;margin-top:0.3rem">
            {{ customerName(o.customerId) }} · {{ new Date(o.createdAt).toLocaleDateString('uk') }}
          </div>
          <div style="margin-top:0.3rem;font-size:0.82rem">
            Разом: <strong>{{ o.total }} {{ o.currency }}</strong>
            · Борг: <span :style="o.debt>0?'color:#ff9ca0':''">{{ o.debt }}</span>
          </div>
        </div>
      </div>

      <!-- Right: detail -->
      <div v-if="selectedOrder">
        <div class="panel" style="padding:1rem">
          <div style="display:flex;justify-content:space-between;align-items:flex-start;flex-wrap:wrap;gap:0.5rem">
            <div>
              <h3 style="margin:0 0 0.3rem">#{{ selectedOrder.id }} — {{ selectedOrder.title }}</h3>
              <div class="subtle" style="font-size:0.88rem">
                Клієнт: {{ customerName(selectedOrder.customerId) }} ·
                Майстер: {{ selectedOrder.technician || '—' }}
              </div>
            </div>
            <div style="display:flex;gap:0.4rem;flex-wrap:wrap">
              <button v-for="s in statusFlow" :key="s"
                :class="['ghost-button', selectedOrder.status===s?'tab-button--active':'']"
                style="padding:0.3rem 0.6rem;font-size:0.8rem"
                @click="updateStatus(selectedOrder!, s)">
                {{ statusLabel[s] }}
              </button>
            </div>
          </div>

          <div style="margin-top:1rem;display:grid;grid-template-columns:1fr 1fr;gap:0.5rem;font-size:0.9rem">
            <div><span class="subtle">Пристрій:</span> {{ productName(selectedOrder.productId) }}</div>
            <div><span class="subtle">Тривалість:</span> {{ selectedOrder.laborMin }} хв</div>
            <div><span class="subtle">Вартість роботи:</span> {{ selectedOrder.price }} {{ selectedOrder.currency }}</div>
            <div><span class="subtle">Запчастини:</span> {{ selectedOrder.partsTotal }} {{ selectedOrder.currency }}</div>
            <div><span class="subtle">Разом:</span> <strong>{{ selectedOrder.total }} {{ selectedOrder.currency }}</strong></div>
            <div><span class="subtle">Оплачено:</span> <span style="color:#6dd4a0">{{ selectedOrder.paid }}</span></div>
            <div><span class="subtle">Борг:</span> <span :style="selectedOrder.debt>0?'color:#ff9ca0;font-weight:700':''">{{ selectedOrder.debt }}</span></div>
          </div>

          <div style="margin-top:1rem">
            <div style="font-size:0.85rem;color:#7ab99a;margin-bottom:0.3rem">Опис несправності:</div>
            <div style="font-size:0.9rem">{{ selectedOrder.description || '—' }}</div>
          </div>

          <!-- Parts -->
          <div style="margin-top:1rem">
            <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:0.5rem">
              <strong style="font-size:0.9rem">Запчастини</strong>
              <button class="ghost-button" style="padding:0.3rem 0.7rem;font-size:0.8rem" @click="showAddPart=true">+ Додати</button>
            </div>
            <table style="font-size:0.85rem">
              <thead><tr><th>Товар</th><th>К-сть</th><th>Ціна</th><th>Сума</th></tr></thead>
              <tbody>
                <tr v-if="!selectedOrder.parts?.length"><td colspan="4" class="subtle">Немає запчастин</td></tr>
                <tr v-for="part in selectedOrder.parts" :key="part.id">
                  <td>{{ productName(part.productId) }}</td>
                  <td>{{ part.quantity }}</td>
                  <td>{{ part.price }}</td>
                  <td>{{ part.total }}</td>
                </tr>
              </tbody>
            </table>
          </div>

          <div style="display:flex;gap:0.5rem;margin-top:1rem;flex-wrap:wrap">
            <button class="ghost-button" @click="createAct"
              :disabled="saving || selectedOrder.status !== 'done'"
              :title="selectedOrder.status !== 'done' ? 'Акт можна створити лише після переведення замовлення у статус «Готово»' : 'Створити акт виконаних робіт'">
              Акт (PDF)
            </button>
            <button class="ghost-button" @click="downloadPdf">Завантажити акт</button>
          </div>
          <p v-if="error" class="error-text">{{ error }}</p>
        </div>
      </div>
      <div v-else class="panel" style="padding:2rem;text-align:center">
        <p class="subtle">Оберіть замовлення зі списку</p>
      </div>
    </div>

    <!-- MODAL: New Order -->
    <div v-if="showNewOrder" class="modal-backdrop" @click.self="showNewOrder=false">
      <div class="panel modal-box">
        <h3>Нове сервісне замовлення</h3>
        <div class="grid">
          <label>Клієнт
            <select v-model.number="newOrder.customerId">
              <option value="0" disabled>Оберіть клієнта</option>
              <option v-for="c in customers" :key="c.id" :value="c.id">{{ c.name }}</option>
            </select>
          </label>
          <label>Заголовок <input v-model="newOrder.title" placeholder="Опис замовлення"></label>
          <label>Опис несправності <textarea v-model="newOrder.description" rows="3"></textarea></label>
          <label>Майстер <input v-model="newOrder.technician"></label>
          <label>Пристрій (товар)
            <select v-model="newOrder.productId">
              <option :value="undefined">— Не вказано —</option>
              <option v-for="p in products" :key="p.id" :value="p.id">{{ p.name }}</option>
            </select>
          </label>
          <div style="display:grid;grid-template-columns:1fr 1fr;gap:0.5rem">
            <label>Вартість роботи <input type="number" v-model.number="newOrder.price"></label>
            <label>Тривалість (хв) <input type="number" v-model.number="newOrder.laborMin"></label>
          </div>
          <label>Валюта
            <select v-model="newOrder.currency"><option value="UAH">UAH (грн)</option><option value="USD">USD ($)</option><option value="EUR">EUR (€)</option></select>
          </label>
        </div>
        <div style="display:flex;gap:0.5rem;margin-top:1rem">
          <button @click="createOrder" :disabled="saving||!newOrder.customerId||!newOrder.title">{{ saving?'..':'Створити' }}</button>
          <button class="ghost-button" @click="showNewOrder=false">Скасувати</button>
        </div>
        <p v-if="error" class="error-text">{{ error }}</p>
      </div>
    </div>

    <!-- MODAL: Add Part -->
    <div v-if="showAddPart" class="modal-backdrop" @click.self="showAddPart=false">
      <div class="panel modal-box">
        <h3>Додати запчастину</h3>
        <div class="grid">
          <label>Товар
            <select v-model.number="partForm.productId">
              <option value="0" disabled>Оберіть товар</option>
              <option v-for="p in products" :key="p.id" :value="p.id">{{ p.name }} ({{ p.sku }})</option>
            </select>
          </label>
          <label>Кількість <input type="number" min="1" v-model.number="partForm.quantity"></label>
          <label>Ціна <input type="number" min="0" v-model.number="partForm.price"></label>
        </div>
        <div style="display:flex;gap:0.5rem;margin-top:1rem">
          <button @click="addPart" :disabled="saving||!partForm.productId">{{ saving?'..':'Додати' }}</button>
          <button class="ghost-button" @click="showAddPart=false">Скасувати</button>
        </div>
        <p v-if="error" class="error-text">{{ error }}</p>
      </div>
    </div>
  </div>
</template>
