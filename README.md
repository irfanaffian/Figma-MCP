# Figma-MCP

Repository untuk konteks dan dokumentasi proyek desain yang dikerjakan melalui MCP Figma.

## Proyek

| Proyek | Fokus | Status |
| --- | --- | --- |
| [Axios](./Axios/) | Redesign visual landing page desktop (template Shopify) | Menunggu instruksi berikutnya; frame aktif Desktop - 11 |
| [Cavline](./Cavline/) | Proyek-proyek Cavline (saat ini: screenshot App Store aplikasi mobile) | Menunggu instruksi; halaman App Store Screenshot masih kosong |
| [True Health](./TrueHealth/) | Creative refresh visual homepage desktop | Menunggu instruksi revisi; tiga frame desain dapat diakses di Figma |

## Struktur

Setiap proyek memiliki folder sendiri dengan README, brief, status, dan riwayat yang relevan. Folder proyek mengikuti riwayat Git repository utama; tidak menggunakan nested Git repository atau submodule.

Desain editable tetap berada di Figma. Penyimpanan konteks di GitHub tidak otomatis menyimpan file Figma, mengaktifkan koneksi MCP, atau memindahkan chat. Kode implementasi dan ekspor aset hanya ditambahkan ketika benar-benar tersedia.

## Skill

| Skill | Fungsi |
| --- | --- |
| [figma-design-audit](./.claude/skills/figma-design-audit/SKILL.md) | Audit dan rapikan konsistensi desain Figma (font, warna, tombol, ikon, overflow, jarak section) untuk proyek mana pun di repo ini |
| [figma-comments](./.claude/skills/figma-comments/SKILL.md) | Baca, balas, dan lacak status comment file Figma (terbuka / sudah dikerjakan ✅ / resolved) lewat Figma REST API dan cocokkan ke frame. Mendukung beberapa akun Figma: env `FIGMA_TOKEN`, `FIGMA_TOKEN_<NAMA>` (cloud) atau Keychain `figma-token`, `figma-token-<nama>` (Mac). Token tidak pernah disimpan di repo |

Skill di `.claude/skills/` otomatis tersedia di setiap sesi Claude Code yang memakai repo ini.
