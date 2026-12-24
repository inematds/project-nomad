# Project NOMAD (INEMA fork)

[![Project NOMAD: the world's knowledge stays with you](guia/assets/banner-en.jpg)](https://inematds.github.io/project-nomad/guia/en/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

> INEMA fork of [Project NOMAD](https://github.com/Crosstalk-Solutions/project-nomad) by Crosstalk Solutions (Apache 2.0). The code is unchanged; the Portuguese/English/Spanish guide lives in `guia/`. The full original README (in English) is [README.md](README.md).

## What it is

What if the internet goes down, or you are somewhere it never reaches? Project NOMAD is a knowledge and education server that runs on your own computer and works without internet. You install it on Linux (Debian or Ubuntu) and open it in the browser: offline Wikipedia and ebooks, Khan Academy courses, maps, a local AI chat, notes and data tools. You only need internet to install it and to download the content you want to keep.

## How much it costs

The guide and the program are free, with no subscription and no usage fees: the AI runs on your own computer. You only pay for the machine, the electricity and the internet. If you plan to buy or build a computer for this, the hardware guide on the official site (projectnomad.us/hardware) shows example builds by price range.

- **🧠 AI:** The chat, the conversation titles and the search across your documents use local AI. It doesn't use up any plan, only memory, processor and graphics card.
- **⚙️ Software, no AI:** The panel, offline Wikipedia and ebooks, courses, maps, notes and data tools run on your own computer, without using AI.
- **🔌 External service:** Only for downloading and updating: GitHub, Kiwix, maps, medication data and the list of models. The code doesn't ask for a paid key for this.

## What’s in the kit

This kit helps you set up a library on your own computer with books, courses, maps and an AI chat that keeps working when the internet goes down. Here’s what you get:

**What you use in the browser**

- **[Dashboard and setup wizard](admin/inertia/pages/easy-setup/index.tsx)**: brings everything together on one screen and walks you through the first setup, where you choose tools, maps and content.
- **[Offline library](collections/kiwix-categories.json)**: downloads Wikipedia, books and guides on medicine, survival and repairs to read without internet; the collections are in English.
- **[AI chat with your documents](admin/inertia/pages/chat.tsx)**: lets you chat with an AI that runs on your own computer and looks for answers in the files you upload; needs a more powerful machine.
- **[Offline maps](admin/inertia/pages/maps.tsx)**: shows the maps of the regions you downloaded earlier in the browser and saves markers at the places you choose.
- **[Medication lookup](admin/inertia/pages/drug-reference/index.tsx)**: searches official United States drug labels by name or symptom, in English; it is for information only and does not replace a doctor.
- **[App catalog](admin/inertia/pages/supply-depot.tsx)**: installs courses, notes, data and PDF tools, an ebook reader, a password vault and more from the dashboard.
- **[Performance test](admin/inertia/pages/settings/benchmark.tsx)**: measures your computer's processor, memory, disk and AI performance and shows a score.

**What comes with it**

- **[Linux installer](install/install_nomad.sh)**: installs the system on Debian or Ubuntu from the terminal; needs internet and an administrator password.
- **[Maintenance scripts](install)**: start, stop, update or remove the system; removal asks for confirmation before deleting anything.
- **[Automatic updates](admin/inertia/pages/settings/update.tsx)**: update the system, the apps and the content when there is internet; they come turned off and you decide whether to turn them on.
- **[Built-in manual](admin/docs)**: explains the first steps, the apps, the updates and common questions, in English.
- **[Code tests](admin/tests)**: check parts of the system and the quality of the AI searches; they are for people who want to work on the code.

## 📖 Usage guide

Full guide (summary + step by step): **https://inematds.github.io/project-nomad/guia/en/**

🎬 Video: coming soon.

Official site: https://www.projectnomad.us
