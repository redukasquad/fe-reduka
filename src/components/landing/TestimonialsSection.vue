<script setup lang="ts">
import { onMounted, onUnmounted, ref, nextTick, watch } from 'vue'
import gsap from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'

gsap.registerPlugin(ScrollTrigger)

type Testimonial = { quote: string; name: string; jurusan: string; initial: string; univ: string; photo?: string }

const ALL: Testimonial[] = [
  { quote: 'Terimakasih akhirnya lolos juga tahun ini #gapyearitumenyenangkan', name: 'Panca Ali Mulyono', jurusan: 'D3 Teknik Kelistrikan Kapal', initial: 'P', univ: 'Politeknik Perkapalan Negeri Surabaya', photo: '/images/testimonial/Panca-Mulyono.jpg' },
  { quote: 'Kakaknya luar biasa, pengajar/pemateri yang hebat', name: 'Xavier Firza Ali ', jurusan: 'Bioteknologi ', initial: 'A', univ: 'Universitas Negeri Surabaya ', photo: '/images/testimonial/anotherofja-za.jpg' },
  { quote: 'sangat menyenangkan ', name: 'Butsainatu Al Iffat ', jurusan: 'Manajemen', initial: 'S', univ: 'Universitas Negeri Surabaya', photo: '/images/testimonial/Eliffath.jpg' },
  { quote: 'Bagus bangett pokoknya, aku gak tau harus ngetik apa. Satu²nya bimbel yang aku ikuti tahun ini dan dapat ""Selamat"". Web-nya juga bagus banget enak diliat, ringan.❤️❤️❤️ Kalo untuk pesan jujur bingung juga. Mungkin web-nya bisa diperbaiki lagi, terutama di subtes literasi. Kemarin pas aku TO, jarak antar paragrafnya gak ada, bacanya pusiiing bangeettt. CINTA REDUKA ❤️ Senang bisa belajar di sini. BANGEETTT. Reduka deserve lebih terkenal lagi sih. Bisalah jadi next Ruangguru. Aamiin. Cerita sedikit, aku tau Reduka dari web Unair hehe, iseng² daftar. Jujur awalnya cuma asal daftar aja, gak niat serius. Ternyata eh ternyata di sini nyamaannn banget. Waktu udah jarang zoom pun (mendekati UTBK), aku kek gak tau lagi mau ngapain. Soalnya buka hp, terutama WA tuh aku nungguin kelas Reduka. Gap year bikin temen aku dikit. Hufffttt. Udah deh kepanjangan HEHE. Oh iya foto aku emang background-nya pas ikut Open House ITB, tapi mendaratnya di Unair. Alhamdulillah. Terima kasih banyaaakkk.', name: 'Andhika Dwi Nugraha', jurusan: 'Bahasa dan Sastra Inggris', initial: 'B', univ: 'Universitas Airlangga', photo: '/images/testimonial/Andhika-dwi.jpg'},
  { quote: "Terima kasih sudah menemani dan membimbing selama proses UTBK. Semua usaha dan pembelajaran di sini sangat membantu sampai akhirnya bisa mencapai tujuan🤍", name: "FIDELLA NANDA FARIZAH", jurusan: "Ekonomi Islam", initial: "F", univ: "Universitas Negeri Surabaya", photo: "/images/testimonial/fidella-nanda.jpg" },
  { quote: "seruu, asik, friendly kaka2 nya", name: "Salwa Maheswari", jurusan: "Sosiologi", initial: "S", univ: "Universitas Negeri Surabaya", photo: "/images/testimonial/Salwa-Maheswari.webp" },
  { quote: "Qodarullah dari kelas 10 tidak bisa ikut bimbel, tetapi Allah punya takdir sendiri untuk saya yaitu memperkenalkan saya dengan Pak Bambang untuk konsul KIP-K. Melalui Pak Bambang saya tau ada bimbel gratis Reduka di Prapen. Meskipun jauh dari rumah saya, saya terus mengikuti kegiatan belajarnya karena kakak-kakak tutor nya sangat enak dalam menjelaskan, tidak hanya itu saya juga bisa tanya-tanya tentang KIP-K dan suasana kuliah dengan kakak-kakak Reduka. Apalagi waktu Intensif diterangkan oleh guru-guru profesional, penjelasannya sangat mudah dipahami dan latsolnya banyak. Dalam waktu tidak lebih dari 2 bulan saya belajar di Reduka (karena taunya pas bulan Ramadhan) saya mendapatkan hasil memuaskan yaitu ONE SHOOT UNAIR GIZI ❤️‍🔥 saya berterimakasih kepada Kakak-Kakak tutor Reduka (Kak Ola, Kak Hesa, Kak Najla, Kak Iqbal, Kak Reito, dll); guru-guru (Pak Ari, Pak Agus, dan Pak Cahyadi); dan Pak Bambang 🙏🏻", name: "Nadya Maharani Wijaya", jurusan: "Gizi", initial: "N", univ: "Universitas Airlangga", photo: "/images/testimonial/Nadya-Maharani.jpg" },
  { quote: "Kakak\" nya mendukung bagi kita yg ingin masuk ptn dan meringankan beban orang tua", name: "Rachmalia Eka C", jurusan: "D3 Keperawatan", initial: "R", univ: "Politeknik Negri Madura", photo: "/images/testimonial/rachmalia.jpg" },
  { quote: "gg kak", name: "Malik achmad al farissi", jurusan: "Sistem Informasi", initial: "M", univ: "UPN \"Veteran\" Jawa Timur", photo: "/images/testimonial/Malik-Achmad.jpg" },
  { quote: "alhamdulillah sangat membantu saya selama pembelajaran untuk pembekalan tes utbk saya", name: "Chaluna Azry Widyavinita", jurusan: "Pendidikan Guru Pendidikan Anak Usia Dini (PG PAUD)", initial: "C", univ: "Universitas Negeri Surabaya", photo: "/images/testimonial/chaluna-aw12.webp" },
  { quote: "reduka sangat membantu dalam mempersiapkan menuju snbt mentornya ramah ramah pembelajaran mudah dipahami makasihh ya redukaa❤😍🔥", name: "Dinda Tiara Rizky Az-zahira", jurusan: "Pendidikan administrasi perkantoran", initial: "D", univ: "Universitas Negeri Surabaya", photo: "/images/testimonial/Dinda-Azzahira.jpg" },
  { quote: "Pesan dan Kesan untuk Les Reduka\n\nKesan:\nSelama mengikuti les di Reduka, saya merasa sangat terbantu dalam memahami materi yang sebelumnya sulit. Cara penyampaian pengajarnya jelas, sabar, dan mudah dipahami, sehingga membuat saya lebih percaya diri dalam belajar. Suasana belajar juga nyaman dan tidak membosankan.\n\nPesan:\nSemoga Les Reduka terus berkembang dan semakin sukses ke depannya. Mungkin bisa ditambahkan lebih banyak latihan soal atau sesi tanya jawab agar pemahaman siswa semakin meningkat. Terima kasih atas bimbingannya selama ini.\nCr:Chatgpt", name: "Christo Belva Kamaril", jurusan: "Matematika", initial: "C", univ: "Universitas Negeri Surabaya", photo: "/images/testimonial/Chris.jpg" },
  { quote: "Alhamdulillah saya bersyukur karena bisa mengerjakan latihan melewati PR yang di berikan", name: "Alifa Zakiyyatusysyifa", jurusan: "Teknik Lingkungan", initial: "A", univ: "UIN Sunan Ampel Surabaya", photo: "/images/testimonial/alifa-syifa.jpg" },
  { quote: "Terimakasih banyak reduka sangat membantu sekali kepada kami para pejuang SNBT, terutama yang terhalang biaya buat ikut bimbel diluaran sana yang cukup mahal😉✨", name: "Nova Abitama Marta", jurusan: "Ilmu Hukum", initial: "N", univ: "Universitas Jember", photo: "/images/testimonial/Nova-Abitama.jpg" },
  { quote: "Menyenangkan banget!! Materi belajarnya gampang di pahamin dan dibahas satu persatu sampai tuntas. Thank you Reduka 🤩🤩", name: "Sheeren Regina Mirza Amanda", jurusan: "Ilmu Komunikasi", initial: "S", univ: "Universitas Udayana", photo: "/images/testimonial/nailah-salsabilah.jpeg" },
  { quote: "Sukses selalu semoga semakin besar dan semakin jaya", name: "Hanif Hening Putranto", jurusan: "Teknik Informatika", initial: "H", univ: "Politeknik Negeri Semarang", photo: "/images/testimonial/hnf-hnng.jpeg" },
  { quote: "makasii banyakk buat kakak-kakak reduka yang udah memberikan pembelajaran dan juga tips-tips yang sangat bermanfaat untuk mengerjakan utbk. seneng banget bisa keterima di pil 2 walaupun bukan di pil pertama tapi ini juga udah bikin seneng bangett❤️", name: "Nazla Rahmah Attazkia", jurusan: "Analis Kimia", initial: "N", univ: "Politeknik Negeri Bandung", photo: "/images/testimonial/NazlaRahmah.jpg" },
  { quote: "Saya ingin mengucapkan terima kasih yang sebanyak-banyaknya kepada REDUKA, terutama kepada pendiri REDUKA yang sudah membuat bimbel gratis ini, dan kepada para mentor yang sudah membimbing saya dan peserta REDUKA lainnya selama kelas berlangsung. Semoga REDUKA semakin sukses dan berjaya kedepannya🙌🏻", name: "Lasmi Kamila Maulida", jurusan: "Kesehatan Masyarakat", initial: "L", univ: "Universitas Siliwangi", photo: "/images/testimonial/lasmi-kamila.jpg" },
  { quote: "selama mengikuti bimbel reduka, saya merasa sangat terbantu dalam memahami materi pelajaran yang sebelumnya sulit saya pahami, para tutor sangat sabar dan mampu menjelaskan dengan cara yang mudah dimengerti. materi yang disampaikan pun selalu up to date dan sesuai dengan kebutuhan siswa.\n‎terima kasih reduka atas bimbingannya selama ini. semoga reduka terus berkembang dan tetap menjadi tempat belajar yang menyenangkan dan berkualitas bagi para siswa. tetap jaga kualitas pengajar dan suasana belajar yang ramah agar semakin banyak siswa yang terbantu untuk mencapai prestasi terbaik mereka.", name: "Alya Tsabitah Syava Raihanah", jurusan: "Ilmu Hukum", initial: "A", univ: "Universitas Negeri Surabaya", photo: "/images/testimonial/Alya-Tsabitah.jpg" },
  { quote: "Sehat selalu dan untuk kakak kakak Reduka semoga dilancarkan proses kuliahnya, dikurangi rasa lelah saat banyak tugas, dan cepat lulus!!!!😋😋✨✨✨\n\nPesannya: Tetap berbuat baik seperti ini", name: "Maulidia nafla", jurusan: "Agroteknologi", initial: "M", univ: "UPN \"Veteran\" Jawa Timur", photo: "/images/testimonial/Maulidia-Nafla.jpg" },
  { quote: "selama saya di reduka banyak sekali kenangan, mulai dari bercanda sama tutor dan bercanda bareng temen-temen. Karena itu rasanya seperti bareng' berjuang buat bisa lolos ptn yang di ingin kan. Semoga reduka semakin berkembang dan jadi lebih baik lagii, menurut saya sudah baik tp masih bisa lebih baik lagi, semoga founder, co founder dan tutor di beri kesehatan selalu dan di permuda urusan nya AAMIIN, intinya bahagia sekali laa ketemu sama reduka Terima kasih redukaaa 🙌💐", name: "Muhammad Dzulkhilmi", jurusan: "Pendidikan Teknik Elektro", initial: "M", univ: "Universitas Negeri Surabaya", photo: "/images/testimonial/MDzull.jpg" },
  { quote: "Sangat bangga bisa menjadi salah satu bagian dari anggota Reduka, Reduka sangat membantu saya dalam mempersiapkan diri untuk menghadapi UTBK 2025. Saya yang terkendala dalam biaya untuk mengikuti bimbel tentunya sangat terbantu dengan adanya Reduka Squad, dengan kakak kakak tutor yang sangat ramah, menjelaskan materi dengan sangat baik, dan selalu mengukur pemahaman kita dengan try out try out yang mereka siapkan. Terimakasih Reduka telah membimbing dan membantu saya sehingga saya dapat mengerjakan soal soal UTBK dengan lancar, semoga ilmu ilmu yang diberikan terus dapat bermanfaat, sukses selalu untuk Reduka!", name: "Nazwa Haifa Putri", jurusan: "Kimia", initial: "N", univ: "Uin Sunan Gunung Djati", photo: "/images/testimonial/Nazwa-Haifa.jpg" },
  { quote: "kakak tutornya keren\" dan penjelasannya mudah dipahami", name: "Hamzah Nur Febrianto", jurusan: "Sistem Kelistrikan", initial: "H", univ: "Politeknik Negeri Malang", photo: "/images/testimonial/Hamzah.jpg" },
  { quote: "Terimakasih reduka", name: "Najla Razinah", jurusan: "Agribisnis", initial: "N", univ: "Universitas Trunojoyo Madura", photo: "/images/testimonial/Najla-Razinah.jpg" },
  { quote: "Terima kasih kakak-kakak yang baik banget yang seru banget yang asik banget tapi Please jangan dadakan ganti hari jadwal gitu minimal 3 hari ada di Instagram gitu kek baik itu jamnya pengajarnya atau mata pelajaran yang akan dibahas tapi seru banget kok Tenang aja aku yang udah berpengalaman 2 tahun pun masih butuh banyak belajar juga", name: "Patricia Amanda Dewi", jurusan: "Penerbitan", initial: "P", univ: "Politeknik Negeri Jakarta", photo: "/images/testimonial/PATRICIA-AMANDA.jpg" },
  { quote: "Reduka bantu banget isi waktu aku saat engga les offline, aku iseng buat ikut dengan tujuan biar kalo lagi gabut bisa tetep belajar sambil mengingat karena menurut aku kita bisa karena terbiasa!", name: "fathi azra", jurusan: "Sekolah Ilmu dan Teknologi Hayati - Sains (SITH-S)", initial: "F", univ: "Institut Teknologi Bandung", photo: "/images/testimonial/Fathi-Azra.jpeg" },
  { quote: "terimakasih kpd kakak kakak yg telah membimbing kami dengan baik. saya doakan kalian sehat selalu dan jangan berhenti untuk terus berbuat baik.", name: "Habib Mustaqim", jurusan: "Bimbingan dan Konseling", initial: "H", univ: "Universitas Negeri Surabaya", photo: "/images/testimonial/habib-mustaqim.jpg" },
  { quote: "Belajar di tempat les ini sangat menyenangkan dan penuh semangat.", name: "Ailsa Az-Zahra", jurusan: "Ekonomi", initial: "A", univ: "Universitas Negeri Surabaya", photo: "/images/testimonial/ailsa-azzahra.jpeg" },
  { quote: "sangat membantu saya dan semoga sukses selalu", name: "Rooney Dwi Krestyawan", jurusan: "Pembangunan Wilayah", initial: "R", univ: "Universitas Gadjah Mada", photo: "/images/testimonial/Rooney-Dwi.jpg" },
  { quote: "Mantap, intinya Alhamdulillah saya bisa dikenalkan teman saya ke REDUKA, meski tidak bisa hadir langsung tapi Alhamdulillah buku-buku yang dikirimkan sangat membantu.", name: "Muhammad Rafa Chelsea Faatiha", jurusan: "Ilmu Hubungan Internasional", initial: "M", univ: "UPN \"Veteran\" Yogyakarta", photo: "/images/testimonial/Rafa-Chelsea.jpg" },
  { quote: "TERIMA KASIH RUMAH REDUKA", name: "M.IMAN ISLAMI PASYA", jurusan: "Sosiologi", initial: "M", univ: "UIN Sunan Ampel Surabaya", photo: "/images/testimonial/KzrTzy.jpeg" },
  { quote: "terima kasih untuk tim reduka sudah membantu membimbing dan mengajari kita selama ini, saya dan teman teman mohon maaf jika ada salah kata atau perbuatan, baik yang di sengaja maupun tidak sengaja. Semoga ilmu yang diberikan bermanfaat bagi kami semua.Semoga kebaikannya akan dibalas dengan yang lebih baik, hanya itu yang bisa saya sampaikan mungkin mewakili teman teman juga, sekali lagi terima kasih atas semua mengajari dan menemani kami selama berjuang di utbk ini😄😄", name: "Satrio Hifni Nadhir", jurusan: "Teknik Informatika", initial: "S", univ: "Politeknik Elektronika Negeri Surabaya", photo:"/images/testimonial/Satrio-Hifni.jpg" },
  { quote: "makasih kakak kakak redukaaa 🫰🏻⭐️🔥 aku suka bangettt sama sistem pembelajarannya yang udah terjadwal, jadi aku belajarnya disiplin 🤩🤩🤩 loev banget banget bangeettt, makasih yaaa atas effortnya buat ngejelasin setiap materinya dengan detail, belum lagi ppt nya yang lucu lucuu, terus latihan soalnya yang oKkk banget ituuu 😈😈🩷🩷", name: "Chika Shelomita", jurusan: "Ilmu Komunikasi", initial: "C", univ: "Universitas Mulawarman", photo: "/images/testimonial/Chika-Shelomita.jpg" },
  { quote: "Makasih buat REDUKA udah mau nemani aku beberapa bulan ini untuk persiapan utbk karena jujur aja awalnya agak bingung mau mulai dari mana belajar utbk nya tapi setelah ada REDUKA jadi belajarnya lebih teratur dan terarah selain itu kakaknya juga baik\" dan seru dalam mengajar. Pokoknya makasih buat program REDUKA karena udah mau membimbing aku selama ini.", name: "Ainiyyah Izzah Nabilah", jurusan: "Manajemen Pemasaran", initial: "A", univ: "Politeknik Negeri Samarinda", photo: "/images/testimonial/Ainiyyah-Izzah.jpg" },
  { quote: "Reduka beneran ngebantu proses belajarku jadi lebih terarah, terutama lewat program Genius yang aku ikutin buat persiapan UTBK. Mentor-mentornya juga keren, inspiratif, dan ilmunya tersampaikan dengan baik\n\nMakasii banyak buat kakak-kakak mentor Genius dan tim Reduka yang udah jadi bagian penting dalam perjalananku masuk PTN. Semoga Reduka makin dikenal dan bantu lebih banyak pejuang lainnyaa", name: "Salma Shofiy", jurusan: "Pendidikan Multimedia", initial: "S", univ: "Universitas Pendidikan Indonesia", photo: "/images/testimonial/Salma.jpg" },
  { quote: "Seru banget terima kasih sudah mengadakan kelas online gratis sangat bermanfaat 💓💓💓", name: "Vinka Bellyani", jurusan: "Ilmu Peternakan", initial: "V", univ: "Universitas Padjajaran", photo: "/images/testimonial/Vinka-Bellyani.jpg" },
  { quote: "selama belajar bareng reduka, aku merasa sangat terbantu, dari segi materi maupun strategi belajar. kakak-kakak tutor juga baik banget, asik, dan sabar saat mengajar. selain dapat materi dan strategi utbk, aku juga dapat motivasi dan kepercayaan diri. terima kasih reduka!", name: "Alya Nur Shakila Poernama", jurusan: "Ilmu Hubungan Internasional", initial: "A", univ: "Universitas Maritim Raja Ali Haji", photo: "/images/testimonial/Alya-Shakila.jpg" },
  { quote: "Bagus", name: "AHMAD HAMAM", jurusan: "Pendidikan Tata Boga", initial: "A", univ: "Universitas Negeri Surabaya", photo: "/images/testimonial/Ahmad-Hamam.jpg" },
]


