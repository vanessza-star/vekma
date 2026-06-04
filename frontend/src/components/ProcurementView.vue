<script setup lang="ts">
import { ref, computed, onMounted } from "vue";
import { api } from "../api";
import type { UserSession, Supplier, SupplierOrder, Purchase, PurchaseRecommendationGroup, CurrencyCode, PurchaseItem } from "../types";

const props = defineProps<{ session: UserSession }>();
const emit = defineEmits<{ (e: "session-expired"): void }>();

const token = computed(() => props.session.token);

const suppliers = ref<Supplier[]>([]);
const supplierOrders = ref<SupplierOrder[]>([]);
const purchases = ref<Purchase[]>([]);
const recommendations = ref<PurchaseRecommendationGroup[]>([]);
const loading = ref(false);
const error = ref("");
const saving = ref(false);
const subTab = ref<"orders" | "purchases" | "recommendations" | "suppliers">("recommendations");

// Forms
const showNewSupplier = ref(false);
const suppForm = ref({ name: "", contact: "", phone: "", email: "", comments: "" });

const showNewOrder = ref(false);
const orderForm = ref({ supplierId: 0, currency: "UAH" as CurrencyCode, items: [] as PurchaseItem[] });
const orderLineProduct = ref(0);
const orderLineQty = ref(1);
const orderLinePrice = ref(0);

const showReceive = ref<SupplierOrder | null>(null);
const receiveLines = ref<Array<{ productId: number; quantity: number; price: number }>>([]);
const receiveNote = ref("");

const showNewPurchase = ref(false);
const purchaseForm = ref({ supplierId: 0, supplierOrderId: undefined as number | undefined, currency: "UAH" as CurrencyCode, note: "", items: [] as PurchaseItem[] });

// Bulk recommendation ordering
const selectedGroups = ref<Set<number>>(new Set());

async function load() {
  loading.value = true; error.value = "";
  try {
    [suppliers.value, supplierOrders.value, purchases.value] = await Promise.all([
      api.suppliers(token.value),
      api.supplierOrders(token.value),
      api.purchases(token.value),
    ]);
  } catch (e: any) {
    if (e.message === "SESSION_EXPIRED") { emit("session-expired"); return; }
    error.value = e.message;
  } finally { loading.value = false; }
}

async function loadRecommendations() {
  try {
    recommendations.value = await api.supplierOrderRecommendationsGrouped(token.value);
  } catch (e: any) {
    if (e.message === "SESSION_EXPIRED") emit("session-expired");
  }
}

async function addSupplier() {
  saving.value = true; error.value = "";
  try {
    await api.createSupplier(token.value, suppForm.value);
    showNewSupplier.value = false;
    suppForm.value = { name: "", contact: "", phone: "", email: "", comments: "" };
    await load();
  } catch (e: any) {
    if (e.message === "SESSION_EXPIRED") { emit("session-expired"); return; }
    error.value = e.message;
  } finally { saving.value = false; }
}

function addOrderLine() {
  if (!orderLineProduct.value) return;
  orderForm.value.items.push({ productId: orderLineProduct.value, quantity: orderLineQty.value, price: orderLinePrice.value });
  orderLineProduct.value = 0; orderLineQty.value = 1; orderLinePrice.value = 0;
}

async function createOrder() {
  saving.value = true; error.value = "";
  try {
    await api.createSupplierOrder(token.value, orderForm.value);
    showNewOrder.value = false;
    orderForm.value = { supplierId: 0, currency: "UAH", items: [] };
    await load();
  } catch (e: any) {
    if (e.message === "SESSION_EXPIRED") { emit("session-expired"); return; }
    error.value = e.message;
  } finally { saving.value = false; }
}

async function updateOrderStatus(id: number, status: any) {
  try {
    await api.updateSupplierOrderStatus(token.value, id, status);
    await load();
  } catch (e: any) {
    if (e.message === "SESSION_EXPIRED") emit("session-expired");
    else error.value = e.message;
  }
}

function openReceive(order: SupplierOrder) {
  showReceive.value = order;
  receiveLines.value = order.items.map(i => ({ productId: i.productId, quantity: i.quantity, price: i.price }));
  receiveNote.value = "";
}

async function doReceive() {
  if (!showReceive.value) return;
  saving.value = true; error.value = "";
  try {
    await api.receiveSupplierOrderByLines(token.value, showReceive.value.id, { lines: receiveLines.value, note: receiveNote.value });
    showReceive.value = null;
    await load();
  } catch (e: any) {
    if (e.message === "SESSION_EXPIRED") { emit("session-expired"); return; }
    error.value = e.message;
  } finally { saving.value = false; }
}

