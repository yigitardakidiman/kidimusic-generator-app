# KıdıMusic ♪ Generator
**Ankara Build Club - Sprint 2 (11.04.2026)**

**English** · [Türkçe](README.tr.md)

A Next.js web application that creates complete music tracks using the MiniMax Music 2.6 AI model from fal.ai. Generate professional-quality music with vocals, backing music, and detailed arrangements—all from simple style descriptions and optional lyrics.

## ✨ Features

- 🎵 **One-Click Music Generation** - Create complete songs instantly from style descriptions
- 🎤 **Vocal & Lyrics Support** - Add custom lyrics with structure tags (Verse, Chorus, Bridge, etc.)
- 🎸 **Instrumental Tracks** - Toggle between vocal and instrumental music
- 🎼 **Full Arrangements** - Includes singing, backing music, and detailed orchestration
- 📥 **Easy Download** - Export generated audio as high-quality MP3
- ⚡ **Real-time Progress** - Watch generation logs as your track is created
- 🌙 **Dark Theme UI** - Modern, responsive design with Tailwind CSS
- 📱 **Mobile Friendly** - Works seamlessly on desktop and mobile
- 💾 **Two-Column Layout** - Form on left, helpful tips on right

## 🎛️ Technology Stack

| Package | Purpose |
|---------|---------|
| **Next.js 16** | React framework with App Router |
| **React 19** | UI components & hooks |
| **TypeScript** | Type-safe development |
| **Tailwind CSS v4** | Styling & responsive design |
| **Motion** | Fluid animations and scroll effects |
| **@fal-ai/client** | MiniMax Music API integration |

## 🚀 Quick Start

### Prerequisites

- Node.js 20.9+ and npm
- fal.ai API key (free account at [fal.ai](https://fal.ai))

### Setup

1. **Clone and install**:
```bash
git clone https://github.com/yigitardakidiman/kidimusic-generator-app.git
cd kidimusic-generator-app
npm install
```

2. **Add API key**:
   - Get your key from [fal.ai dashboard](https://fal.ai/dashboard)
   - Create `.env.local` file in the root directory:
     ```env
     NEXT_PUBLIC_FAL_KEY=your_key_here
     ```

3. **Run locally**:
```bash
npm run dev
```
   - Open http://localhost:3000

## 💡 How to Use

1. **Describe Your Music**: Enter the style, mood, genre, and tempo.
2. **Choose Format**: Toggle Instrumental if you do not want vocals.
3. **Add Lyrics**: Optional for vocal tracks. Use structure tags like `[Verse]`, `[Chorus]`.
4. **Generate**: Click the generate button and wait for the AI to compose your track.
5. **Download**: Play the preview or download the high-quality MP3 directly.

## 📋 Project Structure

```
kidimusic-generator-app/
├── public/                    # Static assets
├── src/
│   ├── app/
│   │   ├── page.tsx           # Home page & landing
│   │   ├── layout.tsx         # Root layout (dark theme)
│   │   ├── globals.css        # Global styles (Tailwind v4)
│   │   ├── icon.svg           # App icon
│   │   ├── robots.ts          # robots.txt
│   │   └── sitemap.ts         # sitemap.xml
│   └── components/
│       ├── CustomAudioPlayer.tsx # Custom UI for audio playback
│       ├── Icons.tsx             # SVG icons
│       └── MusicGenerator.tsx    # Main AI generator component
├── .env.local                 # Environment variables (you create this, not committed)
├── next.config.ts             # Next.js config
├── postcss.config.mjs         # PostCSS / Tailwind v4 config
├── package.json               # Dependencies
├── tsconfig.json              # TypeScript config
└── README.md                  # This file
```

## 📝 License

This project is licensed under the [MIT License](LICENSE).
