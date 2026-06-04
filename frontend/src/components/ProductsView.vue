<script setup lang="ts">
import { ref, computed, onMounted, onBeforeUnmount } from "vue";
import { api } from "../api";
import BarcodeScanner from "./BarcodeScanner.vue";
import type { UserSession, Product, Warehouse, WarehouseStock, StockMovement } from "../types";

const props = defineProps<{ session: UserSession }>();
const emit = defineEmits<{ (e: "session-expired"): void }>();

const token = computed(() => props.session.token);
const can = (p: string) => props.session.permissions?.includes(p) ?? false;

// Barcode camera in product form
const barcodeScanning = ref(false);
const barcodeScanError = ref("");
const barcodeVideoRef = ref<HTMLVideoElement | null>(null);
let barcodeCameraReader: any = null;

async function startBarcodeCamera() {
  barcodeScanError.value = "";
  barcodeScanning.value = true;
  await new Promise(r => setTimeout(r, 80));
  try {
    const { BrowserMultiFormatReader } = await import("@zxing/library");
    barcodeCameraReader = new BrowserMultiFormatReader();
    const devices = await barcodeCameraReader.listVideoInputDevices();
    const deviceId = devices.find((d: any) =>
      d.label.toLowerCase().includes("back") ||
      d.label.toLowerCase().includes("rear") ||
      d.label.toLowerCase().includes("environment")
    )?.deviceId ?? devices[0]?.deviceId;
    if (!deviceId) {
      barcodeScanError.value = "Камеру не знайдено. Скористайтесь USB-сканером або введіть вручну.";
      stopBarcodeCamera(); return;
    }
    await barcodeCameraReader.decodeFromVideoDevice(deviceId, barcodeVideoRef.value!, (result: any) => {
      if (result) {
        newProduct.value.barcode = result.getText();
        stopBarcodeCamera();
      }
    });
  } catch (e: any) {
    barcodeScanError.value = e?.message ?? "Помилка камери";
    stopBarcodeCamera();
  }
}

function stopBarcodeCamera() {
  barcodeCameraReader?.reset();
  barcodeCameraReader = null;
  barcodeScanning.value = false;
}

onBeforeUnmount(() => { stopBarcodeCamera(); });

const products = ref<Product[]>([]);
const warehouses = ref<Warehouse[]>([]);
const warehouseStocks = ref<WarehouseStock[]>([]);
const movements = ref<StockMovement[]>([]);
const loading = ref(false);
const error = ref("");
const subTab = ref<"list" | "movement" | "transfer" | "warehouses">("list");

// filters
const search = ref("");
const filterCategory = ref("");
const filterArchived = ref(false);
const viewMode = ref<"table" | "grid">("table");

// pagination
const PAGE_SIZE = 40;
const currentPage = ref(1);

// forms
const showAddProduct = ref(false);
const showEditProduct = ref<Product | null>(null);
const showMovement = ref(false);
const showTransfer = ref(false);
const showAddWarehouse = ref(false);

const newProduct = ref<Partial<Product> & { initialWarehouseId?: number }>({ currency: "UAH", stock: 0, minStock: 1, initialWarehouseId: 0 });
const movForm = ref({ productId: 0, warehouseId: 0, type: "receipt", quantity: 1, note: "" });
const transferForm = ref({ fromWarehouseId: 0, toWarehouseId: 0, productId: 0, quantity: 1, note: "" });
const newWarehouse = ref({ name: "", isVirtual: false, locationType: "warehouse" });

// Warehouse/shop detail view
const selectedWarehouseId = ref<number | null>(null);
const editingStock = ref<{ productId: number; qty: number } | null>(null);

const saving = ref(false);

async function load() {
  loading.value = true;
  error.value = "";
  try {
    [products.value, warehouses.value, warehouseStocks.value] = await Promise.all([
      api.products(token.value),
      api.warehouses(token.value),
      api.warehouseStocks(token.value),
    ]);
    currentPage.value = 1;
  } catch (e: any) {
    if (e.message === "SESSION_EXPIRED") { emit("session-expired"); return; }
    error.value = e.message;
  } finally {
    loading.value = false;
  }
}

async function loadMovements() {
  try {
    movements.value = await api.stockMovements(token.value);
  } catch (e: any) {
    if (e.message === "SESSION_EXPIRED") emit("session-expired");
  }
}

const categories = computed(() => [...new Set(products.value.map(p => p.category).filter(Boolean))]);

const filteredProducts = computed(() => {
  currentPage.value = 1;
  return products.value.filter(p => {
    if (!filterArchived.value && p.archived) return false;
    if (filterCategory.value && p.category !== filterCategory.value) return false;
    if (search.value) {
      const s = search.value.toLowerCase();
      return p.name.toLowerCase().includes(s) || p.sku.toLowerCase().includes(s) || (p.barcode || "").includes(s);
    }
    return true;
  });
});

const totalPages = computed(() => Math.max(1, Math.ceil(filteredProducts.value.length / PAGE_SIZE)));
const pagedProducts = computed(() => {
  const start = (currentPage.value - 1) * PAGE_SIZE;
  return filteredProducts.value.slice(start, start + PAGE_SIZE);
});
const pageNumbers = computed(() => {
  const pages = [];
  const total = totalPages.value;
  const cur = currentPage.value;
  for (let i = Math.max(1, cur - 2); i <= Math.min(total, cur + 2); i++) pages.push(i);
  return pages;
});

function stockForProduct(productId: number) {
  return warehouseStocks.value.filter(s => s.productId === productId).reduce((a, s) => a + s.quantity, 0);
}

function stockByWarehouse(productId: number) {
  return warehouses.value.map(w => {
    const s = warehouseStocks.value.find(s => s.productId === productId && s.warehouseId === w.id);
    return { warehouse: w.name, qty: s?.quantity ?? 0 };
  }).filter(x => x.qty > 0);
}

async function saveProduct() {
  saving.value = true; error.value = "";
  try {
    if (showEditProduct.value) {
      await api.updateProduct(token.value, showEditProduct.value.id, newProduct.value);
    } else {
      await api.createProduct(token.value, newProduct.value);
    }
    showAddProduct.value = false;
    showEditProduct.value = null;
    newProduct.value = { currency: "UAH", stock: 0, minStock: 1, initialWarehouseId: 0 };
    await load();
  } catch (e: any) {
    if (e.message === "SESSION_EXPIRED") { emit("session-expired"); return; }
    error.value = e.message;
  } finally { saving.value = false; }
}

