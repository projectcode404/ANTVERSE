# ANTVERSE — Reference Audit

**Document ID:** ANT-RA-001  
**Version:** 0.1 — Initial Repository Audit  
**Audit date:** 30 November 2026  
**Primary reference:** https://github.com/Aryma-f4/antwars-emulator  
**Project direction:** Very-high gameplay fidelity, original implementation, 2D chibi characters.

> **Status:** INITIAL AUDIT — NOT FINAL. Dokumen ini merupakan baseline riset, bukan klaim bahwa seluruh mekanisme game asli telah terpetakan. Audit lokal terhadap seluruh file repository masih harus dilakukan.

---

## 1. Tujuan audit

Audit ini bertujuan memahami sistem Perjuangan Semut melalui repository emulator sebagai referensi riset untuk merancang ANTVERSE.

Cakupan:
1. Fitur dan gameplay.
2. Character dan progression.
3. Equipment dan inventory.
4. Weapon dan item.
5. PvE dan battle.
6. PvP dan multiplayer.
7. Quest dan reward.
8. Social system.
9. Guild dan fitur komunitas.
10. Economy dan shop.
11. Database dan model data.
12. Backend architecture.
13. Admin dan game content management.
14. Batas HKI dan clean-room implementation.

Prinsip utama: mengambil pemahaman mengenai fungsi dan perilaku sistem, kemudian merancang implementasi baru. Bukan melakukan porting atau menyalin emulator.

## 2. Repository overview

Repository: `Aryma-f4/antwars-emulator`

Repository ini merupakan proyek preservasi dan emulator lokal Perjuangan Semut / Ant Wars. Emulator memungkinkan client AS3/Starling berkomunikasi dengan layanan server lokal.

### 2.1 Struktur utama yang dilaporkan

| Direktori | Keterangan | Status audit awal |
|---|---|---|
| `emulator/` | Server emulator dan layanan pendukung | Diperiksa sebagian |
| `antwarsmobilestarling.swf-decompile/` | Source hasil dekompilasi client AS3 | Tidak digunakan untuk implementasi ANTVERSE |
| `decompiled/` | Materi dekompilasi | Tidak digunakan untuk implementasi ANTVERSE |
| `resources/` | Resource dan aset hasil ekstraksi | Tidak digunakan sebagai aset ANTVERSE |
| `sources/` | Materi sumber dan hasil ekstraksi | Tidak digunakan sebagai aset ANTVERSE |
| `docs/superpowers/` | Dokumentasi proyek | Belum diaudit menyeluruh |

Nama/path di atas harus diverifikasi kembali terhadap clone lokal; jangan menganggap daftar ini lengkap.

### 2.2 Service topology yang didokumentasikan

| Port | Service | Tanggung jawab yang didokumentasikan |
|---|---|---|
| 8080 | HTTP Gateway | HTTP API, authentication, assets, admin API |
| 9001 | GameServer | Login, data karakter, lobby, layanan game |
| 9002 | BattleServer | Battle room dan robot battle |
| 9003 | Copy/PvE Server | PvE copy stages |

Port dan pembagian layanan tersebut adalah arsitektur emulator, bukan bukti bahwa server produksi asli menggunakan desain identik.

### 2.3 Database

Emulator menggunakan SQLite untuk penyimpanan lokal. Data yang dilaporkan terlihat mencakup user/character, authentication/session, goods/equipment, friendships, friend requests, resources, ledger, dan chat.

ANTVERSE akan menggunakan PostgreSQL dan model data relasional yang dirancang ulang.

## 3. Klasifikasi evidence

| Kode | Kategori | Arti |
|---|---|---|
| CONFIRMED | Terverifikasi | Disebut atau direpresentasikan secara jelas dalam repository |
| IMPLEMENTED | Terimplementasi | Memiliki implementasi yang dapat diperiksa dalam emulator |
| PARTIAL | Sebagian | Ada implementasi, tetapi belum cukup untuk menyimpulkan keseluruhan mekanisme |
| DATA_ONLY | Data saja | Ada struktur atau contoh data, belum membuktikan fitur lengkap |
| UNKNOWN | Belum diketahui | Belum ada bukti memadai |
| EXTERNAL | Perlu referensi tambahan | Harus diteliti melalui gameplay asli, screenshot, video, atau dokumentasi lain |

CONFIRMED tidak selalu berarti fitur lengkap atau sama persis dengan game asli. IMPLEMENTED juga tidak otomatis berarti implementasinya setara dengan produksi.

## 4. Feature audit

### 4.1 Account dan Character

**Evidence awal:** CONFIRMED / IMPLEMENTED

