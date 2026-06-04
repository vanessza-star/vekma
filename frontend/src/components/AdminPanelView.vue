<script setup lang="ts">
import { onMounted, ref, watch } from "vue";
import { SESSION_EXPIRED, api } from "../api";
import type {
  AppUser,
  AuditLog,
  CashOperation,
  CashShift,
  CashShiftStatus,
  Cashbox,
  Customer,
  CustomerReminder,
  CurrencyCode,
  Document,
  DocumentCSVImportResult,
  DocumentItem,
  DocumentTemplate,
  DocumentTemplatePreview,
  DocumentTemplateValidation,
  PaymentMethod,
  Payment,
  Product,
  ProductCSVImportResult,
  ProductPriceBulkUpdateRequest,
  Purchase,
  PurchaseCSVImportResult,
  PurchaseRecommendationCreateOrderRequest,
  PurchaseRecommendationGroup,
  ReceiptBulkRetryResult,
  Receipt,
  ReceiptStatus,
  ReturnAvailability,
  RolePermissions,
  Sale,
  ServiceOrder,
  ServiceOrderStatus,
  StockMovement,
  Supplier,
  TemplatePlaceholder,
  Warehouse,
  UserSession
} from "../types";

const props = defineProps<{
  session: UserSession;
}>();

const emit = defineEmits<{
  sessionExpired: [];
}>();

const auditLogs = ref<AuditLog[]>([]);
const auditLifecycleActions = new Set<string>([
  "service_order.status.update",
  "service_order.reopen",
  "service_order.auto_act.create"
]);
const auditFilter = ref({
  action: "",
  search: "",
  onlyServiceLifecycle: false
});
const adminUsers = ref<AppUser[]>([]);
const rolePermissions = ref<RolePermissions[]>([]);
const allPermissions = ref<string[]>([]);
const roleDrafts = ref<Record<string, string[]>>({});
const documentTemplates = ref<DocumentTemplate[]>([]);
const templatePlaceholders = ref<TemplatePlaceholder[]>([]);
const selectedTemplateCode = ref("");
const templateForm = ref({
  code: "",
  name: "",
  body: "",
  isActive: true
});
const templateStrict = ref(true);
const templateValidation = ref<DocumentTemplateValidation | null>(null);
const templatePreview = ref<DocumentTemplatePreview | null>(null);
const suppliers = ref<Supplier[]>([]);
const recommendationGroups = ref<PurchaseRecommendationGroup[]>([]);
const plannerCurrency = ref<CurrencyCode>("UAH");
const plannerSelections = ref<Record<string, { enabled: boolean; quantity: number; price: string }>>({});
const plannerResultText = ref("");
const cashboxes = ref<Cashbox[]>([]);
const cashOperations = ref<CashOperation[]>([]);
const cashShifts = ref<CashShift[]>([]);
const payments = ref<Payment[]>([]);
const customers = ref<Customer[]>([]);
const customerReminders = ref<CustomerReminder[]>([]);
const serviceOrders = ref<ServiceOrder[]>([]);
const serviceOrderActs = ref<Document[]>([]);
const customerSearch = ref("");
const newCustomer = ref({
  name: "",
  phone: "",
  email: "",
  comment: ""
});
const reminderForm = ref({
  customerId: 0,
  text: "",
  dueAt: ""
});
const serviceOrderForm = ref({
  customerId: 0,
  productId: 0,
  title: "",
  description: "",
  technician: "",
  laborMin: 0,
  price: 0,
  currency: "UAH" as CurrencyCode
});
const serviceOrderFilter = ref<{ customerId: number; status: "" | ServiceOrderStatus }>({
  customerId: 0,
  status: ""
});
const serviceOrderEditForm = ref({
  orderId: 0,
  productId: 0,
  title: "",
  description: "",
  technician: "",
  laborMin: 0,
  price: 0,
  currency: "UAH" as CurrencyCode
});
const serviceOrderPartForm = ref({
  orderId: 0,
  productId: 0,
  quantity: 1,
  price: 0
});
const serviceOrderPaymentForm = ref({
  orderId: 0,
  cashboxId: 0,
  amount: 0,
  method: "cash" as PaymentMethod,
  note: "Оплата ремонту"
});
const serviceOrderActNoteDraft = ref<Record<number, string>>({});
const warehouses = ref<Warehouse[]>([]);
const products = ref<Product[]>([]);
const stockMovements = ref<StockMovement[]>([]);
const stockMovementFilter = ref({
  productId: 0,
  warehouseId: 0
});
const productsCsvForm = ref({
  updateExisting: true,
  csv: "name,sku,stock,purchasePrice,retailPrice,currency\nSample Product,SAMPLE-1,5,100,150,UAH"
});
const productsCsvResult = ref<ProductCSVImportResult | null>(null);
const productsXlsxFile = ref<File | null>(null);
const bulkPriceForm = ref<ProductPriceBulkUpdateRequest>({
  mode: "percent",
  value: 10,
  priceField: "retailPrice",
  roundMode: "none",
  roundTo: 1,
  search: "",
  category: "",
  brand: "",
  supplier: "",
  includeArchived: false
});
const bulkPriceResultText = ref("");
const mergeProductsForm = ref({
  targetProductId: 0,
  sourceProductIdsRaw: ""
});
const mergeProductsResultText = ref("");
const sales = ref<Sale[]>([]);
const receipts = ref<Receipt[]>([]);
const purchases = ref<Purchase[]>([]);
const purchaseCsvForm = ref({
  supplierId: 0,
  supplierOrderId: 0,
  currency: "UAH" as CurrencyCode,
  csv: "productId,quantity,price\n1,1,100",
  note: "Імпорт CSV"
});
const purchaseCsvResult = ref<PurchaseCSVImportResult | null>(null);
const returnDocuments = ref<Document[]>([]);
const documentCsvForm = ref({
  type: "invoice" as Document["type"],
  warehouseId: 0,
  cashboxId: 0,
  currency: "UAH" as CurrencyCode,
  total: 0,
  csv: "productId,quantity,price\n1,1,100",
  note: "Імпорт CSV документа"
});
const documentCsvResult = ref<DocumentCSVImportResult | null>(null);
const receiptFilter = ref<{ saleId: number; status: "" | ReceiptStatus }>({
  saleId: 0,
  status: ""
});
const receiptBulkRetryForm = ref<{ status: "" | "pending" | "failed"; limit: number }>({
  status: "",
  limit: 20
});
const receiptBulkResult = ref<ReceiptBulkRetryResult | null>(null);
const receiptBulkResultText = ref("");
const receiptJobResultText = ref("");
const reservationJobResultText = ref("");
const customerReturnAvailability = ref<ReturnAvailability | null>(null);
const supplierReturnAvailability = ref<ReturnAvailability | null>(null);
const customerReturnForm = ref({
  saleId: 0,
  warehouseId: 0,
  note: ""
});
const supplierReturnForm = ref({
  purchaseId: 0,
  warehouseId: 0,
  note: ""
});
const customerReturnQtyDraft = ref<Record<number, number>>({});
const supplierReturnQtyDraft = ref<Record<number, number>>({});
const returnResultText = ref("");
const saleSearchText = ref("");
const purchaseSearchText = ref("");
const returnDocsFilter = ref<{
  type: "" | "return_from_customer" | "return_to_supplier";
  status: "" | "draft" | "posted" | "cancelled";
}>({
  type: "",
  status: ""
});
const cashShiftFilter = ref<{ cashboxId: number; status: "" | CashShiftStatus }>({
  cashboxId: 0,
  status: ""
});
const openShiftForm = ref({
  cashboxId: 0,
  note: ""
});
const cashOperationForm = ref({
  cashboxId: 0,
  type: "incoming" as "incoming" | "outgoing",
  amount: 0,
  method: "cash" as PaymentMethod,
  description: "Ручна операція"
});
const errorText = ref("");
const isLoading = ref(false);

const newUser = ref({
  username: "",
  password: "",
  role: "seller"
});

function handleError(error: unknown, fallback: string) {
  if (error instanceof Error && error.message === SESSION_EXPIRED) {
    emit("sessionExpired");
    return;
  }
  errorText.value = error instanceof Error ? error.message : fallback;
}

async function loadAdminData() {
  try {
    isLoading.value = true;
    errorText.value = "";
    const [
      loadedLogs,
      loadedUsers,
      loadedRoles,
      loadedTemplates,
      loadedPlaceholders,
      loadedSuppliers,
      loadedGroupedRecommendations,
      loadedCashboxes,
      loadedCashOperations,
      loadedCashShifts,
      loadedPayments,
      loadedCustomers,
      loadedCustomerReminders,
      loadedServiceOrders,
      loadedServiceActs,
      loadedWarehouses,
      loadedProducts,
      loadedSales,
      loadedReceipts,
      loadedPurchases,
      loadedCustomerReturns,
      loadedSupplierReturns,
      loadedStockMovements
    ] = await Promise.all([
      api.auditLogs(props.session.token, 100),
      api.users(props.session.token),
      api.roles(props.session.token),
      api.documentTemplates(props.session.token),
      api.documentTemplatePlaceholders(props.session.token),
      api.suppliers(props.session.token),
      api.supplierOrderRecommendationsGrouped(props.session.token, 200),
      api.cashboxes(props.session.token),
      api.cashOperations(props.session.token),
      api.cashShifts(props.session.token),
      api.payments(props.session.token),
      api.customers(props.session.token),
      api.customerReminders(props.session.token),
      api.serviceOrders(props.session.token),
      api.documents(props.session.token, { type: "act" }),
      api.warehouses(props.session.token),
      api.products(props.session.token),
      api.sales(props.session.token),
      api.receipts(props.session.token),
      api.purchases(props.session.token),
      api.documents(props.session.token, { type: "return_from_customer" }),
      api.documents(props.session.token, { type: "return_to_supplier" }),
      api.stockMovements(props.session.token)
    ]);
    auditLogs.value = loadedLogs;
    adminUsers.value = loadedUsers;
    rolePermissions.value = loadedRoles.roles;
    allPermissions.value = loadedRoles.permissions;
    roleDrafts.value = {};
    for (const role of loadedRoles.roles) {
      roleDrafts.value[role.role] = [...role.permissions];
    }
    documentTemplates.value = loadedTemplates;
    templatePlaceholders.value = loadedPlaceholders;
    suppliers.value = loadedSuppliers;
    recommendationGroups.value = loadedGroupedRecommendations;
    cashboxes.value = loadedCashboxes;
    cashOperations.value = loadedCashOperations;
    cashShifts.value = loadedCashShifts;
    payments.value = loadedPayments;
    customers.value = loadedCustomers;
    customerReminders.value = loadedCustomerReminders;
    serviceOrders.value = loadedServiceOrders;
    serviceOrderActs.value = loadedServiceActs.filter((item) => item.sourceServiceOrderId && item.status !== "cancelled");
    warehouses.value = loadedWarehouses;
    products.value = loadedProducts;
    sales.value = loadedSales;
    receipts.value = loadedReceipts;
    purchases.value = loadedPurchases;
    returnDocuments.value = [...loadedCustomerReturns, ...loadedSupplierReturns].sort((a, b) => b.id - a.id);
    stockMovements.value = loadedStockMovements;
    if (openShiftForm.value.cashboxId === 0 && loadedCashboxes.length > 0) {
      openShiftForm.value.cashboxId = loadedCashboxes[0].id;
    }
    if (cashOperationForm.value.cashboxId === 0 && loadedCashboxes.length > 0) {
      cashOperationForm.value.cashboxId = loadedCashboxes[0].id;
    }
    if (reminderForm.value.customerId === 0 && loadedCustomers.length > 0) {
      reminderForm.value.customerId = loadedCustomers[0].id;
    }
    if (serviceOrderForm.value.customerId === 0 && loadedCustomers.length > 0) {
      serviceOrderForm.value.customerId = loadedCustomers[0].id;
    }
    if (serviceOrderEditForm.value.orderId === 0 && loadedServiceOrders.length > 0) {
      const first = loadedServiceOrders[0];
      serviceOrderEditForm.value.orderId = first.id;
      serviceOrderEditForm.value.productId = first.productId ?? 0;
      serviceOrderEditForm.value.title = first.title;
      serviceOrderEditForm.value.description = first.description;
      serviceOrderEditForm.value.technician = first.technician;
      serviceOrderEditForm.value.laborMin = first.laborMin;
      serviceOrderEditForm.value.price = first.price;
      serviceOrderEditForm.value.currency = first.currency;
    }
    if (serviceOrderPartForm.value.orderId === 0 && loadedServiceOrders.length > 0) {
      serviceOrderPartForm.value.orderId = loadedServiceOrders[0].id;
    }
    if (serviceOrderPaymentForm.value.orderId === 0 && loadedServiceOrders.length > 0) {
      const withDebt = loadedServiceOrders.find((item) => item.debt > 0);
      serviceOrderPaymentForm.value.orderId = withDebt ? withDebt.id : loadedServiceOrders[0].id;
    }
    if (serviceOrderPaymentForm.value.cashboxId === 0 && loadedCashboxes.length > 0) {
      serviceOrderPaymentForm.value.cashboxId = loadedCashboxes[0].id;
    }
    if (customerReturnForm.value.warehouseId === 0 && loadedWarehouses.length > 0) {
      customerReturnForm.value.warehouseId = loadedWarehouses[0].id;
    }
    if (customerReturnForm.value.saleId === 0 && loadedSales.length > 0) {
      customerReturnForm.value.saleId = loadedSales[0].id;
    }
    if (supplierReturnForm.value.warehouseId === 0 && loadedWarehouses.length > 0) {
      supplierReturnForm.value.warehouseId = loadedWarehouses[0].id;
    }
    if (supplierReturnForm.value.purchaseId === 0 && loadedPurchases.length > 0) {
      supplierReturnForm.value.purchaseId = loadedPurchases[0].id;
    }
    if (purchaseCsvForm.value.supplierId === 0 && loadedSuppliers.length > 0) {
      purchaseCsvForm.value.supplierId = loadedSuppliers[0].id;
    }
    if (documentCsvForm.value.warehouseId === 0 && loadedWarehouses.length > 0) {
      documentCsvForm.value.warehouseId = loadedWarehouses[0].id;
    }
    if (documentCsvForm.value.cashboxId === 0 && loadedCashboxes.length > 0) {
      documentCsvForm.value.cashboxId = loadedCashboxes[0].id;
    }
    syncPlannerSelections(loadedGroupedRecommendations);
    if (!selectedTemplateCode.value && loadedTemplates.length > 0) {
      selectedTemplateCode.value = loadedTemplates[0].code;
    }
    syncTemplateFormByCode(selectedTemplateCode.value);
  } catch (error) {
    handleError(error, "Не вдалося завантажити дані адмін-панелі");
  } finally {
    isLoading.value = false;
  }
}

