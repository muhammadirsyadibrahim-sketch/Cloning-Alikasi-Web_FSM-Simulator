# FSM Simulator — DFA & NFA

Aplikasi web interaktif berbasis browser untuk mendefinisikan, memvisualisasikan, dan menguji Finite State Machine (FSM), meliputi DFA dan NFA.

## Fitur
- Panel teks untuk memasukkan states, alphabet, start, accept, dan transitions.
- Validasi definisi mesin.
- Diagram state SVG dengan state awal, state akhir (lingkaran ganda), panah transisi, dan label simbol.
- Node state dapat dipindahkan dengan drag-and-drop.
- Pengujian string dengan Start/Reset, Step Forward, Step Backward, dan Run All.
- Highlight state aktif dan transisi yang digunakan.
- Status akhir ACCEPTED atau REJECTED.
- Mendukung transisi epsilon (`eps` atau `ε`) dan NFA dengan beberapa tujuan transisi.

## Menjalankan aplikasi
1. Ekstrak folder proyek.
2. Buka `index.html` menggunakan Chrome, Edge, Firefox, atau browser modern lainnya.
3. Tidak memerlukan instalasi, database, atau backend.

## Format definisi
```text
states: q0,q1,q2
alphabet: a,b
start: q0
accept: q2
transitions:
q0,a -> q1
q0,b -> q0
q1,a -> q1
q1,b -> q2
q2,a -> q1
q2,b -> q0
```

Untuk NFA, satu transisi dapat memiliki beberapa tujuan:
`q0,a -> q0,q1`

Transisi epsilon:
`q0,eps -> q1`

## Deploy GitHub Pages
1. Buat repository GitHub baru.
2. Unggah `index.html` ke root repository.
3. Buka **Settings → Pages**.
4. Pada **Build and deployment**, pilih **Deploy from a branch**.
5. Pilih branch `main` dan folder `/ (root)`, lalu klik **Save**.
6. Tunggu proses deployment selesai dan buka URL GitHub Pages yang diberikan.

## Deploy Netlify
1. Buka Netlify dan masuk ke akun.
2. Pilih **Add new site → Deploy manually**.
3. Seret folder proyek atau unggah `index.html`.
4. Netlify akan memberikan URL publik.

## Struktur
```text
FSM_Simulator_Project/
├── index.html
└── README.md
```

Dibuat sebagai proyek pembelajaran mata kuliah Teori Bahasa dan Otomata.
