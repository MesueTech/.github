<div align="center">

# Mesue Tech · مسيو تك

### Voice-first Arabic AI software, mobile apps, and commerce automation — from Alexandria, Egypt.

**برمجيات ذكاء اصطناعي عربية تبدأ بالصوت، وتطبيقات موبايل، وأتمتة للتجارة — من الإسكندرية، مصر.**

[Website](https://mesue.tech) · [Products](https://mesue.tech/products/) · [YouTube](https://www.youtube.com/@MesueTechOfficial) · [Founder on LinkedIn](https://www.linkedin.com/in/mahmoud-hamido-abdo-abdel-salam-092ba3159/) · [Contact](mailto:info@mesue.tech)

</div>

---

## Mission

Most software is designed in English first and translated later. **Mesue Tech builds Arabic first, with Egyptian Arabic at the core**, so that a shop owner, a small business, or an everyday user in Egypt can simply *speak* the way people actually talk and have the app understand and act safely.

We design for:
- **Voice-first interaction** — natural Egyptian Arabic commands instead of long forms.
- **Local-first reliability** — core features keep working offline or on weak connections.
- **Human confirmation** — money and sensitive actions are shown to the user before they are saved.
- **Privacy by default** — minimal data collection, strict secret isolation, and owner-approved releases.

## Products

| Product | What it is | Platforms | Links |
|---|---|---|---|
| **Tasabeeh · تسابيح** | Islamic companion app (v5.4.3): floating tasbih, Uthmani Mushaf, Quran radio, adhan, reminders, and the Mazen voice assistant. Free, no ads. | Android · Web | [Google Play](https://play.google.com/store/apps/details?id=radio.mesue.tech) · [Web app](https://radio.mesue.tech) · [Product page](https://mesue.tech/products/tasabeeh.php) |
| **Sebha · سبحة** | Standalone digital tasbih app with realistic beads and daily wird; the same sebha studio is also embedded inside Tasabeeh. | Android (closed test) · Web | [Product page](https://mesue.tech/products/sebha.php) · [Web](https://radio.mesue.tech/sebha/) |
| **Gard · جَرد** | Voice-first Arabic personal accounting, reminders, and inventory management for Egyptian retail, warehouses, and small businesses. | Android · Web | [Product page](https://mesue.tech/products/grd.php) · [Web app](https://grd.mesue.tech) |
| **HLO · هلو** | Communication and calling app: caller identity, organised call history, and free internet voice/video calls and messages between HLO users. | Android · Web | [Product page](https://mesue.tech/products/hlo.php) · [Web](https://hlo.mesue.tech) |
| **Wadi al-Muluk · وادي الملوك** | Live wholesale ordering app for grocery shops and supermarkets in Alexandria, with clear prices and order tracking until delivery. | Android · Web | [Google Play](https://play.google.com/store/apps/details?id=com.melok.melok_customer) · [Web](https://wady.mesue.tech) · [Product page](https://mesue.tech/products/wadi.php) |

More products and services: [mesue.tech/products](https://mesue.tech/products/).

## Architecture at a glance

```mermaid
flowchart LR
    subgraph Clients["Clients"]
      M["Mobile apps<br/>(Android)"]
      W["Web apps"]
      V["Voice input<br/>(Egyptian Arabic)"]
    end
    subgraph Edge["Edge layer"]
      CF["Cloudflare<br/>delivery & protection"]
    end
    subgraph Core["Mesue Arabic intelligence"]
      NLU["Arabic NLU<br/>normalisation → intents & slots"]
      STT["Speech-to-text<br/>on-device / local Whisper<br/>Deepgram Nova-3: planned cloud path"]
    end
    subgraph Data["Local-first data & AI"]
      LF["On-device storage<br/>offline-capable features"]
      CFM["User confirmation<br/>for money & sensitive actions"]
    end
    M --> CF
    W --> CF
    V --> STT --> NLU
    CF --> NLU
    NLU --> CFM --> LF
```

Details: [Architecture Overview](https://github.com/MesueTech/mesue-tech-docs/blob/main/ARCHITECTURE_OVERVIEW.md).

## Featured public repositories

| Repository | What it contains |
|---|---|
| [**arabic-nlu-showcase**](https://github.com/MesueTech/arabic-nlu-showcase) | Public Arabic NLU architecture, intent taxonomy, evaluation methodology, and sample Egyptian Arabic intents. |
| [**mesue-tech-docs**](https://github.com/MesueTech/mesue-tech-docs) | Public technical documentation: products, architecture principles, security and privacy posture. |

> Our public repositories are curated showcases and documentation. Production source code, internal infrastructure, and user data are not published.

## Contact

- 🌐 Website: [mesue.tech](https://mesue.tech)
- ✉️ Email: [info@mesue.tech](mailto:info@mesue.tech)
- ▶️ YouTube: [@MesueTechOfficial](https://www.youtube.com/@MesueTechOfficial)
- 💼 Founder on LinkedIn: [Mahmoud Hamido](https://www.linkedin.com/in/mahmoud-hamido-abdo-abdel-salam-092ba3159/)
- 📍 Alexandria, Egypt
