<script setup>
import { ref, computed } from 'vue'
import LandingPage from './components/LandingPage.vue'

const step = ref('landing')
const currentQuestion = ref(0)
const selectedAnswer = ref('')
const answers = ref([])
const name = ref('')
const email = ref('')

const questions = [
  {
    question: 'Ketika mempelajari materi baru, kamu lebih suka...',
    options: [
      { text: 'Melihat gambar atau diagram', type: 'visual' },
      { text: 'Mendengarkan penjelasan', type: 'auditori' },
      { text: 'Langsung mencoba praktik', type: 'kinestetik' }
    ]
  },
  {
    question: 'Saat mengingat informasi, kamu biasanya...',
    options: [
      { text: 'Mengingat bentuk atau warna', type: 'visual' },
      { text: 'Mengingat suara atau percakapan', type: 'auditori' },
      { text: 'Mengingat pengalaman langsung', type: 'kinestetik' }
    ]
  },
  {
    question: 'Ketika belajar untuk ujian, kamu lebih memilih...',
    options: [
      { text: 'Membaca catatan dan rangkuman', type: 'visual' },
      { text: 'Mendengarkan rekaman materi', type: 'auditori' },
      { text: 'Mengerjakan latihan soal', type: 'kinestetik' }
    ]
  },
  {
    question: 'Jika seseorang menjelaskan arah jalan, kamu lebih suka...',
    options: [
      { text: 'Melihat peta atau gambar', type: 'visual' },
      { text: 'Mendengarkan petunjuk lisan', type: 'auditori' },
      { text: 'Mencoba melewati jalannya langsung', type: 'kinestetik' }
    ]
  },
  {
    question: 'Saat mengikuti pelajaran, kamu lebih tertarik pada...',
    options: [
      { text: 'Slide presentasi dan tulisan', type: 'visual' },
      { text: 'Penjelasan dan diskusi guru', type: 'auditori' },
      { text: 'Demonstrasi dan praktik', type: 'kinestetik' }
    ]
  },
  {
    question: 'Ketika mempelajari aplikasi baru, kamu akan...',
    options: [
      { text: 'Melihat panduan gambar atau video', type: 'visual' },
      { text: 'Mendengarkan penjelasan seseorang', type: 'auditori' },
      { text: 'Mencoba fitur-fiturnya sendiri', type: 'kinestetik' }
    ]
  },
  {
    question: 'Ketika menghafal materi, cara yang nyaman adalah...',
    options: [
      { text: 'Membuat catatan dan mind map', type: 'visual' },
      { text: 'Membaca materi dengan suara keras', type: 'auditori' },
      { text: 'Menulis ulang dan berlatih', type: 'kinestetik' }
    ]
  },
  {
    question: 'Dalam kegiatan kelompok, kamu paling suka...',
    options: [
      { text: 'Membuat poster atau desain', type: 'visual' },
      { text: 'Berdiskusi dan menyampaikan ide', type: 'auditori' },
      { text: 'Membuat atau mempraktikkan sesuatu', type: 'kinestetik' }
    ]
  }
]

const current = computed(() => questions[currentQuestion.value])

const scores = computed(() => {
  const result = {
    visual: 0,
    auditori: 0,
    kinestetik: 0
  }

  answers.value.forEach(type => {
    if (type) result[type]++
  })

  return result
})

const resultType = computed(() => {
  const highest = Math.max(
    scores.value.visual,
    scores.value.auditori,
    scores.value.kinestetik
  )

  if (scores.value.visual === highest) return 'visual'
  if (scores.value.auditori === highest) return 'auditori'
  return 'kinestetik'
})

const results = {
  visual: {
    title: 'Visual',
    description: 'Kamu cenderung lebih mudah memahami informasi melalui penglihatan.',
    tips: [
      'Gunakan gambar, diagram, dan mind map.',
      'Buat catatan dengan warna berbeda.',
      'Manfaatkan video atau infografis.'
    ]
  },
  auditori: {
    title: 'Auditori',
    description: 'Kamu cenderung lebih nyaman memahami informasi melalui suara.',
    tips: [
      'Coba belajar melalui diskusi.',
      'Dengarkan penjelasan atau rekaman materi.',
      'Bacalah catatan dengan suara keras.'
    ]
  },
  kinestetik: {
    title: 'Kinestetik',
    description: 'Kamu cenderung nyaman belajar melalui praktik langsung.',
    tips: [
      'Perbanyak latihan dan praktik.',
      'Gunakan simulasi atau eksperimen.',
      'Selingi belajar dengan aktivitas bergerak.'
    ]
  }
}

const resultInfo = computed(() => results[resultType.value])

