<script setup>
import { ref, computed, onMounted } from "vue";
import { supabase } from "../lib/supabase";
import {
  Plus,
  Search,
  Barcode,
  PackagePlus,
  Trash2,
  AlertTriangle,
} from "lucide-vue-next";
import BarcodeModal from "../components/BarcodeModal.vue";

const products = ref([]);
const loading = ref(true);
const searchQuery = ref("");
const selectedProductForBarcode = ref(null);

// Form state untuk input barang baru
const form = ref({
  barcode: "",
  name: "",
  category: "Fashion",
  cost_price: "",
  sell_price: 35000,
  stock: 10,
  min_stock: 5,
});

const categories = [
  "Fashion",
  "Rumah Tangga",
  "Aksesoris",
  "Kosmetik",
  "Mainan",
  "Umum",
];

// 1. Ambil daftar produk dari Supabase
const fetchProducts = async () => {
  loading.value = true;
  const { data, error } = await supabase
    .from("products")
    .select("*")
    .order("created_at", { ascending: false });

  if (error) {
    console.error("Error mengambil data:", error.message);
  } else {
    products.value = data;
  }
  loading.value = false;
};

onMounted(fetchProducts);

// 2. Buat kode barcode otomatis jika barang belum punya barcode
const generateRandomBarcode = () => {
  const randomNum = Math.floor(100000 + Math.random() * 900000);
  form.value.barcode = `35K-${randomNum}`;
};

// 3. Simpan barang baru ke database
const saveProduct = async () => {
  if (!form.value.barcode || !form.value.name || !form.value.cost_price) {
    alert("Mohon lengkapi Kode Barcode, Nama Barang, dan Harga Modal!");
    return;
  }

  const { data, error } = await supabase
    .from("products")
    .insert([
      {
        barcode: form.value.barcode.trim(),
        name: form.value.name.trim(),
        category: form.value.category,
        cost_price: Number(form.value.cost_price),
        sell_price: Number(form.value.sell_price),
        stock: Number(form.value.stock),
        min_stock: Number(form.value.min_stock),
      },
    ])
    .select();

  if (error) {
    alert("Gagal menyimpan: " + error.message);
  } else if (data && data.length > 0) {
    // Masukkan item baru (data[0]) ke urutan paling atas tabel
    products.value.unshift(data[0]);

    // Reset form setelah berhasil simpan
    form.value = {
      barcode: "",
      name: "",
      category: "Fashion",
      cost_price: "",
      sell_price: 35000,
      stock: 10,
      min_stock: 5,
    };
  }
};

// 4. Tambah stok cepat (+1)
const addStock = async (product, amount = 1) => {
  const newStock = product.stock + amount;
  const { error } = await supabase
    .from("products")
    .update({ stock: newStock })
    .eq("id", product.id);

  if (!error) {
    product.stock = newStock;
  }
};

// 5. Hapus barang dari database
// 5. Hapus barang dari database
const deleteProduct = async (id) => {
  if (!confirm('Yakin ingin menghapus barang ini?')) return
  
  const { error } = await supabase
    .from('products')
    .delete()
    .eq('id', id)

  if (error) {
    alert('Gagal menghapus barang: ' + error.message)
  } else {
    products.value = products.value.filter(p => p.id !== id)
  }
}


// 6. Filter pencarian barang
const filteredProducts = computed(() => {
  const q = searchQuery.value.toLowerCase();
  return products.value.filter(
    (p) =>
      p.name.toLowerCase().includes(q) ||
      p.barcode.toLowerCase().includes(q) ||
      p.category.toLowerCase().includes(q),
  );
});
</script>

