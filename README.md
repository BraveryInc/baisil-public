# baisil-public
The Gardener's Copilot, Where Data Meets The Dirt.

Coming soon!!!

# bAIsil 🌱

### The Gardener's Copilot. Where data meets the dirt.

> bAIsil is an AI-powered garden planning application built for serious home gardeners — combining the precision of Square Foot Gardening with the intelligence of modern AI.

---

## What is bAIsil?

Most garden planning tools are digital versions of a notebook. bAIsil is different.

It knows your grow zone, tracks what's in every square foot of every bed, schedules you seed starting, remembers which variety of tomato did best last year, warns you when companions clash, tells you how many days until harvest, and — when you're not sure what to do next — you can just ask it.

Built for food forest thinkers, serious home growers, and anyone who wants their garden data working as hard as they do.

---

## Features

### 🗺️ Garden Map
Visual raised bed editor built on Square Foot Gardening methodology. Create beds of any size, plant crops in individual squares, and see your whole garden at a glance.

**Paint mode** — select a crop once, paint it across as many squares as you need. No clicking through dialogs for every cell.

**View mode** — click any planted square to see what's there, when it was planted, and when to expect harvest.

### 🌿 Variety Tracking
"Tomatoes" is too vague. bAIsil tracks the actual varieties you grow — Sun Gold, Cherokee Purple, Pink Tiger — with days to maturity, color, flavor notes, seed source, and your personal rating. Year over year, you build a record of what actually works in your garden.

### 📅 Harvest Countdown
Every planted square shows days since planting and expected harvest date based on variety data. Know at a glance what's coming up and when.

### 🌱 Crop Database
Ships with 112 pre-loaded crops and companion flowers, currently optimized for Zone 7a, with full planting schedules, growing conditions, and companion planting data. Add your own crops, edit existing ones, and let the AI fill in the gaps.  Tailor recommendations to your grow zone!

### 🤖 AI Assistant *(coming soon)*
Ask your garden anything. The AI assistant knows your beds, your plantings, your grow zone, and your history. It can suggest what to plant next, warn about companion conflicts, generate task lists, and update your garden directly from the conversation.

Works with Claude or a locally-run Ollama instance — your data stays yours.

### 📡 Sensor Integration *(coming soon)*
Plugin architecture for soil moisture, temperature, and other sensors. Connect your physical garden to your digital one.

### 🎨 Garden Canvas *(coming soon)*
A freeform whiteboard for your whole property. Drag and drop beds into position, place trees, spigots, and perennials, measure distances, and plan your food forest layout visually.

---

## Designed for the serious home gardener

bAIsil is built around a food forest philosophy — it understands that your garden isn't just raised beds. It's orchard trees, perennial borders, companion plantings, and a living system that evolves year over year.

The app grows with you. Start with a single raised bed. Build toward a fully mapped, AI-assisted food forest.

---

## Screenshots

*Coming soon — currently in active development.*

---

## Roadmap

| Feature | Status |
|---------|--------|
| Garden map with SFG grid | ✅ Live |
| Paint mode for bulk planting | ✅ Live |
| Variety tracking per crop | ✅ Live |
| Harvest countdown | ✅ Live |
| User profile + grow zone lookup | ✅ Live |
| Crop database (112 plants) | ✅ Live |
| Task scheduler | 🔧 In development |
| Succession planting tracker | 🔧 In development |
| AI assistant (Claude + Ollama) | 📋 Planned |
| Seed starting inventory | 📋 Planned |
| Sensor plugin architecture | 📋 Planned |
| Garden canvas — whiteboard layout | 📋 Planned |
| Orchard integration | 📋 Planned |
| Light / dark mode | 📋 Planned |
| Mobile app | 📋 Planned |

---

## Self-hosted

bAIsil is designed to run on your own hardware. A single `docker compose up` is all it takes to get running on a home server, NAS, or homelab VM.

Your garden data stays on your infrastructure. No cloud required.

---

## Coming Soon

bAIsil is currently in active development. A hosted version with free and paid tiers is planned.

- **Free tier** — single garden, core planning features
- **Pro tier** — unlimited gardens, AI assistant, sensor integration, priority support
- **Self-hosted** — always available for technical users

---

## Tech Stack

Built with FastAPI, React, SQLite, Docker, and LiteLLM for AI integration.

---

*bAIsil — The Gardener's Copilot. Where data meets the dirt.*