function startQuiz() {
  currentQuestion.value = 0
  selectedAnswer.value = ''
  answers.value = []
  step.value = 'quiz'
}

function nextQuestion() {
  if (!selectedAnswer.value) return

  answers.value[currentQuestion.value] = selectedAnswer.value

  if (currentQuestion.value < questions.length - 1) {
    currentQuestion.value++
    selectedAnswer.value = ''
  } else {
    step.value = 'form'
  }
}

function showResult() {
  step.value = 'result'
}

function restartQuiz() {
  name.value = ''
  email.value = ''
  answers.value = []
  startQuiz()
  step.value = 'landing'
}
</script>

<template>
  <main class="min-h-screen  bg-slate-100 px-4 py-10 flex items-center justify-center">
    <LandingPage v-if="step === 'landing'" @start-quiz="startQuiz" />

    <!-- HALAMAN AWAL -->
    <section v-if="step === 'home'" class="w-full max-w-xl rounded-2xl bg-white p-8 md:p-12 shadow-lg text-center">
      <div class="text-left text-2xl font-extrabold text-blue-600 mb-10">
        Belajar<span class="text-slate-900">Pas</span>
      </div>

      <div class="text-6xl mb-6">📚</div>

      <p class="text-sm font-bold tracking-widest text-blue-600 mb-3">
        KENALI CARA BELAJARMU
      </p>

      <h1 class="text-3xl md:text-4xl font-bold text-slate-900 leading-tight mb-5">
        Setiap Orang Punya Cara Belajar yang Berbeda
      </h1>

      <p class="text-slate-500 leading-relaxed mb-8">
        Ikuti kuis sederhana untuk mengenali kecenderungan gaya
        belajarmu dan temukan tips belajar yang bisa kamu coba.
      </p>

      <button @click="startQuiz"
        class="w-full rounded-xl bg-blue-600 px-6 py-4 font-semibold text-white hover:bg-blue-700 transition">
        Mulai Kuis Sekarang →
      </button>

      <p class="text-xs text-slate-400 mt-5">
        8 pertanyaan · Gratis · Hanya beberapa menit
      </p>
    </section>

    <!-- HALAMAN KUIS -->
    <section v-else-if="step === 'quiz'" class="w-full max-w-xl rounded-2xl bg-white p-6 md:p-10 shadow-lg">
       <button @click="step = 'landing'"
        class="mb-6 flex items-center gap-2 rounded-lg border border-slate-300 px-4 py-2 text-sm font-medium text-slate-600 transition hover:bg-slate-100">
        <span>←</span>
        Kembali ke Beranda
      </button>
      <div class="text-2xl font-extrabold text-blue-600 mb-8">
        Belajar<span class="text-slate-900">Pas</span>
      </div>

      <div class="flex justify-between text-sm text-slate-500 mb-3">
        <span>Pertanyaan {{ currentQuestion + 1 }} dari 8</span>
        <span>{{ Math.round(((currentQuestion + 1) / 8) * 100) }}%</span>
      </div>

      <div class="w-full h-2 bg-slate-200 rounded-full overflow-hidden mb-8">
        <div class="h-full bg-blue-600 transition-all" :style="{ width: `${((currentQuestion + 1) / 8) * 100}%` }">
        </div>
      </div>

      <p class="text-xs font-bold tracking-widest text-blue-600 mb-3">
        PILIH JAWABANMU
      </p>

      <h2 class="text-xl md:text-2xl font-bold text-slate-900 mb-7">
        {{ current.question }}
      </h2>

      <div class="space-y-3">
        <button v-for="option in current.options" :key="option.type" @click="selectedAnswer = option.type"
          class="w-full flex items-center justify-between gap-3 rounded-xl border p-4 text-left transition" :class="selectedAnswer === option.type
            ? 'border-blue-600 bg-blue-50 text-blue-700'
            : 'border-slate-200 hover:border-blue-400 text-slate-700'">
          <span>{{ option.text }}</span>
          <span>{{ selectedAnswer === option.type ? '✓' : '○' }}</span>
        </button>
      </div>

      <button @click="nextQuestion" :disabled="!selectedAnswer"
        class="w-full mt-8 rounded-xl bg-blue-600 px-6 py-4 font-semibold text-white hover:bg-blue-700 disabled:bg-slate-300 disabled:cursor-not-allowed transition">
        {{ currentQuestion === 7 ? 'Selesai' : 'Lanjutkan' }} →
      </button>
     
    </section>

    <!-- FORMULIR -->
    <section v-else-if="step === 'form'" class="w-full max-w-xl rounded-2xl bg-white p-8 md:p-10 shadow-lg">
      <div class="text-2xl font-extrabold text-blue-600 mb-8">
        Belajar<span class="text-slate-900">Pas</span>
      </div>

      <div class="text-5xl text-center mb-5">✉️</div>

      <p class="text-center text-xs font-bold tracking-widest text-blue-600 mb-3">
        TINGGAL SATU LANGKAH LAGI
      </p>

      <h2 class="text-2xl font-bold text-slate-900 text-center mb-3">
        Siapa Namamu?
      </h2>

      <p class="text-center text-slate-500 mb-8">
        Isi data berikut untuk melihat hasil kuis dan tips belajarmu.
      </p>

      <form @submit.prevent="showResult" class="space-y-5">
        <div>
          <label class="block text-sm font-semibold text-slate-700 mb-2">
            Nama lengkap
          </label>
          <input v-model.trim="name" type="text" placeholder="Masukkan nama kamu" required
            class="w-full rounded-xl border border-slate-300 px-4 py-3 outline-none focus:border-blue-600 focus:ring-2 focus:ring-blue-100" />
        </div>

        <div>
          <label class="block text-sm font-semibold text-slate-700 mb-2">
            Alamat email
          </label>
          <input v-model.trim="email" type="email" placeholder="contoh@email.com" required
            class="w-full rounded-xl border border-slate-300 px-4 py-3 outline-none focus:border-blue-600 focus:ring-2 focus:ring-blue-100" />
        </div>

        <button type="submit"
          class="w-full rounded-xl bg-blue-600 px-6 py-4 font-semibold text-white hover:bg-blue-700 transition">
          Lihat Hasil Kuis →
        </button>
      </form>

      <p class="text-xs text-center text-slate-400 mt-6 leading-relaxed">
        Data hanya digunakan untuk ditampilkan pada hasil di halaman ini.
        Tidak disimpan ke database.
      </p>
    </section>

    <!-- HALAMAN HASIL -->
    <section v-else-if="step === 'result'"
      class="w-full max-w-xl rounded-2xl bg-white p-8 md:p-10 shadow-lg text-center">
      <div class="text-left text-2xl font-extrabold text-blue-600 mb-8">
        Belajar<span class="text-slate-900">Pas</span>
      </div>

      <div class="text-6xl mb-5">🎉</div>

      <p class="text-xs font-bold tracking-widest text-blue-600 mb-3">
        HASIL KUIS KAMU
      </p>

      <h2 class="text-2xl font-bold text-slate-900">
        Halo, {{ name }}!
      </h2>

      <p class="text-slate-500 mt-3">
        Kecenderungan gaya belajarmu adalah:
      </p>

      <div class="inline-block rounded-xl bg-blue-50 px-10 py-4 text-3xl font-bold text-blue-700 mt-5">
        {{ resultInfo.title }}
      </div>

      <p class="text-slate-500 leading-relaxed mt-5">
        {{ resultInfo.description }}
      </p>

      <div class="grid grid-cols-3 gap-2 my-8">
        <div class="rounded-xl bg-slate-50 p-3">
          <p class="text-xs text-slate-500">Visual</p>
          <p class="text-2xl font-bold text-blue-600">{{ scores.visual }}</p>
        </div>
        <div class="rounded-xl bg-slate-50 p-3">
          <p class="text-xs text-slate-500">Auditori</p>
          <p class="text-2xl font-bold text-blue-600">{{ scores.auditori }}</p>
        </div>
        <div class="rounded-xl bg-slate-50 p-3">
          <p class="text-xs text-slate-500">Kinestetik</p>
          <p class="text-2xl font-bold text-blue-600">{{ scores.kinestetik }}</p>
        </div>
      </div>

      <div class="rounded-xl bg-blue-50 p-6 text-left">
        <h3 class="font-bold text-slate-900 mb-4">
          💡 Tips Belajar untukmu
        </h3>

        <ul class="space-y-3 text-sm text-slate-600">
          <li v-for="tip in resultInfo.tips" :key="tip" class="flex gap-2">
            <span class="text-blue-600">✓</span>
            <span>{{ tip }}</span>
          </li>
        </ul>
      </div>

      <p class="text-xs text-slate-400 mt-6 leading-relaxed">
        Hasil ini menggambarkan kecenderungan berdasarkan jawabanmu,
        bukan penilaian mutlak. Kamu tetap bisa menggunakan berbagai
        cara belajar sesuai kebutuhan.
      </p>

      <button @click="restartQuiz"
        class="w-full mt-7 rounded-xl bg-blue-600 px-6 py-4 font-semibold text-white hover:bg-blue-700 transition">
        Ulangi Kuis
      </button>
    </section>

  </main>
</template>
