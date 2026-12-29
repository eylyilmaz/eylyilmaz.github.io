# Eylül Yılmaz · Kişisel Web Sitesi

Yazılım öğrencisi ve backend geliştirici adayı olarak kendimi, eğitimimi, teknik yeteneklerimi ve projelerimi tanıttığım kişisel portfolyo sitesi.

**Canlı site:** https://eylyilmaz.github.io

## Bölümler

- **Giriş:** kısa tanıtım, “Projelerimi gör” ve GitHub profili bağlantıları
- **Hakkımda:** backend geliştirme odağım ve öğrenme yaklaşımım
- **Eğitim & Başarılar:** Anadolu Üniversitesi Bilişim Teknolojileri MYO, Arka-Yüz Yazılım Geliştirme (2. sınıf), Yüksek Onur Belgesi
- **Teknik Yetenekler:** Node.js, Express, C#, ASP.NET Core, MySQL, HTML5, CSS3, JavaScript, Tailwind CSS
- **Projelerim:**
  - *Dizge:* kayıt, takip ve tahsilat için çalışma alanı; Node.js, Express, MySQL (TiDB Cloud) · https://dizge.onrender.com
  - *Vizyon v2:* kullanıcı girişli film ve dizi takip uygulaması; Node.js, Express, MySQL (TiDB Cloud) · https://vizyon-v2.onrender.com
  - *Vizyon:* film ve dizi keşif uygulaması; HTML, CSS, JavaScript · https://eylyilmaz.github.io/vizyon
  - *Sigorta Takip Sistemi (Staj ve Kişisel Proje):* C#, ASP.NET Core MVC, Entity Framework Core ve MySQL ile poliçe, müşteri ve süreç takibi yapan web tabanlı sigorta yönetim sistemi
- **İletişim:** e-posta ve GitHub bağlantıları

## Tasarım

- Koyu tema; başlıklarda **Anton**, metinlerde **Inter** yazı tipi
- Fareyi (veya dokunmatik ekranda parmağı) takip eden, canvas ile çizilen örümcek ağı arka planı
- Sayfa kaydırıldıkça uzayan “örümcek ipi” ilerleme göstergesi
- Mobil uyumlu düzen
- Hareket azaltma tercihi (`prefers-reduced-motion`) açık olan ziyaretçilerde arka plan animasyonu kapanır

## Teknolojiler

| | |
|---|---|
| Yapı | Tek dosya: `index.html` (HTML5 + JavaScript) |
| Stil | [Tailwind CSS](https://tailwindcss.com/) (CDN) ve özel CSS |
| Yazı tipleri | Google Fonts: Anton, Inter |
| Yayın | GitHub Pages |

Derleme adımı, paket kurulumu veya sunucu gerektirmez.

## Yerelde çalıştırma

```bash
git clone https://github.com/eylyilmaz/eylyilmaz.github.io.git
cd eylyilmaz.github.io
```

Ardından `index.html` dosyasını tarayıcıda açın (veya VS Code “Live Server” gibi bir yerel sunucu kullanın).

## Yayınlama

Depo adı `eylyilmaz.github.io` olduğu için GitHub Pages siteyi `main` dalından otomatik yayınlar. `index.html` dosyasındaki değişiklikler gönderildikten kısa süre sonra canlı siteye yansır.

## Diğer projeler

| Proje | Açıklama | Canlı site | Kaynak kodu |
|---|---|---|---|
| Vizyon | TMDB tabanlı film ve dizi keşif uygulaması (statik sürüm) | [eylyilmaz.github.io/vizyon](https://eylyilmaz.github.io/vizyon/) | [vizyon](https://github.com/eylyilmaz/vizyon) |
| Vizyon v2 | Kullanıcı girişli, Node.js + MySQL destekli film/dizi takip uygulaması | [vizyon-v2.onrender.com](https://vizyon-v2.onrender.com) | [vizyon-v2](https://github.com/eylyilmaz/vizyon-v2) |

---

© 2026 Eylül Yılmaz

## Stil notu

Sayfa artık Tailwind'in CDN script'ini kullanmıyor; kullanılan sınıflar `style.css` içinde derlenmiş halde. `index.html`'e **yeni** bir Tailwind sınıfı eklenirse `style.css`'te karşılığı olmayabilir: geçici olarak `<script src="https://cdn.tailwindcss.com"></script>` ile renk ayarlarını (`night, card, edge, web, blue, navy, mist`) geri koyup sayfanın ürettiği CSS'i `style.css`'e kopyalamak yeterli.