function filteredCashShifts() {
  return cashShifts.value.filter((shift) => {
    if (cashShiftFilter.value.cashboxId > 0 && shift.cashboxId !== cashShiftFilter.value.cashboxId) {
      return false;
    }
    if (cashShiftFilter.value.status !== "" && shift.status !== cashShiftFilter.value.status) {
      return false;
    }
    return true;
  });
}

function isServiceLifecycleAuditAction(action: string): boolean {
  return auditLifecycleActions.has(action);
}

function filteredAuditLogs() {
  const query = auditFilter.value.search.trim().toLowerCase();
  return auditLogs.value.filter((log) => {
    if (auditFilter.value.onlyServiceLifecycle && !isServiceLifecycleAuditAction(log.action)) {
      return false;
    }
    if (auditFilter.value.action !== "" && log.action !== auditFilter.value.action) {
      return false;
    }
    if (query === "") {
      return true;
    }
    const fullText = `${log.user} ${log.action} ${log.entity} ${log.details}`.toLowerCase();
    return fullText.includes(query);
  });
}

function auditActionsForFilter() {
  return Array.from(new Set(auditLogs.value.map((entry) => entry.action)))
    .filter((action) => !auditLifecycleActions.has(action))
    .sort((a, b) => a.localeCompare(b));
}

function auditCountByAction(action: string): number {
  return auditLogs.value.filter((entry) => entry.action === action).length;
}

function serviceLifecycleAuditCount(): number {
  return auditLogs.value.filter((entry) => isServiceLifecycleAuditAction(entry.action)).length;
}

function resetAuditFilter() {
  auditFilter.value.action = "";
  auditFilter.value.search = "";
  auditFilter.value.onlyServiceLifecycle = false;
}

function auditActionLabel(action: string): string {
  switch (action) {
    case "service_order.status.update":
      return "Оновлено статус ремонту";
    case "service_order.reopen":
      return "Ремонт перевідкрито";
    case "service_order.auto_act.create":
      return "Автостворення акта";
    default:
      return action;
  }
}

function auditActionClass(action: string): string {
  switch (action) {
    case "service_order.status.update":
      return "chip chip--required";
    case "service_order.reopen":
      return "chip chip--warn";
    case "service_order.auto_act.create":
      return "chip chip--ok";
    default:
      return "chip";
  }
}

function filteredReturnDocuments() {
  return returnDocuments.value.filter((doc) => {
    if (returnDocsFilter.value.type !== "" && doc.type !== returnDocsFilter.value.type) {
      return false;
    }
    if (returnDocsFilter.value.status !== "" && doc.status !== returnDocsFilter.value.status) {
      return false;
    }
    return true;
  });
}

function returnDocsCountByStatus(status: "draft" | "posted" | "cancelled"): number {
  return returnDocuments.value.filter((doc) => doc.status === status).length;
}

function filteredCustomers() {
  const query = customerSearch.value.trim().toLowerCase();
  if (query === "") {
    return customers.value;
  }
  return customers.value.filter((customer) =>
    `${customer.name} ${customer.phone} ${customer.email}`.toLowerCase().includes(query)
  );
}

function productLabel(productId: number): string {
  const product = products.value.find((item) => item.id === productId);
  if (!product) {
    return `#${productId}`;
  }
  return `${product.name} (${product.sku})`;
}

function filteredSalesOptions() {
  const search = saleSearchText.value.trim().toLowerCase();
  if (search === "") {
    return sales.value;
  }
  return sales.value.filter((sale) => {
    const text = `#${sale.id} ${sale.currency} ${sale.total.toFixed(2)} ${sale.status}`.toLowerCase();
    return text.includes(search);
  });
}

function filteredReceipts() {
  return receipts.value.filter((receipt) => {
    if (receiptFilter.value.saleId > 0 && receipt.saleId !== receiptFilter.value.saleId) {
      return false;
    }
    if (receiptFilter.value.status !== "" && receipt.status !== receiptFilter.value.status) {
      return false;
    }
    return true;
  });
}

function receiptStatusLabel(status: ReceiptStatus): string {
  switch (status) {
    case "pending":
      return "Очікує";
    case "sent":
      return "sent";
    case "failed":
      return "Помилка";
    default:
      return status;
  }
}

function receiptStatusClass(status: ReceiptStatus): string {
  switch (status) {
    case "sent":
      return "chip chip--ok";
    case "failed":
      return "chip chip--warn";
    default:
      return "chip chip--required";
  }
}

function filteredPurchasesOptions() {
  const search = purchaseSearchText.value.trim().toLowerCase();
  if (search === "") {
    return purchases.value;
  }
  return purchases.value.filter((purchase) => {
    const text = `#${purchase.id} ${purchase.currency} ${purchase.total.toFixed(2)} ${purchase.supplierId}`.toLowerCase();
    return text.includes(search);
  });
}

function syncTemplateFormByCode(code: string) {
  const selected = documentTemplates.value.find((tpl) => tpl.code === code);
  if (!selected) {
    return;
  }
  templateForm.value.code = selected.code;
  templateForm.value.name = selected.name;
  templateForm.value.body = selected.body;
  templateForm.value.isActive = selected.isActive;
  templateValidation.value = null;
  templatePreview.value = null;
}

function recommendationKey(supplierId: number | undefined, productId: number): string {
  return `${supplierId ?? 0}:${productId}`;
}

function getPlannerSelection(supplierId: number | undefined, productId: number, recommendedQty: number) {
  const key = recommendationKey(supplierId, productId);
  if (!plannerSelections.value[key]) {
    plannerSelections.value[key] = {
      enabled: true,
      quantity: recommendedQty,
      price: ""
    };
  }
  return plannerSelections.value[key];
}

function syncPlannerSelections(groups: PurchaseRecommendationGroup[]) {
  const next: Record<string, { enabled: boolean; quantity: number; price: string }> = {};
  for (const group of groups) {
    for (const item of group.items) {
      const key = recommendationKey(group.supplierId, item.productId);
      next[key] = plannerSelections.value[key] ?? {
        enabled: true,
        quantity: item.recommendedQty,
        price: ""
      };
    }
  }
  plannerSelections.value = next;
}

function supplierLabel(group: PurchaseRecommendationGroup): string {
  if (group.supplierId) {
    const supplier = suppliers.value.find((item) => item.id === group.supplierId);
    if (supplier) {
      return `${supplier.name} (#${supplier.id})`;
    }
    return `${group.supplierName} (#${group.supplierId})`;
  }
  return `${group.supplierName} (без ID)`;
}

function roleHasPermission(role: string, permission: string): boolean {
  const list = roleDrafts.value[role] ?? [];
  return list.includes(permission);
}

function toggleRolePermission(role: string, permission: string) {
  const current = roleDrafts.value[role] ?? [];
  if (current.includes(permission)) {
    roleDrafts.value[role] = current.filter((item) => item !== permission);
    return;
  }
  roleDrafts.value[role] = [...current, permission];
}

async function createUser() {
  if (!newUser.value.username || !newUser.value.password || !newUser.value.role) {
    errorText.value = "Заповніть username, password і role";
    return;
  }
  try {
    await api.createUser(props.session.token, newUser.value);
    await loadAdminData();
    newUser.value.username = "";
    newUser.value.password = "";
  } catch (error) {
    handleError(error, "Помилка створення користувача");
  }
}

async function createCustomer() {
  if (!newCustomer.value.name.trim()) {
    errorText.value = "Вкажіть ім'я клієнта";
    return;
  }
  try {
    errorText.value = "";
    await api.createCustomer(props.session.token, newCustomer.value);
    newCustomer.value.name = "";
    newCustomer.value.phone = "";
    newCustomer.value.email = "";
    newCustomer.value.comment = "";
    await loadAdminData();
  } catch (error) {
    handleError(error, "Помилка створення клієнта");
  }
}

async function createCustomerReminder() {
  if (reminderForm.value.customerId <= 0) {
    errorText.value = "Оберіть клієнта";
    return;
  }
  if (!reminderForm.value.text.trim()) {
    errorText.value = "Вкажіть текст нагадування";
    return;
  }
  try {
    errorText.value = "";
    await api.createCustomerReminder(props.session.token, {
      customerId: reminderForm.value.customerId,
      text: reminderForm.value.text,
      dueAt: reminderForm.value.dueAt ? new Date(reminderForm.value.dueAt).toISOString() : undefined
    });
    reminderForm.value.text = "";
    reminderForm.value.dueAt = "";
    await loadAdminData();
  } catch (error) {
    handleError(error, "Помилка створення нагадування");
  }
}

async function completeCustomerReminder(reminderId: number) {
  try {
    errorText.value = "";
    await api.completeCustomerReminder(props.session.token, reminderId);
    await loadAdminData();
  } catch (error) {
    handleError(error, "Помилка завершення нагадування");
  }
}

function filteredServiceOrders() {
  return serviceOrders.value.filter((item) => {
    if (serviceOrderFilter.value.customerId > 0 && item.customerId !== serviceOrderFilter.value.customerId) {
      return false;
    }
    if (serviceOrderFilter.value.status !== "" && item.status !== serviceOrderFilter.value.status) {
      return false;
    }
    return true;
  });
}

function syncServiceOrderEditFormByOrderId() {
  const selected = serviceOrders.value.find((item) => item.id === serviceOrderEditForm.value.orderId);
  if (!selected) {
    return;
  }
  serviceOrderEditForm.value.productId = selected.productId ?? 0;
  serviceOrderEditForm.value.title = selected.title;
  serviceOrderEditForm.value.description = selected.description;
  serviceOrderEditForm.value.technician = selected.technician;
  serviceOrderEditForm.value.laborMin = selected.laborMin;
  serviceOrderEditForm.value.price = selected.price;
  serviceOrderEditForm.value.currency = selected.currency;
}

function selectedServiceOrderForPayment() {
  return serviceOrders.value.find((item) => item.id === serviceOrderPaymentForm.value.orderId) ?? null;
}

function serviceOrderActByOrderId(orderId: number) {
  return serviceOrderActs.value.find((doc) => doc.sourceServiceOrderId === orderId) ?? null;
}

async function createServiceOrder() {
  if (serviceOrderForm.value.customerId <= 0) {
    errorText.value = "Оберіть клієнта";
    return;
  }
  if (!serviceOrderForm.value.title.trim()) {
    errorText.value = "Вкажіть назву сервісного замовлення";
    return;
  }
  if (serviceOrderForm.value.price < 0) {
    errorText.value = "Ціна не може бути від'ємною";
    return;
  }
  if (serviceOrderForm.value.laborMin < 0) {
    errorText.value = "Тривалість робіт не може бути від'ємною";
    return;
  }
  try {
    errorText.value = "";
    await api.createServiceOrder(props.session.token, {
      customerId: serviceOrderForm.value.customerId,
      productId: serviceOrderForm.value.productId > 0 ? serviceOrderForm.value.productId : undefined,
      title: serviceOrderForm.value.title,
      description: serviceOrderForm.value.description,
      technician: serviceOrderForm.value.technician,
      laborMin: serviceOrderForm.value.laborMin,
      price: serviceOrderForm.value.price,
      currency: serviceOrderForm.value.currency
    });
    serviceOrderForm.value.title = "";
    serviceOrderForm.value.description = "";
    serviceOrderForm.value.technician = "";
    serviceOrderForm.value.laborMin = 0;
    serviceOrderForm.value.productId = 0;
    serviceOrderForm.value.price = 0;
    await loadAdminData();
  } catch (error) {
    handleError(error, "Помилка створення сервісного замовлення");
  }
}