const SETS = [0, 1, 2] 
const SPEED = 45 
const RESUME_DELAY = 2500 
const LONG_QUOTE = 150 

const sectionRef = ref<HTMLElement>()
const trackRef = ref<HTMLElement>()

let rafId = 0
let lastTs = 0
let pos = 0
let lastSet = 0
let setW = 0
let pausedUntil = 0
let dragging = false
let dragMoved = false
let dragStartX = 0
let dragStartScroll = 0
let inView = false

const hoverPaused = ref(false)

const reduceMotion =
  typeof window !== 'undefined' &&
  window.matchMedia?.('(prefers-reduced-motion: reduce)').matches

const holdPause = (ms = RESUME_DELAY) => {
  pausedUntil = performance.now() + ms
}

const measure = () => {
  const el = trackRef.value
  if (!el) return
  const cards = el.querySelectorAll<HTMLElement>('[data-card]')
  const firstCard = cards.item(0)
  const nextSetCard = cards.item(ALL.length)
  if (firstCard && nextSetCard) {
    setW = nextSetCard.offsetLeft - firstCard.offsetLeft
  }
}

const wrap = (v: number) => {
  if (setW <= 0) return v
  if (v >= setW * 2) return v - setW
  if (v < setW * 0.5) return v + setW
  return v
}

