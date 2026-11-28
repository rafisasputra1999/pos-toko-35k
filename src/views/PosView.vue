<script setup>
import { ref, computed, onMounted, nextTick } from "vue";
import { supabase } from "../lib/supabase";
import {
  ScanBarcode,
  Search,
  ShoppingCart,
  Trash2,
  Plus,
  Minus,
  CheckCircle2,
  Printer,
  RotateCcw,
} from "lucide-vue-next";

const products = ref([]);
const cart = ref([]);
const barcodeInput = ref("");
const searchQuery = ref("");
const scannerField = ref(null);

// Pengaturan Promo & Pembayaran
const enablePromo3For100k = ref(true);
const paymentMethod = ref("TUNAI");
const cashReceived = ref(0);
const isProcessing = ref(false);
const lastReceipt = ref(null);

// 1. Ambil daftar produk dari Supabase
const fetchProducts = async () => {
  const { data, error } = await supabase
    .from("products")
    .select("*")
    .order("name", { ascending: true });

  if (!error) products.value = data;
};

// Fokuskan kursor otomatis ke kotak scan barcode
const focusScanner = () => {
  nextTick(() => {
    if (scannerField.value && !lastReceipt.value) {
      scannerField.value.focus();
    }
  });
};

onMounted(() => {
  fetchProducts();
  focusScanner();
});

// 2. Logika saat Barcode di-scan (atau ketik kode lalu Enter)
const handleBarcodeScan = () => {
  const code = barcodeInput.value.trim();
  if (!code) return;

  const foundProduct = products.value.find(
    (p) => p.barcode.toLowerCase() === code.toLowerCase(),
  );

  if (foundProduct) {
    addToCart(foundProduct);
  } else {
    alert(`Barcode "${code}" tidak ditemukan di database!`);
  }

  barcodeInput.value = "";
  focusScanner();
};

// 3. Tambah barang ke keranjang dengan validasi stok
const addToCart = (product) => {
  if (product.stock <= 0) {
    alert(`Stok "${product.name}" habis!`)
    return
  }

  const existingItem = cart.value.find(item => item.product.id === product.id)
  if (existingItem) {
    if (existingItem.qty + 1 > product.stock) {
      alert(`Stok "${product.name}" hanya tersisa ${product.stock} pcs!`)
      return
    }
    existingItem.qty++
  } else {
    cart.value.push({ product, qty: 1 })
  }
  // Hapus focusScanner() di sini agar keyboard HP tidak muncul saat klik manual
}

const updateQty = (index, delta) => {
  const item = cart.value[index]
  const newQty = item.qty + delta

  if (newQty <= 0) {
    cart.value.splice(index, 1)
  } else if (newQty > item.product.stock) {
    alert(`Stok maksimal hanya ${item.product.stock} pcs!`)
  } else {
    item.qty = newQty
  }
  // Hapus focusScanner() di sini juga
}


const removeItem = (index) => {
  cart.value.splice(index, 1);
  focusScanner();
};

// 4. Perhitungan Total, Diskon Bundling, dan Kembalian
const totalItems = computed(() => {
  return cart.value.reduce((sum, item) => sum + item.qty, 0);
});

const subtotal = computed(() => {
  return cart.value.reduce(
    (sum, item) => sum + item.product.sell_price * item.qty,
    0,
  );
});

const promoDiscount = computed(() => {
  if (!enablePromo3For100k.value) return 0;
  const bundles = Math.floor(totalItems.value / 3);
  return bundles * 5000;
});

const grandTotal = computed(() => {
  return Math.max(0, subtotal.value - promoDiscount.value);
});

const changeAmount = computed(() => {
  if (paymentMethod.value !== "TUNAI") return 0;
  return Math.max(0, cashReceived.value - grandTotal.value);
});