async function updateServiceOrderStatus(orderId: number, status: ServiceOrderStatus) {
  try {
    errorText.value = "";
    await api.updateServiceOrderStatus(props.session.token, orderId, status);
    await loadAdminData();
  } catch (error) {
    handleError(error, "Помилка оновлення статусу сервісного замовлення");
  }
}

async function updateServiceOrderDetails() {
  if (serviceOrderEditForm.value.orderId <= 0) {
    errorText.value = "Оберіть сервісне замовлення";
    return;
  }
  if (!serviceOrderEditForm.value.title.trim()) {
    errorText.value = "Вкажіть назву сервісного замовлення";
    return;
  }
  if (serviceOrderEditForm.value.laborMin < 0 || serviceOrderEditForm.value.price < 0) {
    errorText.value = "Тривалість і ціна мають бути невід'ємними";
    return;
  }
  try {
    errorText.value = "";
    await api.updateServiceOrder(props.session.token, serviceOrderEditForm.value.orderId, {
      productId: serviceOrderEditForm.value.productId > 0 ? serviceOrderEditForm.value.productId : undefined,
      title: serviceOrderEditForm.value.title,
      description: serviceOrderEditForm.value.description,
      technician: serviceOrderEditForm.value.technician,
      laborMin: serviceOrderEditForm.value.laborMin,
      price: serviceOrderEditForm.value.price,
      currency: serviceOrderEditForm.value.currency
    });
    await loadAdminData();
  } catch (error) {
    handleError(error, "Помилка оновлення деталей сервісного замовлення");
  }
}

async function addServiceOrderPart() {
  if (serviceOrderPartForm.value.orderId <= 0) {
    errorText.value = "Оберіть сервісне замовлення";
    return;
  }
  if (serviceOrderPartForm.value.productId <= 0) {
    errorText.value = "Оберіть товар";
    return;
  }
  if (serviceOrderPartForm.value.quantity <= 0 || serviceOrderPartForm.value.price < 0) {
    errorText.value = "Вкажіть коректні quantity і price";
    return;
  }
  try {
    errorText.value = "";
    await api.addServiceOrderPart(props.session.token, serviceOrderPartForm.value.orderId, {
      productId: serviceOrderPartForm.value.productId,
      quantity: serviceOrderPartForm.value.quantity,
      price: serviceOrderPartForm.value.price
    });
    serviceOrderPartForm.value.quantity = 1;
    serviceOrderPartForm.value.price = 0;
    await loadAdminData();
  } catch (error) {
    handleError(error, "Помилка додавання запчастини");
  }
}

async function createServiceOrderPayment() {
  const order = selectedServiceOrderForPayment();
  if (!order) {
    errorText.value = "Оберіть сервісне замовлення";
    return;
  }
  if (serviceOrderPaymentForm.value.cashboxId <= 0) {
    errorText.value = "Оберіть касу";
    return;
  }
  if (serviceOrderPaymentForm.value.amount <= 0) {
    errorText.value = "Сума оплати має бути більшою за 0";
    return;
  }
  try {
    errorText.value = "";
    await api.createPayment(props.session.token, {
      serviceOrderId: order.id,
      cashboxId: serviceOrderPaymentForm.value.cashboxId,
      amount: serviceOrderPaymentForm.value.amount,
      currency: order.currency,
      method: serviceOrderPaymentForm.value.method,
      note: serviceOrderPaymentForm.value.note
    });
    serviceOrderPaymentForm.value.amount = 0;
    await loadAdminData();
  } catch (error) {
    handleError(error, "Помилка створення оплати ремонту");
  }
}

async function createServiceOrderAct(orderId: number) {
  const note = serviceOrderActNoteDraft.value[orderId] ?? "";
  try {
    errorText.value = "";
    await api.createServiceOrderActDocument(props.session.token, orderId, {
      note,
      autoPost: true
    });
    serviceOrderActNoteDraft.value[orderId] = "";
    await loadAdminData();
  } catch (error) {
    handleError(error, "Помилка створення акта виконаних робіт");
  }
}

async function downloadServiceOrderActPdf(orderId: number) {
  try {
    errorText.value = "";
    const blob = await api.serviceOrderActPdf(props.session.token, orderId);
    const url = window.URL.createObjectURL(blob);
    const link = document.createElement("a");
    link.href = url;
    link.download = `service-order-${orderId}-act.pdf`;
    link.click();
    window.URL.revokeObjectURL(url);
  } catch (error) {
    handleError(error, "Помилка завантаження PDF акта");
  }
}

async function cancelServiceOrderAct(orderId: number) {
  try {
    errorText.value = "";
    await api.cancelServiceOrderActDocument(props.session.token, orderId);
    await loadAdminData();
  } catch (error) {
    handleError(error, "Помилка скасування акта");
  }
}

async function saveRolePermissions(role: string) {
  try {
    await api.updateRolePermissions(props.session.token, role, roleDrafts.value[role] ?? []);
    await loadAdminData();
  } catch (error) {
    handleError(error, "Помилка збереження прав ролі");
  }
}

async function validateTemplate() {
  if (!templateForm.value.code || !templateForm.value.body) {
    errorText.value = "Вкажіть code та body шаблону";
    return;
  }
  try {
    errorText.value = "";
    templateValidation.value = await api.validateDocumentTemplate(props.session.token, {
      code: templateForm.value.code,
      body: templateForm.value.body,
      strict: templateStrict.value
    });
  } catch (error) {
    handleError(error, "Помилка валідації шаблону");
  }
}

async function previewTemplate() {
  if (!templateForm.value.code || !templateForm.value.body) {
    errorText.value = "Вкажіть code та body шаблону";
    return;
  }
  try {
    errorText.value = "";
    templatePreview.value = await api.previewDocumentTemplate(props.session.token, {
      code: templateForm.value.code,
      body: templateForm.value.body,
      strict: templateStrict.value
    });
    templateValidation.value = templatePreview.value.validation;
  } catch (error) {
    handleError(error, "Помилка preview шаблону");
  }
}

async function saveDocumentTemplate() {
  if (!templateForm.value.code || !templateForm.value.name || !templateForm.value.body) {
    errorText.value = "Заповніть code, name і body";
    return;
  }
  try {
    errorText.value = "";
    await api.upsertDocumentTemplate(props.session.token, {
      code: templateForm.value.code,
      name: templateForm.value.name,
      body: templateForm.value.body,
      isActive: templateForm.value.isActive
    });
    selectedTemplateCode.value = templateForm.value.code;
    await loadAdminData();
    await validateTemplate();
  } catch (error) {
    handleError(error, "Помилка збереження шаблону");
  }
}

async function refreshPlanner() {
  try {
    plannerResultText.value = "";
    recommendationGroups.value = await api.supplierOrderRecommendationsGrouped(props.session.token, 200);
    syncPlannerSelections(recommendationGroups.value);
  } catch (error) {
    handleError(error, "Помилка оновлення рекомендацій закупівлі");
  }
}

async function createOrdersFromPlanner() {
  try {
    const ordersPayload: PurchaseRecommendationCreateOrderRequest[] = [];
    for (const group of recommendationGroups.value) {
      if (!group.supplierId) {
        continue;
      }
      const items: Array<{ productId: number; quantity: number; price?: number }> = [];
      for (const item of group.items) {
        const key = recommendationKey(group.supplierId, item.productId);
        const selection = plannerSelections.value[key];
        if (!selection || !selection.enabled) {
          continue;
        }
        if (selection.quantity <= 0) {
          continue;
        }
        const line: { productId: number; quantity: number; price?: number } = {
          productId: item.productId,
          quantity: selection.quantity
        };
        const price = Number.parseFloat(selection.price);
        if (selection.price.trim() !== "" && Number.isFinite(price) && price >= 0) {
          line.price = price;
        }
        items.push(line);
      }
      if (items.length > 0) {
        ordersPayload.push({
          supplierId: group.supplierId,
          currency: plannerCurrency.value,
          items
        });
      }
    }
    if (ordersPayload.length === 0) {
      errorText.value = "Немає валідних позицій для створення замовлень";
      return;
    }
    const created = await api.createSupplierOrdersBulkFromRecommendations(props.session.token, {
      orders: ordersPayload
    });
    plannerResultText.value = `Створено замовлень: ${created.length}`;
    await refreshPlanner();
  } catch (error) {
    handleError(error, "Помилка bulk-створення замовлень з рекомендацій");
  }
}

async function refreshCashShifts() {
  try {
    cashShifts.value = await api.cashShifts(props.session.token);
  } catch (error) {
    handleError(error, "Помилка оновлення касових змін");
  }
}

async function refreshReceipts() {
  try {
    receipts.value = await api.receipts(props.session.token);
  } catch (error) {
    handleError(error, "Помилка оновлення фіскальних чеків");
  }
}

async function retryReceiptSend(receiptId: number) {
  try {
    errorText.value = "";
    receiptBulkResultText.value = "";
    await api.retryReceipt(props.session.token, receiptId);
    await refreshReceipts();
    receiptBulkResult.value = null;
    receiptBulkResultText.value = `Чек #${receiptId} — повторна відправка виконана успішно`;
  } catch (error) {
    handleError(error, "Помилка повторної відправки чека");
  }
}

async function retryReceiptsBulk() {
  if (receiptBulkRetryForm.value.limit <= 0) {
    errorText.value = "Ліміт має бути більшим за 0";
    return;
  }
  try {
    errorText.value = "";
    const result = await api.retryReceiptsBulk(props.session.token, {
      status: receiptBulkRetryForm.value.status === "" ? undefined : receiptBulkRetryForm.value.status,
      limit: receiptBulkRetryForm.value.limit
    });
    receiptBulkResult.value = result;
    receiptBulkResultText.value = `Масовий повтор: спроб=${result.attempted}, успішно=${result.succeeded}, помилок=${result.failed}`;
    await loadAdminData();
  } catch (error) {
    handleError(error, "Помилка масового retry чеків");
  }
}

async function enqueueReceiptRetryJob() {
  if (receiptBulkRetryForm.value.limit <= 0) {
    errorText.value = "Ліміт має бути більшим за 0";
    return;
  }
  try {
    errorText.value = "";
    const job = await api.enqueueReceiptRetryJob(props.session.token, {
      status: receiptBulkRetryForm.value.status === "" ? undefined : receiptBulkRetryForm.value.status,
      limit: receiptBulkRetryForm.value.limit
    });
    receiptJobResultText.value = `Retry job queued: #${job.id} (${job.jobType})`;
    await loadAdminData();
  } catch (error) {
    handleError(error, "Помилка постановки retry job");
  }
}

async function runReceiptRetryJobsNow() {
  try {
    errorText.value = "";
    const runResult = await api.runBackgroundJobs(props.session.token);
    const receiptJobs = runResult.processed.filter((job) => job.jobType === "receipt_retries");
    receiptJobResultText.value = `Jobs run: processed=${runResult.count}, receipt_jobs=${receiptJobs.length}`;
    await loadAdminData();
  } catch (error) {
    handleError(error, "Помилка запуску фонових job");
  }
}

async function enqueueReservationExpiryJob() {
  try {
    errorText.value = "";
    const job = await api.enqueueReservationExpiryJob(props.session.token);
    reservationJobResultText.value = `Reservation expiry job queued: #${job.id}`;
    await loadAdminData();
  } catch (error) {
    handleError(error, "Помилка постановки reservation expiry job");
  }
}

async function importPurchaseCsv() {
  if (purchaseCsvForm.value.supplierId <= 0) {
    errorText.value = "Оберіть постачальника для імпорту надходження";
    return;
  }
  if (purchaseCsvForm.value.csv.trim() === "") {
    errorText.value = "CSV надходження не може бути порожнім";
    return;
  }
  try {
    errorText.value = "";
    purchaseCsvResult.value = await api.importPurchaseCsv(props.session.token, {
      supplierId: purchaseCsvForm.value.supplierId,
      supplierOrderId: purchaseCsvForm.value.supplierOrderId > 0 ? purchaseCsvForm.value.supplierOrderId : undefined,
      currency: purchaseCsvForm.value.currency,
      csv: purchaseCsvForm.value.csv,
      note: purchaseCsvForm.value.note
    });
    await loadAdminData();
  } catch (error) {
    handleError(error, "Помилка імпорту надходження CSV");
  }
}

async function importDocumentCsv() {
  if (documentCsvForm.value.csv.trim() === "") {
    errorText.value = "CSV документа не може бути порожнім";
    return;
  }
  try {
    errorText.value = "";
    documentCsvResult.value = await api.importDocumentCsv(props.session.token, {
      type: documentCsvForm.value.type,
      warehouseId: documentCsvForm.value.warehouseId > 0 ? documentCsvForm.value.warehouseId : undefined,
      cashboxId: documentCsvForm.value.cashboxId > 0 ? documentCsvForm.value.cashboxId : undefined,
      currency: documentCsvForm.value.currency,
      total: documentCsvForm.value.total,
      csv: documentCsvForm.value.csv,
      note: documentCsvForm.value.note
    });
    await loadAdminData();
  } catch (error) {
    handleError(error, "Помилка імпорту документа CSV");
  }
}

