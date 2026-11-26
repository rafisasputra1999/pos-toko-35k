<script setup>
import { ref, onMounted, watch } from 'vue'
import JsBarcode from 'jsbarcode'
import { Printer, X } from 'lucide-vue-next'

const props = defineProps({
  product: { type: Object, required: true }
})

const emit = defineEmits(['close'])
const barcodeSvg = ref(null)
const printQty = ref(1)

const generateBarcode = () => {
  if (barcodeSvg.value && props.product?.barcode) {
    JsBarcode(barcodeSvg.value, props.product.barcode, {
      format: 'CODE128',
      width: 2,
      height: 50,
      displayValue: true,
      fontSize: 14,
      margin: 5
    })
  }
}

onMounted(generateBarcode)
watch(() => props.product, generateBarcode)

const printLabel = () => {
  window.print()
}
</script>

<template>
  <div class="fixed inset-0 bg-black/50 flex items-center justify-center p-4 z-50">
    <!-- Area Modal (Disembunyikan saat print) -->
    <div class="bg-white rounded-xl max-w-md w-full p-6 shadow-xl print:hidden">
      <div class="flex justify-between items-center border-b pb-3 mb-4">
        <h3 class="font-bold text-lg text-slate-800">Cetak Label Barcode</h3>
        <button @click="emit('close')" class="text-slate-400 hover:text-slate-600">
          <X class="w-5 h-5" />
        </button>
      </div>

      <!-- Preview Stiker -->
      <div class="bg-slate-50 border-2 border-dashed border-slate-300 rounded-lg p-4 flex flex-col items-center justify-center mb-4">
        <p class="font-bold text-sm text-slate-800 uppercase text-center line-clamp-1">
          {{ product.name }}
        </p>
        <svg ref="barcodeSvg" class="my-1"></svg>
        <p class="font-extrabold text-base text-slate-900">
          Rp {{ product.sell_price.toLocaleString('id-ID') }}
        </p>
      </div>

      <div class="mb-5">
        <label class="block text-sm font-medium text-slate-700 mb-1">Jumlah Stiker Dicetak</label>
        <input 
          v-model.number="printQty" 
          type="number" 
          min="1" 
          max="100"
          class="w-full border border-slate-300 rounded-lg px-3 py-2 focus:outline-none focus:ring-2 focus:ring-emerald-500"
        />
      </div>

      <div class="flex gap-3">
        <button 
          @click="emit('close')" 
          class="flex-1 py-2.5 border border-slate-300 rounded-lg font-medium text-slate-700 hover:bg-slate-50"
        >
          Batal
        </button>
        <button 
          @click="printLabel" 
          class="flex-1 py-2.5 bg-emerald-600 hover:bg-emerald-700 text-white rounded-lg font-medium flex items-center justify-center gap-2"
        >
          <Printer class="w-4 h-4" />
          Cetak ({{ printQty }}x)
        </button>
      </div>
    </div>

    <!-- Area Khusus Print (Hanya muncul saat dialog print browser aktif) -->
    <div class="hidden print:block print:w-full">
      <div class="grid grid-cols-2 gap-2">
        <div 
          v-for="n in printQty" 
          :key="n" 
          class="border border-slate-300 p-2 flex flex-col items-center justify-center text-center break-inside-avoid"
        >
          <p class="font-bold text-xs uppercase truncate w-full">{{ product.name }}</p>
          <img 
            :src="`https://metafloor.com{product.barcode}&scale=2&height=10&includetext`" 
            alt="barcode" 
            class="h-12 my-1"
          />
          <p class="font-extrabold text-sm">Rp {{ product.sell_price.toLocaleString('id-ID') }}</p>
        </div>
      </div>
    </div>
  </div>
</template>