const onScroll = () => {
  const el = trackRef.value
  if (!el || setW <= 0) return

  if (Math.abs(el.scrollLeft - lastSet) > 2) {
    pos = el.scrollLeft
    holdPause()
  }

  const wrapped = wrap(el.scrollLeft)
  if (wrapped !== el.scrollLeft) {
    el.scrollLeft = wrapped
    pos = wrapped
  }
  lastSet = el.scrollLeft
}

const tick = (ts: number) => {
  rafId = requestAnimationFrame(tick)
  const el = trackRef.value
  const dt = lastTs ? Math.min((ts - lastTs) / 1000, 0.05) : 0
  lastTs = ts
  if (!el || setW <= 0) return

  const canRun =
    inView &&
    !reduceMotion &&
    !hoverPaused.value &&
    !dragging &&
    !activeItem.value &&
    performance.now() >= pausedUntil

  if (!canRun) return

  pos = wrap(pos + SPEED * dt)
  el.scrollLeft = pos
  lastSet = el.scrollLeft
}

const onMouseDown = (e: MouseEvent) => {
  if (e.button !== 0 || !trackRef.value) return
  dragging = true
  dragMoved = false
  dragStartX = e.clientX
  dragStartScroll = trackRef.value.scrollLeft
  window.addEventListener('mousemove', onMouseMove)
  window.addEventListener('mouseup', onMouseUp)
}

