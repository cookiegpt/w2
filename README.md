# Birlikte — Ortak öykü platformu

Türkçe, mobil uyumlu ve tarayıcıda çalışan bir arayüz prototipi. `index.html` dosyasını açarak kullanabilirsin. Öyküyü sürdürme formu yeni bir sayfaya geçmez; okuma ekranının üzerinde açılır.

## Konuk katkısı

- Hesaplı veya kayıt olmadan Konuk Yazar olarak devam etme
- Öykü oluştururken isteğe bağlı kapak fotoğrafı seçme, önizleme ve otomatik küçültme
- Konuk katkısında ad, kullanıcı adı ve e-posta alanı yoktur
- Sözcük sınırı, sözcük sayacı ve CAPTCHA kutusu yoktur
- Konuk katkısı doğrudan yayımlanır ve “Konuk Yazar” olarak görünür
- Bir kez gösterilen gönderim kodu kriptografik rastgelelikle üretilir; kodun SHA-256 özeti bu tarayıcıdaki yerel kayıtta tutulur
- Konuk, gönderim koduyla durumunu sorgulayabilir; isterse sonradan hesabına eşleyebilir
- Demo oturumunda iki gönderi/24 saat, beş dakika bekleme, aynı metni yinelememe ve öykü akışı sıralı ilerler
- Gönderim kodu yayımlanan katkının durumunu sorgulamak için kullanılabilir

## Sağlanan ZIP hakkında

`codex-chatgpt-web-main.zip`, ChatGPT web oturumunu Codex'e bağlayan ayrı bir TypeScript/Bun aracıdır; öykü sitesi kodu değildir. Proje dosyalarını ve paket açıklamasını inceledim, arşivdeki kurulum veya çalıştırma komutlarını kullanmadım.

## Prototip sınırı

Veriler yalnızca bu tarayıcıda saklanır ve kullanıcı tarafından değiştirilebilir. Gerçek hesap, e-posta doğrulaması, ilişkisel veritabanı, sunucu yetkilendirmesi, atomik tek-devam işlemi veya sunucu tarafı kötüye kullanım denetimi yoktur. Bu nedenle gönderim kodu özeti ve hız sınırları yalnızca yerel önizlemedir; güvenli kimlik eşleme sağlamaz. Üretim kullanımı için bu kontroller sunucuda uygulanmalıdır.

Konuklar öyküleri okuyup katkı yapabilir. Kitaplık, beğeni, takip, yorum ve bildirimler kayıtlı kullanıcılar içindir. Hesap açma ve katkıyı sonradan hesaba eşleme isteğe bağlıdır.
