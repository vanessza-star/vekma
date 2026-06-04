<script setup lang="ts">
import { computed, onMounted, ref, watch } from "vue";
import { api } from "./api";
import AdminPanelView from "./components/AdminPanelView.vue";
import AnalyticsView from "./components/AnalyticsView.vue";
import BuyerPortalView from "./components/BuyerPortalView.vue";
import CashboxView from "./components/CashboxView.vue";
import DashboardView from "./components/DashboardView.vue";
import LoginView from "./components/LoginView.vue";
import NotificationsView from "./components/NotificationsView.vue";
import ProcurementView from "./components/ProcurementView.vue";
import ProductsView from "./components/ProductsView.vue";
import RepairsView from "./components/RepairsView.vue";
import SalesView from "./components/SalesView.vue";
import type { UserSession } from "./types";

type Tab = "dashboard" | "products" | "sales" | "repairs" | "cashbox" | "procurement" | "analytics" | "notifications" | "admin" | "buyer";

const session = ref<UserSession | null>(null);
const activeTab = ref<Tab>("dashboard");

function can(p: string) { return (session.value?.permissions ?? []).includes(p); }
function canAny(ps: string[]) { return ps.some(can); }

// ── Theme ─────────────────────────────────────────────────────
const theme = ref<"dark" | "light">((localStorage.getItem("erp_theme") as any) ?? "dark");
function applyTheme(t: "dark" | "light") {
  document.documentElement.setAttribute("data-theme", t === "light" ? "light" : "dark");
  localStorage.setItem("erp_theme", t);
}
function toggleTheme() {
  theme.value = theme.value === "dark" ? "light" : "dark";
  applyTheme(theme.value);
}

// ── Nav groups ────────────────────────────────────────────────
const navGroups = computed(() => [
  {
    label: "Головна",
    items: [
      { id: "dashboard" as Tab, label: "Дашборд", icon: "⊞", show: true },
    ]
  },
  {
    label: "Торгівля",
    items: [
      { id: "sales" as Tab,     label: "Продажі",    icon: "▷", show: canAny(["sales:read","sales:write","orders:read"]) },
      { id: "repairs" as Tab,   label: "Сервіс",     icon: "⚙", show: canAny(["sales:write","sales:read"]) },
    ]
  },
  {
    label: "Склад",
    items: [
      { id: "products" as Tab,    label: "Номенклатура", icon: "▦", show: canAny(["products:read","warehouses:read"]) },
      { id: "procurement" as Tab, label: "Закупівлі",    icon: "↑", show: canAny(["suppliers:read","supplier_orders:read"]) },
    ]
  },
  {
    label: "Фінанси",
    items: [
      { id: "cashbox" as Tab, label: "Каса",     icon: "≡", show: canAny(["cashboxes:read","cashops:read","debts:read"]) },
      { id: "analytics" as Tab, label: "Аналітика", icon: "◈", show: can("analytics:read") },
    ]
  },
  {
    label: "Налаштування",
    items: [
      { id: "notifications" as Tab, label: "Сповіщення", icon: "◉", show: canAny(["notifications:read","notifications:write"]) },
      { id: "admin" as Tab, label: "Адміністратор", icon: "◆", show: session.value?.role === "admin" || canAny(["users:read","roles:read","audit:read"]) },
    ]
  },
  {
    label: "Кабінет",
    items: [
      { id: "buyer" as Tab, label: "Мої замовлення", icon: "◇", show: session.value?.role === "buyer" },
    ]
  },
]);

async function enrichSession(value: UserSession) {
  if (!value.token) { session.value = value; return; }
  try {
    const info = await api.me(value.token);
    session.value = { ...value, role: info.role, user: info.user, permissions: info.permissions, scopes: info.scopes, features: info.features };
  } catch { session.value = value; }
}

async function onAuthenticated(value: UserSession) {
  await enrichSession(value);
  activeTab.value = "dashboard";
}

function logout() { session.value = null; activeTab.value = "dashboard"; }
function handleSessionExpired() { logout(); }

onMounted(async () => {
  applyTheme(theme.value);
  const raw = localStorage.getItem("erp_session");
  if (!raw) return;
  try { await enrichSession(JSON.parse(raw) as UserSession); }
  catch { localStorage.removeItem("erp_session"); }
});

watch(session, (value) => {
  if (!value) { localStorage.removeItem("erp_session"); return; }
  localStorage.setItem("erp_session", JSON.stringify(value));
});
</script>

<template>
  <template v-if="session">
    <div class="app-shell">
      <!-- Sidebar -->
      <aside class="sidebar">
        <div class="sidebar__logo">
          <div style="font-size:1.1rem;font-weight:800;color:var(--accent);letter-spacing:-0.02em">VEKMA</div>
          <div style="font-size:0.65rem;color:var(--text-subtle)">automate. manage. grow.</div>
        </div>

        <div v-for="group in navGroups" :key="group.label">
          <template v-if="group.items.some(i => i.show)">
            <div class="sidebar__section">
              <div class="sidebar__section-label">{{ group.label }}</div>
              <template v-for="item in group.items" :key="item.id">
                <button v-if="item.show"
                  :class="['sidebar__nav-item', activeTab === item.id && 'sidebar__nav-item--active']"
                  @click="activeTab = item.id">
                  <span class="sidebar__nav-icon">{{ item.icon }}</span>
                  {{ item.label }}
                </button>
              </template>
            </div>
          </template>
        </div>

        <!-- Footer -->
        <div class="sidebar__footer">
          <div class="sidebar__user">
            <div class="sidebar__username">{{ session.user }}</div>
            <div class="sidebar__role">{{ session.role }}</div>
          </div>
          <button class="ghost-button" style="padding:0.4rem 0.5rem;font-size:1rem;flex-shrink:0" @click="toggleTheme" :title="theme === 'dark' ? 'Світла тема' : 'Темна тема'">
            {{ theme === 'dark' ? '☀️' : '🌙' }}
          </button>
          <button class="ghost-button" style="padding:0.4rem 0.6rem;font-size:0.8rem;flex-shrink:0" @click="logout">Вийти</button>
        </div>
      </aside>

      <!-- Main -->
      <main class="main-content">
        <DashboardView   v-if="activeTab==='dashboard'"      :session="session" @session-expired="handleSessionExpired" @navigate="activeTab = $event as Tab" />
        <ProductsView    v-else-if="activeTab==='products'"  :session="session" @session-expired="handleSessionExpired" />
        <SalesView       v-else-if="activeTab==='sales'"     :session="session" @session-expired="handleSessionExpired" />
        <RepairsView     v-else-if="activeTab==='repairs'"   :session="session" @session-expired="handleSessionExpired" />
        <CashboxView     v-else-if="activeTab==='cashbox'"   :session="session" @session-expired="handleSessionExpired" />
        <ProcurementView v-else-if="activeTab==='procurement'" :session="session" @session-expired="handleSessionExpired" />
        <AnalyticsView   v-else-if="activeTab==='analytics'" :session="session" @session-expired="handleSessionExpired" />
        <NotificationsView v-else-if="activeTab==='notifications'" :session="session" @session-expired="handleSessionExpired" />
        <AdminPanelView  v-else-if="activeTab==='admin'"     :session="session" @session-expired="handleSessionExpired" />
        <BuyerPortalView v-else-if="activeTab==='buyer'"     :session="session" @session-expired="handleSessionExpired" />
      </main>
    </div>
  </template>
  <LoginView v-else @authenticated="onAuthenticated" />
</template>
