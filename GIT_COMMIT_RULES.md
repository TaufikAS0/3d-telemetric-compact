# Git Commit Rules - 3D Design Project

Taruh file ini di **root folder setiap project** (SolidWorks / SketchUp).
Wajib dibaca semua anggota tim sebelum push ke repository.

---

## Format

```text
type(scope): deskripsi singkat
```

- Maksimal **72 karakter**
- Kata kerja di depan: `tambah`, `perbaiki`, `hapus`, `update`
- **Jangan** pakai titik di akhir
- Pilih satu bahasa (Indonesia atau Inggris), konsisten sampai selesai

---

## Tipe

| Tipe | Kapan dipakai |
|------|---------------|
| `feat` | Tambah part, assembly, model, atau komponen baru |
| `update` | Ubah geometri, dimensi, material, atau visual |
| `fix` | Perbaiki error - broken mate, reversed face, missing ref |
| `docs` | Drawing, BOM, annotation, title block |
| `refactor` | Rename, reorganisasi tree/layer, cleanup - tanpa ubah desain |
| `release` | Versi final siap fabrikasi / render / kirim klien |
| `wip` | Simpan progress sementara - squash sebelum merge |
| `delete` | Hapus file yang tidak dipakai |
| `config` | Template, library material, toolbox, setting workspace |

---

## Scope

**SolidWorks:** `part`, `assembly`, `drawing`, `bom`, `config`, `simulation`

**SketchUp:** `model`, `scene`, `material`, `layer`, `component`, `layout`

---

## Contoh

```bash
feat(part): tambah bracket mounting motor 24V
update(assembly): revisi posisi shaft bearing toleransi ISO
fix(part): perbaiki dangling sketch pada extrude boss
docs(drawing): update title block dan toleransi rev A
refactor(assembly): rename sub-assembly, hapus mate tidak terpakai
release(part): housing enclosure v1.2 siap CNC
feat(model): model fasad gedung B lantai 3
fix(model): perbaiki reversed face atap kanopi
release(scene): scene presentasi klien final render ready
wip(assembly): progress rangka panel belum selesai
```

---

## Aturan Wajib

1. Satu commit = satu perubahan logis - jangan campur `feat` + `fix`
2. Nama file di pesan commit harus sama persis dengan di repo (case-sensitive)
3. Commit `release` wajib cantumkan versi: `release(part): housing v2.0 siap produksi`
4. Gunakan **Git LFS** untuk file biner: `.SLDPRT` `.SLDASM` `.SLDDRW` `.skp`
5. Commit `wip` wajib di-squash sebelum merge ke `develop` atau `main`
6. File export (`.dxf` `.stl` `.pdf` `.png`) jangan push ke `main` - pakai branch `release`

---

## Branch

| Branch | Fungsi |
|--------|--------|
| `main` | Rilis final - hanya dari merge `release` |
| `develop` | Integrasi harian semua anggota |
| `feature/nama` | Komponen atau fitur baru yang terisolasi |
| `fix/nama` | Hotfix error kritis |

---

## .gitattributes (copy ke root repo)

```gitattributes
*.SLDPRT  filter=lfs diff=lfs merge=lfs -text
*.SLDASM  filter=lfs diff=lfs merge=lfs -text
*.SLDDRW  filter=lfs diff=lfs merge=lfs -text
*.skp     filter=lfs diff=lfs merge=lfs -text
*.dxf     filter=lfs diff=lfs merge=lfs -text
*.stl     filter=lfs diff=lfs merge=lfs -text
```