function startEdit(p: Product) {
  showEditProduct.value = p;
  newProduct.value = { ...p };
  showAddProduct.value = true;
}

async function toggleArchive(p: Product) {
  try {
    await api.archiveProduct(token.value, p.id, !p.archived);
    await load();
  } catch (e: any) {
    if (e.message === "SESSION_EXPIRED") emit("session-expired");
  }
}

async function genBarcode(p: Product) {
  try {
    await api.generateProductBarcode(token.value, p.id);
    await load();
  } catch (e: any) {
    if (e.message === "SESSION_EXPIRED") emit("session-expired");
  }
}

async function doMovement() {
  saving.value = true; error.value = "";
  try {
    await api.createMovement(token.value, movForm.value);
    showMovement.value = false;
    movForm.value = { productId: 0, warehouseId: 0, type: "receipt", quantity: 1, note: "" };
    await load();
  } catch (e: any) {
    if (e.message === "SESSION_EXPIRED") { emit("session-expired"); return; }
    error.value = e.message;
  } finally { saving.value = false; }
}

async function doTransfer() {
  saving.value = true; error.value = "";
  try {
    await api.createTransfer(token.value, {
      fromWarehouseId: transferForm.value.fromWarehouseId,
      toWarehouseId: transferForm.value.toWarehouseId,
      items: [{ productId: transferForm.value.productId, quantity: transferForm.value.quantity }],
      note: transferForm.value.note
    });
    showTransfer.value = false;
    await load();
  } catch (e: any) {
    if (e.message === "SESSION_EXPIRED") { emit("session-expired"); return; }
    error.value = e.message;
  } finally { saving.value = false; }
}

async function addWarehouse() {
  saving.value = true; error.value = "";
  try {
    await api.createWarehouse(token.value, newWarehouse.value);
    newWarehouse.value = { name: "", isVirtual: false, locationType: "warehouse" };
    showAddWarehouse.value = false;
    await load();
  } catch (e: any) {
    if (e.message === "SESSION_EXPIRED") { emit("session-expired"); return; }
    error.value = e.message;
  } finally { saving.value = false; }
}

async function handleImportXlsx(e: Event) {
  const file = (e.target as HTMLInputElement).files?.[0];
  if (!file) return;
  try {
    const result = await api.importProductsXlsx(token.value, { file, updateExisting: true });
    alert(`Імпортовано: ${result.imported}, оновлено: ${result.updated}, пропущено: ${result.skipped}`);
    await load();
  } catch (e: any) {
    if (e.message === "SESSION_EXPIRED") { emit("session-expired"); return; }
    error.value = e.message;
  }
}

const showQrProduct = ref<Product | null>(null);
const movPage = ref(1);
const selectedForLabel = ref<number[]>([]);

function toggleLabelSelect(id: number) {
  const idx = selectedForLabel.value.indexOf(id);
  if (idx >= 0) selectedForLabel.value.splice(idx, 1);
  else selectedForLabel.value.push(id);
}

async function printLabels(format: "small" | "large" = "small", overrideIds?: number[]) {
  const ids = overrideIds ?? (selectedForLabel.value.length > 0
    ? [...selectedForLabel.value]
    : filteredProducts.value.map(p => p.id));
  if (!ids.length) return;
  try {
    const blob = await api.labelsPdf(token.value, ids, format);
    const url = URL.createObjectURL(blob);
    window.open(url, "_blank");
    URL.revokeObjectURL(url);
  } catch (e: any) {
    if (e.message === "SESSION_EXPIRED") { emit("session-expired"); return; }
    error.value = e.message;
  }
}

const showBulkPrice = ref(false);
const bulkPriceForm = ref<{ markupPct: number; markupFixed: number; roundMode: "none"|"nearest"|"up"|"down"; roundTo: number; applyToCategory: string }>({
  markupPct: 0, markupFixed: 0, roundMode: "none", roundTo: 1, applyToCategory: ""
});

async function doBulkPrice() {
  saving.value = true; error.value = "";
  try {
    const payload: any = {
      roundMode: bulkPriceForm.value.roundMode,
      roundTo: bulkPriceForm.value.roundTo,
    };
    if (bulkPriceForm.value.markupPct) payload.markupPercent = bulkPriceForm.value.markupPct;
    if (bulkPriceForm.value.markupFixed) payload.markupFixed = bulkPriceForm.value.markupFixed;
    if (bulkPriceForm.value.applyToCategory) payload.category = bulkPriceForm.value.applyToCategory;
    const result = await api.bulkUpdateProductPrices(token.value, payload);
    showBulkPrice.value = false;
    alert(`Оновлено ${result.updatedCount} товарів`);
    await load();
  } catch (e: any) {
    if (e.message === "SESSION_EXPIRED") { emit("session-expired"); return; }
    error.value = e.message;
  } finally { saving.value = false; }
}

async function exportXlsx() {
  try {
    const blob = await api.exportProductsXlsx(token.value, filterArchived.value);
    const url = URL.createObjectURL(blob);
    const a = document.createElement("a"); a.href = url; a.download = "products.xlsx"; a.click();
    URL.revokeObjectURL(url);
  } catch (e: any) {
    if (e.message === "SESSION_EXPIRED") emit("session-expired");
  }
}

// Warehouse/shop detail helpers
const selectedWarehouse = computed(() =>
  warehouses.value.find(w => w.id === selectedWarehouseId.value) ?? null
);

const warehouseProducts = computed(() => {
  if (!selectedWarehouseId.value) return [];
  return products.value.filter(p => {
    const stock = warehouseStocks.value.find(s => s.productId === p.id && s.warehouseId === selectedWarehouseId.value);
    return stock && stock.quantity > 0;
  }).map(p => {
    const stock = warehouseStocks.value.find(s => s.productId === p.id && s.warehouseId === selectedWarehouseId.value);
    return { ...p, warehouseQty: stock?.quantity ?? 0 };
  });
});

const warehouseProductSearch = ref("");
const filteredWarehouseProducts = computed(() => {
  const s = warehouseProductSearch.value.toLowerCase();
  if (!s) return warehouseProducts.value;
  return warehouseProducts.value.filter(p =>
    p.name.toLowerCase().includes(s) || p.sku.toLowerCase().includes(s)
  );
});