Data karakter yang dilaporkan terlihat:
- ID karakter dan nama.
- Sex.
- Level dan EXP.
- Currency dan premium currency.
- Energy.
- Wins dan losses.
- Born dan place.
- Additional properties.

**Implikasi ANTVERSE:**
- Account dan character menjadi entitas terpisah.
- Character progression menyimpan level, EXP, statistik, dan resource.
- Progression dihitung server-side.
- Identitas visual dibuat original dengan gaya 2D chibi.

**Belum terverifikasi:** batas karakter per account, detail customization, formula seluruh atribut, title, achievement, dan specialization.

**Prioritas:** P0.

### 4.2 Character Progression

**Evidence awal:** IMPLEMENTED / PARTIAL

Emulator dilaporkan memiliki progression level dan EXP. Implementasi `level_from_exp()` menggunakan threshold EXP dan membatasi level maksimum pada 45 pada kode yang diperiksa. Nilai ini harus diverifikasi ulang di clone lokal dan tidak boleh dianggap sebagai batas level game asli.

**Implikasi ANTVERSE:**
- Level dan EXP menjadi sistem inti.
- EXP diperoleh dari aktivitas yang valid.
- Level threshold dikelola sebagai konfigurasi game.

**Belum terverifikasi:** formula EXP game asli, peningkatan atribut, level cap asli, dan unlock berdasarkan level.

**Prioritas:** P0.

### 4.3 Inventory / Backpack

**Evidence awal:** IMPLEMENTED

Field goods yang dilaporkan:
- `onlyID`
- `typeID`
- `frameID`
- `count`
- `attribute`
- `synthesis`
- `expiration`
- `strengthen`
- `position`
- `term`
- `amount`
- `isbind`
- `color`
- `slot`

Interpretasi setiap field wajib dikonfirmasi dari kode pemakaiannya, bukan hanya nama field.

**Implikasi ANTVERSE:**
- Inventory dipisahkan dari katalog item.
- Item memiliki template dan instance.
- Item stackable dan non-stackable dibedakan.
- Item equipped tetap tercatat dalam inventory.
- Sumber perolehan dan riwayat transaksi dicatat.

**Prioritas:** P0.

### 4.4 Equipment System

**Evidence awal:** IMPLEMENTED / PARTIAL

Slot yang dilaporkan:
- Coat.
- Shoes.
- Glasses.
- Left ring.
- Necklace.
- Hat.
- Glove.
- Wing.
- Chat frame.
- EXP card.
- Weapon.
- Wedding ring.
- Normal ring.

Emulator dilaporkan memiliki mekanisme equip/unequip dan normalisasi satu item aktif per slot.

**Implikasi ANTVERSE:**
- Slot equipment didefinisikan eksplisit.
- Setiap instance memiliki status equipped.
- Pergantian equipment menjaga konsistensi satu item per slot.
- Avatar renderer membaca equipment aktif.
- Bonus atribut divalidasi server-side.

**Belum terverifikasi:** seluruh slot game asli, bonus equipment, set bonus, rarity, enhancement, dan synthesis.

**Prioritas:** P0.

### 4.5 Weapon System

**Evidence awal:** PARTIAL / EXTERNAL

Emulator mengidentifikasi tipe goods sebagai weapon. Contoh nama item yang dilaporkan antara lain Pedang Semut dan Pisau Madu. Terdapat pemeriksaan weapon terpasang untuk memasuki stage tertentu.

Informasi tersebut belum cukup untuk menyimpulkan sistem pertempuran asli.

**Wajib diteliti:**
1. Jenis senjata.
2. Sistem aiming.
3. Arah tembakan.
4. Power tembakan.
5. Sudut tembakan.
6. Pengaruh angin.
7. Pengaruh terrain.
8. Projectile physics.
9. Damage calculation.
10. Skill khusus weapon.
11. Cooldown dan penggunaan item.
12. Weapon upgrade.

Jangan membuat weapon system generik sebelum mekanisme aslinya dipelajari melalui gameplay reference.

**Prioritas:** P0 — critical research.

### 4.6 PvE / Copy Game

**Evidence awal:** IMPLEMENTED / PARTIAL

Emulator dilaporkan memiliki data monster dan stage.

Contoh monster:
- Laba Kuning.
- Semut Api.
- Belalang Raja.

Data monster yang dilaporkan meliputi ID, nama, level, HP, map ID, character shape information, serta equipment/props.

Data stage dilaporkan meliputi ID, nama, level, map ID, monster ID, reward coin, EXP, item type/frame, dan jumlah reward.

