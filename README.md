# Wastopia

A blockchain and IoT platform for transparent, incentive-driven waste management — built by **team_se7en**.

This repository is [Forest47](https://mohammad-mahadi-hasan-portfolio.vercel.app/)'s (Mohammad Mahadi Hasan) personal presentation of the team's **Wastopia** project, built with Next.js, TypeScript, and a custom green/black identity.

🔗 **Live Demo:** [project-wastopia-five.vercel.app](https://project-wastopia-five.vercel.app/)

<p align="center">
  <img src="docs/screenshot-light.png" alt="Wastopia — light mode" width="49%" />
  <img src="docs/screenshot-dark.png" alt="Wastopia — dark mode" width="49%" />
</p>

## Overview

Wastopia tracks organic, recyclable, and hazardous waste end-to-end using a hybrid **Hyperledger Fabric + Besu** blockchain architecture, keeping every step transparent and fraud-proof. Smart contracts issue **WastoCoin** tokens to reward proper disposal, turning everyday waste habits into a verifiable, incentivized system.

The platform earned **Best Emerging Team – Blockchain Category** at UIU CSE FEST 2025.

## Features

- **Immutable waste tracking ledger** — every collection event is recorded on-chain.
- **IoT-enabled SmartBin network** — RFID access, inductive/capacitive sensors, load cells, and an ultrasonic fill sensor sort and monitor waste automatically.
- **Real-time smart contract rewards** — WastoCoin is issued the moment waste is correctly classified and deposited.
- **Blockchain-verified e-waste management** — full accountability for electronic waste disposal.
- **Decentralized community governance (DAO)** — long-term direction is steered by the community, not a single authority.
- **Light / dark themes** — a green/white and green/black interface with persisted theme preference.

## Tech Stack

- **Framework:** [Next.js](https://nextjs.org/) 15 (App Router, Turbopack)
- **Language:** TypeScript, React 19
- **Styling:** Plain CSS with CSS custom properties for theming (no framework)
- **Fonts:** Poppins (UI), JetBrains Mono (code)

## Getting Started

### Prerequisites

- Node.js 18.18+ and npm

### Installation

```bash
git clone https://github.com/HasanGMS0047/Project-Wastopia.git
cd Project-Wastopia
npm install
```

### Development

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to view it.

### Production build

```bash
npm run build
npm start
```

## Project Structure

```
Project-Wastopia/
├── public/
│   └── assets/         # Logos, team photo, whitepaper, and poster assets
├── src/
│   ├── app/             # App Router pages, layout, global styles
│   └── components/      # Reusable client components (effects, project cards)
├── next.config.ts
├── package.json
└── README.md
```

## Team

**team_se7en**

| Member | Role |
|---|---|
| Najib Hossain Nahin | Team Lead |
| Ahmad Maruf Hossain | Member |
| Mohammad Mahadi Hasan (Forest47) | Member |
| Sadia Noman Tonni | Member |
| Md. Masud Parves | Member |

Full technical details are available in the [team whitepaper](public/assets/Team%20Se7en_Whitepaper.pdf).

## License

This repository showcases a team project for educational and portfolio purposes. Reach out before reusing the Wastopia name, branding, or whitepaper content.

## Author

**Forest47** (Mohammad Mahadi Hasan)
🌐 [Portfolio](https://mohammad-mahadi-hasan-portfolio.vercel.app/)