async function orderFromGroup(group: PurchaseRecommendationGroup) {
  if (!group.supplierId) { alert("У цієї групи немає постачальника"); return; }
  saving.value = true; error.value = "";
  try {
    await api.createSupplierOrderFromRecommendations(token.value, {
      supplierId: group.supplierId,
      items: group.items.map(i => ({ productId: i.productId, quantity: i.recommendedQty }))
    });
    alert(`Замовлення для ${group.supplierName} створено`);
    await load();
  } catch (e: any) {
    if (e.message === "SESSION_EXPIRED") { emit("session-expired"); return; }
    error.value = e.message;
  } finally { saving.value = false; }
}

async function bulkOrderFromRecommendations() {
  const groups = recommendations.value.filter(g => g.supplierId && selectedGroups.value.has(g.supplierId!));
  if (!groups.length) return;
  saving.value = true; error.value = "";
  try {
    await api.createSupplierOrdersBulkFromRecommendations(token.value, {
      orders: groups.map(g => ({
        supplierId: g.supplierId!,
        items: g.items.map(i => ({ productId: i.productId, quantity: i.recommendedQty }))
      }))
    });
    selectedGroups.value.clear();
    alert("Замовлення створено для всіх обраних постачальників");
    await load();
  } catch (e: any) {
    if (e.message === "SESSION_EXPIRED") { emit("session-expired"); return; }
    error.value = e.message;
  } finally { saving.value = false; }
}

function buildTelegramMsg(group: PurchaseRecommendationGroup): string {
  const lines = [`Замовлення від магазину:\n`];
  for (const item of group.items) {
    lines.push(`• ${item.productName} (${item.sku}) — ${item.recommendedQty} шт.`);
  }
  return lines.join('\n');
}

function supplierName(id: number) {
  return suppliers.value.find(s => s.id === id)?.name ?? `#${id}`;
}

const statusLabel: Record<string, string> = {
  draft: "Чернетка", sent: "Надіслано", partially_received: "Частково отримано", received: "Отримано", cancelled: "Скасовано"
};

onMounted(async () => { await load(); await loadRecommendations(); });
</script>