Contoh stage yang dilaporkan:
- Kota Langit.
- Kota Laba-Laba.
- Kota Peri.

**Implikasi ANTVERSE:**

`World → Chapter → Stage → Encounter → Enemy → Reward`

Setiap stage perlu menyimpan unlock requirement, recommended level, enemy configuration, map configuration, reward configuration, completion status, dan replay rules.

**Belum terverifikasi:** jumlah monster per stage, wave system, boss mechanic, difficulty scaling, drop rate, energy consumption, star rating, dan co-op PvE.

**Prioritas:** P0.

### 4.7 PvP / Battle System

**Evidence awal:** PARTIAL / EXTERNAL

README emulator dilaporkan menyebut robot battles dan local PvE copy stages sebagai fitur yang dapat dimainkan. BattleServer menangani battle room dan robot battle. Implementasi robot battle disebut minimal.

Belum terkonfirmasi:
- PvP real-time antar pemain.
- Matchmaking.
- Room invitation.
- Mode 1v1.
- Team battle.
- Turn order.
- Battle timer.
- Combat physics.
- Damage formula.
- Victory/draw condition.
- Disconnect handling.
- Battle ranking.

Battle adalah sistem paling kritis untuk gameplay fidelity. Jangan mengunci desain final combat sebelum gameplay recording dan implementasi emulator diperiksa lebih dalam.

**Prioritas:** P0 — critical research.

### 4.8 Quest dan Tutorial

**Evidence awal:** IMPLEMENTED / PARTIAL

Walkthrough quest dilaporkan memiliki ID, name, description, action code, target, progress requirement, level requirement, reward coin, EXP, item, enabled status, dan tutorial status.

Contoh aktivitas:
- Mencapai level tertentu.
- Memakai equipment.
- Menyelesaikan pertempuran.
- Menambahkan teman.

**Implikasi ANTVERSE:** quest engine berbasis event, misalnya `CHARACTER_LEVEL_UP`, `ITEM_EQUIPPED`, `BATTLE_COMPLETED`, `FRIEND_ADDED`, dan `STAGE_COMPLETED`. Server memvalidasi progress dan reward.

**Prioritas:** P0.

### 4.9 Social dan Friendship

**Evidence awal:** IMPLEMENTED / PARTIAL

Fitur yang dilaporkan:
- Search player.
- Add friend.
- Accept friend request.
- Remove friend.
- Chat.
- Persisted chat history.

**Implikasi ANTVERSE:** friend list, incoming/outgoing request, online status, player profile, private message, chat history, serta block/report sebagai fitur tambahan original.

**Belum terverifikasi:** global/world chat, channel, social interaction dalam lobby, dan gift system.

**Prioritas:** P1.

### 4.10 Guild

**Evidence awal:** DATA_ONLY / PARTIAL

Resource guild dilaporkan dapat dikelola melalui admin dashboard. Contoh data mencakup ID, name, leader, level, dan members. Ini belum membuktikan implementasi gameplay guild lengkap.

**Belum terverifikasi:** creation, join request, roles, contribution, activities, guild battle, ranking, dan warehouse.

**Prioritas:** P1 research.

### 4.11 Shop dan Economy

**Evidence awal:** DATA_ONLY / PARTIAL

Resource shop dilaporkan memiliki item ID, type ID, frame ID, name, dan price. User memiliki field currency/premium currency.

**Implikasi ANTVERSE:**
- Currency definition.
- Item catalog.
- Shop catalog.
- Purchase transaction.
- Reward transaction.
- Currency ledger.
- Inventory transaction.
- Server-side validation.

**Belum terverifikasi:** seluruh mata uang, premium purchase flow, shop category, daily/limited-time shop, trade, gifting, auction house, dan transaction fee.

**Prioritas:** P0 untuk ekonomi dasar; P1 untuk fitur lanjutan.

### 4.12 Admin Dashboard

**Evidence awal:** CONFIRMED / IMPLEMENTED

README dilaporkan menyebut pengelolaan users, equipment/goods, quests, monsters, stages, guilds, dan rewards.

**Implikasi ANTVERSE:** dashboard mengelola user, character, item, equipment, monster, stage, quest, reward, shop, economy audit, battle logs, dan moderation.

**Prioritas:** P1.

### 4.13 Marriage / Relationship

**Evidence awal:** UNKNOWN

Keberadaan slot wedding ring tidak membuktikan adanya marriage gameplay lengkap.

Perlu referensi tambahan tentang marriage hall, proposal, acceptance, status, wedding event, couple benefits, couple ranking, dan relationship progression.

**Prioritas:** P1 research.

### 4.14 Forge / Enhancement / Synthesis

