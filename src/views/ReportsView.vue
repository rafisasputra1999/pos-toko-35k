<script setup>
import { ref, computed, onMounted, watch } from 'vue'
import { supabase } from '../lib/supabase'
import { TrendingUp, DollarSign, ShoppingBag, AlertTriangle, RefreshCw, CalendarDays } from 'lucide-vue-next'

const transactions = ref([])
const lowStockProducts = ref([])
const loading = ref(true)

// Format tanggal lokal YYYY-MM-DD (bukan toISOString, supaya tidak geser hari karena UTC)
const toDateInput = (d) => {
  const y = d.getFullYear()
  const m = String(d.getMonth() + 1).padStart(2, '0')
  const day = String(d.getDate()).padStart(2, '0')
  return `${y}-${m}-${day}`
}

// Filter periode: tanggal mulai & akhir dari kalender (kosong = semua waktu)
const startDate = ref(toDateInput(new Date()))
const endDate = ref(toDateInput(new Date()))

// Pilihan cepat
const setToday = () => {
  const t = toDateInput(new Date())
  startDate.value = t
  endDate.value = t
}

const setLast7Days = () => {
  const now = new Date()
  const start = new Date()
  start.setDate(now.getDate() - 6)
  startDate.value = toDateInput(start)
  endDate.value = toDateInput(now)
}

const setThisMonth = () => {
  const now = new Date()
  startDate.value = toDateInput(new Date(now.getFullYear(), now.getMonth(), 1))
  endDate.value = toDateInput(now)
}

const setAllTime = () => {
  startDate.value = ''
  endDate.value = ''
}

// Penanda tombol cepat yang sedang aktif
const activePreset = computed(() => {
  const now = new Date()
  const today = toDateInput(now)
  if (!startDate.value && !endDate.value) return 'all'
  if (startDate.value === today && endDate.value === today) return 'today'

  const d7 = new Date()
  d7.setDate(now.getDate() - 6)
  if (startDate.value === toDateInput(d7) && endDate.value === today) return '7d'

  const firstOfMonth = toDateInput(new Date(now.getFullYear(), now.getMonth(), 1))
  if (startDate.value === firstOfMonth && endDate.value === today) return 'month'

  return 'custom'
})

// Ambil data transaksi beserta detail itemnya & barang stok menipis
const fetchReports = async () => {
  loading.value = true

  let query = supabase
    .from('transactions')
    .select(`
      *,
      transaction_items (
        qty,
        price,
        cost_price
      )
    `)
    .order('created_at', { ascending: false })

  // Mulai dari 00:00 tanggal awal (waktu lokal)
  if (startDate.value) {
    const start = new Date(`${startDate.value}T00:00:00`)
    query = query.gte('created_at', start.toISOString())
  }

  // Sampai sebelum 00:00 hari setelah tanggal akhir (tanggal akhir ikut terhitung)
  if (endDate.value) {
    const endExclusive = new Date(`${endDate.value}T00:00:00`)
    endExclusive.setDate(endExclusive.getDate() + 1)
    query = query.lt('created_at', endExclusive.toISOString())
  }

  const { data: txData, error: txError } = await query
  if (!txError && txData) {
    transactions.value = txData
  }

  // Ambil daftar produk yang stoknya <= min_stock
  const { data: prodData, error: prodError } = await supabase
    .from('products')
    .select('*')
    .order('stock', { ascending: true })

  if (!prodError && prodData) {
    lowStockProducts.value = prodData.filter(p => p.stock <= p.min_stock)
  }

  loading.value = false
}

onMounted(fetchReports)

// Muat ulang otomatis setiap tanggal diubah.
// Jika tanggal mulai > tanggal akhir, tanggal akhir disamakan dengan tanggal mulai.
watch([startDate, endDate], () => {
  if (startDate.value && endDate.value && startDate.value > endDate.value) {
    endDate.value = startDate.value
    return
  }
  fetchReports()
})

// Teks periode untuk subjudul
const periodLabel = computed(() => {
  const fmt = (s) =>
    new Date(`${s}T00:00:00`).toLocaleDateString('id-ID', {
      day: '2-digit',
      month: 'short',
      year: 'numeric'
    })
  if (!startDate.value && !endDate.value) return 'Semua waktu'
  if (startDate.value && endDate.value) {
    return startDate.value === endDate.value
      ? fmt(startDate.value)
      : `${fmt(startDate.value)} - ${fmt(endDate.value)}`
  }
  if (startDate.value) return `Sejak ${fmt(startDate.value)}`
  return `Sampai ${fmt(endDate.value)}`
})

// Perhitungan Ringkasan Keuangan
const totalRevenue = computed(() => {
  return transactions.value.reduce((sum, tx) => sum + tx.grand_total, 0)
})

