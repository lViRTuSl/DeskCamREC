# DeskCamREC — Devir teslim belgesi (başka bir yapay zekâ ya da geliştirici için)

Son güncelleme: 2026-12-30 · Yayındaki sürüm: **1.0.0** (25 Aralık 2026) · Yapay zekâ kuralları: `AGENTS.md`

## 0) Şu anki durum

- `main` = yayındaki 1.0.0; yayınlanmamış iş yok. `claude/exe-derleme` dalı `main`'e girmiş bitmiş iştir.
- EXE artık GitHub'da derlenip deneniyor, `SURUM` dosyasındaki numara `main`'de artınca kendiliğinden yayınlanıyor (sahibi 25 Aralık 2026'da istedi).
- Tanıtım sitesinde (`lvirtusl.github.io`) yer alıyor, indirme düğmesi son sürümü gösteriyor.
- GitHub'ın Windows makinesinde denendi: EXE açılıyor, kılavuz penceresi geliyor, 12 saniyelik ekran kaydı düzgün MP4 oluyor. **Denenmedi:** kamera, ses, tepsi simgesi, klavye kısayolları (o makinede donanım yok).

Bu belge, bu projeye bir sonraki oturumda/başka bir asistanla kaldığı
yerden devam edebilmek için yazılmıştır. Kod kendi içinde zaten
yoğun Türkçe yorumlarla açıklanmıştır (her fonksiyonun üstünde "neden
böyle yapıldığı" anlatılır); bu belge onun ÜZERİNE, genel resmi ve
tasarım kararlarının GEREKÇELERİNİ özetler.

## 1) Proje nedir, kim için

**DeskCamREC**: Windows için, sistem tepsisinde (system tray) çalışan,
**kişisel/tek kullanıcı** kamera veya ekran kaydı programı. Tek dosyalık
Python betiği (`deskcamrec.py`), PyInstaller ile tek dosyalık `.exe`
olarak derlenir.

Sahibi: ViRTuS, GitHub: `lViRTuSl`.
Depo: **https://github.com/lViRTuSl/DeskCamREC** (public, `main` dalı).

### Kullanıcının kesin tercihleri (ÖNEMLİ — sapılmamalı)
- Türkçe konuşulur, kısa/öz yanıt verilir (kullanıcı "kullanım limiti"
  nedeniyle az adımla ilerlenmesini istiyor).
- Kod/dosya değişikliklerinde sadece DEĞİŞEN kısım verilir, kullanıcı
  tüm dosyayı istemediği sürece dosyanın tamamı tekrar yapıştırılmaz.
- Onaysız, "önlem olarak" kafaya göre değişiklik yapılmaz — özellikle
  kullanıcının başka projelerinde (Home Assistant/inverter vb.).
  Bu projede ise kullanıcı **"tam yetki"** vermiş ve **her değişikliğin
  onay beklemeden otomatik commit+push edilmesini** istemiştir (bkz.
  depodaki `CLAUDE.md`).
- Gereksiz araç çağrısı yapılmaz (aynı dosya tekrar okunmaz, toplu
  yüklenir).

## 2) Programın TEMEL tasarım ilkesi: Şeffaflık

Kullanıcı açıkça **gizli/stalkerware tarzı bir araç İSTEMEMİŞTİR**.
Bu yüzden program kasıtlı olarak:
- Her zaman görünür bir tepsi simgesi gösterir.
- Kayıt klasörü açıkça belirtilir (gizli bir yere yazılmaz).
- Kayıt her an tek tıkla veya klavye kısayoluyla durdurulabilir.
- Windows Service olarak KAYDEDİLMEZ (bu özellik kullanıcı tarafından
  istenmiş ama Session 0 izolasyonu/azalan görünürlük gerekçesiyle
  reddedilmiştir — bunun yerine şeffaf bir Başlangıç klasörü kısayolu
  önerilmiştir).

Bu ilke yeni özellik eklenirken de korunmalıdır.

## 3) Mimari ve "neden böyle" kararları

### 3.1 Tek dosya, ayrı ayar dosyası yok
Tüm ayarlar `deskcamrec.py` içinde sabitler + çalışma zamanı state
olarak tutulur. Kalıcı bir config dosyası YOKTUR (kasıtlı — basitlik).
Program her açıldığında varsayılanlarla başlar, kullanıcı o oturumda
Ayarlar penceresinden değiştirir.

### 3.2 Ayarlar penceresi NEDEN ayrı bir alt süreçte açılıyor
`pystray`'in arka plan thread'inden açılan bir Tkinter penceresi,
Windows'ta klavye/fare odağını ALAMIYORDU (SetForegroundWindow,
AttachThreadInput gibi tüm "zorlama" hileleri denendi, hiçbiri güvenilir
çalışmadı — kullanıcı bunu defalarca "tıklamaya tepki vermiyor" diye
bildirdi). **Kesin çözüm**: pencere, aynı exe/script'in KENDİSİNİ
`--ayarlar-penceresi <giris.json> <cikis.json>` bayrağıyla AYRI bir
process olarak yeniden başlatmasıyla açılır. Yeni bir process'in kendi
ilk penceresi olduğu için Windows normal odak hakkı verir — sorun kökten
çözüldü. Aynı desen kullanım kılavuzu penceresi için de kullanılıyor
(`--kilavuz` bayrağı). **Bu deseni bozmayın** — basit bir Toplevel'e
geri dönmek odak sorununu geri getirir.

### 3.3 Gerçek zamanlı kayıt (frame pacing)
Eskiden sabit `time.sleep(1/FPS)` kullanılıyordu; yüksek çözünürlükte
yakalama/kodlama FPS'den yavaş kaldığında video 1.5x-2x hızlı
oynuyordu (kullanıcı bunu özellikle şikayet etti). Çözüm:
`kayit_dongusu()` içinde HER döngüde "gerçek geçen süreye göre şu ana
kadar kaç kare yazılmış OLMALIYDI" hesaplanır, eksikse aynı kare
tekrar yazılarak (frame duplication) fark kapatılır. Böylece video
SÜRESİ her zaman gerçek geçen süreyle birebir eşleşir.

### 3.4 Ses: PyAudioWPatch (WASAPI), ffmpeg dshow DEĞİL
Eski yaklaşım ffmpeg'in dshow cihaz adı eşleştirmesiyle mikrofon/
"Stereo Mix" arıyordu — güvenilmezdi ("Stereo Mix" çoğu PC'de kapalı).
Şimdiki yaklaşım: `pyaudiowpatch` ile Windows WASAPI'nin o anki
VARSAYILAN giriş cihazını ve varsayılan çıkış cihazının LOOPBACK'ini
doğrudan alır — isim eşleştirme YOK, ekstra cihaz etkinleştirme YOK.
Her segment başında yeniden sorgulanır (kullanıcı kulaklık takıp
çıkarsa bile güncel cihaz kullanılır).

### 3.5 Video + ses nasıl birleştiriliyor
Her segment için: video HAM kareler halinde bir ffmpeg process'ine
stdin üzerinden akıtılır (`-f rawvideo -pix_fmt bgr24`); ses (varsa)
PyAudioWPatch ile AYRI thread'lerde ayrı WAV dosyalarına yazılır.
Segment kapanırken (`_segmenti_kapat_arka_planda`) video+ses(ler)
İKİNCİ bir ffmpeg çağrısıyla (gerekirse `amix` ile karıştırılarak) tek
mp4'te birleştirilir, geçici dosyalar silinir. Kamera/ekran kaynağı
segmentler arasında KAPANMAZ (sürekli açık kalır) — sadece ffmpeg
process'i değişir, böylece segmentler arası kare kaybı/kesinti olmaz.

### 3.6 Exe boyutu küçültme (en son yapılan iş, DİKKATLİ olun)
Kullanıcı derlenmiş exe'nin çok büyük olmasından defalarca şikayet
etti. Alınan önlemler (hepsi `derle.bat` + `hooks/hook-cv2.py` içinde):
1. `cv2` için GUI'siz `opencv-python-headless` kullanılıyor (program
   zaten cv2'nin hiçbir GUI özelliğini kullanmıyor, sadece
   `cv2.VideoCapture(..., cv2.CAP_DSHOW)` ile canlı kamera yakalama).
2. `ffmpeg`'in kendisi (~70-80 MB) exe'ye GÖMÜLMÜYOR diye tasarlandı.
   **Güncel gerçek (25 Aralık 2026):** `imageio-ffmpeg` paketinin kendi
   PyInstaller kancası ffmpeg'i EXE'ye katıyor; yayındaki EXE 113 MB ve
   ffmpeg içinde. İş akışı bunu özellikle denetliyor (ffmpeg yoksa
   derleme durur). Yani yayındaki EXE internetsiz de kayıt yapar; aşağıdaki
   indirme yolu yalnız ffmpeg bulunamazsa çalışır. `ffmpeg_yolunu_getir()`
   fonksiyonu: önce PATH'te ffmpeg var mı bakar, yoksa `imageio_ffmpeg`
   kütüphanesi üzerinden resmi kaynaktan (GitHub Releases, HTTPS)
   **sadece ilk gerçek kayıt denemesinde** indirir ve önbelleğe alır
   (program AÇILIŞINDA değil — açılış asla bloklanmaz/çökmez). Ağ
   hatası `kayit_dongusu()` içinde genel `Exception` olarak yakalanıp
   5 sn sonra otomatik tekrar denenir, simge turuncu olur.
3. `hooks/hook-cv2.py`: cv2'nin Windows paketinde LİSANS nedeniyle
   AYRI bir dosya olarak gelen `opencv_videoio_ffmpeg*.dll` eklentisi
   (~25-30 MB, biz hiç kullanmıyoruz çünkü video dosyası okuma/yazma
   yapmıyoruz) ve msmf/gstreamer eklentileri derlemeden çıkarılıyor.

   **ÖNEMLİ UYARI — burada bir kez hata yapıldı ve düzeltildi:** İlk
   hook denemesi sadece `collect_dynamic_libs("cv2")` kullanmıştı; bu,
   cv2'nin kendi yükleyicisinin DİNAMİK olarak (normal import DEĞİL,
   dosya yolundan) okuduğu `config.py`/`config-3.py` dosyalarını
   `datas` listesinden düşürüyordu ve program **"OpenCV loader: missing
   configuration file"** hatasıyla hiç açılmıyordu. Düzeltme:
   `collect_all("cv2")` kullanmak (bu, `--collect-all cv2` ile AYNI,
   kanıtlanmış doğru yöntem — datas/hiddenimports eksiksiz gelir),
   sadece elde edilen `binaries` listesinden istenmeyen DLL'ler süzülür.
   **Eğer cv2 ile ilgili yeni bir "açılmıyor" hatası gelirse, önce bu
   hook'tan şüphelenin.**

   Son durum: Bu düzeltmeden sonra derlenen 1.0.0 EXE'si GitHub'ın Windows
   makinesinde sorunsuz açıldı (113 MB). Sahibinin kendi bilgisayarındaki
   sonucu bu belgeye ulaşmadı.

   Gerçekçi beklenti (kullanıcıya zaten söylendi): Python çalışma
   zamanı + `tkinter` (ayarlar/kılavuz pencereleri için) + `numpy`/
   `opencv` çekirdeği hâlâ onlarca MB'dir, sıfıra inmez. Daha fazla
   küçültme istenirse: (a) UPX (kullanıcı onayı olmadan OTOMATİK
   indirilmez, sadece PATH'te varsa PyInstaller otomatik kullanır),
   (b) daha agresif ama RİSKLİ bir adım: kamera yakalamayı cv2'den
   tamamen çıkarıp ffmpeg'in kendi dshow girişine bağlamak (bu,
   cv2'yi TAMAMEN kaldırır ama kamera cihaz seçimini isim-eşleştirmeye
   döndürür — kullanıcıya bu seçenek sunulmuş, henüz onay verilmedi).

