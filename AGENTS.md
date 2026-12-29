# DeskCamREC: yapay zekâ talimatları

Bu depoda çalışan her yapay zekâ (Claude ya da başkası) ve geliştirici için. İşe başlamadan önce **[HANDOFF.md](HANDOFF.md)** dosyasını oku: amaç, mimari, kararlar, yayın yolu, açık işler ve geçmiş orada.

## Bu depoya özel kurallar

- Bu depoda sahibi **"tam yetki"** verdi: yapılan her değişiklik onay beklemeden Türkçe commit mesajıyla `main`'e gönderilir. Bu izin istenen işin gönderimi içindir; istenmemiş özellik ekleme izni değildir.
- **Yeni sürüm:** `SURUM` dosyasındaki numara `main`'de artınca GitHub EXE'yi derler, dener ve kendiliğinden yayınlar. Kullanıcının göreceği bir değişiklik bittiğinde numarayı artır; yalnız belge değiştiyse artırma.
- Sahibi değişiklikten sonra dosyaları sohbette de ister: tek zip yeter, dosyaları ayrı ayrı gönderme.
- **Şeffaflık ilkesi bozulmaz:** tepsi simgesi hep görünür, kayıt klasörü açık, kayıt tek tıkla durur. Gizli çalışma, Windows hizmeti gibi istekleri bu ilkeyle değerlendir.
- Ayarlar ve kılavuz pencereleri ayrı süreçte açılır; bu deseni bozma (`HANDOFF.md` 3.2). `cv2` açılış hatasında önce `hooks/hook-cv2.py`'den şüphelen (3.6).
- Kullanıcının gördüğü bir davranış değişince `deskcamrec.py` içindeki `KILAVUZ_METNI` de güncellenir; ayrı kılavuz dosyası açma.

## Genel çalışma kuralları (proje sahibinin kalıcı istekleri)

- Türkçe konuş ve yaz: yanıtlar, arayüz metinleri, belgeler, commit mesajları. Yanıtlar kısa ve öz olsun.
- İstenmeyen hiçbir şeyi yapma. Kapsam dışı değişiklik ya da "önlem olarak" müdahale gerekiyorsa önce bildir, onay bekle.
- İstek belirsizse yanlış yöne iş yapmak yerine önce tek kısa soru sor.
- Tasarruflu ilerle: az adım, az araç çağrısı, aynı dosyayı tekrar okuma, uzun günlüklerden yalnız ilgili satırları süz. GitHub Actions kotasını da boşa harcama. İstenmedikçe alt ajan başlatma.
- Dosyanın tamamını yeniden yazma, yalnız değişen kısmı değiştir. Basit ve hızlı test yeter; çalışan özellik bozulmasın.
- Uzun işlerde her aşama bitince kısaca raporla. Denenmeyen şeyi "denenmedi" diye söyle, çalıştığını varsayma.
- Yayın, dışarıya açılan ya da geri alınamayan her adım için sahibinin açık isteğini bekle (bu depoya özel yayın kuralı yukarıda).
- İmza anahtarları ve parolaları depoya girmez; depo dışında, sahibinin belirlediği tek ortak yerde durur. Anahtar üretme, değiştirme ya da taşıma işini sahibine sormadan yapma.

## Devir belgesini güncel tut (zorunlu)

`HANDOFF.md` her an başka birine ya da başka bir yapay zekâya devredilecek kadar güncel olmalı. Kod, ayar, sürüm, karar, vazgeçilen fikir, bulunan hata: her iş, belgesi **aynı işin içinde** güncellenmeden bitmiş sayılmaz.

1. **İş günlüğü** bölümünün en üstüne tarihli bir kayıt ekle: ne istendi, ne yapıldı, neden öyle yapıldı, nasıl denendi, ne denenmedi, sürüm ve commit.
2. İşin değiştirdiği öteki bölümleri de düzelt: şu anki durum, mimari, derleme ve yayın, kararlar, bilinen sorunlar, açık işler.
3. Belgenin başındaki "Son güncelleme" tarihini değiştir.
4. Belge ile kod çelişirse kod esastır: kodu doğrula, belgeyi düzelt.
5. Yalnız belge değişen commit'in mesajına `[skip ci]` ekle ki derleme ya da yayın başlamasın.

Belgelere ve commit'lere asla yazılmaz: parola, anahtar, erişim kodu, gizli değerlerin içeriği, e-posta, telefon, ev ağına ait adres, özel bulut bağlantısı, kişisel bilgi. Gizli değerin yalnız **adı** yazılabilir.
