# WebXR Atölyesi · Quest 3 · 1:70

Mimari bir sahnede el hareketleriyle birinci şahıs gezinme. Quest, WebXR eklem konumlarını kullanır. Masaüstü, webcam görüntüsünü tarayıcı içinde MediaPipe ile işler. Her ikisi aynı jest ve hareket kodunu kullanır.

| Jest | Hareket |
| --- | --- |
| Başparmak + işaret | Yatay bakış yönünde 1,15 m/s |
| Başparmak + serçe | Dünya Y ekseninde sağa 45°/s |
| Başparmak + yüzük | Dünya Y ekseninde sola 45°/s |
| Pinch bırakıldı veya el kayboldu | Dur |

## GitHub Pages

1. Bu klasörün **içeriğini** bir GitHub deposunun köküne yükleyin. `index.html`, `css/`, `js/` ve `assets/` aynı seviyede bulunmalı.
2. Depoda **Settings → Pages → Source → Deploy from a branch** seçin. Dal olarak `main`, klasör olarak `/ (root)` seçin ve kaydedin.
3. Pages ekranında gösterilen HTTPS adresini açın. Proje deposunun adresi genellikle `https://KULLANICI.github.io/DEPO/` biçimindedir.
4. Masaüstü ve Quest’te aynı adresi kullanın. Three.js, MediaPipe WASM dosyaları ve el modeli çalışma sırasında sürümleri sabitlenmiş adreslerden yüklenir. İlk yükleme için internet bağlantısı gerekir.

Yerel masaüstü denemesi için klasör içinde `python -m http.server 8000` çalıştırıp `http://localhost:8000/` açabilirsiniz. Bu komut yalnızca yerel önizleme içindir. Pages dağıtımı statiktir. HTML dosyasına çift tıklamak ES modülleri ve kamera izinleri için güvenilir bir yöntem değildir.

## Masaüstünde test

1. Güncel Chrome veya Edge’de **Start Camera** düğmesine basın ve kamera iznini verin. Aynalanmış önizlemede iki elin eklem noktalarını kontrol edin.
2. Üç jesti iki elle ayrı ayrı deneyin. Panelde aktif el, pinch ve hız değişmeli. Elinizi görüntü dışına çıkarınca hız sıfırlanmalı.
3. Farklı komutları iki elle aynı anda verin. Hareket durmalı. **Reset Position** ile başlangıca dönün. **Stop Camera** ile kamera ışığının söndüğünü ve takibin kapandığını kontrol edin.
4. İzni reddedip mesajı kontrol edin. Yeniden denemek için tarayıcının site izinlerinden kamera erişimini açın.

## Quest 3’te test

1. Quest ayarlarından el takibini açın ve kontrolcüleri bırakın. Quest Browser’da Pages adresini açın ve **Enter VR** düğmesine doğal pinch ile basın.
2. Küçük durum noktasını izleyin. Krem bekleme, yeşil yürüyüş, mavi sol, turuncu sağ, kırmızı el verisi yok anlamına gelir.
3. Yerinizde başınızı çevirin, eğilin ve fiziksel olarak kısa bir adım atın. Baş hareketi ve stereo görüş doğal kalmalı. İşaret parmağı pinch’iyle başınızın yatay baktığı yöne yürüyün.
4. Serçe ve yüzük pinch’ini ayrı ayrı tutun. Bırakınca dönüş durmalı. Fiziksel takip merkezinden yana kaymışken dönmeyi de deneyin. Sanal göz konumu dönüş sırasında yatayda yer değiştirmemeli.
5. Ellerinizi takip alanından çıkarın. Hareket durmalı. Sistem menüsünden VR’ı kapatın. Sayfa masaüstü görünümüne geri dönmeli ve yeniden VR’a girebilmelisiniz.

Quest Browser’da el girdisi görünmezse el takibinin açık olduğunu ve kontrolcülerin uykuya geçtiğini kontrol edin. Oturum el özelliğini isteğe bağlı ister. El eklemi verisi gelene kadar sanal hareket kapalıdır.

## Ölçek ve takip

- Fiziksel model ölçeği **1/70**. Referans insan boyu **1,70 m**, göz yüksekliği **1,60 m**. Model koordinatlarında bunlar **0,02429 m** ve **0,02286 m**.
- Görüntülenen sahne ve WebXR takip uzayı gerçek metre cinsinden çalışır. Model kökünde **×70** dönüşümü uygulanır. Modeldeki 0,02286 m göz referansı yaklaşık 1,60 sahne birimine, modeldeki 0,20 m oda ölçüsü 14 sahne birimine karşılık gelir.
- `local-floor` varsa XR sisteminin takip ettiği göz yüksekliği kullanılır. `local` geri dönüşünde ilk göz konumu bir kez 1,60 m referansa hizalanır. Sonraki tüm fiziksel konum ve yön değişimleri 1:1 korunur. Masaüstü kamerası 1,60 m’den başlar.
- Jestler, kamera ebeveynini dünya koordinatlarında hareket ettirir. XR baş pozuna ölçek uygulanmaz. Yürüyüş bakışın yatay izdüşümünü kullanır. Dönüş, takip merkezinden fiziksel olarak uzaklaşılmış olsa bile kullanıcının yatay göz konumunu merkez alır.
- Örnek sahnenin kapı ve duvarları mekânsal referanslardır. Gezinti çarpışma sistemi içermez.

## GLB/GLTF model yükleme

Dosyayı `assets/models/` altına koyun. glTF için harici doku ve bin dosyalarını glTF’nin göreli yollarına göre yerleştirin. Model Y-yukarı olmalı ve zemin seviyesi model orijininde olmalı.

| Model dosyası hangi birimde? | Örnek URL |
| --- | --- |
| 1:70 boyutlar metre olarak | `?model=assets/models/oda.glb` |
| Gerçek boyut metre olarak | `?model=assets/models/oda.glb&units=0.014285714285714286` |
| 1:70 boyutlar milimetre olarak | `?model=assets/models/oda.gltf&units=0.001` |

`units` dosya koordinatlarını fiziksel model metresine çevirir. Model kökü ardından ×70 uygular. Örnek oda her zaman görünür. Kendi sahnenizle çalışırken `environment.js` içindeki örnek geometriyi kullanmak istediğiniz modele göre düzenleyebilirsiniz.

## Jest motoru ve otomatik test

Parmak ucu mesafesi, el bileği–orta parmak kökü mesafesi ile avuç genişliğinin ortalamasına bölünür. Başlama eşiği 0,23, bırakma eşiği 0,35. Yakın iki aday, birden fazla aktif pinch ve eller arası çelişkili komutlar hareketi engeller. Takip kaybı bir sonraki güncellemede komutu temizler.

İsteğe bağlı test için Node.js 22+ ile `node --test tests/gestures.test.mjs` çalıştırın. Web uygulamasının Node.js bağımlılığı yoktur.

**Cihaz doğrulaması:** Fiziksel Quest 3 ile immersive oturum, doğal el girişi ve konfor testi bu teslimde yapılmadı. Fiziksel webcam testi de cihaz üzerinde yapılmalıdır.

Kaynaklar: [Three.js WebXRManager](https://threejs.org/docs/pages/WebXRManager.html) · [MediaPipe Hand Landmarker Web](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker/web_js)