**Evidence awal:** PARTIAL / UNKNOWN

Goods dilaporkan memiliki field `strengthen` dan `synthesis`. Ini menunjukkan representasi data terkait penguatan/sintesis, tetapi belum membuktikan keseluruhan fitur, formula, biaya, atau UI.

Perlu diteliti: enhancement level, success rate, failure behavior, materials, currency cost, synthesis recipes, maximum enhancement, serta destruction/downgrade rules.

**Prioritas:** P1 research.

### 4.15 Expedition

**Evidence awal:** UNKNOWN

Belum ada bukti cukup untuk menyimpulkan fitur expedition lengkap. Perlu screenshot, video, atau dokumentasi tambahan.

**Prioritas:** P2 research.

## 5. Feature parity matrix

Status adalah status bukti audit, bukan penilaian bahwa game asli tidak mempunyai fitur tersebut.

| Feature | Evidence awal | ANTVERSE action |
|---|---|---|
| Account | IMPLEMENTED | Include |
| Character | IMPLEMENTED | Include |
| Character progression | IMPLEMENTED / PARTIAL | Include |
| Main lobby | CONFIRMED | Include |
| Avatar rendering | IMPLEMENTED / PARTIAL | Include |
| Backpack | IMPLEMENTED | Include |
| Equipment | IMPLEMENTED | Include |
| Weapon | PARTIAL | Research deeper |
| PvE | IMPLEMENTED / PARTIAL | Include |
| PvP | PARTIAL / UNKNOWN | Critical research |
| Battle physics | UNKNOWN | Critical research |
| Quest | IMPLEMENTED | Include |
| Friendship | IMPLEMENTED | Include |
| Chat | IMPLEMENTED | Include |
| Guild | DATA_ONLY / PARTIAL | Research deeper |
| Shop | DATA_ONLY / PARTIAL | Include |
| Economy | PARTIAL | Include |
| Marriage | UNKNOWN | Research deeper |
| Forge | PARTIAL / UNKNOWN | Research deeper |
| Synthesis | PARTIAL / UNKNOWN | Research deeper |
| Expedition | UNKNOWN | Research deeper |
| Ranking | UNKNOWN | Research deeper |

## 6. Critical research gaps

Urutan investigasi:
1. Battle mechanics dan weapon physics.
2. PvP matchmaking dan room flow.
3. Weapon attributes dan damage calculation.
4. Character statistics dan equipment bonus.
5. PvE progression dan reward.
6. Equipment enhancement dan synthesis.
7. Main lobby dan building interaction.
8. Social dan guild.
9. Marriage dan relationship.
10. Economy dan shop.

## 7. ANTVERSE architecture implications

Target architecture:

| Component | ANTVERSE |
|---|---|
| Browser client | Phaser 3 + TypeScript |
| Realtime backend | Nakama |
| Game logic | TypeScript server modules |
| Persistent database | PostgreSQL |
| Cache/transient data | Redis, jika dibutuhkan |
| Admin dashboard | Next.js atau stack terpisah |
| Art assets | Original 2D chibi assets |

Domain modules:
1. Identity & Account.
2. Character.
3. Progression.
4. Inventory.
5. Equipment.
6. Weapon.
7. Battle.
8. PvE.
9. PvP.
10. Quest.
11. Social.
12. Guild.
13. Economy.
14. Shop.
15. World & Lobby.
16. Content Management.
17. Admin & Moderation.

### 7.1 Server-authoritative principle

Server memvalidasi damage calculation, battle result, item/currency/EXP reward, purchase, equipment state, quest progress, dan PvP result.

Client mengirimkan intent/action. Client tidak menentukan hasil akhir reward, damage, atau transaksi.

## 8. Proposed ANTVERSE data model

Rancangan awal domain, bukan salinan schema SQLite emulator:

| Entity | Fungsi |
|---|---|
| accounts | Identitas dan autentikasi |
| characters | Data karakter |
| character_stats | Atribut karakter |
| character_progressions | Level dan EXP |
| item_definitions | Template item |
| character_inventory | Item milik karakter |
| equipment_slots | Definisi slot |
| character_equipment | Equipment aktif |
| weapon_definitions | Definisi senjata |
| monsters | Data enemy |
| worlds | Dunia |
| chapters | Chapter |
| stages | Stage |
| stage_encounters | Encounter |
| stage_rewards | Reward stage |
| quests | Definisi quest |
| character_quests | Progress quest |
| battle_rooms | Battle room |
| battle_participants | Peserta battle |
| battle_actions | Action log |
| battle_results | Hasil battle |
| friendships | Relasi pertemanan |
| friend_requests | Permintaan teman |
| chat_messages | Pesan |
| guilds | Data guild |
| guild_members | Anggota guild |
| currencies | Definisi currency |
| economy_transactions | Ledger ekonomi |
| shop_items | Katalog toko |
| shop_transactions | Pembelian |
| content_versions | Versi konfigurasi game |

