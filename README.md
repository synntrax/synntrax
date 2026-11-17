# Hi, I'm Zeedan 👋

**Machine Learning and Data Science Engineer** based in the UK.

I recently finished an MSc in Data Science and Machine Learning at Queen Mary University of London (Merit, graduating December 2026). I build, tune and evaluate deep learning and machine learning models in Python. I also like shipping full products end to end, from data pipelines to desktop apps and websites.

I use AI coding tools as part of my workflow to ship features quickly. I stay responsible for the architecture, review every change and back it with tests. That's how I built [Agris](https://agris-beta.vercel.app/), a Rust, TypeScript and Python product, on my own.

## Featured projects

### [Agris](https://agris-beta.vercel.app/): loot tracker and community statistics platform
A Black Desert Online loot tracker (desktop app) with a community statistics website.
- **Desktop:** Tauri app with a Rust packet-capture sidecar that records loot in real time, with a live overlay and a local session dashboard.
- **Web:** Next.js site with Discord sign-in. Players upload sessions and compare community drop averages per grind spot. Averages are recomputed on the server, so values sent by the client can't skew them.
- **Data:** a Python scraper builds the grind-spot and item dataset that seeds a Supabase (PostgreSQL) database. A daily job refreshes EU and NA market prices.
- **Privacy and security:** fully opt-in sharing, device-code linking, upload tokens kept in the OS keychain (the server stores only SHA-256 hashes), rate limiting and signed releases.

`Rust` `TypeScript` `Next.js` `Tauri` `Python` `Supabase` `PostgreSQL`

### Vision Transformer fine-tuning for image classification
Fine-tuned a pretrained ViT-B/16 in PyTorch on the Oxford-IIIT Pet Dataset (37 classes, about 7,400 images), reaching **96.2% validation accuracy**. Ran a 24-configuration factorial experiment across learning rate, unfrozen layers and layer-wise learning-rate decay.

`PyTorch` `ViT` `Transfer learning` `pandas`

### Representation learning for high-dimensional outcome prediction (MSc dissertation)
End-to-end pipeline that predicts clinical outcomes from about 47,000 features across five public GEO datasets. It includes ComBat batch correction, leakage-safe feature selection inside cross-validation folds, and an autoencoder pre-trained on about 93,000 ARCHS4 samples. The best AUROC was **0.615**, and a negative control scored at chance level.

`scikit-learn` `PyTorch` `pandas` `Autoencoders`

### Guild management bot and self-hosted infrastructure
A Python Discord bot for a 30-50 member community. It tracks member stats from Node War events, automates member management and runs a private ticketing system for applications. It runs on a Linux VPS alongside a TeamSpeak server in isolated Docker containers.

`Python` `aiosqlite` `Docker` `Linux`

## Tech stack

| Area | Tools |
| --- | --- |
| Languages | Python, Rust, TypeScript, SQL |
| ML and data | PyTorch, scikit-learn, pandas, NumPy, UMAP, PCA |
| Web and apps | Next.js, Tauri, Supabase, PostgreSQL |
| Infrastructure | Docker, Linux, VPS hosting, Vercel, Git, GitHub Actions |

## Get in touch

- LinkedIn: [linkedin.com/in/zeedan-kazi](https://www.linkedin.com/in/zeedan-kazi/)
- Email: [zeedan1103@outlook.com](mailto:zeedan1103@outlook.com)
