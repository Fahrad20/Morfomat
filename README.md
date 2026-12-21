<h1 align="center">
  <img src="assets/hero.svg" width="100%" alt="Morfomat. Compare an HEIC photo with the JPG saved on your device.">
</h1>

<h3 align="center">Turn iPhone photos into JPGs, fit a scan into 100 KB or put a trip’s receipts into one PDF.</h3>

<p align="center">
  Free to use · No account required · English and Russian · Desktop and mobile
</p>

<p align="center">
  <a href="#tools">Tools</a> ·
  <a href="#png-to-svg">PNG to SVG</a> ·
  <a href="#privacy">Privacy</a> ·
  <a href="#benchmarks">Benchmarks</a> ·
  <a href="#order-a-project">Order a project</a> ·
  <a href="#contact">Contact</a> ·
  <a href="README.ru.md"><b>Русский</b></a>
</p>

<p align="center">
  <a href="../../issues/new?template=order.yml"><img src="assets/btn-order.svg" height="48" alt="Order a project"></a>
  <a href="https://t.me/fahrad_l"><img src="assets/btn-telegram.svg" height="48" alt="Telegram @fahrad_l"></a>
  <a href="mailto:levonyanfahrad@gmail.com?subject=Morfomat"><img src="assets/btn-email.svg" height="48" alt="Email · levonyanfahrad@gmail.com"></a>
  <a href="https://www.linkedin.com/in/levonyanfahrad"><img src="assets/btn-linkedin.svg" height="48" alt="LinkedIn · Fahrad Levonyan"></a>
</p>

> [!NOTE]
> **This repository is a portfolio showcase.** Morfomat is in development and has not opened to the public yet. The application source is private. The illustrations below show how it works.

## Tools

<p align="center">
  <img src="assets/pdf.svg" width="100%" alt="A JPG, a PNG and a one-page PDF become a single three-page PDF in the order you choose.">
</p>

A photo of a receipt, a boarding pass saved as a screenshot and a hotel invoice in PDF can all go into the same document. Drag the pages into order, rotate a sideways receipt and save the result. If the expense form has a file limit, compress the finished PDF.

| Task | What you can do |
|---|---|
| **Convert photos** | Open HEIC, AVIF, WebP, TIFF, JPEG XL and camera RAW files. Save a JPG or PNG for an app that needs it. |
| **Meet a size limit** | Choose a target such as 100 KB. Compare the result with the original before saving it. |
| **Prepare a portrait** | Line up the face with the template guides, then save a single photo or a sheet for printing. |
| **Edit an image** | Crop a circle, change the dimensions, strip GPS metadata or make a favicon. |
| **Work with PDFs** | Combine photos and documents, split a file, delete or rotate pages, compress scans or export pages as JPG or PNG. |

**Working through a whole folder?** Add up to 200 images on a computer or 50 on a phone. Save individual results or download a ZIP.

## PNG to SVG

<p align="center">
  <img src="assets/trace.svg" width="100%" alt="Pixel steps become smooth editable curves. A separate four-colour test logo shrank from 42 KB to 4.9 KB.">
</p>

A small logo can look jagged on a large sign. Morfomat groups similar colours along the edges, then VTracer draws curves that scale with the artwork.

The type of picture matters. In a Chromium test on 19 December 2026, a **1200 × 600 four-colour logo** became five SVG shapes. A **12 MP photo** went from 4.9 MB to 1.1 MB but produced 1,717 shapes. For a photo you want to edit later, keep the original.

## Privacy

<p align="center">
  <img src="assets/privacy.svg" width="100%" alt="The browser reads the original, processes it in Web Workers and saves a copy on the same device.">
</p>

The browser downloads the tool and the codecs it needs. The original file, its name and the result stay on your device. There is no conversion server or account to set up.

| Part | How it works |
|---|---|
| **Interface** | Next.js 16, React 19 and TypeScript. The English and Russian pages are built as static files. |
| **Processing** | Web Workers handle batches. The scheduler estimates memory use from image dimensions before starting another job. |
| **Images** | WebAssembly codecs load on demand. libheif reads HEIC, LibRaw develops camera files and VTracer traces artwork. |
| **Documents** | PDF.js reads and renders pages. A dedicated PDF writer puts pictures onto pages with the chosen size and margins. |

## Benchmarks

<p align="center">
  <img src="assets/sizes.svg" width="100%" alt="A 3.2 MB JPG became a 502 KB WebP at full resolution or a 95 KB JPG at a lower resolution in Chromium.">
</p>

| Task | Chromium | WebKit |
|---|---:|---:|
| HEIC to JPG, 3840 × 2160, 4.9 MB | 0.82 s | 0.60 s |
| JPG to WebP, 4096 × 2160, 3.2 MB | 1.1 s | 1.1 s |
| Fit that JPG into 100 KB | 3.6 s | 2.8 s |

Measured on a MacBook Pro with an M1 Pro chip on 28 November 2026. Each run started on a fresh page and ended when the download was ready. Codecs came from a local server. Network speed and device memory can change these times.

**Build snapshot · 20 December 2026**

60 tool pages per language · 156 pages across both languages · 795 unit tests passed in 61 files.

## Order a project

I build browser tools for teams that handle photos and documents. For example, a job application portal can check a portrait’s proportions, crop it and fit it to the form’s file limit before the applicant submits it.

Send me the input format, a description of the result and any size or privacy requirements. I’ll suggest a first version and estimate the work. A description is enough to start. Keep sensitive files private.

## Contact

<p align="center">
  <a href="https://t.me/fahrad_l"><img src="assets/cta.svg" width="100%" alt="Discuss your project with Fahrad on Telegram."></a>
</p>

<p align="center">
  <a href="../../issues/new?template=order.yml"><img src="assets/btn-order.svg" height="48" alt="Order a project"></a>
  <a href="https://t.me/fahrad_l"><img src="assets/btn-telegram.svg" height="48" alt="Telegram @fahrad_l"></a>
  <a href="mailto:levonyanfahrad@gmail.com?subject=Morfomat"><img src="assets/btn-email.svg" height="48" alt="Email · levonyanfahrad@gmail.com"></a>
  <a href="https://www.linkedin.com/in/levonyanfahrad"><img src="assets/btn-linkedin.svg" height="48" alt="LinkedIn · Fahrad Levonyan"></a>
</p>

Reach me in English or Russian on [Telegram](https://t.me/fahrad_l) or by [email](mailto:levonyanfahrad@gmail.com?subject=Morfomat). The [project form](../../issues/new?template=order.yml) and [questions](../../issues/new?template=question.yml) on GitHub are public.

## Rights

This repository contains portfolio material only. See [LICENSE](LICENSE) for terms of use.