const onMouseMove = (e: MouseEvent) => {
  if (!dragging || !trackRef.value) return
  const dx = e.clientX - dragStartX
  if (Math.abs(dx) > 5) dragMoved = true
  trackRef.value.scrollLeft = dragStartScroll - dx
}

const onMouseUp = () => {
  dragging = false
  holdPause()
  window.removeEventListener('mousemove', onMouseMove)
  window.removeEventListener('mouseup', onMouseUp)
}

const activeItem = ref<Testimonial | null>(null)

const openItem = (item: Testimonial) => {
  if (dragMoved) return
  activeItem.value = item
}

const closeItem = () => {
  activeItem.value = null
  holdPause(1200)
}

const onKey = (e: KeyboardEvent) => {
  if (e.key === 'Escape' && activeItem.value) closeItem()
}

watch(activeItem, (v) => {
  document.body.style.overflow = v ? 'hidden' : ''
})

let resizeObserver: ResizeObserver | null = null
let intersectionObserver: IntersectionObserver | null = null

onMounted(async () => {
  await nextTick()

  const el = trackRef.value
  if (el) {
    measure()
    el.scrollLeft = setW
    pos = el.scrollLeft
    lastSet = el.scrollLeft

    resizeObserver = new ResizeObserver(() => {
      const ratio = setW > 0 ? (el.scrollLeft - setW) / setW : 0
      measure()
      el.scrollLeft = setW + ratio * setW
      pos = el.scrollLeft
      lastSet = el.scrollLeft
    })
    resizeObserver.observe(el)
  }

  intersectionObserver = new IntersectionObserver(
    ([entry]) => {
      inView = !!entry?.isIntersecting
    },
    { threshold: 0.15 }
  )
  if (sectionRef.value) intersectionObserver.observe(sectionRef.value)

  window.addEventListener('keydown', onKey)
  rafId = requestAnimationFrame(tick)

  gsap.fromTo(
    sectionRef.value!,
    { opacity: 0, y: 60 },
    {
      opacity: 1,
      y: 0,
      duration: 0.8,
      ease: 'power3.out',
      scrollTrigger: {
        trigger: sectionRef.value,
        start: 'top 80%'
      }
    }
  )
})

