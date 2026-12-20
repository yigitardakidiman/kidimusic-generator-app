# KıdıMusic ♪ Generator
**Ankara Build Club - Sprint 2 (11.04.2026)**

[English](README.md) · **Türkçe**

fal.ai'nin MiniMax Music 2.6 yapay zeka modelini kullanarak sıfırdan ve tam bir müzik parçası oluşturan Next.js web uygulamasıdır. Yalnızca basit bir stil açıklaması (ve isteğe bağlı sözler) girerek profesyonel kalitede vokaller, arka plan müzikleri ve detaylı aranjmanlara sahip parçalar üretebilirsiniz.

## ✨ Özellikler

- 🎵 **Tek Tıkla Müzik Üretimi** - Sadece stil açıklaması yazarak saniyeler içinde şarkı oluşturun.
- 🎤 **Vokal ve Şarkı Sözü Desteği** - (Verse, Chorus, Bridge vb.) yapı etiketleri kullanarak kendi sözlerinizi ekleyin.
- 🎸 **Enstrümantal Parçalar** - Vokalli veya sadece enstrümantal müzik arasında geçiş yapın.
- 🎼 **Tam Aranjman** - Şarkı söyleme, arka plan müziği ve detaylı orkestrasyon içerir.
- 📥 **Kolay İndirme** - Üretilen müziği yüksek kaliteli MP3 formatında indirin.
- ⚡ **Gerçek Zamanlı İlerleme** - Şarkınız oluşturulurken işlem loglarını anlık olarak izleyin.
- 🌙 **Koyu Tema (Dark Mode)** - Tailwind CSS ile modern ve duyarlı tasarım.
- 📱 **Mobil Uyumluluk** - Masaüstü ve mobil cihazlarda sorunsuz çalışır.
- 💾 **İki Sütunlu Düzen** - Solda form, sağda yardımcı ipuçları.

## 🎛️ Kullanılan Teknolojiler

| Paket | Kullanım Amacı |
|---------|---------|
| **Next.js 16** | App Router özellikli React framework'ü |
| **React 19** | Kullanıcı arayüzü bileşenleri ve hook'lar |
| **TypeScript** | Tip güvenli geliştirme |
| **Tailwind CSS v4** | Stil ve duyarlı tasarım |
| **Motion** | Akıcı animasyonlar ve kaydırma efektleri |
| **@fal-ai/client** | MiniMax Music API entegrasyonu |

## 🚀 Başlangıç

### Gereksinimler

- Node.js 20.9+ ve npm
- fal.ai API anahtarı ([fal.ai](https://fal.ai) üzerinden ücretsiz hesap açabilirsiniz)

### Kurulum

1. **Projeyi indirin ve bağımlılıkları kurun**:
```bash
git clone https://github.com/yigitardakidiman/kidimusic-generator-app.git
cd kidimusic-generator-app
npm install
```

2. **API anahtarını ekleyin**:
   - Anahtarınızı [fal.ai panosu](https://fal.ai/dashboard) üzerinden alın.
   - Proje ana dizininde `.env.local` dosyası oluşturun:
     ```env
     NEXT_PUBLIC_FAL_KEY=sizin_api_anahtariniz
     ```

3. **Uygulamayı çalıştırın**:
```bash
npm run dev
```
   - Tarayıcınızda http://localhost:3000 adresine gidin.

## 💡 Nasıl Kullanılır?

1. **Müziğinizi Tarif Edin**: Stil, ruh hali, tür ve tempo bilgilerini girin.
2. **Format Seçin**: Vokal istemiyorsanız "Instrumental" seçeneğini aktif hale getirin.
3. **Sözleri Ekleyin**: Vokalli parçalar için isteğe bağlıdır. `[Verse]`, `[Chorus]` gibi etiketler kullanarak şarkı yapısını belirtebilirsiniz.
4. **Üretin**: Üret butonuna tıklayın ve yapay zekanın parçanızı bestelemesini bekleyin.
5. **İndirin**: Üretilen müziği dinleyin veya yüksek kaliteli MP3 olarak cihazınıza indirin.

## 📋 Proje Yapısı

```
kidimusic-generator-app/
├── public/                    # Statik dosyalar
├── src/
│   ├── app/
│   │   ├── page.tsx           # Ana sayfa
│   │   ├── layout.tsx         # Kök düzen dosyası (koyu tema ayarları)
│   │   ├── globals.css        # Global CSS stilleri (Tailwind v4)
│   │   ├── icon.svg           # Uygulama ikonu
│   │   ├── robots.ts          # robots.txt
│   │   └── sitemap.ts         # sitemap.xml
│   └── components/
│       ├── CustomAudioPlayer.tsx # Özel ses oynatıcı bileşeni
│       ├── Icons.tsx             # SVG ikonlar
│       └── MusicGenerator.tsx    # Ana yapay zeka üretici bileşeni
├── .env.local                 # Ortam değişkenleri (sizin oluşturduğunuz dosya, repoda yok)
├── next.config.ts             # Next.js ayarları
├── postcss.config.mjs         # PostCSS / Tailwind v4 ayarları
├── package.json               # Proje bağımlılıkları
├── tsconfig.json              # TypeScript ayarları
└── README.md                  # Bu dosya
```

## 📝 Lisans

Bu proje [MIT Lisansı](LICENSE) ile lisanslanmıştır.