async function openCashShift() {
  if (openShiftForm.value.cashboxId <= 0) {
    errorText.value = "Оберіть касу для відкриття зміни";
    return;
  }
  try {
    errorText.value = "";
    await api.openCashShift(props.session.token, {
      cashboxId: openShiftForm.value.cashboxId,
      note: openShiftForm.value.note
    });
    openShiftForm.value.note = "";
    await loadAdminData();
  } catch (error) {
    handleError(error, "Помилка відкриття зміни");
  }
}

async function createCashOperation() {
  if (cashOperationForm.value.cashboxId <= 0 || cashOperationForm.value.amount <= 0) {
    errorText.value = "Оберіть касу та суму касової операції";
    return;
  }
  try {
    errorText.value = "";
    await api.createCashOperation(props.session.token, cashOperationForm.value);
    cashOperationForm.value.amount = 0;
    await loadAdminData();
  } catch (error) {
    handleError(error, "Помилка створення касової операції");
  }
}

async function closeCashShift(shiftId: number) {
  try {
    errorText.value = "";
    await api.closeCashShift(props.session.token, shiftId, { note: "closed from admin panel" });
    await loadAdminData();
  } catch (error) {
    handleError(error, "Помилка закриття зміни");
  }
}

async function loadCustomerReturnAvailability() {
  if (customerReturnForm.value.saleId <= 0) {
    errorText.value = "Вкажіть коректний saleId";
    return;
  }
  try {
    errorText.value = "";
    customerReturnAvailability.value = await api.customerReturnAvailability(props.session.token, customerReturnForm.value.saleId);
    customerReturnQtyDraft.value = {};
    for (const item of customerReturnAvailability.value.items) {
      customerReturnQtyDraft.value[item.productId] = item.availableQty;
    }
  } catch (error) {
    handleError(error, "Помилка завантаження доступних позицій повернення покупця");
  }
}

function fillMaxCustomerReturnQty() {
  if (!customerReturnAvailability.value) {
    return;
  }
  for (const item of customerReturnAvailability.value.items) {
    customerReturnQtyDraft.value[item.productId] = item.availableQty;
  }
}

function clearCustomerReturnQty() {
  if (!customerReturnAvailability.value) {
    return;
  }
  for (const item of customerReturnAvailability.value.items) {
    customerReturnQtyDraft.value[item.productId] = 0;
  }
}

async function loadSupplierReturnAvailability() {
  if (supplierReturnForm.value.purchaseId <= 0) {
    errorText.value = "Вкажіть коректний purchaseId";
    return;
  }
  try {
    errorText.value = "";
    supplierReturnAvailability.value = await api.supplierReturnAvailability(props.session.token, supplierReturnForm.value.purchaseId);
    supplierReturnQtyDraft.value = {};
    for (const item of supplierReturnAvailability.value.items) {
      supplierReturnQtyDraft.value[item.productId] = item.availableQty;
    }
  } catch (error) {
    handleError(error, "Помилка завантаження доступних позицій повернення постачальнику");
  }
}

function fillMaxSupplierReturnQty() {
  if (!supplierReturnAvailability.value) {
    return;
  }
  for (const item of supplierReturnAvailability.value.items) {
    supplierReturnQtyDraft.value[item.productId] = item.availableQty;
  }
}

function clearSupplierReturnQty() {
  if (!supplierReturnAvailability.value) {
    return;
  }
  for (const item of supplierReturnAvailability.value.items) {
    supplierReturnQtyDraft.value[item.productId] = 0;
  }
}

function selectedReturnItems(
  availability: ReturnAvailability | null,
  qtyDraft: Record<number, number>
): DocumentItem[] {
  if (!availability) {
    return [];
  }
  const items: DocumentItem[] = [];
  for (const item of availability.items) {
    const requested = Math.max(0, Math.floor(qtyDraft[item.productId] ?? 0));
    const quantity = Math.min(requested, item.availableQty);
    if (quantity <= 0) {
      continue;
    }
    items.push({
      productId: item.productId,
      quantity,
      price: item.price
    });
  }
  return items;
}

async function createCustomerReturnDocument() {
  if (!customerReturnAvailability.value) {
    errorText.value = "Спочатку завантажте доступні позиції повернення";
    return;
  }
  if (customerReturnForm.value.warehouseId <= 0) {
    errorText.value = "Оберіть склад";
    return;
  }
  const items = selectedReturnItems(customerReturnAvailability.value, customerReturnQtyDraft.value);
  if (items.length === 0) {
    errorText.value = "Оберіть хоча б одну позицію з quantity > 0";
    return;
  }
  try {
    errorText.value = "";
    const doc = await api.createCustomerReturnDocument(props.session.token, {
      saleId: customerReturnForm.value.saleId,
      warehouseId: customerReturnForm.value.warehouseId,
      currency: customerReturnAvailability.value.currency,
      items,
      note: customerReturnForm.value.note
    });
    returnResultText.value = `Створено документ повернення від покупця: ${doc.number}`;
    customerReturnForm.value.note = "";
    await loadCustomerReturnAvailability();
    await loadAdminData();
  } catch (error) {
    handleError(error, "Помилка створення документа повернення від покупця");
  }
}

async function createSupplierReturnDocument() {
  if (!supplierReturnAvailability.value) {
    errorText.value = "Спочатку завантажте доступні позиції повернення";
    return;
  }
  if (supplierReturnForm.value.warehouseId <= 0) {
    errorText.value = "Оберіть склад";
    return;
  }
  const items = selectedReturnItems(supplierReturnAvailability.value, supplierReturnQtyDraft.value);
  if (items.length === 0) {
    errorText.value = "Оберіть хоча б одну позицію з quantity > 0";
    return;
  }
  try {
    errorText.value = "";
    const doc = await api.createSupplierReturnDocument(props.session.token, {
      purchaseId: supplierReturnForm.value.purchaseId,
      warehouseId: supplierReturnForm.value.warehouseId,
      currency: supplierReturnAvailability.value.currency,
      items,
      note: supplierReturnForm.value.note
    });
    returnResultText.value = `Створено документ повернення постачальнику: ${doc.number}`;
    supplierReturnForm.value.note = "";
    await loadSupplierReturnAvailability();
    await loadAdminData();
  } catch (error) {
    handleError(error, "Помилка створення документа повернення постачальнику");
  }
}

async function postReturnDocument(documentId: number) {
  try {
    errorText.value = "";
    const doc = await api.postDocument(props.session.token, documentId);
    returnResultText.value = `Документ ${doc.number} проведено`;
    await loadAdminData();
  } catch (error) {
    handleError(error, "Помилка проведення return документа");
  }
}

async function importProductsCsv() {
  if (productsCsvForm.value.csv.trim() === "") {
    errorText.value = "CSV не може бути порожнім";
    return;
  }
  try {
    errorText.value = "";
    productsCsvResult.value = await api.importProductsCsv(props.session.token, {
      csv: productsCsvForm.value.csv,
      updateExisting: productsCsvForm.value.updateExisting
    });
    await loadAdminData();
  } catch (error) {
    handleError(error, "Помилка імпорту CSV");
  }
}

async function exportProductsCsv() {
  try {
    errorText.value = "";
    const blob = await api.exportProductsCsv(props.session.token, true);
    const url = window.URL.createObjectURL(blob);
    const link = document.createElement("a");
    link.href = url;
    link.download = "products.csv";
    link.click();
    window.URL.revokeObjectURL(url);
  } catch (error) {
    handleError(error, "Помилка експорту CSV");
  }
}

async function exportProductsXlsx() {
  try {
    errorText.value = "";
    const blob = await api.exportProductsXlsx(props.session.token, true);
    const url = window.URL.createObjectURL(blob);
    const link = document.createElement("a");
    link.href = url;
    link.download = "products.xlsx";
    link.click();
    window.URL.revokeObjectURL(url);
  } catch (error) {
    handleError(error, "Помилка експорту XLSX");
  }
}

async function importProductsXlsx() {
  if (!productsXlsxFile.value) {
    errorText.value = "Оберіть XLSX файл для імпорту";
    return;
  }
  try {
    errorText.value = "";
    productsCsvResult.value = await api.importProductsXlsx(props.session.token, {
      file: productsXlsxFile.value,
      updateExisting: productsCsvForm.value.updateExisting
    });
    await loadAdminData();
  } catch (error) {
    handleError(error, "Помилка імпорту XLSX");
  }
}

async function applyBulkPriceUpdate() {
  if (!Number.isFinite(bulkPriceForm.value.value) || bulkPriceForm.value.value === 0) {
    errorText.value = "Вкажіть ненульове value для масового оновлення";
    return;
  }
  try {
    errorText.value = "";
    const result = await api.bulkUpdateProductPrices(props.session.token, bulkPriceForm.value);
    bulkPriceResultText.value = `Оновлено товарів: ${result.updated}`;
    await loadAdminData();
  } catch (error) {
    handleError(error, "Помилка масового оновлення цін");
  }
}

async function generateProductBarcode(productId: number) {
  try {
    await api.generateProductBarcode(props.session.token, productId);
    await loadAdminData();
  } catch (error) {
    handleError(error, "Не вдалося згенерувати штрихкод");
  }
}

async function archiveProduct(productId: number, archived: boolean) {
  try {
    await api.archiveProduct(props.session.token, productId, archived);
    await loadAdminData();
  } catch (error) {
    handleError(error, "Не вдалося змінити статус архіву товару");
  }
}

function filteredStockMovements() {
  return stockMovements.value.filter((movement) => {
    if (stockMovementFilter.value.productId > 0 && movement.productId !== stockMovementFilter.value.productId) {
      return false;
    }
    if (
      stockMovementFilter.value.warehouseId > 0 &&
      movement.fromWarehouseId !== stockMovementFilter.value.warehouseId &&
      movement.toWarehouseId !== stockMovementFilter.value.warehouseId
    ) {
      return false;
    }
    return true;
  });
}

async function mergeDuplicateProducts() {
  if (mergeProductsForm.value.targetProductId <= 0) {
    errorText.value = "Вкажіть targetProductId";
    return;
  }
  const sourceIds = mergeProductsForm.value.sourceProductIdsRaw
    .split(",")
    .map((item) => Number.parseInt(item.trim(), 10))
    .filter((value) => Number.isFinite(value) && value > 0);
  if (sourceIds.length === 0) {
    errorText.value = "Вкажіть sourceProductIds через кому";
    return;
  }
  try {
    errorText.value = "";
    const result = await api.mergeDuplicateProducts(props.session.token, {
      targetProductId: mergeProductsForm.value.targetProductId,
      sourceProductIds: sourceIds
    });
    mergeProductsResultText.value = `Об'єднано в target #${result.targetProductId}: ${result.mergedProductIds.join(", ")}`;
    await loadAdminData();
  } catch (error) {
    handleError(error, "Помилка об'єднання дублів");
  }
}

watch(selectedTemplateCode, (nextCode) => {
  syncTemplateFormByCode(nextCode);
});

watch(
  () => serviceOrderEditForm.value.orderId,
  () => {
    syncServiceOrderEditFormByOrderId();
  }
);

watch(
  () => serviceOrderPaymentForm.value.orderId,
  () => {
    const order = selectedServiceOrderForPayment();
    if (!order) {
      return;
    }
    serviceOrderPaymentForm.value.amount = Number(order.debt.toFixed(2));
    const matchedCashbox = cashboxes.value.find((item) => item.currency === order.currency);
    if (matchedCashbox) {
      serviceOrderPaymentForm.value.cashboxId = matchedCashbox.id;
    }
  }
);

const adminTab = ref('audit');

onMounted(loadAdminData);
</script>