Schema final ditentukan setelah battle, equipment, dan economy mechanics selesai diteliti.

## 9. HKI and clean-room implementation policy

Repository memuat source hasil dekompilasi client dan aset hasil ekstraksi. ANTVERSE tidak menjadikan materi tersebut sebagai source implementation atau asset library.

### 9.1 Research direction

- Memahami konsep sistem game.
- Mengamati alur fitur.
- Mendokumentasikan interaksi.
- Memetakan hubungan antar sistem.
- Menganalisis perilaku gameplay melalui observasi.
- Merancang ulang data model.
- Mengimplementasikan sistem dengan kode original.

### 9.2 Prohibited project workflow

Jangan menyalin source hasil dekompilasi, menggunakan sprite/texture/audio/UI artwork/map asli, menggunakan logo atau identitas merek asli, atau menganggap akses repository publik sebagai izin komersial untuk seluruh isinya.

### 9.3 Originality requirements

ANTVERSE harus mempunyai original character design, chibi animation, weapon artwork, enemy design, world/map artwork, UI/UX, iconography, sound effects/music, lore/dialogue, source code, branding, dan naming.

Semua aset pihak ketiga harus mempunyai catatan asal-usul dan lisensi.

Catatan: kebijakan ini merupakan langkah kehati-hatian proyek, bukan opini hukum final. Sebelum rilis komersial, lakukan pemeriksaan HKI dan merek dagang oleh pihak yang kompeten.

## 10. Research backlog

| ID | Task | Priority | Deliverable |
|---|---|---|---|
| RA-001 | Audit README dan struktur | P0 | Repository overview |
| RA-002 | Audit character dan progression | P0 | Character specification |
| RA-003 | Audit inventory dan equipment | P0 | Equipment specification |
| RA-004 | Audit weapon mechanics | P0 | Weapon specification |
| RA-005 | Audit PvE dan stage | P0 | PvE specification |
| RA-006 | Audit PvP dan battle | P0 | Battle specification |
| RA-007 | Audit quest dan reward | P0 | Quest specification |
| RA-008 | Audit economy dan shop | P1 | Economy specification |
| RA-009 | Audit social dan chat | P1 | Social specification |
| RA-010 | Audit guild | P1 | Guild specification |
| RA-011 | Audit marriage | P1 | Relationship specification |
| RA-012 | Audit forge dan synthesis | P1 | Enhancement specification |
| RA-013 | Audit expedition | P2 | Expedition specification |
| RA-014 | Review HKI dan asset provenance | P0 | IP asset register |
| RA-015 | Update GDD dan PRD | P0 | Updated GDD/PRD |

## 11. Definition of done

Audit tidak dianggap selesai hanya karena README sudah dibaca.

Satu fitur baru boleh dinyatakan terverifikasi apabila:
1. Ada sumber referensi yang jelas.
2. Ada deskripsi perilaku fitur.
3. Input dan output diketahui.
4. State transition diketahui.
5. Syarat dan batasan diketahui.
6. Reward atau konsekuensi diketahui.
7. Hubungan dengan sistem lain diketahui.
8. Terdapat acceptance criteria.
9. Implementasi ANTVERSE dirancang secara original.
10. Risiko HKI diperiksa.

Untuk battle, acceptance criteria harus mencakup mekanisme gameplay dan aturan hasil pertandingan, bukan hanya keberhasilan masuk room.

## 12. Current audit conclusion

Repository memberikan fondasi awal untuk memahami account/character, progression, inventory, equipment, quest, PvE data, friendship, chat, economy data, admin resources, dan pembagian layanan emulator.

Namun, repository ini belum cukup untuk menyatakan seluruh gameplay Perjuangan Semut telah terpetakan.

Tiga hal yang harus diprioritaskan sebelum finalisasi GDD dan PRD:
1. Memahami battle dan weapon mechanics.
2. Memastikan PvP dan multiplayer behavior.
3. Memastikan hubungan equipment, character stats, dan combat outcome.

ANTVERSE mengejar fidelity gameplay sangat tinggi melalui spesifikasi yang terverifikasi, sambil tetap menggunakan karakter 2D chibi, visual, aset, kode, dan identitas original.

**Document status:** INITIAL AUDIT — NOT FINAL  
**Next action:** Continue repository investigation and gameplay reference collection.
