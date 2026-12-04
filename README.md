Piezoelektrik Zemin Karosu — Proje Tanıtım Sayfası

Yüksek trafikli alanlarda (okul koridoru, turnike, yaya geçidi) adım enerjisini piezoelektrik karolarla elektriğe çeviren mühendislik projesinin tek dosyalık tanıtım sayfası. Mimari, devre topolojisi, güç yönetimi, performans metrikleri, uygulama alanları, iki interaktif demo (3D belgesel + MediaPipe adım simülasyonu) ve 3 soruluk bir değerlendirme sınavı içerir.

GitHub Pages ile yayınlama
Bu depoyu (veya index.html dosyasını) GitHub'a yükleyin.
Depo ayarlarında Settings → Pages bölümüne gidin.
Source olarak main dalını (veya ilgili dalı) ve / (root) klasörünü seçin, kaydedin.
Birkaç dakika içinde sayfa https://<kullanici-adiniz>.github.io/<depo-adi>/ adresinde yayınlanır. Dosya adı index.html olduğu için ekstra bir ayara gerek yoktur.
Notlar
Sayfa tek bir index.html dosyasından oluşur; tüm görseller ve iki demo dosyası (muhendislikprojevideo_html.html, piezoelektrik_zemin_karosu_mediapipe_sim_lasyonu.html) base64/JS string olarak bu dosyanın içine gömülüdür — ayrı dosya yüklemenize gerek yoktur.
"Belgeseli Aç" ve "Simülasyonu Aç" butonları demoları sayfa içinde tam ekran bir panelde (iframe) açar; harici kütüphaneler (Three.js, Tone.js, Tailwind, MediaPipe, Font Awesome, Google Fonts) bu demoların kendi içinde CDN üzerinden yüklenir, bu yüzden demoların tam çalışması için internet bağlantısı gerekir (GitHub Pages üzerinde sorun oluşturmaz).
Harici kütüphane gerektirmeyen tek kişisel veri toplamayan statik bir sayfadır; sunucu veya build adımı gerekmez.