<template>
  <main class="page-content">
    <div class="page-header">
      <h2>Адміністратор</h2>
    </div>
    <p v-if="errorText" class="error-text" style="margin-bottom:0.75rem">{{ errorText }}</p>
    <p v-if="isLoading" class="subtle" style="margin-bottom:0.75rem">Оновлення даних...</p>

    <div class="tab-row" style="margin-bottom:1.5rem">
      <button :class="['tab-button', adminTab==='audit'&&'tab-button--active']" @click="adminTab='audit'">Журнал</button>
      <button :class="['tab-button', adminTab==='users'&&'tab-button--active']" @click="adminTab='users'">Користувачі</button>
      <button :class="['tab-button', adminTab==='repairs'&&'tab-button--active']" @click="adminTab='repairs'">Ремонти</button>
      <button :class="['tab-button', adminTab==='products'&&'tab-button--active']" @click="adminTab='products'">Товари</button>
      <button :class="['tab-button', adminTab==='documents'&&'tab-button--active']" @click="adminTab='documents'">Документи</button>
      <button :class="['tab-button', adminTab==='procurement'&&'tab-button--active']" @click="adminTab='procurement'">Закупівлі</button>
      <button :class="['tab-button', adminTab==='finance'&&'tab-button--active']" @click="adminTab='finance'">Фінанси</button>
      <button :class="['tab-button', adminTab==='returns'&&'tab-button--active']" @click="adminTab='returns'">Повернення</button>
    </div>

    <section v-if="adminTab==='audit'" class="panel">
      <h2>Журнал дій</h2>
      <div class="chip-row">
        <label>
          Фільтр по дії
          <select v-model="auditFilter.action">
            <option value="">Усі</option>
            <option value="service_order.status.update">service_order.status.update</option>
            <option value="service_order.reopen">service_order.reopen</option>
            <option value="service_order.auto_act.create">service_order.auto_act.create</option>
            <option v-for="action in auditActionsForFilter()" :key="`audit-action-${action}`" :value="action">
              {{ action }}
            </option>
          </select>
        </label>
        <label>
          Пошук
          <input v-model="auditFilter.search" placeholder="користувач / дія / деталі" />
        </label>
        <label class="permission-item">
          <input v-model="auditFilter.onlyServiceLifecycle" type="checkbox" />
          <span>Лише lifecycle ремонтів</span>
        </label>
        <button type="button" class="ghost-button" @click="resetAuditFilter">Скинути фільтр</button>
      </div>
      <div class="chip-row">
        <span class="chip chip--required">status updates: {{ auditCountByAction("service_order.status.update") }}</span>
        <span class="chip chip--warn">reopen: {{ auditCountByAction("service_order.reopen") }}</span>
        <span class="chip chip--ok">auto acts: {{ auditCountByAction("service_order.auto_act.create") }}</span>
        <span class="chip">lifecycle total: {{ serviceLifecycleAuditCount() }}</span>
        <span class="chip">shown: {{ filteredAuditLogs().length }} / {{ auditLogs.length }}</span>
      </div>
      <table>
        <thead>
          <tr>
            <th>ID</th>
            <th>Користувач</th>
            <th>Дія</th>
            <th>Об'єкт</th>
            <th>Деталі</th>
            <th>Коли</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="log in filteredAuditLogs()" :key="log.id">
            <td>{{ log.id }}</td>
            <td>{{ log.user }}</td>
            <td>
              <span :class="auditActionClass(log.action)">{{ auditActionLabel(log.action) }}</span>
            </td>
            <td>{{ log.entity }}</td>
            <td>{{ log.details }}</td>
            <td>{{ new Date(log.createdAt).toLocaleString() }}</td>
          </tr>
        </tbody>
      </table>
      <p v-if="filteredAuditLogs().length === 0" class="subtle">За поточним фільтром записів не знайдено.</p>
    </section>

    <section v-if="adminTab==='audit'" class="panel">
      <h2>Фіскальні чеки</h2>
      <div class="chip-row">
        <label>
          Sale
          <select v-model.number="receiptFilter.saleId">
            <option :value="0">Усі sale</option>
            <option v-for="sale in sales" :key="`receipt-sale-filter-${sale.id}`" :value="sale.id">
              #{{ sale.id }} · {{ sale.total.toFixed(2) }} {{ sale.currency }}
            </option>
          </select>
        </label>
        <label>
          Статус
          <select v-model="receiptFilter.status">
            <option value="">Усі</option>
            <option value="pending">Очікує</option>
            <option value="sent">Надіслано</option>
            <option value="failed">Помилка</option>
          </select>
        </label>
        <label>
          Bulk status
          <select v-model="receiptBulkRetryForm.status">
            <option value="">pending + failed</option>
            <option value="pending">Тільки очікуючі</option>
            <option value="failed">Тільки помилкові</option>
          </select>
        </label>
        <label>
          Bulk limit
          <input v-model.number="receiptBulkRetryForm.limit" min="1" max="200" type="number" />
        </label>
        <button type="button" class="ghost-button" @click="refreshReceipts">Оновити чеки</button>
        <button type="button" class="ghost-button" @click="retryReceiptsBulk">Повторити масово</button>
        <button type="button" class="ghost-button" @click="enqueueReceiptRetryJob">Поставити в чергу</button>
        <button type="button" class="ghost-button" @click="runReceiptRetryJobsNow">Запустити зараз</button>
        <button
          type="button"
          class="ghost-button"
          @click="
            receiptFilter.saleId = 0;
            receiptFilter.status = '';
          "
        >
          Скинути фільтри
        </button>
      </div>
      <p v-if="receiptBulkResultText" class="ok-text">{{ receiptBulkResultText }}</p>
      <p v-if="receiptJobResultText" class="ok-text">{{ receiptJobResultText }}</p>
      <div class="chip-row">
        <span class="chip chip--required">pending: {{ receipts.filter((item) => item.status === "pending").length }}</span>
        <span class="chip chip--ok">sent: {{ receipts.filter((item) => item.status === "sent").length }}</span>
        <span class="chip chip--warn">failed: {{ receipts.filter((item) => item.status === "failed").length }}</span>
        <span class="chip">shown: {{ filteredReceipts().length }} / {{ receipts.length }}</span>
      </div>
      <div v-if="receiptBulkResult" class="chip-row">
        <span class="chip">last attempted: {{ receiptBulkResult.attempted }}</span>
        <span class="chip chip--ok">last succeeded: {{ receiptBulkResult.succeeded }}</span>
        <span class="chip chip--warn">last failed: {{ receiptBulkResult.failed }}</span>
      </div>
      <table>
        <thead>
          <tr>
            <th>ID</th>
            <th>Продаж</th>
            <th>Статус</th>
            <th>Провайдер</th>
            <th>Зовнішній</th>
            <th>Фіскальний</th>
            <th>QR</th>
            <th>Помилка</th>
            <th>Надіслано</th>
            <th>Дія</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="receipt in filteredReceipts()" :key="receipt.id">
            <td>{{ receipt.id }}</td>
            <td>#{{ receipt.saleId }}</td>
            <td>
              <span :class="receiptStatusClass(receipt.status)">{{ receiptStatusLabel(receipt.status) }}</span>
            </td>
            <td>{{ receipt.provider }}</td>
            <td>{{ receipt.externalId || "-" }}</td>
            <td>{{ receipt.fiscalNumber || "-" }}</td>
            <td>
              <a v-if="receipt.qrUrl" :href="receipt.qrUrl" rel="noreferrer" target="_blank">QR</a>
              <span v-else>-</span>
            </td>
            <td>{{ receipt.errorMessage || "-" }}</td>
            <td>{{ receipt.sentAt ? new Date(receipt.sentAt).toLocaleString() : "-" }}</td>
            <td>
              <button
                v-if="receipt.status !== 'sent'"
                type="button"
                class="ghost-button"
                title="Повторно надіслати цей чек до Checkbox"
                @click="retryReceiptSend(receipt.id)"
              >
                Повторити
              </button>
            </td>
          </tr>
        </tbody>
      </table>
      <p v-if="filteredReceipts().length === 0" class="subtle">Чеки не знайдено за поточним фільтром.</p>
    </section>

    <section v-if="adminTab==='users'" class="panel">
      <article class="panel">
        <h2>Користувачі</h2>
        <form class="grid" @submit.prevent="createUser">
          <label>Username <input v-model="newUser.username" /></label>
          <label>Пароль <input v-model="newUser.password" type="password" /></label>
          <label>
            Роль
            <select v-model="newUser.role">
              <option v-for="role in rolePermissions" :key="role.role" :value="role.role">
                {{ role.role }}
              </option>
            </select>
          </label>
          <button type="submit">Додати користувача</button>
        </form>
        <table>
          <thead>
            <tr>
              <th>Логін</th>
              <th>Роль</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="user in adminUsers" :key="user.username">
              <td>{{ user.username }}</td>
              <td>{{ user.role }}</td>
            </tr>
          </tbody>
        </table>
      </article>

      <article v-if="adminTab==='users'" class="panel">
        <h2>Права ролей</h2>
        <div v-for="role in rolePermissions" :key="role.role" class="grid">
          <strong>{{ role.role }}</strong>
          <div class="chip-row">
            <label v-for="permission in allPermissions" :key="`${role.role}-${permission}`" class="permission-item">
              <input
                :checked="roleHasPermission(role.role, permission)"
                type="checkbox"
                @change="toggleRolePermission(role.role, permission)"
              />
              <span>{{ permission }}</span>
            </label>
          </div>
          <button type="button" @click="saveRolePermissions(role.role)">Зберегти права ролі</button>
        </div>
      </article>
    </section>

    <section v-if="adminTab==='users'" class="panel">
      <h2>Клієнти та нагадування</h2>
      <div class="panel-grid">
        <article class="panel">
          <h3>Новий клієнт</h3>
          <form class="grid" @submit.prevent="createCustomer">
            <label>Ім'я <input v-model="newCustomer.name" required /></label>
            <label>Телефон <input v-model="newCustomer.phone" /></label>
            <label>Email <input v-model="newCustomer.email" type="email" /></label>
            <label>Коментар <input v-model="newCustomer.comment" /></label>
            <button type="submit">Додати клієнта</button>
          </form>
        </article>

        <article class="panel">
          <h3>Нове нагадування</h3>
          <form class="grid" @submit.prevent="createCustomerReminder">
            <label>
              Клієнт
              <select v-model.number="reminderForm.customerId">
                <option :value="0">Оберіть клієнта</option>
                <option v-for="customer in customers" :key="`reminder-customer-${customer.id}`" :value="customer.id">
                  {{ customer.name }} (#{{ customer.id }})
                </option>
              </select>
            </label>
            <label>Текст <input v-model="reminderForm.text" required /></label>
            <label>Due at <input v-model="reminderForm.dueAt" type="datetime-local" /></label>
            <button type="submit">Створити нагадування</button>
          </form>
        </article>
      </div>

      <div class="chip-row">
        <label>
          Пошук клієнтів
          <input v-model="customerSearch" placeholder="ім'я / телефон / email" />
        </label>
      </div>

      <h3>Клієнти</h3>
      <table>
        <thead>
          <tr>
            <th>ID</th>
            <th>Ім'я</th>
            <th>Телефон</th>
            <th>Email</th>
            <th>Коментар</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="customer in filteredCustomers()" :key="`crm-customer-${customer.id}`">
            <td>{{ customer.id }}</td>
            <td>{{ customer.name }}</td>
            <td>{{ customer.phone || "-" }}</td>
            <td>{{ customer.email || "-" }}</td>
            <td>{{ customer.comment || "-" }}</td>
          </tr>
        </tbody>
      </table>
      <p v-if="filteredCustomers().length === 0" class="subtle">Клієнтів не знайдено.</p>

      <h3>Нагадування</h3>
      <table>
        <thead>
          <tr>
            <th>ID</th>
            <th>Клієнт ID</th>
            <th>Текст</th>
            <th>Статус</th>
            <th>Термін</th>
            <th>Дія</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="item in customerReminders" :key="`crm-reminder-${item.id}`">
            <td>{{ item.id }}</td>
            <td>{{ item.customerId }}</td>
            <td>{{ item.text }}</td>
            <td>{{ item.status }}</td>
            <td>{{ item.dueAt ?? "-" }}</td>
            <td>
              <button
                v-if="item.status === 'pending'"
                type="button"
                class="ghost-button"
                @click="completeCustomerReminder(item.id)"
              >
                Виконано
              </button>
            </td>
          </tr>
        </tbody>
      </table>
      <p v-if="customerReminders.length === 0" class="subtle">Нагадувань поки немає.</p>
    </section>

    <section v-if="adminTab==='repairs'" class="panel">
      <h2>Сервісні замовлення (ремонти)</h2>
      <div class="panel-grid">
        <article class="panel">
          <h3>Нове сервісне замовлення</h3>
          <form class="grid" @submit.prevent="createServiceOrder">
            <label>
              Клієнт
              <select v-model.number="serviceOrderForm.customerId">
                <option :value="0">Оберіть клієнта</option>
                <option v-for="customer in customers" :key="`service-customer-${customer.id}`" :value="customer.id">
                  {{ customer.name }} (#{{ customer.id }})
                </option>
              </select>
            </label>
            <label>
              Товар (опц.)
              <select v-model.number="serviceOrderForm.productId">
                <option :value="0">Без прив'язки до товару</option>
                <option v-for="product in products" :key="`service-product-${product.id}`" :value="product.id">
                  {{ product.name }} (#{{ product.id }})
                </option>
              </select>
            </label>
            <label>Назва <input v-model="serviceOrderForm.title" required /></label>
            <label>Опис <input v-model="serviceOrderForm.description" /></label>
            <label>Майстер <input v-model="serviceOrderForm.technician" placeholder="Ім'я майстра" /></label>
            <div class="chip-row">
              <label>
                Роботи, хв
                <input v-model.number="serviceOrderForm.laborMin" type="number" min="0" step="1" />
              </label>
              <label>
                Ціна
                <input v-model.number="serviceOrderForm.price" type="number" min="0" step="0.01" />
              </label>
              <label>
                Валюта
                <select v-model="serviceOrderForm.currency">
                  <option value="UAH">UAH</option>
                  <option value="USD">USD</option>
                  <option value="EUR">EUR</option>
                </select>
              </label>
            </div>
            <button type="submit">Створити сервісне замовлення</button>
          </form>
        </article>

        <article class="panel">
          <h3>Оновити деталі</h3>
          <form class="grid" @submit.prevent="updateServiceOrderDetails">
            <label>
              Замовлення
              <select v-model.number="serviceOrderEditForm.orderId">
                <option :value="0">Оберіть замовлення</option>
                <option v-for="item in serviceOrders" :key="`service-edit-${item.id}`" :value="item.id">
                  #{{ item.id }} - {{ item.title }}
                </option>
              </select>
            </label>
            <label>
              Товар (опц.)
              <select v-model.number="serviceOrderEditForm.productId">
                <option :value="0">Без прив'язки до товару</option>
                <option v-for="product in products" :key="`service-edit-product-${product.id}`" :value="product.id">
                  {{ product.name }} (#{{ product.id }})
                </option>
              </select>
            </label>
            <label>Назва <input v-model="serviceOrderEditForm.title" required /></label>
            <label>Опис <input v-model="serviceOrderEditForm.description" /></label>
            <label>Майстер <input v-model="serviceOrderEditForm.technician" /></label>
            <div class="chip-row">
              <label>
                Роботи, хв
                <input v-model.number="serviceOrderEditForm.laborMin" type="number" min="0" step="1" />
              </label>
              <label>
                Ціна
                <input v-model.number="serviceOrderEditForm.price" type="number" min="0" step="0.01" />
              </label>
              <label>
                Валюта
                <select v-model="serviceOrderEditForm.currency">
                  <option value="UAH">UAH</option>
                  <option value="USD">USD</option>
                  <option value="EUR">EUR</option>
                </select>
              </label>
            </div>
            <button type="submit">Зберегти деталі</button>
          </form>
        </article>

        <article class="panel">
          <h3>Додати запчастину</h3>
          <form class="grid" @submit.prevent="addServiceOrderPart">
            <label>
              Замовлення
              <select v-model.number="serviceOrderPartForm.orderId">
                <option :value="0">Оберіть замовлення</option>
                <option v-for="item in serviceOrders" :key="`service-part-order-${item.id}`" :value="item.id">
                  #{{ item.id }} - {{ item.title }}
                </option>
              </select>
            </label>
            <label>
              Товар
              <select v-model.number="serviceOrderPartForm.productId">
                <option :value="0">Оберіть товар</option>
                <option v-for="product in products" :key="`service-part-product-${product.id}`" :value="product.id">
                  {{ product.name }} (#{{ product.id }})
                </option>
              </select>
            </label>
            <div class="chip-row">
              <label>
                Кількість
                <input v-model.number="serviceOrderPartForm.quantity" type="number" min="1" step="1" />
              </label>
              <label>
                Ціна
                <input v-model.number="serviceOrderPartForm.price" type="number" min="0" step="0.01" />
              </label>
            </div>
            <button type="submit">Додати запчастину</button>
          </form>
        </article>

        <article class="panel">
          <h3>Оплата ремонту</h3>
          <form class="grid" @submit.prevent="createServiceOrderPayment">
            <label>
              Замовлення
              <select v-model.number="serviceOrderPaymentForm.orderId">
                <option :value="0">Оберіть замовлення</option>
                <option v-for="item in serviceOrders" :key="`service-payment-order-${item.id}`" :value="item.id">
                  #{{ item.id }} - {{ item.title }} (борг {{ item.debt.toFixed(2) }} {{ item.currency }})
                </option>
              </select>
            </label>
            <label>
              Каса
              <select v-model.number="serviceOrderPaymentForm.cashboxId">
                <option :value="0">Оберіть касу</option>
                <option v-for="cashbox in cashboxes" :key="`service-payment-cashbox-${cashbox.id}`" :value="cashbox.id">
                  {{ cashbox.name }} ({{ cashbox.currency }})
                </option>
              </select>
            </label>
            <div class="chip-row">
              <label>
                Сума
                <input v-model.number="serviceOrderPaymentForm.amount" type="number" min="0.01" step="0.01" />
              </label>
              <label>
                Метод
                <select v-model="serviceOrderPaymentForm.method">
                  <option value="cash">Готівка</option>
                  <option value="card">Картка</option>
                  <option value="bank">Банк</option>
                  <option value="virtual">virtual</option>
                </select>
              </label>
            </div>
            <label>Примітка <input v-model="serviceOrderPaymentForm.note" /></label>
            <button type="submit">Провести оплату</button>
          </form>
        </article>
      </div>

      <div class="chip-row">
        <label>
          Клієнт
          <select v-model.number="serviceOrderFilter.customerId">
            <option :value="0">Всі клієнти</option>
            <option v-for="customer in customers" :key="`service-filter-${customer.id}`" :value="customer.id">
              {{ customer.name }} (#{{ customer.id }})
            </option>
          </select>
        </label>
        <label>
          Статус
          <select v-model="serviceOrderFilter.status">
            <option value="">Всі</option>
            <option value="new">new</option>
            <option value="in_progress">in_progress</option>
            <option value="done">done</option>
            <option value="cancelled">cancelled</option>
          </select>
        </label>
      </div>

      <table>
        <thead>
          <tr>
            <th>ID</th>
            <th>Клієнт ID</th>
            <th>Товар ID</th>
            <th>Назва</th>
            <th>Майстер</th>
            <th>Статус</th>
            <th>Роботи</th>
            <th>Запчастини</th>
            <th>Всього</th>
            <th>Оплачено</th>
            <th>Борг</th>
            <th>Оновлено</th>
            <th>Дії</th>
          </tr>
        </thead>
        <tbody>
          <template v-for="item in filteredServiceOrders()" :key="`service-order-group-${item.id}`">
            <tr>
            <td>{{ item.id }}</td>
            <td>{{ item.customerId }}</td>
            <td>{{ item.productId ?? "-" }}</td>
            <td>
              <strong>{{ item.title }}</strong>
              <div class="subtle">{{ item.description || "-" }}</div>
            </td>
            <td>{{ item.technician || "-" }}</td>
            <td>{{ item.status }}</td>
            <td>{{ item.laborMin }} хв</td>
            <td>
              {{ item.partsTotal.toFixed(2) }} {{ item.currency }}
              <div class="subtle">позицій: {{ item.parts.length }}</div>
            </td>
            <td>{{ item.total.toFixed(2) }} {{ item.currency }}</td>
            <td>{{ item.paid.toFixed(2) }} {{ item.currency }}</td>
            <td>{{ item.debt.toFixed(2) }} {{ item.currency }}</td>
            <td>{{ item.updatedAt }}</td>
            <td class="chip-row">
              <button
                v-if="serviceOrderActByOrderId(item.id)"
                type="button"
                class="ghost-button"
                @click="downloadServiceOrderActPdf(item.id)"
              >
                PDF акта
              </button>
              <button
                v-if="item.status === 'done' && serviceOrderActByOrderId(item.id)"
                type="button"
                class="ghost-button"
                @click="cancelServiceOrderAct(item.id)"
              >
                Скасувати акт
              </button>
              <button
                v-if="item.status === 'done' && !serviceOrderActByOrderId(item.id)"
                type="button"
                class="ghost-button"
                @click="createServiceOrderAct(item.id)"
              >
                Створити акт
              </button>
              <button
                v-if="item.status === 'done' && !serviceOrderActByOrderId(item.id)"
                type="button"
                class="ghost-button"
                @click="updateServiceOrderStatus(item.id, 'in_progress')"
              >
                Перевідкрити
              </button>
              <button
                v-if="item.status === 'new'"
                type="button"
                class="ghost-button"
                @click="updateServiceOrderStatus(item.id, 'in_progress')"
              >
                В роботу
              </button>
              <button
                v-if="item.status === 'new' || item.status === 'in_progress'"
                type="button"
                class="ghost-button"
                @click="updateServiceOrderStatus(item.id, 'cancelled')"
              >
                Скасувати
              </button>
              <button
                v-if="item.status === 'in_progress'"
                type="button"
                class="ghost-button"
                @click="updateServiceOrderStatus(item.id, 'done')"
              >
                Завершити
              </button>
            </td>
            </tr>
            <tr>
              <td colspan="13" class="subtle">
                Запчастини:
                <span v-if="item.parts.length === 0"> немає</span>
                <span v-else>
                  {{
                    item.parts
                      .map((part) => `product #${part.productId} x${part.quantity} @ ${part.price.toFixed(2)}`)
                      .join("; ")
                  }}
                </span>
                <span v-if="serviceOrderActByOrderId(item.id)">
                  | Акт: #{{ serviceOrderActByOrderId(item.id)?.id }} ({{ serviceOrderActByOrderId(item.id)?.status }})
                </span>
                <span v-else-if="item.status === 'done'">
                  | Примітка до акта:
                  <input
                    v-model="serviceOrderActNoteDraft[item.id]"
                    class="inline-note-input"
                    placeholder="примітка до акту"
                  />
                </span>
              </td>
            </tr>
          </template>
        </tbody>
      </table>
      <p v-if="filteredServiceOrders().length === 0" class="subtle">Сервісних замовлень поки немає.</p>
    </section>

    <section v-if="adminTab==='products'" class="panel">
      <h2>Номенклатура товарів</h2>
      <table v-if="products.length > 0">
        <thead>
          <tr>
            <th>ID</th>
            <th>Назва</th>
            <th>SKU</th>
            <th>Штрихкод</th>
            <th>Категорія</th>
            <th>Бренд</th>
            <th>Залишок</th>
            <th>Ціни</th>
            <th>Статус</th>
            <th>Дії</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="product in products" :key="`product-row-${product.id}`">
            <td>#{{ product.id }}</td>
            <td>{{ product.name }}</td>
            <td>{{ product.sku }}</td>
            <td>{{ product.barcode || "—" }}</td>
            <td>{{ product.category || "—" }}</td>
            <td>{{ product.brand || "—" }}</td>
            <td>{{ product.stock }} / min {{ product.minStock }}</td>
            <td>
              purchase {{ product.purchasePrice.toFixed(2) }} · retail {{ product.retailPrice.toFixed(2) }}
              <span v-if="product.wholesalePrice !== undefined"> · wholesale {{ product.wholesalePrice.toFixed(2) }}</span>
            </td>
            <td>
              <span :class="['chip', product.archived ? 'chip--warn' : 'chip--ok']">
                {{ product.archived ? "archived" : "active" }}
              </span>
            </td>
            <td>
              <div class="chip-row">
                <button type="button" class="ghost-button" @click="generateProductBarcode(product.id)">
                  Barcode
                </button>
                <button
                  type="button"
                  class="ghost-button"
                  @click="archiveProduct(product.id, !product.archived)"
                >
                  {{ product.archived ? "Розархівувати" : "Архівувати" }}
                </button>
              </div>
            </td>
          </tr>
        </tbody>
      </table>
      <p v-else class="subtle">Товарів поки немає.</p>
    </section>

    <section v-if="adminTab==='products'" class="panel">
      <h2>Рух товарів</h2>
      <div class="chip-row">
        <label>
          Product
          <select v-model.number="stockMovementFilter.productId">
            <option :value="0">All</option>
            <option v-for="product in products" :key="`flow-product-${product.id}`" :value="product.id">
              #{{ product.id }} — {{ product.name }}
            </option>
          </select>
        </label>
        <label>
          Warehouse
          <select v-model.number="stockMovementFilter.warehouseId">
            <option :value="0">All</option>
            <option v-for="warehouse in warehouses" :key="`flow-warehouse-${warehouse.id}`" :value="warehouse.id">
              #{{ warehouse.id }} — {{ warehouse.name }}
            </option>
          </select>
        </label>
      </div>
      <table v-if="filteredStockMovements().length > 0">
        <thead>
          <tr>
            <th>ID</th>
            <th>Товар</th>
            <th>Тип</th>
            <th>Qty</th>
            <th>From</th>
            <th>To</th>
            <th>Примітка</th>
            <th>When</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="movement in filteredStockMovements()" :key="`stock-movement-${movement.id}`">
            <td>#{{ movement.id }}</td>
            <td>#{{ movement.productId }}</td>
            <td>{{ movement.type }}</td>
            <td>{{ movement.quantity }}</td>
            <td>{{ movement.fromWarehouseId ?? "-" }}</td>
            <td>{{ movement.toWarehouseId ?? "-" }}</td>
            <td>{{ movement.note || "-" }}</td>
            <td>{{ new Date(movement.createdAt).toLocaleString() }}</td>
          </tr>
        </tbody>
      </table>
      <p v-else class="subtle">Рухів товарів поки немає.</p>
    </section>

    <section v-if="adminTab==='products'" class="panel">
      <h2>Імпорт / Експорт товарів (CSV)</h2>
      <form class="grid" @submit.prevent="importProductsCsv">
        <label class="permission-item">
          <input v-model="productsCsvForm.updateExisting" type="checkbox" />
          <span>Оновлювати існуючі товари за SKU</span>
        </label>
        <label>
          CSV
          <textarea v-model="productsCsvForm.csv" rows="8" />
        </label>
        <div class="chip-row">
          <button type="submit">Імпортувати CSV</button>
          <button type="button" class="ghost-button" @click="exportProductsCsv">Експортувати CSV</button>
        </div>
        <label>
          XLSX file
          <input
            type="file"
            accept=".xlsx,application/vnd.openxmlformats-officedocument.spreadsheetml.sheet"
            @change="productsXlsxFile = (($event.target as HTMLInputElement).files?.[0] ?? null)"
          />
        </label>
        <div class="chip-row">
          <button type="button" class="ghost-button" @click="importProductsXlsx">Імпортувати XLSX</button>
          <button type="button" class="ghost-button" @click="exportProductsXlsx">Експортувати XLSX</button>
        </div>
      </form>
      <div v-if="productsCsvResult" class="chip-row">
        <span class="chip chip--ok">imported: {{ productsCsvResult.imported }}</span>
        <span class="chip chip--required">updated: {{ productsCsvResult.updated }}</span>
        <span class="chip chip--warn">skipped: {{ productsCsvResult.skipped }}</span>
      </div>
      <table v-if="productsCsvResult && productsCsvResult.errors.length > 0">
        <thead>
          <tr>
            <th>Line</th>
            <th>Помилка</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="rowError in productsCsvResult.errors" :key="`csv-error-${rowError.line}-${rowError.error}`">
            <td>{{ rowError.line }}</td>
            <td>{{ rowError.error }}</td>
          </tr>
        </tbody>
      </table>
    </section>

    <section v-if="adminTab==='products'" class="panel">
      <h2>Масове оновлення цін</h2>
      <form class="grid" @submit.prevent="applyBulkPriceUpdate">
        <div class="chip-row">
          <label>
            Mode
            <select v-model="bulkPriceForm.mode">
              <option value="percent">Відсоток</option>
              <option value="fixed">Фіксована</option>
            </select>
          </label>
          <label>
            Value
            <input v-model.number="bulkPriceForm.value" type="number" step="0.01" />
          </label>
          <label>
            Price field
            <select v-model="bulkPriceForm.priceField">
              <option value="retailPrice">Роздрібна</option>
              <option value="purchasePrice">Закупівельна</option>
              <option value="wholesalePrice">wholesalePrice</option>
            </select>
          </label>
          <label>
            Round
            <select v-model="bulkPriceForm.roundMode">
              <option value="none">Без округлення</option>
              <option value="nearest">До найближчого</option>
              <option value="up">Вгору</option>
              <option value="down">Вниз</option>
            </select>
          </label>
          <label>
            Round to
            <input v-model.number="bulkPriceForm.roundTo" type="number" step="0.01" min="0.01" />
          </label>
        </div>
        <div class="chip-row">
          <label>
            Search
            <input v-model="bulkPriceForm.search" placeholder="назва/sku/артикул/штрихкод" />
          </label>
          <label>
            Category
            <input v-model="bulkPriceForm.category" placeholder="категорія" />
          </label>
          <label>
            Brand
            <input v-model="bulkPriceForm.brand" placeholder="бренд" />
          </label>
          <label>
            Supplier
            <input v-model="bulkPriceForm.supplier" placeholder="постачальник" />
          </label>
          <label class="permission-item">
            <input v-model="bulkPriceForm.includeArchived" type="checkbox" />
            <span>Включити архівні</span>
          </label>
        </div>
        <div class="chip-row">
          <button type="submit">Застосувати</button>
        </div>
      </form>
      <p v-if="bulkPriceResultText" class="ok-text">{{ bulkPriceResultText }}</p>
    </section>

    <section v-if="adminTab==='products'" class="panel">
      <h2>Об'єднання дублів товарів</h2>
      <form class="grid" @submit.prevent="mergeDuplicateProducts">
        <label>
          ID цільового товару
          <input v-model.number="mergeProductsForm.targetProductId" type="number" min="1" />
        </label>
        <label>
          ID товарів-джерел IDs (comma separated)
          <input v-model="mergeProductsForm.sourceProductIdsRaw" placeholder="12, 15, 16" />
        </label>
        <div class="chip-row">
          <button type="submit">Об'єднати дублікати</button>
        </div>
      </form>
      <p v-if="mergeProductsResultText" class="ok-text">{{ mergeProductsResultText }}</p>
    </section>

    <section v-if="adminTab==='documents'" class="panel">
      <h2>Шаблони документів</h2>
      <form class="grid" @submit.prevent="saveDocumentTemplate">
        <label>
          Існуючі шаблони
          <select v-model="selectedTemplateCode">
            <option v-for="tpl in documentTemplates" :key="tpl.code" :value="tpl.code">
              {{ tpl.code }} — {{ tpl.name }}
            </option>
          </select>
        </label>
        <label>Code <input v-model="templateForm.code" required /></label>
        <label>Name <input v-model="templateForm.name" required /></label>
        <label>Body <textarea v-model="templateForm.body" rows="5" required /></label>
        <label class="permission-item">
          <input v-model="templateForm.isActive" type="checkbox" />
          <span>Активний шаблон</span>
        </label>
        <label class="permission-item">
          <input v-model="templateStrict" type="checkbox" />
          <span>Суворий режим</span>
        </label>
        <div class="chip-row">
          <button type="button" class="ghost-button" @click="validateTemplate">Перевірити</button>
          <button type="button" class="ghost-button" @click="previewTemplate">Переглянути</button>
          <button type="submit">Зберегти шаблон</button>
        </div>
      </form>

      <div v-if="templateValidation" class="grid">
        <p>
          Статус:
          <strong :class="templateValidation.valid ? 'ok-text' : 'warn-text'">
            {{ templateValidation.valid ? "OK" : "Помилка" }}
          </strong>
          · strict: <strong>{{ templateValidation.strict ? "on" : "off" }}</strong>
        </p>
        <div class="chip-row">
          <span v-for="item in templateValidation.required" :key="`req-${item}`" class="chip chip--required">{{ item }}</span>
        </div>
        <div class="chip-row">
          <span v-for="item in templateValidation.used" :key="`used-${item}`" class="chip chip--ok">{{ item }}</span>
          <span v-if="templateValidation.used.length === 0" class="subtle">used: порожньо</span>
        </div>
        <div class="chip-row">
          <span v-for="item in templateValidation.missingRequired" :key="`missing-${item}`" class="chip chip--warn">{{ item }}</span>
          <span v-if="templateValidation.missingRequired.length === 0" class="subtle">missing: немає</span>
        </div>
      </div>

      <div v-if="templatePreview" class="grid">
        <h3>Попередній перегляд</h3>
        <pre>{{ templatePreview.content }}</pre>
      </div>

      <div class="grid">
        <h3>Доступні placeholders</h3>
        <div class="chip-row">
          <span v-for="placeholder in templatePlaceholders" :key="placeholder.name" class="chip">
            {{ placeholder.name }}
          </span>
        </div>
      </div>
    </section>

    <section v-if="adminTab==='documents'" class="panel">
      <h2>Імпорт документів (CSV)</h2>
      <form class="grid" @submit.prevent="importDocumentCsv">
        <div class="chip-row">
          <label>
            Type
            <select v-model="documentCsvForm.type">
              <option value="invoice">Накладна</option>
              <option value="act">act</option>
              <option value="return_from_customer">Повернення від покупця</option>
              <option value="return_to_supplier">Повернення постачальнику</option>
              <option value="cash_in_order">cash_in_order</option>
              <option value="cash_out_order">cash_out_order</option>
            </select>
          </label>
          <label>
            Warehouse
            <select v-model.number="documentCsvForm.warehouseId">
              <option :value="0">None</option>
              <option v-for="warehouse in warehouses" :key="`doc-csv-wh-${warehouse.id}`" :value="warehouse.id">
                #{{ warehouse.id }} — {{ warehouse.name }}
              </option>
            </select>
          </label>
          <label>
            Cashbox
            <select v-model.number="documentCsvForm.cashboxId">
              <option :value="0">None</option>
              <option v-for="cashbox in cashboxes" :key="`doc-csv-cb-${cashbox.id}`" :value="cashbox.id">
                #{{ cashbox.id }} — {{ cashbox.name }}
              </option>
            </select>
          </label>
        </div>
        <div class="chip-row">
          <label>
            Валюта
            <select v-model="documentCsvForm.currency">
              <option value="UAH">UAH</option>
              <option value="USD">USD</option>
            </select>
          </label>
          <label>
            Загальна сума (для касових документів)
            <input v-model.number="documentCsvForm.total" type="number" step="0.01" min="0" />
          </label>
        </div>
        <label>
          CSV: productId,quantity,price
          <textarea v-model="documentCsvForm.csv" rows="5" />
        </label>
        <label>Note <input v-model="documentCsvForm.note" /></label>
        <button type="submit">Імпортувати документ</button>
      </form>
      <div v-if="documentCsvResult" class="chip-row">
        <span class="chip chip--ok">document #{{ documentCsvResult.document.id }}</span>
        <span class="chip">imported: {{ documentCsvResult.imported }}</span>
        <span class="chip chip--warn">skipped: {{ documentCsvResult.skipped }}</span>
      </div>
    </section>

    <section v-if="adminTab==='documents'" class="panel">
      <h2>Імпорт надходжень від постачальника (CSV)</h2>
      <form class="grid" @submit.prevent="importPurchaseCsv">
        <div class="chip-row">
          <label>
            Supplier
            <select v-model.number="purchaseCsvForm.supplierId">
              <option :value="0">Оберіть постачальника</option>
              <option v-for="supplier in suppliers" :key="`purchase-csv-supplier-${supplier.id}`" :value="supplier.id">
                #{{ supplier.id }} — {{ supplier.name }}
              </option>
            </select>
          </label>
          <label>
            ID замовлення постачальнику
            <input v-model.number="purchaseCsvForm.supplierOrderId" type="number" min="0" />
          </label>
          <label>
            Валюта
            <select v-model="purchaseCsvForm.currency">
              <option value="UAH">UAH</option>
              <option value="USD">USD</option>
            </select>
          </label>
        </div>
        <label>
          CSV: productId,quantity,price
          <textarea v-model="purchaseCsvForm.csv" rows="5" />
        </label>
        <label>
          Note
          <input v-model="purchaseCsvForm.note" />
        </label>
        <button type="submit">Імпортувати надходження</button>
      </form>
      <div v-if="purchaseCsvResult" class="chip-row">
        <span class="chip chip--ok">purchase #{{ purchaseCsvResult.purchase.id }}</span>
        <span class="chip">imported: {{ purchaseCsvResult.imported }}</span>
        <span class="chip chip--warn">skipped: {{ purchaseCsvResult.skipped }}</span>
      </div>
      <table v-if="purchaseCsvResult && purchaseCsvResult.errors.length > 0">
        <thead>
          <tr>
            <th>Line</th>
            <th>Помилка</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="rowError in purchaseCsvResult.errors" :key="`purchase-csv-error-${rowError.line}-${rowError.error}`">
            <td>{{ rowError.line }}</td>
            <td>{{ rowError.error }}</td>
          </tr>
        </tbody>
      </table>
    </section>

    <section v-if="adminTab==='procurement'" class="panel">
      <h2>Авто-планування закупівель</h2>
      <div class="chip-row">
        <label>
          Валюта
          <select v-model="plannerCurrency">
            <option value="UAH">UAH</option>
            <option value="USD">USD</option>
          </select>
        </label>
        <button type="button" class="ghost-button" @click="refreshPlanner">Оновити рекомендації</button>
        <button type="button" @click="createOrdersFromPlanner">Створити замовлення (bulk)</button>
      </div>
      <p v-if="plannerResultText" class="ok-text">{{ plannerResultText }}</p>
      <div v-for="group in recommendationGroups" :key="`${group.supplierId ?? 0}-${group.supplierName}`" class="panel">
        <h3>{{ supplierLabel(group) }}</h3>
        <p class="subtle">Товарів: {{ group.productsCount }} · Рекомендовано: {{ group.totalRecommended }}</p>
        <p v-if="!group.supplierId" class="warn-text">Для цієї групи немає `supplierId`, bulk-створення пропустить її.</p>
        <table>
          <thead>
            <tr>
              <th>Pick</th>
              <th>Товар</th>
              <th>Залишок</th>
              <th>Зарезервовано</th>
              <th>Min</th>
              <th>Рек. к-сть</th>
              <th>Замовити</th>
              <th>Ціна вручну</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="item in group.items" :key="item.productId">
              <td>
                <input
                  :checked="getPlannerSelection(group.supplierId, item.productId, item.recommendedQty).enabled"
                  type="checkbox"
                  @change="getPlannerSelection(group.supplierId, item.productId, item.recommendedQty).enabled = ($event.target as HTMLInputElement).checked"
                />
              </td>
              <td>{{ item.productName }} ({{ item.sku }})</td>
              <td>{{ item.currentStock }}</td>
              <td>{{ item.reserved }}</td>
              <td>{{ item.minStock }}</td>
              <td>{{ item.recommendedQty }}</td>
              <td>
                <input
                  :value="getPlannerSelection(group.supplierId, item.productId, item.recommendedQty).quantity"
                  min="0"
                  type="number"
                  @input="getPlannerSelection(group.supplierId, item.productId, item.recommendedQty).quantity = Math.max(0, Number.parseInt(($event.target as HTMLInputElement).value || '0', 10))"
                />
              </td>
              <td>
                <input
                  :value="getPlannerSelection(group.supplierId, item.productId, item.recommendedQty).price"
                  placeholder="auto"
                  @input="getPlannerSelection(group.supplierId, item.productId, item.recommendedQty).price = ($event.target as HTMLInputElement).value"
                />
              </td>
            </tr>
          </tbody>
        </table>
      </div>
      <p v-if="recommendationGroups.length === 0" class="subtle">Немає активних рекомендацій на закупівлю.</p>
    </section>

    <section v-if="adminTab==='finance'" class="panel">
      <h2>Каса та оплати</h2>
      <form class="grid" @submit.prevent="createCashOperation">
        <div class="chip-row">
          <label>
            Cashbox
            <select v-model.number="cashOperationForm.cashboxId">
              <option :value="0">Оберіть касу</option>
              <option v-for="cashbox in cashboxes" :key="`cash-op-cb-${cashbox.id}`" :value="cashbox.id">
                {{ cashbox.name }} ({{ cashbox.currency }})
              </option>
            </select>
          </label>
          <label>
            Type
            <select v-model="cashOperationForm.type">
              <option value="incoming">Надходження</option>
              <option value="outgoing">Видача</option>
            </select>
          </label>
          <label>
            Amount
            <input v-model.number="cashOperationForm.amount" type="number" step="0.01" min="0" />
          </label>
          <label>
            Method
            <select v-model="cashOperationForm.method">
              <option value="cash">Готівка</option>
              <option value="card">Картка</option>
              <option value="bank">Банк</option>
              <option value="virtual">virtual</option>
            </select>
          </label>
        </div>
        <label>Опис <input v-model="cashOperationForm.description" /></label>
        <button type="submit">Створити касову операцію</button>
      </form>
      <div class="panel-grid">
        <article class="panel">
          <h3>Касові операції</h3>
          <table>
            <thead>
              <tr>
                <th>ID</th>
                <th>Каса</th>
                <th>Тип</th>
                <th>Сума</th>
                <th>Метод</th>
                <th>Опис</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="operation in cashOperations.slice(0, 20)" :key="`cash-operation-${operation.id}`">
                <td>#{{ operation.id }}</td>
                <td>{{ operation.cashboxId }}</td>
                <td>{{ operation.type }}</td>
                <td>{{ operation.amount.toFixed(2) }}</td>
                <td>{{ operation.method }}</td>
                <td>{{ operation.description }}</td>
              </tr>
            </tbody>
          </table>
        </article>
        <article class="panel">
          <h3>Журнал оплат</h3>
          <table>
            <thead>
              <tr>
                <th>ID</th>
                <th>Каса</th>
                <th>Сума</th>
                <th>Валюта</th>
                <th>Метод</th>
                <th>Одержувач</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="payment in payments.slice(0, 20)" :key="`payment-journal-${payment.id}`">
                <td>#{{ payment.id }}</td>
                <td>{{ payment.cashboxId || "-" }}</td>
                <td>{{ payment.amount.toFixed(2) }}</td>
                <td>{{ payment.currency }}</td>
                <td>{{ payment.method }}</td>
                <td>
                  <span v-if="payment.orderId">order #{{ payment.orderId }}</span>
                  <span v-else-if="payment.saleId">sale #{{ payment.saleId }}</span>
                  <span v-else-if="payment.serviceOrderId">service #{{ payment.serviceOrderId }}</span>
                  <span v-else>-</span>
                </td>
              </tr>
            </tbody>
          </table>
        </article>
      </div>
    </section>

    <section v-if="adminTab==='finance'" class="panel">
      <h2>Управління касовими змінами</h2>
      <form class="chip-row" @submit.prevent="openCashShift">
        <label>
          Каса
          <select v-model.number="openShiftForm.cashboxId">
            <option :value="0">Оберіть касу</option>
            <option v-for="cashbox in cashboxes" :key="cashbox.id" :value="cashbox.id">
              {{ cashbox.name }} ({{ cashbox.currency }}) balance {{ cashbox.balance.toFixed(2) }}
            </option>
          </select>
        </label>
        <label>
          Note
          <input v-model="openShiftForm.note" placeholder="примітка до зміни" />
        </label>
        <button type="submit">Відкрити зміну</button>
        <button type="button" class="ghost-button" @click="refreshCashShifts">Оновити зміни</button>
      </form>

      <div class="chip-row">
        <label>
          Фільтр каси
          <select v-model.number="cashShiftFilter.cashboxId">
            <option :value="0">Усі каси</option>
            <option v-for="cashbox in cashboxes" :key="`filter-${cashbox.id}`" :value="cashbox.id">
              {{ cashbox.name }}
            </option>
          </select>
        </label>
        <label>
          Статус
          <select v-model="cashShiftFilter.status">
            <option value="">Усі</option>
            <option value="open">Відкрита</option>
            <option value="closed">Закрита</option>
          </select>
        </label>
      </div>

      <table>
        <thead>
          <tr>
            <th>ID</th>
            <th>Каса</th>
            <th>Статус</th>
            <th>Відкрив</th>
            <th>Відкриття</th>
            <th>Закриття</th>
            <th>Час відкриття</th>
            <th>Час закриття</th>
            <th>Дія</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="shift in filteredCashShifts()" :key="shift.id">
            <td>{{ shift.id }}</td>
            <td>{{ shift.cashboxId }}</td>
            <td>{{ shift.status }}</td>
            <td>{{ shift.openedBy }}</td>
            <td>{{ shift.openingBalance.toFixed(2) }}</td>
            <td>{{ (shift.closingBalance ?? 0).toFixed(2) }}</td>
            <td>{{ shift.openedAt }}</td>
            <td>{{ shift.closedAt ?? "-" }}</td>
            <td>
              <button
                v-if="shift.status === 'open'"
                type="button"
                class="ghost-button"
                @click="closeCashShift(shift.id)"
              >
                Закрити
              </button>
            </td>
          </tr>
        </tbody>
      </table>
      <p v-if="filteredCashShifts().length === 0" class="subtle">Касові зміни не знайдено за поточним фільтром.</p>
    </section>

    <section v-if="adminTab==='returns'" class="panel">
      <h2>Повернення товарів</h2>
      <p v-if="returnResultText" class="ok-text">{{ returnResultText }}</p>
      <div class="panel-grid">
        <article class="panel">
          <h3>Повернення від покупця</h3>
          <form class="grid" @submit.prevent="loadCustomerReturnAvailability">
            <label>
              Пошук sale
              <input v-model="saleSearchText" placeholder="id / статус / сума / валюта" />
            </label>
            <label>
              Sale
              <select v-model.number="customerReturnForm.saleId">
                <option :value="0">Оберіть продаж</option>
                <option v-for="sale in filteredSalesOptions()" :key="`return-sale-${sale.id}`" :value="sale.id">
                  #{{ sale.id }} · total {{ sale.total.toFixed(2) }} {{ sale.currency }} · {{ sale.items.length }} items
                </option>
              </select>
            </label>
            <label>
              Склад
              <select v-model.number="customerReturnForm.warehouseId">
                <option :value="0">Оберіть склад</option>
                <option v-for="warehouse in warehouses" :key="`customer-return-wh-${warehouse.id}`" :value="warehouse.id">
                  {{ warehouse.name }} (#{{ warehouse.id }})
                </option>
              </select>
            </label>
            <label>Note <input v-model="customerReturnForm.note" placeholder="return from customer" /></label>
            <div class="chip-row">
              <button type="submit" class="ghost-button">Завантажити доступні позиції</button>
              <button type="button" @click="createCustomerReturnDocument">Створити return документ</button>
            </div>
          </form>

          <table v-if="customerReturnAvailability">
            <caption class="subtle">
              <button type="button" class="ghost-button" @click="fillMaxCustomerReturnQty">Заповнити макс</button>
              <button type="button" class="ghost-button" @click="clearCustomerReturnQty">Очистити</button>
            </caption>
            <thead>
              <tr>
                <th>Товар</th>
                <th>Ціна</th>
                <th>Sold</th>
                <th>Повернено</th>
                <th>Доступно</th>
                <th>К-сть повернення</th>
              </tr>
            </thead>
            <tbody>
              <tr
                v-for="item in customerReturnAvailability.items"
                :key="`cr-item-${item.productId}`"
                :class="{ 'row-muted': item.availableQty <= 0 }"
              >
                <td>{{ productLabel(item.productId) }}</td>
                <td>{{ item.price.toFixed(2) }} {{ customerReturnAvailability.currency }}</td>
                <td>{{ item.sourceQty }}</td>
                <td>{{ item.returnedQty }}</td>
                <td>{{ item.availableQty }}</td>
                <td>
                  <input
                    v-model.number="customerReturnQtyDraft[item.productId]"
                    :disabled="item.availableQty <= 0"
                    :max="item.availableQty"
                    min="0"
                    type="number"
                  />
                </td>
              </tr>
            </tbody>
          </table>
        </article>

        <article class="panel">
          <h3>Повернення постачальнику</h3>
          <form class="grid" @submit.prevent="loadSupplierReturnAvailability">
            <label>
              Пошук purchase
              <input v-model="purchaseSearchText" placeholder="id / постачальник / сума / валюта" />
            </label>
            <label>
              Purchase
              <select v-model.number="supplierReturnForm.purchaseId">
                <option :value="0">Оберіть закупівлю</option>
                <option v-for="purchase in filteredPurchasesOptions()" :key="`return-purchase-${purchase.id}`" :value="purchase.id">
                  #{{ purchase.id }} · total {{ purchase.total.toFixed(2) }} {{ purchase.currency }} · {{ purchase.items.length }} items
                </option>
              </select>
            </label>
            <label>
              Склад
              <select v-model.number="supplierReturnForm.warehouseId">
                <option :value="0">Оберіть склад</option>
                <option v-for="warehouse in warehouses" :key="`supplier-return-wh-${warehouse.id}`" :value="warehouse.id">
                  {{ warehouse.name }} (#{{ warehouse.id }})
                </option>
              </select>
            </label>
            <label>Note <input v-model="supplierReturnForm.note" placeholder="return to supplier" /></label>
            <div class="chip-row">
              <button type="submit" class="ghost-button">Завантажити доступні позиції</button>
              <button type="button" @click="createSupplierReturnDocument">Створити return документ</button>
            </div>
          </form>

          <table v-if="supplierReturnAvailability">
            <caption class="subtle">
              <button type="button" class="ghost-button" @click="fillMaxSupplierReturnQty">Заповнити макс</button>
              <button type="button" class="ghost-button" @click="clearSupplierReturnQty">Очистити</button>
            </caption>
            <thead>
              <tr>
                <th>Товар</th>
                <th>Ціна</th>
                <th>Отримано</th>
                <th>Повернено</th>
                <th>Доступно</th>
                <th>К-сть повернення</th>
              </tr>
            </thead>
            <tbody>
              <tr
                v-for="item in supplierReturnAvailability.items"
                :key="`sr-item-${item.productId}`"
                :class="{ 'row-muted': item.availableQty <= 0 }"
              >
                <td>{{ productLabel(item.productId) }}</td>
                <td>{{ item.price.toFixed(2) }} {{ supplierReturnAvailability.currency }}</td>
                <td>{{ item.sourceQty }}</td>
                <td>{{ item.returnedQty }}</td>
                <td>{{ item.availableQty }}</td>
                <td>
                  <input
                    v-model.number="supplierReturnQtyDraft[item.productId]"
                    :disabled="item.availableQty <= 0"
                    :max="item.availableQty"
                    min="0"
                    type="number"
                  />
                </td>
              </tr>
            </tbody>
          </table>
        </article>
      </div>

      <h3>Return документи</h3>
      <div class="chip-row">
        <span class="chip">draft: {{ returnDocsCountByStatus("draft") }}</span>
        <span class="chip">posted: {{ returnDocsCountByStatus("posted") }}</span>
        <span class="chip">cancelled: {{ returnDocsCountByStatus("cancelled") }}</span>
      </div>
      <div class="chip-row">
        <label>
          Type
          <select v-model="returnDocsFilter.type">
            <option value="">all</option>
            <option value="return_from_customer">Повернення від покупця</option>
            <option value="return_to_supplier">Повернення постачальнику</option>
          </select>
        </label>
        <label>
          Status
          <select v-model="returnDocsFilter.status">
            <option value="">all</option>
            <option value="draft">draft</option>
            <option value="posted">posted</option>
            <option value="cancelled">cancelled</option>
          </select>
        </label>
      </div>
      <table>
        <thead>
          <tr>
            <th>ID</th>
            <th>Номер</th>
            <th>Тип</th>
            <th>Джерело</th>
            <th>Статус</th>
            <th>Разом</th>
            <th>Дія</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="doc in filteredReturnDocuments()" :key="`return-doc-${doc.id}`">
            <td>{{ doc.id }}</td>
            <td>{{ doc.number }}</td>
            <td>{{ doc.type }}</td>
            <td>
              <span v-if="doc.sourceSaleId">sale #{{ doc.sourceSaleId }}</span>
              <span v-else-if="doc.sourcePurchaseId">purchase #{{ doc.sourcePurchaseId }}</span>
              <span v-else>-</span>
            </td>
            <td>{{ doc.status }}</td>
            <td>{{ doc.total.toFixed(2) }} {{ doc.currency }}</td>
            <td>
              <button
                v-if="doc.status === 'draft'"
                type="button"
                class="ghost-button"
                @click="postReturnDocument(doc.id)"
              >
                Провести
              </button>
            </td>
          </tr>
        </tbody>
      </table>
      <p v-if="filteredReturnDocuments().length === 0" class="subtle">Немає return документів за поточним фільтром.</p>
    </section>
  </main>
</template>