<template>
  <div class="page-content">
    <div class="page-header" style="margin-bottom:1rem">
      <h2 style="margin:0">Закупівлі та постачальники</h2>
      <div style="display:flex;gap:0.5rem">
        <button class="ghost-button" @click="showNewOrder=true">+ Замовлення постачальнику</button>
        <button class="ghost-button" @click="showNewSupplier=true">+ Постачальник</button>
      </div>
    </div>

    <div class="tab-row" style="margin-bottom:1rem">
      <button :class="['tab-button', subTab==='recommendations'&&'tab-button--active']" @click="subTab='recommendations'">Рекомендації</button>
      <button :class="['tab-button', subTab==='orders'&&'tab-button--active']" @click="subTab='orders'">Замовлення</button>
      <button :class="['tab-button', subTab==='purchases'&&'tab-button--active']" @click="subTab='purchases'">Надходження</button>
      <button :class="['tab-button', subTab==='suppliers'&&'tab-button--active']" @click="subTab='suppliers'">Постачальники</button>
    </div>

    <p v-if="error" class="error-text">{{ error }}</p>
    <p v-if="loading" class="subtle">Завантаження...</p>

    <!-- RECOMMENDATIONS -->
    <div v-if="subTab==='recommendations'">
      <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:0.8rem">
        <span class="subtle" style="font-size:0.9rem">Рекомендації по дефіциту (мін. залишок + продажі за 30 днів)</span>
        <button v-if="selectedGroups.size" class="ghost-button" @click="bulkOrderFromRecommendations" :disabled="saving">
          Замовити обраних ({{ selectedGroups.size }})
        </button>
      </div>
      <div v-if="!recommendations.length" class="subtle">Дефіциту не виявлено</div>
      <div v-for="group in recommendations" :key="group.supplierName" class="panel" style="padding:1rem;margin-bottom:0.8rem">
        <div style="display:flex;align-items:center;gap:0.8rem;margin-bottom:0.7rem">
          <input v-if="group.supplierId" type="checkbox"
            :checked="selectedGroups.has(group.supplierId!)"
            @change="group.supplierId && (selectedGroups.has(group.supplierId!) ? selectedGroups.delete(group.supplierId!) : selectedGroups.add(group.supplierId!))">
          <strong>{{ group.supplierName }}</strong>
          <span class="subtle" style="font-size:0.85rem">{{ group.productsCount }} позицій · {{ group.totalRecommended }} шт</span>
          <button class="ghost-button" style="margin-left:auto;padding:0.3rem 0.8rem;font-size:0.85rem"
            @click="orderFromGroup(group)" :disabled="saving||!group.supplierId">
            Замовити
          </button>
          <a v-if="group.supplierPhone"
            :href="`https://t.me/${group.supplierPhone.replace(/[^0-9]/,'')}?text=${encodeURIComponent(buildTelegramMsg(group))}`"
            target="_blank" rel="noopener"
            class="ghost-button" style="padding:0.3rem 0.8rem;font-size:0.85rem;text-decoration:none">Telegram
          </a>
        </div>
        <table style="font-size:0.85rem">
          <thead><tr><th>Товар</th><th>Залишок</th><th>Мін</th><th>Продано 30д</th><th>Рекомендовано</th></tr></thead>
          <tbody>
            <tr v-for="item in group.items" :key="item.productId">
              <td>{{ item.productName }} <span class="subtle">({{ item.sku }})</span></td>
              <td :style="item.currentStock<=item.minStock?'color:#ff9ca0;font-weight:700':''">{{ item.currentStock }}</td>
              <td>{{ item.minStock }}</td>
              <td>{{ item.soldLast30Days }}</td>
              <td style="font-weight:700;color:#9fe8c4">{{ item.recommendedQty }}</td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>

    <!-- SUPPLIER ORDERS -->
    <div v-if="subTab==='orders'">
      <table>
        <thead><tr><th>#</th><th>Постачальник</th><th>Статус</th><th>Сума</th><th>Дата</th><th>Дії</th></tr></thead>
        <tbody>
          <tr v-for="o in supplierOrders" :key="o.id">
            <td>{{ o.id }}</td>
            <td>{{ supplierName(o.supplierId) }}</td>
            <td><span class="chip chip--required" style="font-size:0.78rem">{{ statusLabel[o.status]||o.status }}</span></td>
            <td>{{ o.total }} {{ o.currency }}</td>
            <td>{{ new Date(o.createdAt).toLocaleDateString('uk') }}</td>
            <td>
              <div style="display:flex;gap:0.3rem;flex-wrap:wrap">
                <button class="ghost-button" style="padding:0.3rem 0.6rem;font-size:0.8rem"
                  @click="openReceive(o)"
                  :disabled="o.status==='received'||o.status==='cancelled'">
                  Прийняти
                </button>
                <select style="padding:0.25rem;font-size:0.8rem" :value="o.status"
                  @change="updateOrderStatus(o.id, ($event.target as HTMLSelectElement).value)">
                  <option v-for="s in ['draft','sent','partially_received','received','cancelled']" :key="s" :value="s">
                    {{ statusLabel[s]||s }}
                  </option>
                </select>
              </div>
            </td>
          </tr>
          <tr v-if="!supplierOrders.length"><td colspan="6" class="subtle">Немає замовлень</td></tr>
        </tbody>
      </table>
    </div>

    <!-- PURCHASES -->
    <div v-if="subTab==='purchases'">
      <table>
        <thead><tr><th>#</th><th>Постачальник</th><th>Сума</th><th>Валюта</th><th>Позицій</th><th>Дата</th><th>Примітка</th></tr></thead>
        <tbody>
          <tr v-for="p in purchases" :key="p.id">
            <td>{{ p.id }}</td>
            <td>{{ supplierName(p.supplierId) }}</td>
            <td style="font-weight:600">{{ p.total }}</td>
            <td>{{ p.currency }}</td>
            <td>{{ p.items?.length ?? 0 }}</td>
            <td>{{ new Date(p.createdAt).toLocaleDateString('uk') }}</td>
            <td class="subtle">{{ p.note }}</td>
          </tr>
          <tr v-if="!purchases.length"><td colspan="7" class="subtle">Немає надходжень</td></tr>
        </tbody>
      </table>
    </div>

    <!-- SUPPLIERS -->
    <div v-if="subTab==='suppliers'">
      <table>
        <thead><tr><th>Назва</th><th>Контакт</th><th>Телефон</th><th>Email</th></tr></thead>
        <tbody>
          <tr v-for="s in suppliers" :key="s.id">
            <td>{{ s.name }}</td><td>{{ s.contact }}</td><td>{{ s.phone }}</td><td>{{ s.email }}</td>
          </tr>
          <tr v-if="!suppliers.length"><td colspan="4" class="subtle">Немає постачальників</td></tr>
        </tbody>
      </table>
    </div>

    <!-- SUPPLIER B2B PORTAL -->
    <!-- MODAL: New Supplier -->
    <div v-if="showNewSupplier" class="modal-backdrop" @click.self="showNewSupplier=false">
      <div class="panel modal-box">
        <h3>Новий постачальник</h3>
        <div class="grid">
          <label>Назва <input v-model="suppForm.name"></label>
          <label>Контактна особа <input v-model="suppForm.contact"></label>
          <label>Телефон <input v-model="suppForm.phone"></label>
          <label>Email <input type="email" v-model="suppForm.email"></label>
          <label>Коментарі <textarea v-model="suppForm.comments" rows="2"></textarea></label>
        </div>
        <div style="display:flex;gap:0.5rem;margin-top:1rem">
          <button @click="addSupplier" :disabled="saving||!suppForm.name">{{ saving?'..':'Зберегти' }}</button>
          <button class="ghost-button" @click="showNewSupplier=false">Скасувати</button>
        </div>
        <p v-if="error" class="error-text">{{ error }}</p>
      </div>
    </div>

    <!-- MODAL: New Supplier Order -->
    <div v-if="showNewOrder" class="modal-backdrop" @click.self="showNewOrder=false">
      <div class="panel modal-box" style="max-width:560px">
        <h3>Нове замовлення постачальнику</h3>
        <div class="grid">
          <label>Постачальник
            <select v-model.number="orderForm.supplierId">
              <option value="0" disabled>Оберіть постачальника</option>
              <option v-for="s in suppliers" :key="s.id" :value="s.id">{{ s.name }}</option>
            </select>
          </label>
          <label>Валюта
            <select v-model="orderForm.currency"><option value="UAH">UAH (грн)</option><option value="USD">USD ($)</option><option value="EUR">EUR (€)</option></select>
          </label>
        </div>
        <div style="margin-top:0.8rem">
          <strong style="font-size:0.9rem">Позиції:</strong>
          <table v-if="orderForm.items.length" style="font-size:0.85rem;margin-top:0.4rem">
            <thead><tr><th>ID товару</th><th>К-сть</th><th>Ціна</th><th></th></tr></thead>
            <tbody>
              <tr v-for="(item, i) in orderForm.items" :key="i">
                <td>{{ item.productId }}</td><td>{{ item.quantity }}</td><td>{{ item.price }}</td>
                <td><button class="ghost-button" style="padding:0.2rem 0.5rem" @click="orderForm.items.splice(i,1)">✕</button></td>
              </tr>
            </tbody>
          </table>
          <div style="display:flex;gap:0.4rem;margin-top:0.6rem;flex-wrap:wrap">
            <input type="number" v-model.number="orderLineProduct" placeholder="ID товару" style="width:90px">
            <input type="number" v-model.number="orderLineQty" placeholder="К-сть" style="width:70px">
            <input type="number" v-model.number="orderLinePrice" placeholder="Ціна" style="width:80px">
            <button class="ghost-button" @click="addOrderLine">+ Рядок</button>
          </div>
        </div>
        <div style="display:flex;gap:0.5rem;margin-top:1rem">
          <button @click="createOrder" :disabled="saving||!orderForm.supplierId||!orderForm.items.length">{{ saving?'..':'Створити' }}</button>
          <button class="ghost-button" @click="showNewOrder=false">Скасувати</button>
        </div>
        <p v-if="error" class="error-text">{{ error }}</p>
      </div>
    </div>

    <!-- MODAL: Receive Order -->
    <div v-if="showReceive" class="modal-backdrop" @click.self="showReceive=null">
      <div class="panel modal-box" style="max-width:560px">
        <h3>Прийняти замовлення #{{ showReceive.id }}</h3>
        <table style="font-size:0.85rem;margin-bottom:0.8rem">
          <thead><tr><th>ID товару</th><th>Замовлено</th><th>Приймаємо</th><th>Ціна</th></tr></thead>
          <tbody>
            <tr v-for="(line, i) in receiveLines" :key="i">
              <td>{{ line.productId }}</td>
              <td>{{ showReceive.items[i]?.quantity }}</td>
              <td><input type="number" min="0" v-model.number="line.quantity" style="width:70px;padding:0.25rem"></td>
              <td><input type="number" min="0" v-model.number="line.price" style="width:80px;padding:0.25rem"></td>
            </tr>
          </tbody>
        </table>
        <label>Примітка <input v-model="receiveNote" placeholder="Примітка"></label>
        <div style="display:flex;gap:0.5rem;margin-top:1rem">
          <button @click="doReceive" :disabled="saving">{{ saving?'..':'Провести надходження' }}</button>
          <button class="ghost-button" @click="showReceive=null">Скасувати</button>
        </div>
        <p v-if="error" class="error-text">{{ error }}</p>
      </div>
    </div>
  </div>
</template>