onUnmounted(() => {
  cancelAnimationFrame(rafId)
  resizeObserver?.disconnect()
  intersectionObserver?.disconnect()
  window.removeEventListener('keydown', onKey)
  window.removeEventListener('mousemove', onMouseMove)
  window.removeEventListener('mouseup', onMouseUp)
  document.body.style.overflow = ''
})
</script>

<template>
  <section
    ref="sectionRef"
    class="w-full bg-secondary py-20 md:py-28 overflow-hidden"
  >
    <div class="max-w-7xl mx-auto px-6">
      <div class="text-center space-y-3 mb-12">
        <span class="text-xs font-semibold tracking-widest uppercase text-primary">
          Kata Mereka
        </span>
        <h2 class="text-3xl md:text-4xl font-bold text-foreground font-heading">
          Cerita Nyata dari Siswa
        </h2>
        <p class="text-sm text-muted-foreground max-w-md mx-auto">
          Ribuan siswa telah membuktikan — pendidikan itu hak semua orang.
        </p>
      </div>
    </div>

    <div
      ref="trackRef"
      class="testi-track flex gap-4 overflow-x-auto overflow-y-hidden px-6 py-6 select-none cursor-grab active:cursor-grabbing"
      @scroll.passive="onScroll"
      @mousedown="onMouseDown"
      @mouseenter="hoverPaused = true"
      @mouseleave="hoverPaused = false"
      @touchstart.passive="holdPause(RESUME_DELAY)"
      @touchend.passive="holdPause(RESUME_DELAY)"
    >
      <template v-for="set in SETS" :key="set">
        <div
          v-for="(item, i) in ALL"
          :key="`${set}-${i}`"
          data-card
          role="button"
          :tabindex="set === 1 ? 0 : -1"
          :aria-hidden="set === 1 ? undefined : 'true'"
          :aria-label="`Baca testimoni ${item.name}`"
          class="group shrink-0 w-[290px] md:w-[350px] h-[270px] rounded-2xl border border-border bg-background p-5
                 flex flex-col gap-3 cursor-pointer
                 hover:shadow-lg hover:-translate-y-1 transition-all duration-300
                 focus-visible:outline-2 focus-visible:outline-primary"
          @click="openItem(item)"
          @keydown.enter.prevent="openItem(item)"
          @keydown.space.prevent="openItem(item)"
        >
          <div class="flex items-center gap-3 h-16 shrink-0">
            <img
              v-if="item.photo"
              :src="item.photo"
              :alt="item.name"
              loading="lazy"
              draggable="false"
              class="size-14 shrink-0 rounded-full object-cover aspect-square"
            />
            <div
              v-else
              class="size-14 shrink-0 rounded-full bg-primary/15 flex items-center justify-center text-base font-bold text-primary uppercase"
            >
              {{ item.initial }}
            </div>

            <div class="min-w-0">
              <p class="text-sm font-semibold text-foreground leading-tight line-clamp-1">
                {{ item.name }}
              </p>
              <p class="text-[11px] text-muted-foreground font-medium leading-snug line-clamp-1 mt-0.5">
                {{ item.jurusan }}
              </p>
              <p class="text-[10px] font-semibold uppercase tracking-wider text-primary leading-snug line-clamp-2 mt-0.5">
                {{ item.univ }}
              </p>
            </div>
          </div>

          <p class="flex-1 min-h-0 overflow-hidden text-sm leading-relaxed text-foreground line-clamp-5">
            {{ item.quote }}
          </p>

          <p
            class="h-4 shrink-0 text-[11px] font-semibold text-primary"
            :class="item.quote.length > LONG_QUOTE ? '' : 'invisible'"
          >
            Baca selengkapnya →
          </p>
        </div>
      </template>
    </div>

    <p class="text-center text-xs text-muted-foreground mt-2 px-6">
      Geser untuk melihat lainnya · ketuk kartu untuk membaca selengkapnya
    </p>
  </section>

  <!-- Detail testimoni -->
  <Teleport to="body">
    <Transition name="testi-modal">
      <div
        v-if="activeItem"
        class="fixed inset-0 z-[100] flex items-center justify-center p-4 bg-black/55 backdrop-blur-sm"
        @click.self="closeItem"
      >
        <div
          role="dialog"
          aria-modal="true"
          :aria-label="`Testimoni ${activeItem.name}`"
          class="testi-modal-card relative w-full max-w-lg max-h-[85vh] overflow-y-auto rounded-3xl border border-border bg-background p-6 md:p-8 shadow-2xl"
        >
          <button
            type="button"
            aria-label="Tutup"
            class="absolute top-4 right-4 size-9 rounded-full flex items-center justify-center text-muted-foreground hover:bg-muted hover:text-foreground transition-colors"
            @click="closeItem"
          >
            <svg viewBox="0 0 24 24" class="size-5" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round">
              <path d="M6 6l12 12M18 6L6 18" />
            </svg>
          </button>

          <div class="flex items-center gap-4 pr-10 mb-5">
            <img
              v-if="activeItem.photo"
              :src="activeItem.photo"
              :alt="activeItem.name"
              class="size-20 shrink-0 rounded-full object-cover aspect-square"
            />
            <div
              v-else
              class="size-20 shrink-0 rounded-full bg-primary/15 flex items-center justify-center text-xl font-bold text-primary uppercase"
            >
              {{ activeItem.initial }}
            </div>

            <div class="min-w-0">
              <p class="text-base font-bold text-foreground leading-tight">
                {{ activeItem.name }}
              </p>
              <p class="text-xs text-muted-foreground font-medium mt-1">
                {{ activeItem.jurusan }}
              </p>
              <p class="text-[11px] font-semibold uppercase tracking-wider text-primary mt-0.5">
                {{ activeItem.univ }}
              </p>
            </div>
          </div>

          <p class="text-sm md:text-[15px] leading-relaxed text-foreground whitespace-pre-line">
            {{ activeItem.quote }}
          </p>
        </div>
      </div>
    </Transition>
  </Teleport>
</template>

<style scoped>
.testi-track {
  scrollbar-width: none;
  -ms-overflow-style: none;
  -webkit-overflow-scrolling: touch;
  mask-image: linear-gradient(to right, transparent 0%, black 6%, black 94%, transparent 100%);
  -webkit-mask-image: linear-gradient(to right, transparent 0%, black 6%, black 94%, transparent 100%);
}
.testi-track::-webkit-scrollbar {
  display: none;
}

.testi-modal-enter-active,
.testi-modal-leave-active {
  transition: opacity 0.2s ease;
}
.testi-modal-enter-active .testi-modal-card,
.testi-modal-leave-active .testi-modal-card {
  transition: transform 0.25s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.2s ease;
}
.testi-modal-enter-from,
.testi-modal-leave-to {
  opacity: 0;
}
.testi-modal-enter-from .testi-modal-card,
.testi-modal-leave-to .testi-modal-card {
  transform: translateY(16px) scale(0.96);
  opacity: 0;
}
</style>