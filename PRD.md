# PRD — Sayac App (sayac-app-42268)

## 1. Proje Genel Bakışı

**Proje Adı:** Sayac App
**Platform:** Web (SPA)
**Özet:** Kullanıcının sayıyı artırıp azaltabildiği ve sıfırlayabildiği minimalist bir sayaç uygulaması. Tek ekran, büyük sayı gösterimi, sade ve şık tasarım.
**Hedef Kullanıcı:** Günlük kullanım için basit bir sayaç ihtiyacı olan herkes.

---

## 2. Hedef Platform

- **Platform Türü:** Web SPA (Single Page Application)
- **Hedef Cihazlar:** Masaüstü, tablet, mobil (responsive)
- **Tarayıcı Desteği:** Modern tarayıcılar (Chrome, Firefox, Safari, Edge)

---

## 3. Fonksiyonel Gereksinimler

### 3.1 Temel Özellikler

| # | Özellik | Açıklama |
|---|---------|----------|
| 1 | Sayıyı Artır | "+" butonu ile sayı 1 artırılır |
| 2 | Sayıyı Azalt | "−" butonu ile sayı 1 azaltılır |
| 3 | Sıfırla | "Sıfırla" butonu ile sayı 0'a döner |
| 4 | Anlık Sayı Gösterimi | Ekranın ortasında büyük ve okunaklı sayı |

### 3.2 Kullanıcı Etkileşimleri

- **Artır Butonu:** Her tıklamada sayı +1 artar
- **Azalt Butonu:** Her tıklamada sayı -1 azalır (negatif değerlere izin var)
- **Sıfırla Butonu:** Sayıyı 0'a resetler, onay gerektirmez
- **Klavye Desteği:** + / - tuşları ile artırma/azaltma (opsiyonel)

### 3.3 Sınır Koşulları

- Sayı negatif değere düşebilir (alt sınır yok)
- Üst sınır: JavaScript `Number.MAX_SAFE_INTEGER` (9,007,199,254,740,991)
- Büyük sayılar için binlik ayracı gösterimi (1.000.000 formatında)

---

## 4. Teknik Gereksinimler

### 4.1 Teknoloji Stack

| Katman | Teknoloji |
|--------|-----------|
| Framework | React 18 |
| Build Tool | Vite |
| Styling | Tailwind CSS |
| State Yönetimi | React useState (yerel state, basit proje) |
| Paket Yönetimi | npm |

### 4.2 Dosya Yapısı

```
src/
├── App.jsx            # Ana uygulama bileşeni
├── main.jsx           # React giriş noktası
├── index.css          # Tailwind yönergeleri + global stiller
└── components/
    └── Counter.jsx    # Sayaç bileşeni (tüm mantık burada)
```

### 4.3 Bağımlılıklar

- react ^18.x
- react-dom ^18.x
- vite
- tailwindcss
- postcss
- autoprefixer

---

## 5. UI/UX Gereksinimleri

### 5.1 Genel Tasarım

- **Tasarım Stili:** Minimalist, temiz, sade
- **Renk Paleti:**
  - Arka plan: Açık ton (#F5F5F5 veya benzeri)
  - Ana vurgu: Koyu ton (#1A1A1A)
  - Butonlar: Nötr gri tonları, hover'da renk değişimi
  - Sıfırla butonu: Dikkat çekici ama abartısız (kırmızımsı veya turuncu)
- **Tipografi:** Büyük, okunaklı font; sayı için mono-width tercih edilebilir

### 5.2 Sayı Gösterimi

- Sayı ekranın tam ortasında (dikey + yatay)
- Font boyutu: Çok büyük (8rem veya viewport bazlı)
- Renk: Koyu (#1A1A1A)
- Binlik ayracı ile gösterim (1.234 gibi)

### 5.3 Butonlar

| Buton | Pozisyon | Stil |
|-------|----------|------|
| Artır (+) | Sayının sağ altında | Yuvarlak, büyük, yeşil/nötr ton |
| Azalt (−) | Sayının sol altında | Yuvarlak, büyük, gri ton |
| Sıfırla | Sayının altında, ortada | Daha küçük, kırmızımsı uyarı rengi |

### 5.4 Buton Etiketleri (Türkçe)

- Artır butonu: **"+1"** veya **"Artır"**
- Azalt butonu: **"−1"** veya **"Azalt"**
- Sıfırla butonu: **"Sıfırla"**

### 5.5 Responsive Davranış

- **Masaüstü:** Sayı büyük, butonlar rahat tıklanabilir
- **Tablet:** Aynı düzen, biraz daha kompakt
- **Mobil:** Dikey yönde tüm öğeler sığmalı, butonlar parmak dostu (min 48px)

---

## 6. Performans Gereksinimleri

- İlk yükleme: < 1 saniye (Vite + React hızlı bundle)
- Buton tıklaması yanıtı: Anlık (useState ile senkron güncelleme)
- Lighthouse performans skoru: > 95

---

## 7. Erişilebilirlik

- Butonlar `aria-label` ile erişilebilir
- Klavye ile navigasyon destekli (Tab, Enter)
- Yeterli renk kontrastı
- Sayı `role="status"` ile ekran okuyucuya bildirilir

---

## 8. Boş Durum ve Hata Durumları

### 8.1 Başlangıç Durumu (Boş Değil)

- Uygulama açıldığında sayaç varsayılan olarak **0** değerini gösterir.
- Boş durum yoktur (sayaç başlangıçta sıfır).

### 8.2 Hata Durumu

- JavaScript hata sınırları içinde正常工作 (Number.MAX_SAFE_INTEGER aşılmaz)
- Kullanıcı hata durumu ile karşılaşmaz; bu basit uygulama hata üretmez.

---

## 9. Genişletilebilirlik (Gelecek)

- Şimdilik sadece tek sayaç; ileride çoklu sayaç desteği eklenebilir
- Sayı geçmişi (son 10 işlem) kaydedilebilir
- Renk teması seçeneği eklenebilir (ileri aşama)

---

## 10. Ekranlar (Screens)

| # | Ekran Adı | Tür | Açıklama |
|---|-----------|-----|----------|
| 1 | Ana Sayaç Ekranı | main-view | Artır, azalt, sıfırla butonları ve büyük sayı gösterimi |
| 2 | Sıfır Onay Dialogu | dialog | Sıfırla butonuna basıldığında onay modalı |
| 3 | Hakkında Ekranı | info-view | Uygulama hakkında bilgi, sürüm numarası |

---

## 11. Çıktı Bilgileri

- **REPO:** /home/setrox/projects/sayac-app-42268
- **BRANCH:** feature/sayac-app-42268
- **TECH_STACK:** vite-react
- **DB_REQUIRED:** none
- **PRD_SCREEN_COUNT:** 3