const editingWarehouseProduct = ref<(typeof warehouseProducts.value[0]) | null>(null);
const editWarehouseProductForm = ref<Partial<typeof products.value[0]>>({});

function startEditWarehouseProduct(p: typeof warehouseProducts.value[0]) {
  editingWarehouseProduct.value = p;
  editWarehouseProductForm.value = { ...p };
}

async function saveWarehouseProduct() {
  if (!editingWarehouseProduct.value) return;
  saving.value = true; error.value = "";
  try {
    await api.updateProduct(token.value, editingWarehouseProduct.value.id, editWarehouseProductForm.value);
    editingWarehouseProduct.value = null;
    await load();
  } catch (e: any) {
    if (e.message === "SESSION_EXPIRED") { emit("session-expired"); return; }
    error.value = e.message;
  } finally { saving.value = false; }
}

onMounted(() => { load(); loadMovements(); });
</script>

<template>
  <div class="page-content">
    <div class="page-header" style="margin-bottom:1rem">
      <h2 style="margin:0">Товари та склад</h2>
      <div style="display:flex;gap:0.5rem">
        <button v-if="can('products:write')" class="ghost-button" @click="showAddProduct=true;showEditProduct=null;newProduct={currency:'UAH',stock:0,minStock:1}">+ Товар</button>
        <button class="ghost-button" @click="showMovement=true">Рух товару</button>
        <button class="ghost-button" @click="showTransfer=true">Переміщення</button>
        <button class="ghost-button" @click="exportXlsx">XLSX</button>
        <label class="ghost-button" style="cursor:pointer;padding:0.62rem 0.75rem">Імпорт
          <input type="file" accept=".xlsx,.csv" style="display:none" @change="handleImportXlsx">
        </label>
        <button v-if="can('products:write')" class="ghost-button" @click="showBulkPrice=true"> Ціни масово</button>
        <button class="ghost-button" @click="printLabels('small')" title="Друк цінників (малий формат)"> Цінники малі</button>
        <button class="ghost-button" @click="printLabels('large')" title="Друк цінників (великий формат)"> Цінники великі</button>
      </div>
    </div>
    <div v-if="selectedForLabel.length > 0" style="margin-bottom:0.5rem;font-size:0.85rem;color:#9fe8c4">
      Обрано {{ selectedForLabel.length }} товарів для цінників
      <button class="ghost-button" style="padding:0.2rem 0.5rem;font-size:0.8rem;margin-left:0.5rem" @click="selectedForLabel = []">✕ Зняти</button>
    </div>

    <div class="tab-row" style="margin-bottom:1rem">
      <button :class="['tab-button', subTab==='list'&&'tab-button--active']" @click="subTab='list'">Список</button>
      <button :class="['tab-button', subTab==='movement'&&'tab-button--active']" @click="subTab='movement';loadMovements()">Рухи</button>
      <button :class="['tab-button', subTab==='warehouses'&&'tab-button--active']" @click="subTab='warehouses'">Склади та Магазини</button>
    </div>

    <p v-if="error" class="error-text">{{ error }}</p>
    <p v-if="loading" class="subtle">Завантаження...</p>

    <!-- PRODUCT LIST -->
    <div v-if="subTab==='list'">
      <div style="display:flex;gap:0.5rem;margin-bottom:1rem;flex-wrap:wrap">
        <div style="flex:1;min-width:180px">
          <BarcodeScanner
            placeholder="Пошук (назва, SKU, штрихкод)..."
            @scanned="search = $event"
          />
        </div>
        <select v-model="filterCategory" style="min-width:130px">
          <option value="">Всі категорії</option>
          <option v-for="c in categories" :key="c" :value="c">{{ c }}</option>
        </select>
        <label style="display:flex;align-items:center;gap:0.4rem;font-size:0.9rem">
          <input type="checkbox" v-model="filterArchived"> Архів
        </label>
        <button class="ghost-button" style="padding:0.5rem 0.75rem"
          @click="viewMode = viewMode==='table' ? 'grid' : 'table'"
          :title="viewMode==='table' ? 'Вигляд сіткою' : 'Вигляд таблицею'">
          {{ viewMode === 'table' ? '⊞' : '☰' }}
        </button>
      </div>
      <!-- GRID VIEW (tablet / toggle) -->
      <div v-if="viewMode==='grid'" class="products-grid" style="display:grid;grid-template-columns:repeat(auto-fill,minmax(160px,1fr));gap:0.75rem">
        <div v-for="p in pagedProducts" :key="p.id"
          class="panel" style="padding:0.9rem;margin-top:0;cursor:pointer;position:relative"
          :style="p.archived ? 'opacity:0.5' : ''"
          @click="startEdit(p)">
          <div style="position:absolute;top:0.5rem;right:0.5rem">
            <input type="checkbox" :checked="selectedForLabel.includes(p.id)"
              @click.stop="toggleLabelSelect(p.id)">
          </div>
          <div style="font-weight:600;font-size:0.88rem;margin-bottom:0.25rem;padding-right:1.2rem">{{ p.name }}</div>
          <div class="subtle" style="font-size:0.75rem;margin-bottom:0.4rem">{{ p.sku }}</div>
          <div style="font-size:0.8rem;color:var(--text-muted)">{{ p.category }}</div>
          <div style="margin:0.5rem 0;font-size:1.05rem;font-weight:700;color:var(--accent)">
            {{ p.retailPrice }} {{ p.currency || 'UAH' }}
          </div>
          <div v-if="can('products:write')" class="subtle" style="font-size:0.75rem">
            Закупівля: {{ p.purchasePrice }}
          </div>
          <div style="margin-top:0.4rem;font-size:0.82rem"
            :style="stockForProduct(p.id) <= (p.minStock||0) ? 'color:var(--danger);font-weight:700' : 'color:var(--ok)'">
            Залишок: {{ stockForProduct(p.id) }}
          </div>
          <div style="display:flex;gap:0.3rem;margin-top:0.6rem;flex-wrap:wrap">
            <button class="ghost-button" style="padding:0.25rem 0.5rem;font-size:0.75rem" @click.stop="showQrProduct=p"> QR</button>
            <button v-if="can('products:write')" class="ghost-button" style="padding:0.25rem 0.5rem;font-size:0.75rem" @click.stop="toggleArchive(p)">
              {{ p.archived ? '↩' : '🗄' }}
            </button>
          </div>
        </div>
      </div>

      <!-- TABLE VIEW -->
      <div v-else class="products-table-wrap table-wrap">
        <table>
          <thead>
            <tr>
              <th style="width:32px"></th>
              <th>Назва</th><th>SKU</th><th>Категорія</th>
              <th>Закупівля</th><th>Роздріб</th>
              <th>Залишок</th><th>Мін</th><th>SKU пост.</th><th>Дії</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="p in pagedProducts" :key="p.id" :class="p.archived?'row-muted':''">
              <td>
                <input type="checkbox"
                  :checked="selectedForLabel.includes(p.id)"
                  @change="toggleLabelSelect(p.id)">
              </td>
              <td>
                <div>{{ p.name }}</div>
                <div v-if="p.barcode" style="font-family:monospace;font-size:0.78rem;color:#7ab99a">{{ p.barcode }}</div>
                <div v-else style="font-size:0.75rem;color:#e0a060;font-style:italic">Немає штрихкоду</div>
              </td>
              <td>{{ p.sku }}</td>
              <td>{{ p.category }}</td>
              <td v-if="can('products:write')">{{ p.purchasePrice }} {{ p.currency || 'UAH' }}</td>
              <td v-else>—</td>
              <td>{{ p.retailPrice }} {{ p.currency || 'UAH' }}</td>
              <td :style="stockForProduct(p.id) <= (p.minStock||0) ? 'color:var(--danger);font-weight:700' : ''">
                {{ stockForProduct(p.id) }}
                <span v-if="stockForProduct(p.id) > 0" class="subtle" style="font-size:0.75rem">
                  ({{ stockByWarehouse(p.id).map(x=>x.warehouse+':'+x.qty).join(', ') }})
                </span>
              </td>
              <td>{{ p.minStock }}</td>
              <td>
                <div style="font-size:0.82rem">{{ p.supplierSku || '—' }}</div>
                <div class="subtle" style="font-size:0.75rem">{{ p.supplierNameExt }}</div>
              </td>
              <td>
                <div style="display:flex;gap:0.3rem;flex-wrap:wrap">
                  <button v-if="can('products:write')" class="ghost-button" style="padding:0.3rem 0.6rem;font-size:0.8rem" @click="startEdit(p)">Ред.</button>
                  <button v-if="can('products:write')" class="ghost-button" style="padding:0.3rem 0.6rem;font-size:0.8rem;color:#6dd4a0;border-color:rgba(72,187,120,0.4)"
                    @click="movForm.productId=p.id; movForm.type='receipt'; movForm.quantity=1; movForm.note=''; showMovement=true"
                    title="Змінити кількість на складі">
                    Кількість
                  </button>
                  <button v-if="can('products:write') && !p.barcode" class="ghost-button" style="padding:0.3rem 0.6rem;font-size:0.8rem;color:#e0a060;border-color:rgba(224,160,96,0.4)" @click="genBarcode(p)" title="Згенерувати штрихкод автоматично">+ Штрихкод</button>
                  <button v-if="p.barcode || p.sku" class="ghost-button" style="padding:0.3rem 0.6rem;font-size:0.8rem" @click="showQrProduct=p" title="Показати та роздрукувати штрихкод">Друк</button>
                  <button v-if="can('products:write')" class="ghost-button" style="padding:0.3rem 0.6rem;font-size:0.8rem" @click="toggleArchive(p)">{{ p.archived ? 'Відновити' : 'Архів' }}</button>
                </div>
              </td>
            </tr>
          </tbody>
        </table>
      </div>

      <!-- PAGINATION -->
      <div class="pagination" v-if="totalPages > 1">
        <button class="pagination__btn" :disabled="currentPage===1" @click="currentPage=1">«</button>
        <button class="pagination__btn" :disabled="currentPage===1" @click="currentPage--">‹</button>
        <button v-for="n in pageNumbers" :key="n"
          :class="['pagination__btn', n===currentPage && 'pagination__btn--active']"
          @click="currentPage=n">{{ n }}</button>
        <button class="pagination__btn" :disabled="currentPage===totalPages" @click="currentPage++">›</button>
        <button class="pagination__btn" :disabled="currentPage===totalPages" @click="currentPage=totalPages">»</button>
        <span class="subtle" style="font-size:0.82rem;margin-left:0.3rem">
          {{ (currentPage-1)*PAGE_SIZE+1 }}–{{ Math.min(currentPage*PAGE_SIZE, filteredProducts.length) }} з {{ filteredProducts.length }}
        </span>
      </div>
    </div>

    <!-- MOVEMENTS -->
    <div v-if="subTab==='movement'">
      <table>
        <thead><tr><th>Товар ID</th><th>Тип</th><th>Кількість</th><th>Склад з</th><th>Склад до</th><th>Примітка</th><th>Дата</th></tr></thead>
        <tbody>
          <tr v-for="m in movements.slice((movPage-1)*30, movPage*30)" :key="m.id">
            <td>{{ m.productId }}</td><td>{{ m.type }}</td><td>{{ m.quantity }}</td>
            <td>{{ m.fromWarehouseId || '—' }}</td><td>{{ m.toWarehouseId || '—' }}</td>
            <td>{{ m.note }}</td><td>{{ new Date(m.createdAt).toLocaleString('uk') }}</td>
          </tr>
        </tbody>
      </table>
      <div class="pagination" v-if="movements.length > 30">
        <button class="pagination__btn" :disabled="movPage===1" @click="movPage--">‹</button>
        <span class="subtle" style="font-size:0.82rem">{{ movPage }} / {{ Math.ceil(movements.length/30) }}</span>
        <button class="pagination__btn" :disabled="movPage>=Math.ceil(movements.length/30)" @click="movPage++">›</button>
      </div>
    </div>

    <!-- WAREHOUSES & SHOPS -->
    <div v-if="subTab==='warehouses'">
      <div style="display:flex;gap:1rem;align-items:center;margin-bottom:1rem;flex-wrap:wrap">
        <button v-if="can('products:write')" class="ghost-button" @click="showAddWarehouse=true;selectedWarehouseId=null">+ Склад / Магазин</button>
        <div v-if="selectedWarehouseId" style="margin-left:auto">
          <button class="ghost-button" @click="selectedWarehouseId=null">← Назад до списку</button>
        </div>
      </div>

      <!-- Warehouse/shop list -->
      <div v-if="!selectedWarehouseId">
        <!-- Shops -->
        <div v-if="warehouses.filter(w=>w.locationType==='shop').length" style="margin-bottom:1.5rem">
          <div style="font-size:0.8rem;font-weight:600;color:#7ab99a;text-transform:uppercase;letter-spacing:0.05em;margin-bottom:0.5rem">🏪 Магазини</div>
          <div style="display:grid;grid-template-columns:repeat(auto-fill,minmax(220px,1fr));gap:0.8rem">
            <div v-for="w in warehouses.filter(x=>x.locationType==='shop')" :key="w.id"
              class="panel" style="padding:1rem;cursor:pointer;transition:border-color 0.2s"
              @click="selectedWarehouseId=w.id">
              <div style="font-size:1.1rem;font-weight:600;margin-bottom:0.3rem">🏪 {{ w.name }}</div>
              <div class="subtle" style="font-size:0.8rem">
                {{ warehouseStocks.filter(s=>s.warehouseId===w.id && s.quantity>0).length }} позицій
              </div>
              <div class="subtle" style="font-size:0.75rem">{{ w.isVirtual ? 'Віртуальний' : 'Фізичний' }}</div>
            </div>
          </div>
        </div>
        <!-- Warehouses -->
        <div>
          <div style="font-size:0.8rem;font-weight:600;color:#7ab99a;text-transform:uppercase;letter-spacing:0.05em;margin-bottom:0.5rem">🏭 Склади</div>
          <div style="display:grid;grid-template-columns:repeat(auto-fill,minmax(220px,1fr));gap:0.8rem">
            <div v-for="w in warehouses.filter(x=>x.locationType!=='shop')" :key="w.id"
              class="panel" style="padding:1rem;cursor:pointer;transition:border-color 0.2s"
              @click="selectedWarehouseId=w.id">
              <div style="font-size:1.1rem;font-weight:600;margin-bottom:0.3rem">🏭 {{ w.name }}</div>
              <div class="subtle" style="font-size:0.8rem">
                {{ warehouseStocks.filter(s=>s.warehouseId===w.id && s.quantity>0).length }} позицій
              </div>
              <div class="subtle" style="font-size:0.75rem">{{ w.isVirtual ? 'Віртуальний' : 'Фізичний' }}</div>
            </div>
          </div>
        </div>
      </div>

      <!-- Warehouse detail: products + edit -->
      <div v-else-if="selectedWarehouse">
        <div style="display:flex;align-items:center;gap:0.8rem;margin-bottom:1rem;flex-wrap:wrap">
          <h3 style="margin:0">
            {{ selectedWarehouse.locationType === 'shop' ? '🏪' : '🏭' }} {{ selectedWarehouse.name }}
          </h3>
          <span class="chip">{{ filteredWarehouseProducts.length }} позицій</span>
        </div>

        <input v-model="warehouseProductSearch" placeholder="🔍 Пошук товарів..." style="width:100%;max-width:320px;margin-bottom:1rem">

        <!-- Product edit modal inline -->
        <div v-if="editingWarehouseProduct" class="panel" style="padding:1rem;margin-bottom:1rem;border:1px solid rgba(122,185,154,0.4)">
          <h4 style="margin-top:0">✏️ Редагувати: {{ editingWarehouseProduct.name }}</h4>
          <div class="grid" style="grid-template-columns:1fr 1fr">
            <label>Назва <input v-model="editWarehouseProductForm.name"></label>
            <label>SKU <input v-model="editWarehouseProductForm.sku"></label>
            <label>Категорія <input v-model="editWarehouseProductForm.category"></label>
            <label>Бренд <input v-model="editWarehouseProductForm.brand"></label>
            <label>Ціна закупівлі <input type="number" v-model.number="editWarehouseProductForm.purchasePrice"></label>
            <label>Ціна роздрібна <input type="number" v-model.number="editWarehouseProductForm.retailPrice"></label>
            <label>Мін. залишок <input type="number" v-model.number="editWarehouseProductForm.minStock"></label>
            <label>Позиція на полиці <input v-model="editWarehouseProductForm.warehousePosition"></label>
            <label style="grid-column:1/-1">Коментар <textarea v-model="editWarehouseProductForm.comments" rows="2"></textarea></label>
          </div>
          <div style="display:flex;gap:0.5rem;margin-top:0.8rem">
            <button @click="saveWarehouseProduct" :disabled="saving">{{ saving ? 'Збереження...' : 'Зберегти' }}</button>
            <button class="ghost-button" @click="editingWarehouseProduct=null">Скасувати</button>
          </div>
          <p v-if="error" class="error-text">{{ error }}</p>
        </div>

        <table v-if="filteredWarehouseProducts.length" style="font-size:0.87rem">
          <thead>
            <tr>
              <th>Товар</th>
              <th>SKU</th>
              <th>Категорія</th>
              <th>К-сть</th>
              <th>Роздрібна ціна</th>
              <th>Дія</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="p in filteredWarehouseProducts" :key="p.id"
              :style="editingWarehouseProduct?.id===p.id ? 'background:rgba(122,185,154,0.08)' : ''">
              <td style="font-weight:500">{{ p.name }}</td>
              <td style="font-family:monospace;font-size:0.8rem">{{ p.sku }}</td>
              <td>{{ p.category || '—' }}</td>
              <td>
                <span :class="p.warehouseQty <= p.minStock ? 'chip chip--warn' : 'chip chip--ok'">
                  {{ p.warehouseQty }}
                </span>
              </td>
              <td>{{ p.retailPrice?.toFixed(2) }} {{ p.currency }}</td>
              <td>
                <button v-if="can('products:write')" class="ghost-button" style="padding:0.2rem 0.5rem;font-size:0.8rem"
                  @click="startEditWarehouseProduct(p)">✏️ Редагувати</button>
              </td>
            </tr>
          </tbody>
        </table>
        <p v-else class="subtle">У цьому місці немає товарів із залишком.</p>
      </div>
    </div>

    <!-- MODAL: Add/Edit Product -->
    <div v-if="showAddProduct" class="modal-backdrop" @click.self="showAddProduct=false;showEditProduct=null;stopBarcodeCamera()">
      <div class="panel modal-box">
        <h3>{{ showEditProduct ? 'Редагувати товар' : 'Новий товар' }}</h3>
        <div class="grid">
          <label>Назва <input v-model="newProduct.name" placeholder="Назва товару"></label>
          <label>SKU <input v-model="newProduct.sku" placeholder="SKU"></label>
          <div>
            <div style="font-size:0.8rem;font-weight:500;margin-bottom:0.3rem">Штрихкод</div>
            <div style="display:flex;gap:0.4rem;align-items:center">
              <input v-model="newProduct.barcode" placeholder="Введіть або скануйте штрихкод" style="flex:1">
              <button type="button" class="ghost-button"
                style="padding:0.4rem 0.75rem;font-size:0.8rem;white-space:nowrap"
                :style="barcodeScanning ? 'border-color:rgba(72,187,120,0.6);color:#6dd4a0' : ''"
                @click="barcodeScanning ? stopBarcodeCamera() : startBarcodeCamera()">
                {{ barcodeScanning ? 'Зупинити' : 'Сканувати' }}
              </button>
              <button v-if="!newProduct.barcode && showEditProduct" type="button" class="ghost-button"
                style="padding:0.4rem 0.75rem;font-size:0.8rem;white-space:nowrap"
                @click="genBarcode(showEditProduct); showAddProduct=false"
                title="Згенерувати штрихкод автоматично">
                Згенерувати
              </button>
            </div>
            <div v-if="barcodeScanning" style="margin-top:0.5rem">
              <div style="font-size:0.78rem;color:#6dd4a0;margin-bottom:0.3rem">Наведіть камеру на штрихкод…</div>
              <video ref="barcodeVideoRef"
                style="width:100%;max-width:320px;border-radius:0.6rem;border:2px solid rgba(72,187,120,0.4);display:block"
                autoplay muted playsinline />
              <div style="font-size:0.75rem;color:#aaa;margin-top:0.25rem">Штрихкод буде вставлено автоматично</div>
            </div>
            <div v-if="barcodeScanError" style="font-size:0.78rem;color:#e07070;margin-top:0.25rem">{{ barcodeScanError }}</div>
            <div style="font-size:0.75rem;color:#6a9e84;margin-top:0.25rem">
              Можна сканувати USB-сканером — просто клікніть у поле і скануйте
            </div>
          </div>
          <label>Категорія <input v-model="newProduct.category" placeholder="Категорія"></label>
          <label>Бренд <input v-model="newProduct.brand" placeholder="Бренд"></label>
          <div style="display:grid;grid-template-columns:1fr 1fr;gap:0.5rem">
            <label>Ціна закупівлі <input type="number" v-model.number="newProduct.purchasePrice"></label>
            <label>Ціна роздрібна <input type="number" v-model.number="newProduct.retailPrice"></label>
          </div>
          <label>Валюта
            <select v-model="newProduct.currency">
              <option value="UAH">UAH (грн)</option><option value="USD">USD ($)</option><option value="EUR">EUR (€)</option>
            </select>
          </label>
          <label>Позиція на полиці <input v-model="newProduct.warehousePosition" placeholder="A1-B3"></label>
          <label>Коментар <textarea v-model="newProduct.comments" rows="2"></textarea></label>
          <hr style="border-color:rgba(100,200,140,0.15);margin:0.3rem 0">

          <!-- NEW PRODUCT: initial stock placement -->
          <div v-if="!showEditProduct">
            <div style="font-size:0.88rem;font-weight:600;color:#7ab99a;margin-bottom:0.6rem">Початкова кількість на складі</div>
            <div style="display:grid;grid-template-columns:1fr 1fr;gap:0.5rem">
              <label>Кількість (шт.)
                <input type="number" min="0" v-model.number="newProduct.stock" placeholder="0">
                <span style="font-size:0.75rem;color:#6a9e84;margin-top:0.15rem;display:block">Скільки одиниць є в наявності</span>
              </label>
              <label>Мін. залишок (шт.)
                <input type="number" min="0" v-model.number="newProduct.minStock" placeholder="1">
                <span style="font-size:0.75rem;color:#6a9e84;margin-top:0.15rem;display:block">Попередження при меншому залишку</span>
              </label>
            </div>
            <label style="margin-top:0.5rem">Розмістити на складі / магазині
              <select v-model.number="newProduct.initialWarehouseId">
                <option :value="0">— Не обирати —</option>
                <optgroup label="Магазини">
                  <option v-for="w in warehouses.filter(w => w.locationType === 'shop')" :key="w.id" :value="w.id">
                    {{ w.name }}
                  </option>
                </optgroup>
                <optgroup label="Склади">
                  <option v-for="w in warehouses.filter(w => w.locationType !== 'shop')" :key="w.id" :value="w.id">
                    {{ w.name }}
                  </option>
                </optgroup>
              </select>
            </label>
            <div v-if="newProduct.initialWarehouseId && (newProduct.stock || 0) > 0"
              style="font-size:0.8rem;color:#6dd4a0;background:rgba(72,187,120,0.08);border-radius:6px;padding:0.4rem 0.6rem;margin-top:0.3rem">
              {{ newProduct.stock }} шт. буде зараховано на склад при збереженні
            </div>
            <div v-else-if="!newProduct.initialWarehouseId && (newProduct.stock || 0) > 0"
              style="font-size:0.8rem;color:#e0a060;background:rgba(224,160,96,0.08);border-radius:6px;padding:0.4rem 0.6rem;margin-top:0.3rem">
              Оберіть склад, щоб зарахувати кількість
            </div>
          </div>

          <!-- EDIT PRODUCT: show current stock + quick adjust -->
          <div v-if="showEditProduct">
            <div style="font-size:0.88rem;font-weight:600;color:#7ab99a;margin-bottom:0.5rem">Залишок на складі</div>
            <div style="background:rgba(72,187,120,0.07);border-radius:8px;padding:0.6rem 0.8rem;margin-bottom:0.5rem">
              <div style="font-size:1.1rem;font-weight:700;color:var(--accent)">
                {{ stockForProduct(showEditProduct.id) }} шт.
              </div>
              <div style="font-size:0.78rem;color:#aaa;margin-top:0.2rem">
                <span v-for="s in stockByWarehouse(showEditProduct.id)" :key="s.warehouse" style="margin-right:0.6rem">
                  {{ s.warehouse }}: {{ s.qty }}
                </span>
              </div>
            </div>
            <label style="margin-top:0.4rem;margin-bottom:0.5rem">Склад для операції
              <select v-model.number="movForm.warehouseId">
                <option :value="0">— Основний склад —</option>
                <optgroup label="Магазини">
                  <option v-for="w in warehouses.filter(w => w.locationType === 'shop')" :key="w.id" :value="w.id">{{ w.name }}</option>
                </optgroup>
                <optgroup label="Склади">
                  <option v-for="w in warehouses.filter(w => w.locationType !== 'shop')" :key="w.id" :value="w.id">{{ w.name }}</option>
                </optgroup>
              </select>
            </label>
            <div style="display:flex;gap:0.5rem">
              <button type="button" class="ghost-button" style="font-size:0.82rem;padding:0.35rem 0.75rem"
                @click="movForm.productId=showEditProduct!.id; movForm.type='receipt'; movForm.quantity=1; movForm.note=''; showMovement=true; showAddProduct=false">
                + Додати кількість
              </button>
              <button type="button" class="ghost-button" style="font-size:0.82rem;padding:0.35rem 0.75rem"
                @click="movForm.productId=showEditProduct!.id; movForm.type='writeoff'; movForm.quantity=1; movForm.note=''; showMovement=true; showAddProduct=false">
                − Списати
              </button>
              <button type="button" class="ghost-button" style="font-size:0.82rem;padding:0.35rem 0.75rem"
                @click="movForm.productId=showEditProduct!.id; movForm.type='adjustment'; movForm.quantity=stockForProduct(showEditProduct!.id); movForm.note=''; showMovement=true; showAddProduct=false">
                Скоригувати
              </button>
            </div>
            <label style="margin-top:0.6rem">Мін. залишок (шт.)
              <input type="number" min="0" v-model.number="newProduct.minStock" placeholder="1">
              <span style="font-size:0.75rem;color:#6a9e84;margin-top:0.15rem;display:block">Попередження при меншому залишку</span>
            </label>
          </div>

          <hr style="border-color:rgba(100,200,140,0.15);margin:0.3rem 0">
          <div style="font-size:0.8rem;color:#7ab99a;margin-bottom:0.2rem">Мапінг назв постачальника</div>
          <label>SKU постачальника <input v-model="newProduct.supplierSku" placeholder="Артикул у постачальника"></label>
          <label>Назва у постачальника <input v-model="newProduct.supplierNameExt" placeholder="Як цей товар називає постачальник"></label>
        </div>
        <div style="display:flex;gap:0.5rem;margin-top:1rem">
          <button @click="saveProduct" :disabled="saving">{{ saving ? 'Збереження...' : 'Зберегти' }}</button>
          <button class="ghost-button" @click="showAddProduct=false;showEditProduct=null;stopBarcodeCamera()">Скасувати</button>
        </div>
        <p v-if="error" class="error-text">{{ error }}</p>
      </div>
    </div>

    <!-- MODAL: Movement -->
    <div v-if="showMovement" class="modal-backdrop" @click.self="showMovement=false">
      <div class="panel modal-box">
        <h3>Змінити кількість товару</h3>
        <div class="grid">
          <label>Товар
            <select v-model.number="movForm.productId">
              <option value="0" disabled>Оберіть товар</option>
              <option v-for="p in products" :key="p.id" :value="p.id">{{ p.name }} ({{ p.sku }})</option>
            </select>
          </label>

          <label>Склад / Магазин
            <select v-model.number="movForm.warehouseId">
              <option :value="0">— Основний склад —</option>
              <optgroup label="Магазини">
                <option v-for="w in warehouses.filter(w => w.locationType === 'shop')" :key="w.id" :value="w.id">{{ w.name }}</option>
              </optgroup>
              <optgroup label="Склади">
                <option v-for="w in warehouses.filter(w => w.locationType !== 'shop')" :key="w.id" :value="w.id">{{ w.name }}</option>
              </optgroup>
            </select>
          </label>

          <!-- Current stock display -->
          <div v-if="movForm.productId" style="background:rgba(72,187,120,0.07);border-radius:8px;padding:0.55rem 0.8rem">
            <span style="font-size:0.82rem;color:#aaa">Зараз на складі: </span>
            <span style="font-weight:700;font-size:1rem;color:var(--accent)">{{ stockForProduct(movForm.productId) }} шт.</span>
          </div>

          <label>Що зробити?
            <select v-model="movForm.type">
              <option value="receipt">Надходження — збільшити кількість (прийшов товар)</option>
              <option value="writeoff">Списання — зменшити кількість (брак, втрата)</option>
              <option value="adjustment">Коригування — встановити точну кількість</option>
            </select>
          </label>

          <label>
            {{ movForm.type === 'adjustment' ? 'Нова кількість (шт.)' : 'Кількість (шт.)' }}
            <input type="number" min="0" v-model.number="movForm.quantity">
            <span v-if="movForm.productId && movForm.type === 'receipt'" style="font-size:0.78rem;color:#6dd4a0;margin-top:0.15rem;display:block">
              Буде: {{ stockForProduct(movForm.productId) + (movForm.quantity || 0) }} шт.
            </span>
            <span v-else-if="movForm.productId && movForm.type === 'writeoff'" style="font-size:0.78rem;color:#e07070;margin-top:0.15rem;display:block">
              Буде: {{ stockForProduct(movForm.productId) - (movForm.quantity || 0) }} шт.
            </span>
            <span v-else-if="movForm.productId && movForm.type === 'adjustment'" style="font-size:0.78rem;color:#e0c060;margin-top:0.15rem;display:block">
              Зміна: {{ (movForm.quantity || 0) - stockForProduct(movForm.productId) >= 0 ? '+' : '' }}{{ (movForm.quantity || 0) - stockForProduct(movForm.productId) }} шт.
            </span>
          </label>
          <label>Примітка (необов'язково)
            <input v-model="movForm.note" placeholder="Наприклад: інвентаризація, повернення від клієнта...">
          </label>
        </div>
        <div style="display:flex;gap:0.5rem;margin-top:1rem">
          <button @click="doMovement" :disabled="saving || !movForm.productId || !movForm.quantity">
            {{ saving ? 'Збереження...' : 'Зберегти зміни' }}
          </button>
          <button class="ghost-button" @click="showMovement=false">Скасувати</button>
        </div>
        <p v-if="error" class="error-text">{{ error }}</p>
      </div>
    </div>

    <!-- MODAL: Transfer -->
    <div v-if="showTransfer" class="modal-backdrop" @click.self="showTransfer=false">
      <div class="panel modal-box">
        <h3>Переміщення між складами</h3>
        <div class="grid">
          <label>Зі складу
            <select v-model.number="transferForm.fromWarehouseId">
              <option value="0" disabled>Оберіть склад</option>
              <option v-for="w in warehouses" :key="w.id" :value="w.id">{{ w.name }}</option>
            </select>
          </label>
          <label>На склад
            <select v-model.number="transferForm.toWarehouseId">
              <option value="0" disabled>Оберіть склад</option>
              <option v-for="w in warehouses" :key="w.id" :value="w.id">{{ w.name }}</option>
            </select>
          </label>
          <label>Товар
            <select v-model.number="transferForm.productId">
              <option value="0" disabled>Оберіть товар</option>
              <option v-for="p in products" :key="p.id" :value="p.id">{{ p.name }}</option>
            </select>
          </label>
          <label>Кількість <input type="number" min="1" v-model.number="transferForm.quantity"></label>
          <label>Примітка <input v-model="transferForm.note"></label>
        </div>
        <div style="display:flex;gap:0.5rem;margin-top:1rem">
          <button @click="doTransfer" :disabled="saving">{{ saving?'..':'Перемістити' }}</button>
          <button class="ghost-button" @click="showTransfer=false">Скасувати</button>
        </div>
        <p v-if="error" class="error-text">{{ error }}</p>
      </div>
    </div>

    <!-- MODAL: New Warehouse -->
    <div v-if="showAddWarehouse" class="modal-backdrop" @click.self="showAddWarehouse=false">
      <div class="panel modal-box">
        <h3>Нове місце зберігання</h3>
        <div class="grid">
          <label>Назва <input v-model="newWarehouse.name" placeholder="Назва складу / магазину"></label>
          <label>Тип
            <select v-model="newWarehouse.locationType">
              <option value="warehouse">🏭 Склад</option>
              <option value="shop">🏪 Магазин</option>
            </select>
          </label>
          <label style="flex-direction:row;align-items:center;gap:0.5rem">
            <input type="checkbox" v-model="newWarehouse.isVirtual"> Віртуальний
          </label>
        </div>
        <div style="display:flex;gap:0.5rem;margin-top:1rem">
          <button @click="addWarehouse" :disabled="saving||!newWarehouse.name">{{ saving?'..':'Зберегти' }}</button>
          <button class="ghost-button" @click="showAddWarehouse=false">Скасувати</button>
        </div>
        <p v-if="error" class="error-text">{{ error }}</p>
      </div>
    </div>
    <!-- MODAL: QR / Barcode -->
    <div v-if="showQrProduct" class="modal-backdrop" @click.self="showQrProduct=null">
      <div class="panel modal-box" style="max-width:340px;text-align:center">
        <h3 style="margin-bottom:0.3rem">{{ showQrProduct.name }}</h3>
        <div style="font-family:monospace;font-size:0.88rem;color:#7ab99a;margin-bottom:0.3rem">{{ showQrProduct.barcode || showQrProduct.sku }}</div>
        <div class="subtle" style="font-size:0.78rem;margin-bottom:1rem">Штрихкод / QR для сканування на касі</div>
        <img
          :src="api.productQrSvgUrl(token, showQrProduct.id)"
          :alt="showQrProduct.barcode || showQrProduct.sku"
          style="width:100%;max-width:280px;border-radius:0.6rem;background:#fff;padding:0.5rem"
        >
        <div style="font-size:0.78rem;color:#6a9e84;margin-top:0.7rem">
          Роздрукуйте та наклейте на товар.<br>Сканер або камера на касі розпізнає його автоматично.
        </div>
        <div style="margin-top:1rem;display:flex;gap:0.5rem;justify-content:center">
          <button class="ghost-button" @click="printLabels('small', [showQrProduct!.id])">Роздрукувати цінник</button>
          <button class="ghost-button" @click="showQrProduct=null">Закрити</button>
        </div>
      </div>
    </div>

    <!-- MODAL: Bulk Price Update -->
    <div v-if="showBulkPrice" class="modal-backdrop" @click.self="showBulkPrice=false">
      <div class="panel modal-box">
        <h3>Масове оновлення цін</h3>
        <div class="grid">
          <label>Категорія (порожньо = всі)
            <select v-model="bulkPriceForm.applyToCategory">
              <option value="">Всі категорії</option>
              <option v-for="c in categories" :key="c" :value="c">{{ c }}</option>
            </select>
          </label>
          <div style="display:grid;grid-template-columns:1fr 1fr;gap:0.5rem">
            <label>Націнка %
              <input type="number" v-model.number="bulkPriceForm.markupPct" placeholder="0">
            </label>
            <label>Фіксована націнка
              <input type="number" v-model.number="bulkPriceForm.markupFixed" placeholder="0">
            </label>
          </div>
          <label>Округлення ціни
            <select v-model="bulkPriceForm.roundMode">
              <option value="none">Без округлення</option>
              <option value="nearest">До найближчого</option>
              <option value="up">Вгору</option>
              <option value="down">Вниз</option>
            </select>
          </label>
          <label v-if="bulkPriceForm.roundMode !== 'none'">Округляти до
            <select v-model.number="bulkPriceForm.roundTo">
              <option :value="1">1 (без копійок)</option>
              <option :value="5">5</option>
              <option :value="10">10</option>
              <option :value="50">50</option>
              <option :value="100">100</option>
            </select>
          </label>
        </div>
        <p style="font-size:0.82rem;color:#7ab99a;margin-top:0.5rem">
          Буде оновлено роздрібну ціну на основі закупівельної ціни + націнка.
        </p>
        <div style="display:flex;gap:0.5rem;margin-top:1rem">
          <button @click="doBulkPrice" :disabled="saving">{{ saving ? 'Оновлення...' : 'Застосувати' }}</button>
          <button class="ghost-button" @click="showBulkPrice=false">Скасувати</button>
        </div>
        <p v-if="error" class="error-text">{{ error }}</p>
      </div>
    </div>
  </div>
</template>