const totalCost = computed(() => {
  return transactions.value.reduce((sum, tx) => {
    const txCost = (tx.transaction_items || []).reduce(
      (itemSum, item) => itemSum + (item.cost_price * item.qty),
      0
    )
    return sum + txCost
  }, 0)
})

const netProfit = computed(() => {
  return totalRevenue.value - totalCost.value
})

const totalItemsSold = computed(() => {
  return transactions.value.reduce((sum, tx) => sum + tx.total_qty, 0)
})

const formatDate = (isoString) => {
  return new Date(isoString).toLocaleString('id-ID', {
    day: '2-digit',
    month: 'short',
    hour: '2-digit',
    minute: '2-digit'
  })
}

const presetClass = (key) =>
  activePreset.value === key
    ? 'bg-slate-800 text-white border-slate-800'
    : 'bg-white text-slate-700 border-slate-300 hover:bg-slate-50'
</script>

<template>
  <div class="max-w-6xl mx-auto p-4 md:p-6 space-y-6">
    <!-- Header & Filter Periode -->
    <div class="flex flex-col lg:flex-row lg:items-end justify-between gap-4">
      <div>
        <h1 class="text-2xl font-bold text-slate-800">Laporan Penjualan & Laba</h1>
        <p class="text-sm text-slate-500">Pantau omzet bersih, modal terjual, dan peringatan stok menipis</p>
        <p class="text-xs text-emerald-700 font-semibold mt-1 flex items-center gap-1">
          <CalendarDays class="w-3.5 h-3.5" />
          Periode: {{ periodLabel }}
        </p>
      </div>

      <div class="flex flex-col gap-2 lg:items-end">
        <!-- Pilihan cepat -->
        <div class="flex flex-wrap gap-1.5">
          <button
            type="button"
            @click="setToday"
            :class="presetClass('today')"
            class="px-3 py-1.5 border rounded-lg text-xs font-bold cursor-pointer"
          >
            Hari Ini
          </button>
          <button
            type="button"
            @click="setLast7Days"
            :class="presetClass('7d')"
            class="px-3 py-1.5 border rounded-lg text-xs font-bold cursor-pointer"
          >
            7 Hari
          </button>
          <button
            type="button"
            @click="setThisMonth"
            :class="presetClass('month')"
            class="px-3 py-1.5 border rounded-lg text-xs font-bold cursor-pointer"
          >
            Bulan Ini
          </button>
          <button
            type="button"
            @click="setAllTime"
            :class="presetClass('all')"
            class="px-3 py-1.5 border rounded-lg text-xs font-bold cursor-pointer"
          >
            Semua
          </button>
        </div>

        <!-- Kalender -->
        <div class="flex items-center gap-2">
          <input
            v-model="startDate"
            type="date"
            :max="endDate || undefined"
            class="bg-white border border-slate-300 rounded-lg px-3 py-2 text-xs font-bold text-slate-700 focus:outline-none focus:ring-2 focus:ring-emerald-500"
          />
          <span class="text-xs text-slate-500">s/d</span>
          <input
            v-model="endDate"
            type="date"
            :min="startDate || undefined"
            class="bg-white border border-slate-300 rounded-lg px-3 py-2 text-xs font-bold text-slate-700 focus:outline-none focus:ring-2 focus:ring-emerald-500"
          />
          <button
            @click="fetchReports"
            class="p-2 bg-white border border-slate-300 rounded-lg hover:bg-slate-50 text-slate-600 cursor-pointer"
            title="Refresh data"
          >
            <RefreshCw class="w-4 h-4" />
          </button>
        </div>
      </div>
    </div>

    <!-- 4 Kartu Ringkasan Utama -->
    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
      <!-- Total Omzet -->
      <div class="bg-white p-5 rounded-xl shadow-sm border border-slate-200">
        <div class="flex items-center justify-between text-slate-500 mb-2">
          <span class="text-xs font-semibold uppercase">Total Omzet</span>
          <DollarSign class="w-4 h-4 text-emerald-600" />
        </div>
        <p class="text-2xl font-extrabold text-slate-800">
          Rp {{ totalRevenue.toLocaleString('id-ID') }}
        </p>
        <p class="text-xs text-slate-400 mt-1">{{ transactions.length }} transaksi berhasil</p>
      </div>

      <!-- Laba Kotor (Omzet - Modal HPP) -->
      <div class="bg-emerald-600 p-5 rounded-xl shadow-sm text-white">
        <div class="flex items-center justify-between text-emerald-100 mb-2">
          <span class="text-xs font-semibold uppercase">Laba Kotor (Profit)</span>
          <TrendingUp class="w-4 h-4 text-white" />
        </div>
        <p class="text-2xl font-extrabold">
          Rp {{ netProfit.toLocaleString('id-ID') }}
        </p>
        <p class="text-xs text-emerald-100 mt-1">
          Modal HPP: Rp {{ totalCost.toLocaleString('id-ID') }}
        </p>
      </div>

      <!-- Barang Terjual -->
      <div class="bg-white p-5 rounded-xl shadow-sm border border-slate-200">
        <div class="flex items-center justify-between text-slate-500 mb-2">
          <span class="text-xs font-semibold uppercase">Barang Terjual</span>
          <ShoppingBag class="w-4 h-4 text-blue-600" />
        </div>
        <p class="text-2xl font-extrabold text-slate-800">
          {{ totalItemsSold }} <span class="text-sm font-normal text-slate-500">pcs</span>
        </p>
        <p class="text-xs text-slate-400 mt-1">Total kuantitas keluar</p>
      </div>

      <!-- Peringatan Stok Menipis -->
      <div class="bg-white p-5 rounded-xl shadow-sm border border-slate-200">
        <div class="flex items-center justify-between text-slate-500 mb-2">
          <span class="text-xs font-semibold uppercase">Stok Menipis</span>
          <AlertTriangle class="w-4 h-4 text-amber-500" />
        </div>
        <p class="text-2xl font-extrabold" :class="lowStockProducts.length > 0 ? 'text-amber-600' : 'text-slate-800'">
          {{ lowStockProducts.length }} <span class="text-sm font-normal text-slate-500">SKU</span>
        </p>
        <p class="text-xs text-slate-400 mt-1">Perlu segera restock</p>
      </div>
    </div>

    <!-- Grid Bawah: Riwayat Transaksi & Daftar Stok Menipis -->
    <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
      <!-- Tabel Riwayat Transaksi -->
      <div class="lg:col-span-8 bg-white rounded-xl shadow-sm border border-slate-200 overflow-hidden">
        <div class="p-4 border-b border-slate-200">
          <h2 class="font-bold text-slate-800 text-sm">Riwayat Struk Transaksi</h2>
        </div>
        <div class="overflow-x-auto">
          <table class="w-full text-left border-collapse text-sm">
            <thead>
              <tr class="bg-slate-50 border-b border-slate-200 text-xs font-semibold text-slate-600 uppercase">
                <th class="p-3.5">No. Struk</th>
                <th class="p-3.5">Waktu</th>
                <th class="p-3.5">Item</th>
                <th class="p-3.5">Metode</th>
                <th class="p-3.5 text-right">Total Bayar</th>
              </tr>
            </thead>
            <tbody class="divide-y divide-slate-100">
              <tr v-if="loading">
                <td colspan="5" class="p-6 text-center text-slate-400">Memuat laporan...</td>
              </tr>
              <tr v-else-if="transactions.length === 0">
                <td colspan="5" class="p-6 text-center text-slate-400">Belum ada transaksi pada periode ini.</td>
              </tr>
              <tr v-for="tx in transactions" :key="tx.id" class="hover:bg-slate-50">
                <td class="p-3.5 font-mono text-xs font-bold text-slate-700">{{ tx.invoice_no }}</td>
                <td class="p-3.5 text-xs text-slate-500">{{ formatDate(tx.created_at) }}</td>
                <td class="p-3.5 text-xs font-medium">{{ tx.total_qty }} pcs</td>
                <td class="p-3.5">
                  <span class="px-2 py-0.5 bg-slate-100 text-slate-700 rounded text-[11px] font-bold">
                    {{ tx.payment_method }}
                  </span>
                </td>
                <td class="p-3.5 text-right font-bold text-emerald-600">
                  Rp {{ tx.grand_total.toLocaleString('id-ID') }}
                </td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>

      <!-- Panel Peringatan Stok Menipis -->
      <div class="lg:col-span-4 bg-white rounded-xl shadow-sm border border-slate-200 overflow-hidden h-fit">
        <div class="p-4 border-b border-slate-200 bg-amber-50/50 flex items-center gap-2">
          <AlertTriangle class="w-4 h-4 text-amber-600" />
          <h2 class="font-bold text-slate-800 text-sm">Daftar Perlu Restock</h2>
        </div>
        <div class="p-4 divide-y divide-slate-100">
          <div v-if="lowStockProducts.length === 0" class="text-center py-6 text-xs text-slate-400">
            Semua stok barang masih aman!
          </div>
          <div
            v-for="item in lowStockProducts"
            :key="item.id"
            class="py-2.5 flex items-center justify-between gap-2"
          >
            <div class="min-w-0">
              <p class="font-semibold text-slate-800 text-xs truncate">{{ item.name }}</p>
              <p class="text-[11px] font-mono text-slate-400">{{ item.barcode }}</p>
            </div>
            <span class="px-2 py-1 bg-red-100 text-red-700 font-bold rounded text-xs whitespace-nowrap">
              Sisa {{ item.stock }}
            </span>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>