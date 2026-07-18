# Periodic Table (TR-EN) / Periyodik Tablo Uygulaması

[English](#english) | [Türkçe](#türkçe)

---

> [!NOTE]
> **Showcase Only:** This repository contains the documentation and project overview only. The source code is private due to a freelance development agreement.
> **Sadece Vitrin:** Bu depo sadece dokümantasyon ve proje özetini içermektedir. Kaynak kodları, freelance geliştirme sözleşmesi gereği gizlidir.

---

<a name="english"></a>
## 🇬🇧 English

A high-performance, interactive Periodic Table application engineered with **React Native** and **Expo**. This project focuses on providing a premium educational experience through modern UI/UX principles and interactive 3D visualizations.

### 🌟 Key Features
- **Comprehensive Database:** Detailed data for all 118 elements, including atomic mass, electronic configuration, phase, and more.
- **Interactive 3D Bohr Models:** Real-time 3D atom visualizations powered by **Three.js** (`@react-three/fiber`), supporting pinch-to-zoom and multi-axis rotation gestures.
- **Dual-Language Engine:** Seamless on-the-fly switching between **English** and **Turkish** with persistent preference storage.
- **Premium Monetization:** Integrated Google AdMob for sustainable revenue and In-App Purchases (IAP) for an ad-free premium experience.
- **Wikipedia Integration:** Direct links to detailed scientific articles for deep-dive research.

### 🛠️ Technical Architecture & Stack
- **Framework:** React Native (Expo SDK 54)
- **3D Graphics:** Three.js via `@react-three/fiber` and `@react-three/drei`
- **Navigation:** React Navigation (Stack with smooth transitions)
- **State Management:** Context API (used for Subscription/Premium status)
- **Internationalization:** `i18next` with a custom language detector
- **UI Components:** Custom-built dark theme with `react-native-safe-area-context`

### 🚀 Technical Challenges & Solutions
1. **Mobile 3D Performance:** Optimizing Three.js models to run smoothly on a wide range of mobile devices. Solved by using simplified 3D geometries and efficient rendering loops.
2. **Gesture Interaction:** Implementing intuitive pinch-to-zoom and rotation for 3D models within a native ScrollView. Solved using `PanResponder` to distinguish between accidental scrolling and intentional model manipulation.
3. **Dynamic Localization:** Managing vast amounts of scientific text in two languages without bloating the application size. Solved using a modular translation system.

### 📸 Screenshots
<p align="center">
  <img src="screenshots/screenshot1.png" width="23%" />
  <img src="screenshots/screenshot2.png" width="23%" /> 
  <img src="screenshots/screenshot3.png" width="23%" />
  <img src="screenshots/screenshot4.png" width="23%" />
</p>

---

<a name="türkçe"></a>
## 🇹🇷 Türkçe

**React Native** ve **Expo** ile titizlikle geliştirilmiş, yüksek performanslı ve etkileşimli bir Periyodik Tablo uygulamasıdır. Modern UI/UX prensipleri ve 3D etkileşimli görseller aracılığıyla üst düzey bir eğitim deneyimi sunmayı hedefler.

### 🌟 Öne Çıkan Özellikler
- **Kapsamlı Veri Bankası:** 118 elementin tamamı için atomik kütle, elektron dizilimi, fiziksel hal ve keşif bilgileri gibi detaylı veriler.
- **Etkileşimli 3D Bohr Modelleri:** **Three.js** (`@react-three/fiber`) altyapısı ile sunulan, yakınlaştırma (zoom) ve döndürme destekli gerçek zamanlı atom modelleri.
- **Gelişmiş Dil Motoru:** **Türkçe** ve **İngilizce** arasında kesintisiz geçiş ve kullanıcı tercihlerinin otomatik kaydı.
- **Gelir Modelleri:** Google AdMob reklam entegrasyonu ve uygulama içi satın alma (IAP) ile profesyonel abonelik sistemi.
- **Akademik Entegrasyon:** Her element için doğrudan Wikipedia bağlantısı.

### 🛠️ Teknik Mimari ve Teknoloji Yığını
- **Çerçeve:** React Native (Expo SDK 54)
- **3D Grafikler:** Three.js / @react-three/fiber
- **Navigasyon:** React Navigation (Geçiş animasyonlu Stack mimarisi)
- **Durum Yönetimi:** Context API (Abonelik ve Premium statüsü için)
- **Yerelleştirme:** `i18next` ve özel dil algılayıcı (Language Detector)
- **Arayüz Elemanları:** Özelleştirilmiş Karanlık Tema (Dark Theme)

### 🚀 Teknik Zorluklar ve Çözümler
1. **Mobil 3D Performansı:** 3D modellerin düşük donanımlı telefonlarda bile akıcı çalışması için basitleştirilmiş geometriler ve optimize edilmiş render döngüleri kullanıldı.
2. **Dokunmatik Kontroller:** 3D modellerin bir ScrollView içerisinde kilitlenmeden döndürülebilmesi ve yakınlaştırılabilmesi için `PanResponder` ile hassas jest kontrolü sağlandı.
3. **Dinamik Veri Yönetimi:** Bilimsel verilerin iki dilde yönetimi, uygulama boyutunu minimumda tutacak modüler bir çeviri sistemi ile çözüldü.

### 📸 Ekran Görüntüleri
<p align="center">
  <img src="screenshots/screenshot1.png" width="23%" />
  <img src="screenshots/screenshot2.png" width="23%" /> 
  <img src="screenshots/screenshot3.png" width="23%" />
  <img src="screenshots/screenshot4.png" width="23%" />
</p>

---

## 📄 License / Lisans
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Developer / Geliştirici
**Egemen Bozca**


