<script setup>
import { ref, computed, onMounted } from "vue";
import { supabase } from "./lib/supabase";
import PosView from "./views/PosView.vue";
import ProductsView from "./views/ProductsView.vue";
import ReportsView from "./views/ReportsView.vue";
import LoginView from "./views/LoginView.vue";
import {
  ShoppingBag,
  Package,
  BarChart3,
  LogOut,
  UserCheck,
} from "lucide-vue-next";

// Ganti dengan email akun Admin Anda
const ADMIN_EMAIL = "rafisasputra99@gmail.com";

const session = ref(null);
const authLoading = ref(true);
const activeTab = ref("pos");

// Cek status login saat aplikasi dibuka & dengarkan perubahan login/logout
onMounted(async () => {
  const { data } = await supabase.auth.getSession();
  session.value = data.session;
  authLoading.value = false;

  supabase.auth.onAuthStateChange((_event, newSession) => {
    session.value = newSession;
    // Jika kasir yang login, pastikan tab kembali ke halaman kasir
    if (newSession && newSession.user.email !== ADMIN_EMAIL) {
      activeTab.value = "pos";
    }
  });
});

// Cek apakah user yang login adalah Admin
const isAdmin = computed(() => {
  return (
    session.value?.user?.email?.toLowerCase() === ADMIN_EMAIL.toLowerCase()
  );
});

const handleLogout = async () => {
  await supabase.auth.signOut();
};
</script>

<template>
  <!-- Loading awal saat mengecek sesi -->
  <div
    v-if="authLoading"
    class="min-h-screen bg-slate-100 flex items-center justify-center text-slate-500 text-sm"
  >
    Memuat sesi...
  </div>

  <!-- Tampilkan Halaman Login jika belum masuk -->
  <LoginView v-else-if="!session" />

  <!-- Tampilkan Aplikasi Utama jika sudah masuk -->
  <div v-else class="min-h-screen bg-slate-100">
    <!-- Navbar Navigasi -->
    <nav
      class="bg-white border-b border-slate-200 px-4 md:px-6 py-3 flex items-center justify-between sticky top-0 z-40 print:hidden"
    >
      <div class="flex items-center gap-3">
        <span
          class="bg-emerald-600 text-white font-extrabold px-2.5 py-1 rounded-lg text-sm"
          >35K</span
        >
        <div>
          <span class="font-bold text-slate-800 hidden sm:inline leading-none"
            >POS & Stok Toko</span
          >
          <span
            class="text-[11px] text-slate-500 flex items-center gap-1 mt-0.5"
          >
            <UserCheck class="w-3 h-3 text-emerald-600" />
            {{ isAdmin ? "Admin (Pemilik)" : "Kasir" }} •
            {{ session.user.email }}
          </span>
        </div>
      </div>

      <!-- Menu Navigasi Berdasarkan Role -->
      <div class="flex items-center gap-1.5 sm:gap-2">
        <button
          @click="activeTab = 'pos'"
          :class="
            activeTab === 'pos'
              ? 'bg-emerald-600 text-white'
              : 'bg-slate-100 text-slate-700 hover:bg-slate-200'
          "
          class="px-3 sm:px-4 py-2 rounded-lg text-xs font-bold flex items-center gap-1.5 transition cursor-pointer"
        >
          <ShoppingBag class="w-4 h-4" />
          Kasir (POS)
        </button>

        <!-- Menu Khusus Admin -->
        <template v-if="isAdmin">
          <button
            @click="activeTab = 'products'"
            :class="
              activeTab === 'products'
                ? 'bg-emerald-600 text-white'
                : 'bg-slate-100 text-slate-700 hover:bg-slate-200'
            "
            class="px-3 sm:px-4 py-2 rounded-lg text-xs font-bold flex items-center gap-1.5 transition cursor-pointer"
          >
            <Package class="w-4 h-4" />
            Stok & Barcode
          </button>

          <button
            @click="activeTab = 'reports'"
            :class="
              activeTab === 'reports'
                ? 'bg-emerald-600 text-white'
                : 'bg-slate-100 text-slate-700 hover:bg-slate-200'
            "
            class="px-3 sm:px-4 py-2 rounded-lg text-xs font-bold flex items-center gap-1.5 transition cursor-pointer"
          >
            <BarChart3 class="w-4 h-4" />
            Laporan
          </button>
        </template>

        <!-- Tombol Logout -->
        <button
          @click="handleLogout"
          class="ml-1 px-3 py-2 bg-red-50 hover:bg-red-100 text-red-600 rounded-lg text-xs font-bold flex items-center gap-1 transition cursor-pointer"
          title="Keluar dari akun"
        >
          <LogOut class="w-4 h-4" />
          <span class="hidden md:inline">Keluar</span>
        </button>
      </div>
    </nav>

    <!-- Konten Utama -->
    <main>
      <PosView v-if="activeTab === 'pos'" />
      <ProductsView v-else-if="activeTab === 'products' && isAdmin" />
      <ReportsView v-else-if="activeTab === 'reports' && isAdmin" />
    </main>
    <footer
      class="bg-white border-t border-slate-200 py-4 px-4 text-center text-xs text-slate-500 mt-10 print:hidden"
    >
      <p>
        &copy; {{ new Date().getFullYear() }}
        <span class="font-semibold text-slate-700">POS Toko Serba 35K</span> •
        Dibuat oleh
        <span class="font-bold text-emerald-600">Rafi Sasputra</span>
      </p>
    </footer>
  </div>
</template>
