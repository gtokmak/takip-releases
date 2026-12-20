# TAKİP · Videodan trafik analizi

Bir kavşaktan kaç araç geçiyor? Hangi yönden gelip nereye gidiyorlar? En uzun bekleme nerede yaşanıyor? TAKİP, drone ve sabit kamera kayıtlarından araçların izlediği yolları çıkarır. Sonuçları haritada, zaman çizelgesinde ve araç bazında inceleyebilirsiniz.

**[Windows için TAKİP 1.3.1 indir](https://github.com/gtokmak/takip-releases/releases/download/v1.3.1/TAKIP-Windows-1.3.1.zip)** · [Sürüm notları ve dosyalar](https://github.com/gtokmak/takip-releases/releases/latest) · [Linux ve macOS kurulumu](https://hub.docker.com/r/gtokmak/takip-web)

Bu depo Windows başlatıcısını, kurulum kılavuzunu ve eğitim dosyalarını içerir. Başlatıcı, [web arayüzünü](https://hub.docker.com/r/gtokmak/takip-web) ve [analiz sunucusunu](https://hub.docker.com/r/gtokmak/takip-api) Docker Hub’dan indirir. Arayüz Türkçe ve İngilizce kullanılabilir.

## Hangi kurulumu seçmeliyim?

| Bilgisayar | Başlangıç |
| --- | --- |
| Windows, işlemciyle analiz | Docker Desktop’ı açın. ZIP’i çıkarıp `Takip.cmd` çalıştırın. |
| Windows, uyumlu NVIDIA ekran kartı | NVIDIA sürücüsünü ve Docker Desktop’ın WSL 2 desteğini hazırlayın. İlk kurulumda `Takip-NVIDIA.cmd` çalıştırın. |
| Linux, işlemci veya NVIDIA | [Docker Compose kılavuzundaki](https://hub.docker.com/r/gtokmak/takip-api) CPU veya CUDA adımlarını izleyin. |
| Intel Mac | [Docker Desktop ile CPU kurulumu](https://hub.docker.com/r/gtokmak/takip-web) |
| Apple Silicon | Kaynak paketiyle [Metal / MPS](#apple-silicon-ile-mps) veya Docker ile CPU |

### Apple Silicon ile MPS

Apple GPU’yu kullanmak için **TAKİP 1.3.1 kaynak paketine erişim** gerekir. Bu GitHub deposunda Windows başlatıcısı ve eğitim dosyaları bulunur. Docker Hub’daki Linux API imajı Metal’e erişemez. Kaynak paketiniz yoksa [Docker ile CPU kurulumunu](https://hub.docker.com/r/gtokmak/takip-web) kullanın. Apple Silicon’da hazır imajlar için AMD64 emülasyonu gerekir.

1. Docker Desktop’ı açın. Yerel ARM64 Terminal’de `uname -m` çıktısı `arm64` olmalı. Homebrew ile `brew install python@3.12 ffmpeg` çalıştırın. Python 3.11 de desteklenir.
2. İki Terminal penceresinde de `compose.mps.yaml` dosyasının bulunduğu kaynak klasörüne geçin. Aynı veri klasörünü kullanan eski API’yi durdurun. Önceki Docker kurulumunu kapatmak için o kurulumun klasöründe `docker compose down` çalıştırın.
3. İlk pencerede `DEVICE=mps ./scripts/start-mps.sh` çalıştırın. Bağımlılıklar kurulup API başlayınca pencereyi açık bırakın. Yerel API, Docker’dan bağlantı için tüm ağ arayüzlerinde 8000 portunu dinler. Güvenlik duvarında dış erişimi sınırlayın.
4. İkinci pencerede `docker compose -f compose.mps.yaml up --build -d --wait` çalıştırın. Docker yalnızca arayüzü çalıştırır.
5. [TAKİP’i açın](http://127.0.0.1:8080). [Durum ekranında](http://127.0.0.1:8080/api/health) `version: 1.3.1`, `hardware.device: mps` ve `hardware.ready: true` değerlerini kontrol edin. Güvendiğiniz bir `.pt` modeliyle kısa analiz yapın. Sonuçta kullanılan cihaz **MPS** olmalı.

Durdurmak için analizlerin bitmesini bekleyin. İlk pencerede Ctrl+C, ikinci pencerede `docker compose -f compose.mps.yaml down` kullanın. Güncellemeden önce `data` klasörünü yedekleyin. Yeni kaynak sürümüyle 3–5. adımları tekrarlayın.

### Windows’ta ilk açılış

1. [Docker Desktop](https://www.docker.com/products/docker-desktop/) çalışırken Linux kapsayıcılarını kullanın. Windows paketini kalıcı bir klasöre çıkarın. Başlatıcıyı ZIP’in içinden çalıştırmayın.
2. Yukarıdaki tabloda donanımınıza uygun dosyayı açın. İlk indirme sırasında pencereyi açık tutun. NVIDIA imajı daha büyüktür. Kurulum klasörünün yanında Docker Desktop’ın disk görüntüsünün bulunduğu sürücüde de boş alan gerekir.
3. Uygulama hazır olduğunda aynı bilgisayarda [takip.localhost](http://takip.localhost) adresini açın. 80 numaralı port kullanımdaysa veya önceki bir kurulumdan güncellediyseniz [127.0.0.1:8080](http://127.0.0.1:8080) adresini deneyin.

## İlk analizinizi bir dakikalık örnekle yapın

1. **Yardım → Uygulamalı tur** ile başlayın. Turdaki iki bağlantıdan `best.pt` modelini ve örnek kavşak videosunu bilgisayarınıza indirin.
2. **Modeller → Model ekle → Bilgisayardan** yolunu izleyin. İndirdiğiniz dosyayı seçin. Model dosyaları kod çalıştırabildiğinden yalnızca güvendiğiniz kaynağı onaylayın.
3. **Stüdyo → Video yükle** ile örnek kaydı açın. Turuncu çerçeve sıradaki adımı gösterir. Tur, örnek kayıt için 14 metrelik referans kullanır.
4. Analizi başlatın. İşlem bittiğinde **Özet** bölümünde işlenen kare sayısını toplam kare sayısıyla karşılaştırın. Kaydı daha sonra **Geçmiş** bölümünden açabilirsiniz.

## Kendi çekimlerinizle çalışma

- **Video hazırlığı** — 4K çekimleri yükleyin, ilgilendiğiniz zaman aralığını kesin veya hızlandırın. Kamera kayıyorsa ölçeği ve sınırları çizmeden önce sabitlenmiş kopyayı hazırlayın.
- **Sayım alanı** — Otopark gibi bölgeleri **Analiz dışı alanlar** sekmesinde işaretleyin. Hız ölçümü için zeminde aralarındaki mesafeyi bildiğiniz iki nokta seçin. Örnek videonun ölçeğini başka bir çekime taşımayın.
- **Hareketler** — Kaynak–hedef tablosunda satır giriş yönünü, sütun çıkış yönünü gösterir. Kesiştikleri hücreyi seçerek rotayı haritada inceleyin. İki ucu da eşleşmeyen izler nedeniyle tablo toplamı araç sayısından düşük olabilir.
- **Video ve izler** — Kimlik, sınıf, anlık hız ve bekleme etiketlerini ayrı ayrı açın. Bir aracın işaretine tıklayarak yalnızca o araca odaklanın. Ağaç veya yapı arkasında kesilen izleri görüntü üzerinden kontrol edin.
- **Raporlar** — Paylaşılabilir bir özet için PDF, araç bazında inceleme için Excel, başka araçlara veri aktarmak için CSV veya JSON seçin. Kısa kayıtlardaki saatlik akış ve videodan hesaplanan hız değerleri tahminidir.

## Türkçe eğitim

[Seslendirmeli eğitim · 06:27](https://github.com/gtokmak/takip-releases/releases/download/v1.3.1/TAKIP-Egitim-v5.mp4) · [Türkçe altyazı](https://github.com/gtokmak/takip-releases/releases/download/v1.3.1/TAKIP-Egitim-v5.tr.srt) · [Tek araç takibi · 01:01](https://github.com/gtokmak/takip-releases/releases/download/v1.3.1/TAKIP-Egitim-v5-Arac-Takibi.mp4)

| Zaman | Konu |
| --- | --- |
| 00:00 | Uygulamayı açma ve trafik analizine giriş |
| 00:41 | Modeli ve örnek videoyu indirme |
| 00:54 | Model yükleme ve kaynak kontrolü |
| 01:49 | Video, ölçek ve analiz ayarları |
| 02:43 | Canlı analiz, hız, bekleme ve kaynak–hedef tablosu |
| 03:44 | Etiketler ve tek araç takibi |
| 04:57 | Aynı kavşakta sabitleme öncesi ve sonrası |
| 05:39 | PDF, Excel ve geçmiş analizler |

## Güncelleme ve veriler

Windows paketinde her oturumda `Takip.cmd` ile güncelleme yardımcısını başlatın. İlk donanım seçimi hatırlanır. Aktif analizlerin bitmesini bekleyin, `data` klasörünü yedekleyin ve **Güncellemeler → Güncellemeleri kontrol et → Şimdi güncelle** yolunu izleyin.

Elle kurulan Compose sistemlerinde web ve API sürümlerini birlikte değiştirin. NVIDIA kullanıyorsanız API etiketindeki `-cuda` ekini koruyun. Kurulum adımları ve örnek dosyalar [Docker Hub kılavuzunda](https://hub.docker.com/r/gtokmak/takip-web) yer alır.

Videolar, modeller ve analizler yerel `data` klasöründe saklanır. İlk imaj ve model indirmeleri için internet gerekir. Yayıncının hesap bilgilerine ihtiyacınız yoktur.