// 5. Proses Checkout ke Supabase (RPC process_sale)
const checkout = async () => {
  if (cart.value.length === 0) return;
  if (
    paymentMethod.value === "TUNAI" &&
    cashReceived.value < grandTotal.value
  ) {
    alert("Uang tunai yang diterima kurang dari total belanja!");
    return;
  }

  isProcessing.value = true;
  const invoiceNo = `INV-${Date.now().toString().slice(-8)}`;

  const itemsPayload = cart.value.map((item) => ({
    product_id: item.product.id,
    qty: item.qty,
    price: item.product.sell_price,
    cost_price: item.product.cost_price,
  }));

  const { error } = await supabase.rpc("process_sale", {
    p_invoice_no: invoiceNo,
    p_total_qty: totalItems.value,
    p_subtotal: subtotal.value,
    p_discount: promoDiscount.value,
    p_grand_total: grandTotal.value,
    p_payment_method: paymentMethod.value,
    p_items: itemsPayload,
  });

  isProcessing.value = false;

  if (error) {
    alert("Transaksi gagal: " + error.message);
  } else {
    lastReceipt.value = {
      invoiceNo,
      date: new Date().toLocaleString("id-ID"),
      items: JSON.parse(JSON.stringify(cart.value)),
      totalItems: totalItems.value,
      subtotal: subtotal.value,
      discount: promoDiscount.value,
      grandTotal: grandTotal.value,
      paymentMethod: paymentMethod.value,
      cashReceived:
        paymentMethod.value === "TUNAI" ? cashReceived.value : grandTotal.value,
      change: changeAmount.value,
    };

    cart.value = [];
    cashReceived.value = 0;
    await fetchProducts();
  }
};

const closeReceiptAndNext = () => {
  lastReceipt.value = null;
  focusScanner();
};

const printReceipt = () => {
  window.print();
};

const resetCart = () => {
  cart.value = [];
  cashReceived.value = 0;
  focusScanner();
};

const filteredCatalog = computed(() => {
  const q = searchQuery.value.toLowerCase();
  return products.value.filter(
    (p) =>
      p.name.toLowerCase().includes(q) || p.barcode.toLowerCase().includes(q),
  );
});

const rp = (n) => Number(n || 0).toLocaleString("id-ID");
</script>