### 3.7 Kullanım kılavuzu programın İÇİNDE
Ayrı bir `KULLANIM_KILAVUZU.md`/PDF artık YOK (kullanıcı özellikle
kaldırılmasını istedi). Kılavuz metni `deskcamrec.py` içinde
`KILAVUZ_METNI` sabitinde tutulur, tepsi menüsündeki
**"📖 Kullanım Kılavuzu"** öğesiyle (yine ayrı bir alt süreçte, bkz.
3.2) salt okunur bir pencerede gösterilir. **Programda kullanıcıya
görünür bir davranış değiştiğinde bu metni de güncelleyin** — tek
doğru kaynak budur, ayrı dosya yazmayın.

## 4) Dosya yapısı

| Dosya | Ne işe yarar |
|---|---|
| `deskcamrec.py` | Tüm program (tek dosya) |
| `derle.bat` | Windows'ta PyInstaller ile tek dosyalık `.exe` üretir |
| `hooks/hook-cv2.py` | Özel PyInstaller hook'u (bkz. 3.6) |
| `README.md` | Kısa tanıtım + hızlı başlangıç |
| `OKUBENI.md` | Kurulum, ayarlar, teknik detaylar (uzun) |
| `SURUM` | Sürüm numarası; `main`'de artınca GitHub yeni sürümü yayınlar |
| `.github/workflows/derle.yml` | EXE'yi derler, dener, yeni numaraysa yayınlar |
| `AGENTS.md` | Yapay zekâ talimatları (çalışma kuralları, belge güncelleme kuralı) |
| `CLAUDE.md` | Bu depodaki çalışma kuralı: her değişiklik otomatik push edilir |
| `LICENSE` | MIT |
| `.gitignore` | `build/`, `dist/`, `*.spec`, `__pycache__/` vb. |

