# Arcade Hub

Satu website berisi beberapa game (seperti Poki). Murni statis, cocok untuk GitHub Pages.

## Struktur
```
index.html        ← halaman hub (daftar game, pencarian, favorit)
games.js          ← DAFTAR GAME (satu-satunya file yang diedit untuk menambah game)
games/
  stick-brawl/index.html
  bid-wars/index.html
```

## Deploy ke GitHub Pages
1. Upload semua isi folder ini ke repository (root repo, bukan di dalam folder `hub`).
2. Di GitHub: **Settings → Pages → Build and deployment → Deploy from a branch → `main` / `(root)` → Save**.
3. Tunggu ±1 menit. Alamatnya: `https://USERNAME.github.io/NAMA-REPO/`.
4. Multiplayer butuh HTTPS. GitHub Pages sudah HTTPS, jadi aman.

## Menambah game baru
1. Buat folder `games/nama-game/` dan taruh game-nya di sana (minimal `index.html`).
   Pakai path relatif untuk file lain (`./gambar.png`), jangan diawali `/`.
2. Tambahkan satu objek di `games.js`:
```js
{id:"nama-game",title:"Nama Game",desc:"Deskripsi singkat.",path:"games/nama-game/",
 emoji:"🎲",colors:["#22c55e","#0ea5e9"],tags:["Puzzle"],players:"1",online:false}
```
   - `online:true` memberi lencana 🌐 dan masuk filter Multiplayer
   - `featured:true` menjadikannya banner besar (hanya satu game)
   - `soon:true` menampilkan kartu "Segera hadir" yang belum bisa diklik
3. (Opsional) Tambahkan tombol kembali ke hub di dalam game: `location.href='../../'`.
4. Commit & push. Halaman hub akan otomatis menampilkan game baru, termasuk filter kategori dari `tags`.

## Catatan
- Nama situs dan tagline diubah di bagian `SITE` pada `games.js`.
- Favorit dan "Lanjut main" disimpan di browser pemain (localStorage).
- Multiplayer Stick Brawl dan Bid Wars memakai PeerJS (WebRTC) dengan kode room, tanpa server sendiri. Link undangan otomatis mengikuti alamat game masing-masing.
