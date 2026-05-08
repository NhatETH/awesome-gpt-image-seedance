<div align="center">

<img src="assets/hero-banner.svg" alt="GPT Image 2 × Seedance 2.0 Playbook" width="100%" />

# 🎬 Awesome GPT Image 2 + Seedance 2.0

### Sách Vận Hành Toàn Cầu · Drop Viral Hàng Tuần · Pro Techniques

**Tài nguyên open-source cập nhật nhanh nhất cho creators dùng GPT Image 2 + Seedance 2.0.**
**Trend viral đã giải mã · Kỹ thuật cutting-edge · Workflow chuyên nghiệp · Update mỗi thứ Hai.**

<br>

[**🇬🇧 English**](README.md) · [**🔥 Drop tuần này**](#-drop-tuần-này--may-w19-2026) · [**📚 Trending**](#-thư-viện-trending) · [**⚡ Pro Techniques**](#-pro-techniques--lợi-thế-cạnh-tranh) · [**🇻🇳 VN Edition**](https://github.com/NhatETH/awesome-seedance-vn)

</div>

---

## 🎯 Repo Này Là Gì

Hầu hết tài nguyên AI video hiện tại hoặc **nông** (prompt generic không transfer được) hoặc **cũ** (kỹ thuật từ 6 tháng trước, trước Seedance 2.0 multimodal). Repo này thì ngược lại.

Đây là **playbook update hàng tuần** cho creators coi AI video là một craft. Ba thứ bạn không tìm thấy ở 99% tutorials khác:

- 🔥 **Decoded viral prompts** — không phải chỉ prompt như đã post, mà công thức đằng sau lý do tại sao nó work
- ⚡ **Pro techniques** mà competitor chưa document (`@reference tagging`, motion transfer, timestamp editorial cuts, audio-driven rhythm)
- 🎬 **Multi-engine pipelines** — chain GPT Image 2 → Nano Banana 2 → FLUX 1.1 Pro → Seedance 2.0

Mọi prompt và technique ở đây đều **đã được test trong production**, không phải lý thuyết. Nếu nó không work reliably qua 5+ generations, không ship.

---

## 🔥 Drop Tuần Này · May W19, 2026

> **Mới mỗi thứ Hai 9am UTC.** Top kỹ thuật viral từ 7 ngày qua, decode thành công thức tái sử dụng được.

Spotlight tuần này: hệ thống **`@Reference Tagging`** — feature mạnh nhất của Seedance 2.0 mà 90% creators vẫn chưa dùng đúng.

| # | Drop | Loại | Độ khó |
|:-:|------|------|:------:|
| 1 | [@Reference Tagging — Director's Console](pro-techniques/01-reference-tagging.md) | 🔧 Pro Technique | ⭐⭐ |
| 2 | [Motion Transfer — Animate any character](pro-techniques/02-motion-transfer.md) | 🔧 Pro Technique | ⭐⭐⭐ |
| 3 | [Action Figure / Toy-ification](trending/01-action-figure.md) | 🔥 Viral Trend | ⭐⭐ |
| 4 | [Childhood Self Meets Adult](trending/02-childhood-self.md) | 🔥 Viral Trend | ⭐ |

📚 **Drop archive:** [`weekly-drops/`](weekly-drops/)

---

## ⚡ Pro Techniques · Lợi Thế Cạnh Tranh

> **Bí quyết.** Kỹ thuật cutting-edge mà 99% creators chưa khám phá. Mỗi cái mở khóa một dimension control mới.

| Technique | Tác dụng | Killer Use Case |
|-----------|----------|-----------------|
| 🏷️ [@Reference Tagging System](pro-techniques/01-reference-tagging.md) | Dùng `@Image1`, `@Video1`, `@Audio1` để gán role cụ thể cho file reference | Direct AI như đạo diễn — character từ 1 image, motion từ video khác |
| 🎯 [Motion Transfer](pro-techniques/02-motion-transfer.md) | Upload video motion reference, transfer sang character của bạn | Choreography, sport moves, action sequences |
| 🖼️ [First/Last Frame Interpolation](pro-techniques/03-first-last-frame.md) | `@Image1 first frame, @Image2 last frame` — AI fill phần giữa | Smooth morphs, transformation videos |
| 🎬 [Timestamp Editorial Cuts](pro-techniques/04-timestamp-cuts.md) | Dùng cú pháp `[00:00-00:05]` để force editorial cuts | Multi-shot 15s narratives không cần re-prompt |
| 🎵 [Audio-Driven Rhythm](pro-techniques/05-audio-driven-rhythm.md) | Audio reference dictate pacing, cuts, emotional beats | Music videos sync motion với drum hits |
| ⚙️ [Physics Language](pro-techniques/06-physics-language.md) | Specify physics bằng technical language cho cinema realism | "Khói từ lốp xe drift" vs "xe quay" — phân biệt AI vs cinema |
| 📋 [JSON-Structured Prompts](pro-techniques/07-json-structured-prompts.md) | Cấu trúc prompts dạng JSON với named sections + weight syntax | Brand identity systems, character posters, output chất lượng $15K |

> 💡 **Tại sao quan trọng:** Standard prompts hit quality ceiling rất nhanh. Những techniques này phá ceiling đó. Khoảng cách giữa "trông như AI" và "trông như filmed" nằm hết ở section này.

---

## 📚 Thư Viện Trending

> 8 viral trends từ tháng 5/2026 — decode thành công thức tái sử dụng được, có variations, anti-patterns, pro tips.

1. 🧸 [Action Figure / Toy-ification](trending/01-action-figure.md)
2. 👶 [Childhood Self Meets Adult Self](trending/02-childhood-self.md)
3. 🎨 [Studio Ghibli Portrait](trending/03-ghibli-portrait.md)
4. 📱 [Fictional Instagram Profile](trending/04-fictional-instagram.md)
5. 📸 [Y2K Direct Flash](trending/05-y2k-flash.md)
6. 🕹️ [90s Game Console](trending/06-90s-game-console.md)
7. 🐕 [Pet to Human](trending/07-pet-to-human.md)
8. 💿 [Vinyl Record Cover](trending/08-vinyl-cover.md)

---

## 🎬 Pipeline Patterns

1. 📐 [9-Panel Grid as Visual DNA](pipeline-patterns/01-grid-as-visual-dna.md) — Single GPT Image 2 grid → 15s narrative Seedance video, lock character
2. 📜 [Script to Scene](pipeline-patterns/02-script-to-scene.md) — Full script → segmented scenes → assembled video
3. 🎨 [Multi-Engine Composite](pipeline-patterns/03-multi-engine-composite.md) — GPT Image 2 + Nano Banana + FLUX → Seedance
4. 📱 [16-Grid iPhone Album → Vlog](pipeline-patterns/04-iphone-album-to-vlog.md) — 4×4 candid moments collage → lifestyle/travel vlog

---

## 🤝 Đóng góp

Chào mừng PR cho:
- ✅ Prompts viral mới (kèm proof of virality + tested generation)
- ✅ Pro techniques khám phá qua production
- ✅ Pipeline patterns từ real client work
- ✅ Translations
- ✅ Bug reports / typo fixes

[**📋 Submission template**](.github/ISSUE_TEMPLATE/) · [**📖 Contributing guide**](CONTRIBUTING.md)

---

## 🇻🇳 Cần phiên bản chuyên Việt Nam?

Nếu bạn cần **đặc thù văn hóa Việt** (cổ trang, áo dài, pháp sư folk cinema, period drama Việt Nam), check sibling repo:

[**awesome-seedance-vn**](https://github.com/NhatETH/awesome-seedance-vn) — *Filmmaking-grade workflows cho Vietnamese AI video creators. 53 files. 5 case studies. Full production methodology.*

---

## 📜 License & Disclaimers

Work này được cấp phép theo [**MIT License**](LICENSE) — free cho commercial và non-commercial use.

**Lấy cảm hứng** từ patterns observed trong global AI video creator community. Tất cả techniques ở đây đã được independently tested và rewritten — không có content nào của creator được reproduce. Đây là educational synthesis.

> ⚠️ **Unofficial community resource.** Seedance 2.0 là sản phẩm của ByteDance. GPT Image 2 là sản phẩm của OpenAI. Claude là sản phẩm của Anthropic. Không liên kết với các công ty này.

---

<div align="center">

### ⭐ Star repo nếu nó giúp craft của bạn

**Curated với ❤️ từ Saigon bởi [@0ailab](https://x.com/0ailab)**

*Update hàng tuần — mỗi thứ Hai 9am UTC.*

[⬆ Lên đầu](#-awesome-gpt-image-2--seedance-20)

</div>