## 5) Derleme (Windows'ta)

```
derle.bat
```
Gerekli pip paketlerini kurar, `python -c "import ..."` ile önce
gerçekten çalıştıklarını doğrular, sonra PyInstaller ile derler.
Çıktı: `dist\DeskCamREC.exe`.

### GitHub'da derleme ve yayın
`.github/workflows/derle.yml`, `main` ya da `claude/**` dalında program
(`deskcamrec.py`, `derle.bat`, `hooks/`, `SURUM`, iş akışı) değişince çalışır:
aynı `derle.bat` ile derler, ffmpeg içeride mi bakar, EXE'yi iki kez açar,
kaynaktan 12 saniyelik ekran kaydı yapıp MP4'ü denetler. `main`'de `SURUM`
içindeki numara daha önce yayınlanmamışsa `vX.Y.Z` sürümünü oluşturur.
**Yeni sürüm çıkarmak = `SURUM` numarasını artırıp `main`'e göndermek.**
Programı değiştirip numarayı artırmazsan yalnız derlenir, yayınlanmaz.
Belge değişiklikleri iş akışını başlatmaz. EXE'de kod imzası yoktur.

## 6) Bilinen sınırlamalar / açık uçlar
- Program içindeki kılavuz ve `OKUBENI.md` hâlâ "ffmpeg ilk kayıtta
  indirilir" diyor; yayındaki EXE için yanlış (ffmpeg EXE'nin içinde).
  Sahibine söylendi, düzeltmesi istenmedi. Kaynaktan çalıştırmada durum
  kurulu `imageio-ffmpeg` paketine bağlıdır.