<template>
  <div class="max-w-6xl mx-auto p-4 md:p-6">
    <!-- Header & Pencarian -->
    <div
      class="flex flex-col md:flex-row md:items-center justify-between gap-4 mb-6"
    >
      <div>
        <h1 class="text-2xl font-bold text-slate-800">
          Manajemen Stok & Barcode
        </h1>
        <p class="text-sm text-slate-500">
          Input barang baru, pantau harga modal, dan cetak stiker label 35K
        </p>
      </div>

      <div class="relative w-full md:w-72">
        <Search class="w-4 h-4 absolute left-3 top-3 text-slate-400" />
        <input
          v-model="searchQuery"
          type="text"
          placeholder="Cari nama atau scan barcode..."
          class="w-full pl-9 pr-4 py-2 bg-white border border-slate-300 rounded-lg text-sm focus:outline-none focus:ring-2 focus:ring-emerald-500"
        />
      </div>
    </div>

    <!-- Form Tambah Barang Baru -->
    <div class="bg-white p-5 rounded-xl shadow-sm border border-slate-200 mb-6">
      <h2 class="font-semibold text-slate-800 mb-4 flex items-center gap-2">
        <Plus class="w-5 h-5 text-emerald-600" />
        Input Barang Baru
      </h2>

      <form
        @submit.prevent="saveProduct"
        class="grid grid-cols-1 md:grid-cols-6 gap-4"
      >
        <!-- Barcode + Tombol Auto -->
        <div class="md:col-span-2">
          <label class="block text-xs font-medium text-slate-600 mb-1"
            >Kode Barcode *</label
          >
          <div class="flex gap-1">
            <input
              v-model="form.barcode"
              type="text"
              placeholder="Scan / ketik kode..."
              class="w-full border border-slate-300 rounded-lg px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-emerald-500"
            />
            <button
              type="button"
              @click="generateRandomBarcode"
              class="px-3 py-2 bg-slate-100 hover:bg-slate-200 text-slate-700 rounded-lg text-xs font-medium whitespace-nowrap"
              title="Buat kode otomatis"
            >
              Auto
            </button>
          </div>
        </div>

        <!-- Nama Barang -->
        <div class="md:col-span-2">
          <label class="block text-xs font-medium text-slate-600 mb-1"
            >Nama Barang *</label
          >
          <input
            v-model="form.name"
            type="text"
            placeholder="Contoh: Pashmina Ceruty Babydoll"
            class="w-full border border-slate-300 rounded-lg px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-emerald-500"
          />
        </div>

        <!-- Kategori -->
        <div>
          <label class="block text-xs font-medium text-slate-600 mb-1"
            >Kategori</label
          >
          <select
            v-model="form.category"
            class="w-full border border-slate-300 rounded-lg px-3 py-2 text-sm bg-white focus:outline-none focus:ring-2 focus:ring-emerald-500"
          >
            <option v-for="cat in categories" :key="cat" :value="cat">
              {{ cat }}
            </option>
          </select>
        </div>

        <!-- Harga Modal -->
        <div>
          <label class="block text-xs font-medium text-slate-600 mb-1"
            >Harga Modal (Rp)</label
          >
          <input
            v-model.number="form.cost_price"
            type="number"
            placeholder="22000"
            class="w-full border border-slate-300 rounded-lg px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-emerald-500"
          />
        </div>

        <!-- Stok Awal -->
        <div>
          <label class="block text-xs font-medium text-slate-600 mb-1"
            >Stok Awal</label
          >
          <input
            v-model.number="form.stock"
            type="number"
            class="w-full border border-slate-300 rounded-lg px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-emerald-500"
          />
        </div>

        <!-- Harga Jual -->
        <div>
          <label class="block text-xs font-medium text-slate-600 mb-1"
            >Harga Jual (Rp)</label
          >
          <input
            v-model.number="form.sell_price"
            type="number"
            class="w-full border border-slate-300 rounded-lg px-3 py-2 text-sm bg-slate-50 font-semibold text-emerald-700"
          />
        </div>

        <!-- Info Estimasi Profit -->
        <div class="md:col-span-2 flex items-end pb-2">
          <p v-if="form.cost_price" class="text-xs text-slate-600">
            Estimasi Profit:
            <span class="font-bold text-emerald-600">
              Rp
              {{ (form.sell_price - form.cost_price).toLocaleString("id-ID") }}
              / pcs
            </span>
          </p>
        </div>

        <!-- Tombol Simpan -->
        <div class="md:col-span-2 flex items-end">
          <button
            type="submit"
            class="w-full bg-emerald-600 hover:bg-emerald-700 text-white font-medium py-2 px-4 rounded-lg text-sm transition cursor-pointer"
          >
            + Simpan ke Stok
          </button>
        </div>
      </form>
    </div>

    <!-- Tabel Daftar Produk -->
    <div
      class="bg-white rounded-xl shadow-sm border border-slate-200 overflow-hidden"
    >
      <div class="overflow-x-auto">
        <table class="w-full text-left border-collapse">
          <thead>
            <tr
              class="bg-slate-50 border-b border-slate-200 text-xs font-semibold text-slate-600 uppercase"
            >
              <th class="p-4">Barcode</th>
              <th class="p-4">Nama Barang</th>
              <th class="p-4">Kategori</th>
              <th class="p-4">Modal (HPP)</th>
              <th class="p-4">Profit</th>
              <th class="p-4">Sisa Stok</th>
              <th class="p-4 text-right">Aksi</th>
            </tr>
          </thead>
          <tbody class="divide-y divide-slate-100 text-sm">
            <tr v-if="loading">
              <td colspan="7" class="p-8 text-center text-slate-400">
                Memuat data stok...
              </td>
            </tr>
            <tr v-else-if="filteredProducts.length === 0">
              <td colspan="7" class="p-8 text-center text-slate-400">
                Belum ada barang. Silakan input barang pertama Anda di atas.
              </td>
            </tr>
            <tr
              v-for="item in filteredProducts"
              :key="item.id"
              class="hover:bg-slate-50"
            >
              <td class="p-4 font-mono text-xs text-slate-600">
                {{ item.barcode }}
              </td>
              <td class="p-4 font-medium text-slate-800">{{ item.name }}</td>
              <td class="p-4">
                <span
                  class="px-2.5 py-1 bg-slate-100 text-slate-600 rounded-full text-xs"
                >
                  {{ item.category }}
                </span>
              </td>
              <td class="p-4 text-slate-600">
                Rp {{ item.cost_price.toLocaleString("id-ID") }}
              </td>
              <td class="p-4 font-medium text-emerald-600">
                +Rp
                {{ (item.sell_price - item.cost_price).toLocaleString("id-ID") }}
              </td>
              <td class="p-4">
                <span
                  :class="
                    item.stock <= item.min_stock
                      ? 'text-red-600 font-bold'
                      : 'text-slate-700'
                  "
                  class="inline-flex items-center gap-1.5"
                >
                  <AlertTriangle
                    v-if="item.stock <= item.min_stock"
                    class="w-4 h-4"
                  />
                  {{ item.stock }} pcs
                </span>
              </td>
              <td class="p-4">
                <div class="flex items-center justify-end gap-1.5">
                  <button
                    type="button"
                    @click="addStock(item, 1)"
                    class="p-1.5 text-slate-500 hover:text-emerald-600 hover:bg-emerald-50 rounded cursor-pointer"
                    title="Tambah stok +1"
                  >
                    <PackagePlus class="w-4 h-4" />
                  </button>
                  <button
                    type="button"
                    @click="selectedProductForBarcode = item"
                    class="p-1.5 text-slate-500 hover:text-slate-900 hover:bg-slate-100 rounded cursor-pointer"
                    title="Cetak barcode"
                  >
                    <Barcode class="w-4 h-4" />
                  </button>
                  <button
                    type="button"
                    @click="deleteProduct(item.id)"
                    class="p-1.5 text-slate-400 hover:text-red-600 hover:bg-red-50 rounded cursor-pointer"
                    title="Hapus barang"
                  >
                    <Trash2 class="w-4 h-4" />
                  </button>
                </div>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>

    <!-- Modal Barcode -->
    <BarcodeModal
      v-if="selectedProductForBarcode"
      :product="selectedProductForBarcode"
      @close="selectedProductForBarcode = null"
    />
  </div>
</template>