
<script setup>
const emit = defineEmits(['start-quiz'])

const benefits = [
  {
    number: '01',
    title: 'Kenali preferensi belajar',
    description: 'Cari tahu cara belajar yang paling nyaman dan sesuai dengan kebiasaanmu.'
  },
  {
    number: '02',
    title: 'Dapatkan tips belajar',
    description: 'Dapatkan saran sederhana yang bisa kamu coba dalam kegiatan belajar sehari-hari.'
  },
  {
    number: '03',
    title: 'Proses cepat dan mudah',
    description: 'Jawab 8 pertanyaan singkat tanpa perlu membuat akun.'
  }
]

const steps = [
  {
    number: '1',
    title: 'Jawab pertanyaan',
    description: 'Pilih jawaban yang paling menggambarkan kebiasaan belajarmu.'
  },
  {
    number: '2',
    title: 'Isi identitas',
    description: 'Masukkan nama dan email sebelum melihat hasil kuis.'
  },
  {
    number: '3',
    title: 'Lihat hasilmu',
    description: 'Kenali kecenderungan belajar dan baca tips yang bisa kamu terapkan.'
  }
]
</script>

<template>
  <div class="min-h-screen bg-white text-slate-800">
    <!-- Navbar -->
    <header class="border-b border-slate-100">
      <nav class="mx-auto flex max-w-7xl items-center justify-between px-6 py-5">
        <a href="#" class="text-2xl font-extrabold tracking-tight text-blue-700">
          Belajar<span class="text-slate-800">Pas.</span>
        </a>

        <div class="hidden items-center gap-8 text-sm font-medium text-slate-600 md:flex">
          <a href="#tentang" class="transition hover:text-blue-700">Tentang</a>
          <a href="#manfaat" class="transition hover:text-blue-700">Manfaat</a>
          <a href="#cara-kerja" class="transition hover:text-blue-700">Cara Kerja</a>
        </div>

        <button
          @click="emit('start-quiz')"
          class="rounded-xl bg-blue-700 px-5 py-2.5 text-sm font-semibold text-white transition hover:bg-blue-800"
        >
          Mulai Kuis
        </button>
      </nav>
    </header>

    <main>
      <!-- Hero -->
      <section class="overflow-hidden bg-blue-50">
        <div class="mx-auto grid max-w-7xl items-center gap-12 px-6 py-20 md:grid-cols-2 md:py-28">
          <div>
            <span class="inline-flex rounded-full bg-blue-100 px-4 py-2 text-sm font-semibold text-blue-700">
              Temukan cara belajar yang nyaman
            </span>

            <h1 class="mt-6 text-4xl font-extrabold leading-tight tracking-tight text-slate-900 md:text-6xl">
              Belajar Lebih Nyaman, Mulai dari
              <span class="text-blue-700">Mengenal Diri.</span>
            </h1>

            <p class="mt-6 max-w-xl text-base leading-8 text-slate-600 md:text-lg">
              Setiap orang punya kebiasaan belajar yang berbeda.
              Yuk, kenali kecenderungan belajarmu dan temukan tips
              sederhana agar kegiatan belajar terasa lebih nyaman.
            </p>

            <div class="mt-8 flex flex-col gap-3 sm:flex-row">
              <button
                @click="emit('start-quiz')"
                class="rounded-xl bg-blue-700 px-7 py-4 font-semibold text-white shadow-lg shadow-blue-200 transition hover:-translate-y-0.5 hover:bg-blue-800"
              >
                Mulai Kuis Sekarang
                <span class="ml-2">→</span>
              </button>

              <a
                href="#cara-kerja"
                class="rounded-xl border border-slate-300 bg-white px-7 py-4 text-center font-semibold text-slate-700 transition hover:bg-slate-50"
              >
                Pelajari Caranya
              </a>
            </div>

            <p class="mt-5 text-sm text-slate-500">
              8 pertanyaan singkat · Gratis · Tanpa membuat akun
            </p>
          </div>

          <!-- Ilustrasi sederhana -->
          <div class="relative mx-auto w-full max-w-md">
            <div class="absolute -right-5 -top-5 h-32 w-32 rounded-full bg-blue-200"></div>
            <div class="absolute -bottom-5 -left-5 h-28 w-28 rounded-full bg-yellow-200"></div>

            <div class="relative rounded-3xl border border-blue-100 bg-white p-7 shadow-xl shadow-blue-100">
              <div class="flex items-center justify-between">
                <div>
                  <p class="text-sm font-medium text-slate-500">Belajar dengan nyaman</p>
                  <h2 class="mt-1 text-xl font-bold text-slate-900">Kenali dirimu!</h2>
                </div>
                <div class="rounded-2xl bg-blue-100 p-3 text-2xl">📚</div>
              </div>

              <div class="mt-8 space-y-4">
                <div class="flex items-center gap-4 rounded-2xl bg-blue-50 p-4">
                  <div class="flex h-12 w-12 items-center justify-center rounded-xl bg-blue-100 text-2xl">👀</div>
                  <div>
                    <p class="font-bold text-slate-800">Visual</p>
                    <p class="text-sm text-slate-500">Belajar melalui gambar</p>
                  </div>
                </div>

                <div class="flex items-center gap-4 rounded-2xl bg-emerald-50 p-4">
                  <div class="flex h-12 w-12 items-center justify-center rounded-xl bg-emerald-100 text-2xl">🎧</div>
                  <div>
                    <p class="font-bold text-slate-800">Auditori</p>
                    <p class="text-sm text-slate-500">Belajar melalui suara</p>
                  </div>
                </div>

                <div class="flex items-center gap-4 rounded-2xl bg-orange-50 p-4">
                  <div class="flex h-12 w-12 items-center justify-center rounded-xl bg-orange-100 text-2xl">✍️</div>
                  <div>
                    <p class="font-bold text-slate-800">Kinestetik</p>
                    <p class="text-sm text-slate-500">Belajar melalui praktik</p>
                  </div>
                </div>
              </div>

              <p class="mt-6 text-center text-xs text-slate-400">
                Ilustrasi kategori kecenderungan belajar
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Masalah -->
      <section id="tentang" class="mx-auto max-w-7xl px-6 py-20 md:py-24">
        <div class="mx-auto max-w-3xl text-center">
          <p class="font-semibold text-blue-700">TENTANG BELAJARPAS</p>
          <h2 class="mt-3 text-3xl font-extrabold text-slate-900 md:text-4xl">
            Sudah belajar lama, tapi masih sulit memahami materi?
          </h2>
          <p class="mt-5 leading-8 text-slate-600">
            Bisa jadi kamu belum menemukan cara belajar yang paling nyaman.
            BelajarPas hadir untuk membantumu mengenali kecenderungan belajar
            melalui kuis sederhana dan memberikan tips yang mudah dicoba.
          </p>
        </div>

        <div class="mt-12 grid gap-6 md:grid-cols-3">
          <div class="rounded-2xl border border-slate-100 p-6">
            <div class="text-3xl">😵‍💫</div>
            <h3 class="mt-4 font-bold text-slate-900">Bingung mulai dari mana</h3>
            <p class="mt-2 text-sm leading-7 text-slate-600">
              Tidak yakin metode belajar seperti apa yang cocok untuk dicoba.
            </p>
          </div>

          <div class="rounded-2xl border border-slate-100 p-6">
            <div class="text-3xl">📖</div>
            <h3 class="mt-4 font-bold text-slate-900">Sulit memahami materi</h3>
            <p class="mt-2 text-sm leading-7 text-slate-600">
              Cara belajar yang digunakan belum tentu terasa nyaman bagimu.
            </p>
          </div>

          <div class="rounded-2xl border border-slate-100 p-6">
            <div class="text-3xl">💡</div>
            <h3 class="mt-4 font-bold text-slate-900">Butuh arahan sederhana</h3>
            <p class="mt-2 text-sm leading-7 text-slate-600">
              Kamu membutuhkan ide dan tips untuk mencoba kebiasaan belajar baru.
            </p>
          </div>
        </div>
      </section>

      <!-- Manfaat -->
      <section id="manfaat" class="bg-slate-50 py-20 md:py-24">
        <div class="mx-auto max-w-7xl px-6">
          <div class="text-center">
            <p class="font-semibold text-blue-700">MANFAAT</p>
            <h2 class="mt-3 text-3xl font-extrabold text-slate-900 md:text-4xl">
              Apa yang kamu dapatkan?
            </h2>
            <p class="mt-4 text-slate-600">
              Langkah kecil untuk mengenali kebiasaan belajarmu.
            </p>
          </div>

          <div class="mt-12 grid gap-6 md:grid-cols-3">
            <div
              v-for="benefit in benefits"
              :key="benefit.number"
              class="rounded-2xl bg-white p-7 shadow-sm"
            >
              <span class="text-sm font-bold text-blue-700">{{ benefit.number }}</span>
              <h3 class="mt-4 text-xl font-bold text-slate-900">{{ benefit.title }}</h3>
              <p class="mt-3 leading-7 text-slate-600">{{ benefit.description }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Cara kerja -->
      <section id="cara-kerja" class="mx-auto max-w-7xl px-6 py-20 md:py-24">
        <div class="text-center">
          <p class="font-semibold text-blue-700">CARA KERJA</p>
          <h2 class="mt-3 text-3xl font-extrabold text-slate-900 md:text-4xl">
            Hanya 3 langkah mudah
          </h2>
          <p class="mt-4 text-slate-600">
            Tidak perlu proses yang rumit untuk memulainya.
          </p>
        </div>

        <div class="mt-12 grid gap-8 md:grid-cols-3">
          <div v-for="item in steps" :key="item.number" class="text-center">
            <div class="mx-auto flex h-16 w-16 items-center justify-center rounded-2xl bg-blue-700 text-2xl font-extrabold text-white">
              {{ item.number }}
            </div>
            <h3 class="mt-5 text-xl font-bold text-slate-900">{{ item.title }}</h3>
            <p class="mx-auto mt-3 max-w-xs leading-7 text-slate-600">
              {{ item.description }}
            </p>
          </div>
        </div>
      </section>

      <!-- CTA -->
      <section class="px-6 pb-20">
        <div class="mx-auto max-w-5xl rounded-3xl bg-blue-700 px-7 py-14 text-center text-white md:px-16">
          <h2 class="text-3xl font-extrabold md:text-4xl">
            Siap mengenali cara belajarmu?
          </h2>
          <p class="mx-auto mt-4 max-w-2xl leading-7 text-blue-100">
            Luangkan beberapa menit untuk menjawab 8 pertanyaan.
            Temukan kecenderungan belajar dan tips yang bisa kamu coba.
          </p>
          <button
            @click="emit('start-quiz')"
            class="mt-8 rounded-xl bg-white px-8 py-4 font-bold text-blue-700 transition hover:-translate-y-0.5 hover:bg-blue-50"
          >
            Mulai Kuis Gratis →
          </button>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="border-t border-slate-100 px-6 py-7">
      <div class="mx-auto flex max-w-7xl flex-col items-center justify-between gap-3 text-center sm:flex-row sm:text-left">
        <p class="font-extrabold text-blue-700">BelajarPas.</p>
        <p class="text-sm text-slate-500">
          © 2026 BelajarPas. Kenali kebiasaan belajarmu.
        </p>
      </div>
    </footer>
  </div>
</template>