- Kamera her zaman `KAMERA_INDEX = 0` (tek kameralı kullanıcı için
  yeterli; birden fazla kamera varsa dosyanın başındaki sabitten elle
  değiştirilir — ayarlar penceresinde YOK).
- Tek ekran desteklenir (`mss.monitors[1]`); çoklu ekran seçimi yok.
- Kamera, ses, tepsi simgesi ve kısayollar yayındaki EXE'de denenmedi
  (bkz. bölüm 0).
- Program kendini güncellemez; yeni EXE elle indirilir.

## 7) Git/GitHub durumu
- Repo: `https://github.com/lViRTuSl/DeskCamREC`, dal: `main`.
- Bu depo, eski `lViRTuSl/Kamera_Ekran_Kayit` deposunun yeniden
  adlandırılmış/taşınmış hâlidir (eski depo kullanıcı tarafından
  silindi). Eski depoda daha fazla commit geçmişi vardı; bu depo
  temiz tek commit ile başlatıldı, kod içeriği güncel ve eksiksizdir.
- **Kural (CLAUDE.md'den):** Bu depoda yapılan HER değişiklik, onay
  beklemeden commit edilip `git push` ile yayınlanır. Anlamlı Türkçe
  commit mesajı yazılır.

## 8) Açık işler ve onaylanmamış fikirler
- Sahibinden bekleyen istek yok.
- Kılavuz metnindeki ffmpeg cümlesinin düzeltilmesi (küçük metin işi, program dosyası değişir).
- EXE'yi küçültme: UPX ya da kamerayı cv2 yerine ffmpeg dshow ile açma. İkincisi riskli, onay verilmedi (bkz. 3.6).
- Windows hizmeti olarak çalıştırma istendi, görünürlük ilkesi nedeniyle yapılmadı (bkz. 2).

## 9) İş günlüğü

En yeni üstte. Her iş buraya tarihli olarak eklenir.

- **2026-12-30** Sahibinin isteğiyle ad ve e-posta bu belgeden ve `LICENSE`'tan kaldırıldı (telif sahibi: ViRTuS). Kod değişmedi, sürüm çıkmadı. Eski commit'lere dokunulmadı.
- **2026-12-30** Devir belgesi bugünkü duruma getirildi, `AGENTS.md` eklendi, `CLAUDE.md` belge güncelleme kuralıyla genişletildi. Kod değişmedi, sürüm çıkmadı.
- **2026-12-25 · 1.0.0** Sahibinin isteğiyle EXE GitHub'da derlenir, denenir ve numara artınca kendiliğinden yayınlanır oldu; tanıtım sitesine eklendi. Program kodu değişmedi.
- **2026-11-19** Bu devir belgesinin ilk hâli.
- **2026-11-12** Proje `Kamera_Ekran_Kayit` adından DeskCamREC'e çevrildi, yeni depoda temiz başlangıç yapıldı. Bundan önce yapılanlar: şeffaf tepsi programı, ayrı süreçte ayarlar penceresi, gerçek zamanlı kare hesabı, WASAPI ses, EXE küçültme, gömülü kılavuz (gerekçeleri bölüm 2 ve 3'te; eski deponun commit geçmişi yok).

## 10) Commit geçmişi

30 Aralık 2026'ya kadar olan bütün commit'ler; sonrası için `git log`.

- 2026-12-25 `ac68d5c` EXE GitHub'da derlenip denensin, yeni sürüm numarasında kendiliğinden yayınlansın
- 2026-11-19 `23b51d2` HANDOFF.md eklendi: başka bir yapay zeka asistanının projeye devam edebilmesi için kapsamlı devam kılavuzu
- 2026-11-12 `b09029c` DeskCamREC: proje DeskCamREC olarak yeniden adlandırıldı