<template>
  <div class="max-w-7xl mx-auto p-4 md:p-6">
    <!-- Area Layar Kasir -->
    <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 print:hidden">
      <!-- KOLOM KIRI: Scanner & Katalog Cepat -->
      <div class="lg:col-span-7 space-y-4">
        <!-- Kotak Scan Barcode Utama -->
        <div class="bg-emerald-700 p-4 rounded-xl shadow-sm text-white">
          <label
            class="text-xs font-medium text-emerald-100 flex items-center gap-1.5 mb-2"
          >
            <ScanBarcode class="w-4 h-4" />
            SCAN BARCODE BARANG (Otomatis Masuk Keranjang)
          </label>
          <form @submit.prevent="handleBarcodeScan" class="flex gap-2">
            <input
              ref="scannerField"
              v-model="barcodeInput"
              type="text"
              placeholder="Arahkan scanner ke barcode atau ketik kode lalu Enter..."
              class="w-full bg-white text-slate-900 font-mono font-bold px-4 py-3 rounded-lg focus:outline-none focus:ring-4 focus:ring-emerald-400"
            />
            <button
              type="submit"
              class="bg-slate-900 hover:bg-slate-800 text-white px-5 py-3 rounded-lg font-semibold text-sm cursor-pointer"
            >
              Input
            </button>
          </form>
        </div>

        <!-- Pencarian Katalog Manual -->
        <div class="bg-white p-4 rounded-xl shadow-sm border border-slate-200">
          <div class="flex items-center justify-between gap-3 mb-4">
            <h2 class="font-bold text-slate-800 text-sm">
              Pilih Manual / Katalog Stok
            </h2>
            <div class="relative w-60">
              <Search class="w-4 h-4 absolute left-3 top-2.5 text-slate-400" />
              <input
                v-model="searchQuery"
                type="text"
                placeholder="Cari nama barang..."
                class="w-full pl-9 pr-3 py-1.5 border border-slate-300 rounded-lg text-xs focus:outline-none focus:ring-2 focus:ring-emerald-500"
              />
            </div>
          </div>

          <div
            class="grid grid-cols-2 sm:grid-cols-3 gap-3 max-h-460px overflow-y-auto pr-1"
          >
            <button
              v-for="item in filteredCatalog"
              :key="item.id"
              type="button"
              @click="addToCart(item)"
              :disabled="item.stock <= 0"
              :class="
                item.stock <= 0
                  ? 'opacity-50 cursor-not-allowed bg-slate-50'
                  : 'hover:border-emerald-500 hover:shadow-sm bg-white cursor-pointer'
              "
              class="text-left p-3 rounded-xl border border-slate-200 transition flex flex-col justify-between"
            >
              <div>
                <span class="text-[10px] font-mono text-slate-400 block">{{
                  item.barcode
                }}</span>
                <p
                  class="font-semibold text-slate-800 text-sm line-clamp-2 mt-0.5"
                >
                  {{ item.name }}
                </p>
              </div>
              <div
                class="mt-3 pt-2 border-t border-slate-100 flex items-center justify-between"
              >
                <span class="font-bold text-emerald-600 text-xs">
                  Rp {{ rp(item.sell_price) }}
                </span>
                <span
                  :class="
                    item.stock <= item.min_stock
                      ? 'text-red-600 font-bold'
                      : 'text-slate-500'
                  "
                  class="text-[11px]"
                >
                  Stok: {{ item.stock }}
                </span>
              </div>
            </button>
          </div>
        </div>
      </div>

      <!-- KOLOM KANAN: Keranjang & Pembayaran -->
      <div class="lg:col-span-5">
        <div
          class="bg-white rounded-xl shadow-sm border border-slate-200 flex flex-col h-full"
        >
          <!-- Header Keranjang -->
          <div
            class="p-4 border-b border-slate-200 flex items-center justify-between"
          >
            <div class="flex items-center gap-2">
              <ShoppingCart class="w-5 h-5 text-emerald-600" />
              <h2 class="font-bold text-slate-800">Keranjang Belanja</h2>
            </div>
            <div class="flex items-center gap-2">
              <button
                type="button"
                @click="resetCart"
                :disabled="cart.length === 0"
                class="p-1.5 text-slate-400 hover:text-red-600 disabled:opacity-40 cursor-pointer"
                title="Kosongkan keranjang"
              >
                <RotateCcw class="w-4 h-4" />
              </button>
              <span
                class="bg-emerald-100 text-emerald-800 text-xs font-bold px-2.5 py-1 rounded-full"
              >
                {{ totalItems }} Item
              </span>
            </div>
          </div>

          <!-- Daftar Item di Keranjang -->
          <div class="p-4 flex-1 space-y-3 max-h-300px overflow-y-auto">
            <div
              v-if="cart.length === 0"
              class="text-center py-12 text-slate-400 text-sm"
            >
              Keranjang masih kosong.<br />Silakan klik barang di kiri atau scan
              barcode.
            </div>

            <div
              v-for="(item, index) in cart"
              :key="item.product.id"
              class="flex items-center justify-between gap-2 p-2.5 bg-slate-50 rounded-lg border border-slate-100"
            >
              <div class="min-w-0 flex-1">
                <p class="font-semibold text-slate-800 text-sm truncate">
                  {{ item.product.name }}
                </p>
                <p class="text-xs text-slate-500">
                  Rp {{ rp(item.product.sell_price) }} x {{ item.qty }}
                </p>
              </div>
              <div class="flex items-center gap-1.5">
                <button
                  type="button"
                  @click="updateQty(index, -1)"
                  class="p-1 bg-white border border-slate-300 rounded hover:bg-slate-100 cursor-pointer"
                >
                  <Minus class="w-3.5 h-3.5" />
                </button>
                <span class="w-6 text-center text-sm font-bold text-slate-800">
                  {{ item.qty }}
                </span>
                <button
                  type="button"
                  @click="updateQty(index, 1)"
                  class="p-1 bg-white border border-slate-300 rounded hover:bg-slate-100 cursor-pointer"
                >
                  <Plus class="w-3.5 h-3.5" />
                </button>
                <button
                  type="button"
                  @click="removeItem(index)"
                  class="p-1 text-slate-400 hover:text-red-600 ml-1 cursor-pointer"
                >
                  <Trash2 class="w-4 h-4" />
                </button>
              </div>
            </div>
          </div>

          <!-- Ringkasan & Pembayaran -->
          <div class="p-4 border-t border-slate-200 space-y-3 bg-slate-50 rounded-b-xl">
            <label
              class="flex items-center gap-2 text-xs text-slate-700 cursor-pointer"
            >
              <input
                type="checkbox"
                v-model="enablePromo3For100k"
                class="rounded border-slate-300 text-emerald-600 focus:ring-emerald-500"
              />
              Aktifkan promo paket 3 barang Rp 100.000
            </label>

            <div class="space-y-1.5 text-sm">
              <div class="flex justify-between text-slate-600">
                <span>Subtotal ({{ totalItems }} pcs)</span>
                <span>Rp {{ rp(subtotal) }}</span>
              </div>
              <div class="flex justify-between text-emerald-700">
                <span>Diskon Paket 35K</span>
                <span>- Rp {{ rp(promoDiscount) }}</span>
              </div>
              <div
                class="flex justify-between items-center pt-2 border-t border-slate-200"
              >
                <span class="font-bold text-slate-800">TOTAL BAYAR</span>
                <span class="font-bold text-xl text-emerald-700">
                  Rp {{ rp(grandTotal) }}
                </span>
              </div>
            </div>

            <div class="grid grid-cols-2 gap-2">
              <button
                type="button"
                @click="paymentMethod = 'TUNAI'"
                :class="
                  paymentMethod === 'TUNAI'
                    ? 'bg-slate-800 text-white'
                    : 'bg-white text-slate-700 border border-slate-300'
                "
                class="py-2 rounded-lg text-xs font-bold cursor-pointer"
              >
                TUNAI (CASH)
              </button>
              <button
                type="button"
                @click="paymentMethod = 'QRIS'"
                :class="
                  paymentMethod === 'QRIS'
                    ? 'bg-slate-800 text-white'
                    : 'bg-white text-slate-700 border border-slate-300'
                "
                class="py-2 rounded-lg text-xs font-bold cursor-pointer"
              >
                QRIS / TRANSFER
              </button>
            </div>

            <div v-if="paymentMethod === 'TUNAI'" class="space-y-2">
              <div class="flex gap-2">
                <input
                  v-model.number="cashReceived"
                  type="number"
                  min="0"
                  placeholder="Uang diterima..."
                  class="w-full px-3 py-2 border border-slate-300 rounded-lg text-sm font-mono focus:outline-none focus:ring-2 focus:ring-emerald-500"
                />
                <button
                  type="button"
                  @click="cashReceived = grandTotal"
                  class="px-3 py-2 bg-slate-200 hover:bg-slate-300 text-slate-800 rounded-lg text-xs font-bold whitespace-nowrap cursor-pointer"
                >
                  Uang Pas
                </button>
              </div>
              <div class="flex justify-between text-sm">
                <span class="text-slate-600">Kembalian:</span>
                <span class="font-bold text-slate-800">
                  Rp {{ rp(changeAmount) }}
                </span>
              </div>
            </div>

            <button
              type="button"
              @click="checkout"
              :disabled="cart.length === 0 || isProcessing"
              class="w-full py-3.5 bg-emerald-600 hover:bg-emerald-700 disabled:bg-slate-300 text-white font-bold rounded-xl shadow-sm transition cursor-pointer disabled:cursor-not-allowed"
            >
              {{ isProcessing ? "Memproses..." : "SELESAIKAN TRANSAKSI" }}
            </button>
          </div>
        </div>
      </div>
    </div>

    <!-- Modal Struk -->
    <div
      v-if="lastReceipt"
      class="fixed inset-0 bg-black/50 flex items-center justify-center p-4 z-50 print:static print:bg-white print:p-0 print:block"
    >
      <div
        class="bg-white w-full max-w-sm rounded-xl shadow-xl p-5 max-h-[90vh] overflow-y-auto print:shadow-none print:max-h-none print:max-w-full print:p-0"
      >
        <div class="text-center mb-4 print:hidden">
          <CheckCircle2 class="w-12 h-12 text-emerald-600 mx-auto" />
          <h3 class="font-bold text-slate-800 mt-2">Transaksi Berhasil!</h3>
          <p class="text-xs text-slate-500">Terimaksih sudaj berbelanja di Suryamode Payakumbuh</p>
        </div>

        <!-- Isi Struk -->
        <div class="font-mono text-xs text-slate-800 space-y-2">
          <div class="text-center">
            <p class="font-bold text-sm">TOKO SERBA 35K</p>
            <p>{{ lastReceipt.invoiceNo }} | {{ lastReceipt.date }}</p>
          </div>

          <div class="border-t border-dashed border-slate-400 pt-2 space-y-1.5">
            <div v-for="item in lastReceipt.items" :key="item.product.id">
              <p>{{ item.product.name }}</p>
              <div class="flex justify-between">
                <span>{{ item.qty }} x {{ rp(item.product.sell_price) }}</span>
                <span>{{ rp(item.qty * item.product.sell_price) }}</span>
              </div>
            </div>
          </div>

          <div class="border-t border-dashed border-slate-400 pt-2 space-y-1">
            <div class="flex justify-between">
              <span>Subtotal</span>
              <span>{{ rp(lastReceipt.subtotal) }}</span>
            </div>
            <div class="flex justify-between">
              <span>Diskon Promo</span>
              <span>-{{ rp(lastReceipt.discount) }}</span>
            </div>
            <div class="flex justify-between font-bold text-sm">
              <span>TOTAL</span>
              <span>Rp {{ rp(lastReceipt.grandTotal) }}</span>
            </div>
            <div class="flex justify-between">
              <span>Bayar ({{ lastReceipt.paymentMethod }})</span>
              <span>{{ rp(lastReceipt.cashReceived) }}</span>
            </div>
            <div class="flex justify-between">
              <span>Kembalian</span>
              <span>Rp {{ rp(lastReceipt.change) }}</span>
            </div>
          </div>

          <p class="text-center pt-2 border-t border-dashed border-slate-400">
            Terima kasih telah berbelanja!
          </p>
        </div>

        <div class="flex gap-2 mt-5 print:hidden">
          <button
            type="button"
            @click="printReceipt"
            class="flex-1 py-2.5 bg-slate-800 hover:bg-slate-900 text-white rounded-xl text-xs font-bold flex items-center justify-center gap-1.5 cursor-pointer"
          >
            <Printer class="w-4 h-4" />
            Cetak Struk
          </button>
          <button
            type="button"
            @click="closeReceiptAndNext"
            class="flex-1 py-2.5 bg-emerald-600 hover:bg-emerald-700 text-white rounded-xl text-xs font-bold flex items-center justify-center gap-1.5 cursor-pointer"
          >
            <RotateCcw class="w-4 h-4" />
            Transaksi Baru
          </button>
        </div>
      </div>
    </div>
  </div>
</template>