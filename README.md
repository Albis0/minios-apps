# MiniOS App Store — Registry

[MiniOS](https://github.com/Albis0/miniOS) masaüstü ortamının uygulama
mağazası. Buradaki app'ler MiniOS'un App Store'unda listelenir, kullanıcı
"Yükle" deyince indirilir ve MiniOS penceresi içinde çalışır.

## App nasıl yazılır?

Bir MiniOS app'i = **tek, kendi kendine yeten HTML dosyası**. Framework
serbest (vanilla, CDN'den React/Vue, ne istersen) — tek şart her şeyin tek
dosyada olması (inline CSS/JS) veya CDN'den yüklenmesi.

1. [`template/app.html`](template/app.html)'i kopyala, kendi app'ini yaz.
2. Tarayıcıda açıp test et — tarayıcıda çalışıyorsa MiniOS'ta da çalışır.
3. `apps/<app-id>/app.html` olarak bu repoya ekle.
4. [`registry.json`](registry.json)'a girdini ekle:

```json
{
  "id": "benim-appim",            // benzersiz, küçük harf, tire
  "name": "Benim App'im",
  "icon": "🎯",                    // tek emoji
  "description": "Kısa açıklama.",
  "category": "eğlence",           // "üretkenlik" | "eğlence" | "sistem"
  "version": "1.0.0",              // güncelleme çıkarırken artır
  "author": "github-kullanici-adin",
  "entry": "apps/benim-appim/app.html",
  "defaultSize": { "w": 480, "h": 540 },
  "minSize": { "w": 360, "h": 420 }
}
```

5. **PR aç.** Merge edilince app mağazada belirir (raw.githubusercontent
   ~5 dk cache'lediği için görünmesi birkaç dakika sürebilir).

## Güncelleme çıkarmak

`app.html`'ini değiştir + `registry.json`'daki `version`'ı artır → PR.
Kurulu kullanıcılar mağazada **"Güncelle"** butonu görür.

## Bilmen gerekenler (sandbox)

App'in MiniOS içinde `sandbox="allow-scripts"` iframe'inde çalışır:

- ✅ JS, canvas, WebGL, ses, klavye/fare, `fetch` ile internet, CDN
- ❌ Dosya sistemi, Tauri API'leri, MiniOS'un kendi verileri, `localStorage`
  (opaque origin — sayfa kapanınca durum sıfırlanır; kalıcılık gerekiyorsa
  şimdilik yok)
- Pencere boyutu değişebilir → responsive tasarla (`100vw/100vh` dolu çalış)

## Tema köprüsü (opsiyonel)

Kullanıcının vurgu rengine uymak istersen:

```js
window.addEventListener("message", (e) => {
  if (e.data?.type === "minios-theme" && e.data.accent) {
    document.documentElement.style.setProperty("--accent", e.data.accent);
  }
});
```

## Örnek

[`apps/yilan/app.html`](apps/yilan/app.html) — canvas tabanlı yılan oyunu:
klavye kontrolü, skor, tema köprüsü kullanımı. İyi bir başlangıç referansı.
