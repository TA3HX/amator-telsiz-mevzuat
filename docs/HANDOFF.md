# Devir Notu

Son güncelleme: 31 Aralık 2026

## Nerede kalındı

**31 Aralık 2026 — Sürüm 2.0: tek Ana Belge ve Toplantı Özeti.**
Güncel dosyalar: `Amator_Telsizcilik_Mevzuati_Ana_Belge_v2.0` (.pdf, .docx), `Amator_Telsizcilik_Mevzuati_Toplanti_Ozeti_v2.0.pdf`,
`Konu_Haritasi_v1.1.html`, Kanal Planı v1.2, `Uzlasi_Oy_Pusulasi_Duzeltme_Notu_v1.0.md`. Ayrıntılı liste CHANGELOG 2.0'da.

- Analiz, Envanter ve Tablo B ayrı dosya olarak sürdürülmüyor. Karşılıkları: Bölüm 2-4, Ek B ve C, Ek A.
- Oylama kayıtları değiştirilmez; içlerindeki "Tablo B" göndermesi Ek A demektir.
- Betikler git'in izlemediği `ara_gorev/surum_2.0/` klasöründe. Sıra: `anabelge.py` (docx) → `anapdf.ps1` (Word ile PDF ve
  `sayfa.json`) → `anabelge.py` (docx içindeki sayfa numaraları). Özet: `ozet.py` → `ozet.sh`. İçerik `veri.py` ve
  `icerik1-3.py` dosyalarında.
- Denetlendi: Spektrum, Telsiz İşlemleri ve KEGM yönetmeliklerinde 2026 değişikliği yok; Gümrük Yönetmeliği'nin son
  değişikliği 15.01.2025, Ek-71 kuralı aynı.
- **Tuzak:** 1.16'da "yeni düzenleme yok" denen GA-POTA'da 2873 sayılı Kanun değişmişti. Bir konuya "değişmedi" demeden önce
  dayandığı her kanunun değişiklik tablosuna ayrı ayrı bakılmalı. Kanunda geçmeyen yasak, yorum olarak işaretlenmeli.
- aprsagent.com ana sayfasında bu siteye bağlanan bir kart var. Karttaki "22 soru", "65 sayfa" ve "4 sayfa" elle yazılı;
  bu sayılar değişirse kart da güncellenmeli.

**31 Aralık 2026 — Sürüm 1.16: kaynak denetimi, 22 konunun yeniden değerlendirilmesi, Konu Haritası.**
O sürümün dosyaları: Analiz v1.7, Envanter v1.7, Tablo B v1.8, Kanal Planı v1.2, `Konu_Haritasi_v1.0.html`,
`Uzlasi_Oy_Pusulasi_Duzeltme_Notu_v1.0.md`. Ayrıntılı liste CHANGELOG 1.16'da.

Kaynak denetiminin sonuçları (birincil metinden, 31.12.2026):
- **Yeni:** ECC/DEC/(25)01 (1258-1300 MHz güç sınırları) ve IARU R1 VHF El Kitabı v11.01. Kararın Türkiye'de uygulandığına
  ilişkin belge bulunamadı; Analiz'de oylanmamış bir **gözlem** olarak duruyor, talebe dönüştürülmedi.
- **Değişmedi:** FTM Teknik Ölçütler, TAD, MFP, KEGM Yönetmeliği (Md.23 dahil), T/R 61-01 ve 61-02.
- **Kısa yanıtı değişen iki konu:** GA-ARAC (Karayolları Trafik Yön. Md.145/2) ve GA-LORA (433,775 MHz, Tablo 25
  bölütlerinin dışında).
- **En yaygın yanlış atıf 2813'tü.** Kanunun telsize ilişkin hükümleri 2008'de kaldırılmış, adı "Bilgi Teknolojileri ve
  İletişim Kurumunun Kuruluşuna İlişkin Kanun" olmuştur. Bu Kanuna yeni atıf yapılmamalı.

Kararlar:
- Oy Pusulası ve Sunum v1.3, oylanan metnin kaydı olarak **değiştirilmez**; yanlışları Düzeltme Notu listeler. Yeni bir yanlış
  bulunursa notun sürümü artırılır.
- Oylanan talepler değişmedi. Tek istisna Taslak 4'ün üçüncü talebi: T/R 61-01 gümrük işlemlerini düzenlemediği için rehberde
  açıklama talebi olarak yeniden yazıldı.
- Şekil 2'den, oylamada benimsenmeyen CEPT uyumu (GA-3) çıkarıldı.

Tuzaklar:
- **Makinede Word ve Excel var.** Eski notlardaki "Word yok" bilgisi yanlış. Belgeler PowerShell'den COM ile açılıp PDF'e
  aktarılarak görsel olarak denetlendi; kopya üzerinde çalışın.
- Envanter'de satır yükseklikleri sabitti ve uzun metinleri kesiyordu. Metin değişince Excel'in AutoFit değerleri yeniden
  ölçülmeli.
- `VHF_UHF_FM_DV_Kanal_Plani` ve `Konu_Haritasi` dosya adları sürüm taşıyor. Sürüm artınca eski adres yeni sürüme
  yönlendirilmeli, Konu Haritası'ndaki belge bağlantıları da güncellenmeli.
- Üretim betikleri depoda değil; git'in izlemediği `ara_gorev/surum_1.16/` klasöründe. 22 konunun değerlendirmesi: `veri.py`.

**18 Aralık 2026 — Kanal Planı v1.1 (Sürüm 1.15).**
- "Izgara dışı" ifadesi açıklamasızdı.
  - Kutulardaki etiket artık nedeni yazıyor.
  - "IARU no" açıklama kutusu eklendi.
- Taslak .xlsx Sayfa1 düzeninde yan yana kanal tablosu eklendi. Başlıklarda [n] kaynak bağlantıları var.
- **Tuzak:** v1.0, 2 m'de 145 MHz altını ve 70 cm'de 432–433 MHz'i "ızgara dışı" ya da U-numaralı gösteriyordu.
  - IARU bu aralıklarda FM kanalı numaralandırmıyor.
  - Numara üretmeden önce El Kitabı'ndaki "FM channel numbering" notlarına bak (v10.03 s.65).
- Eski sürüm adresleri güncel sürüme meta-refresh ile yönlendiriyor; paylaşılmış bağlantılar kırılmıyor.

**17 Aralık 2026 — Yeni sayfa: `VHF_UHF_FM_DV_Kanal_Plani_v1.0.html` (Sürüm 1.14).**
Kaynak, 07.07.2024 tarihli taslak band planı (.xlsx; depoda değil).
Taslağın her satırı BTK TAD08-01-04/05, FTM Tablo 25 ve IARU R1 VHF Handbook v10.03 ile karşılaştırıldı.
Sayfada her satır için BTK ve IARU uyumu ayrı ayrı etiketli: 23 uyumlu, 6 kısmi, 1 dayanak yok.
Önemli bulgular:
- 6 m röle BTK belgelerinde tanımlı değil.
- 50 MHz güç sınırı TAD'de 75 W, FTM'de 100 W.
- 70 cm'de yalnız altı bölüt var; taslaktaki "430-440 MHz" başlığı düzeltildi.
- 2 m ve 70 cm'deki Echolink yerleşimi IARU önerisinden farklı.
- IARU 50 MHz kanal adımı 10 kHz, taslakta 12,5 kHz.
- Kaynakçada mülga yönetmelik vardı; v9.01 yerine v10.03 kullanıldı; "Tablo-26" aslında Tablo 25.

**Tuzaklar:**
- `btk.gov.tr/uploads/pages/amator-sistemleri-tad.pdf` 17.12'de 404 verdi. TAD'ın güncel adresi `btk.gov.tr/telsiz-arayuz-ozellikleri` sayfasında; 31.12'de o belgeyle yeniden karşılaştırıldı.
- IARU Handbook'un pdftotext çıktısında sütunlar karışıyor. Kanal/bölüt eşlemesi `VHF-Bandplan.pdf` ve `UHF-Bandplan.pdf` (2020) ile çapraz okundu.

**Açık:**
- **Aile teması uygulanmadı:** `_shared/aprsagent-site-standardi/README.md` mevzuat sitesini tarafsızlık gereği bilerek "aile dışı" sayıyor; **Karar (25.12.2026):** aile teması uygulanmayacak, aprsagent.com kanal planına bağlantı vermeyecek.
- Bu sayfa için BTK'nın yayımlanmış bir kanal/Echolink planı bulunamadı. FTM Md.22(12) "Kurum tarafından yapılan frekans planlamasına uyulur" diyor; böyle bir plan çıkarsa sayfa ona göre güncellenmeli.

**12 Aralık 2026 — Yayın adresi https://mevzuat.aprsagent.com/ oldu.** GitHub kullanıcı adı
TA3HRJ → TA3HX değişecek; `ta3hrj.github.io/...` Pages adresleri kullanıcı adına bağlı ve
yönlenmiyor. GoDaddy CNAME `mevzuat` → `ta3hrj.github.io`, kökte `CNAME` dosyası; eski adres 301
ile yeni adrese gider. Worker'ın `IZIN_VERILEN` dizisine yeni köken eklendi, eskisi duruyor (depoda ve canlıda; panodan, sürüm fd0b3e27, `OYLAMA_ACIK` korundu, yeni adreste rozet "Oylama şu an kapalı" okunuyor). GitHub kullanıcı adı aynı gün TA3HX oldu; CNAME hedefi `ta3hx.github.io`.
**Bilerek dokunulmayanlar:** Sunum v1.3 (`.pptx`) ve CHANGELOG'daki eski oylama bağlantısı —
yayımlanmış/tarihsel metin; eski adresi ad değişikliğinden sonra TA3HRJ adına açılacak
yönlendirme yaşatacak.


**15 Kasım 2026 — Sürüm 1.13: dernek mevzuatı atıfları (Tablo A Analiz v1.6, Envanter v1.6).**
Önceki durum: yalnız TRAC Tüzüğü vardı (ana sayfa bağlantısıyla); 4721 ve 5253 hiçbir belgede
geçmiyordu. Birincil metinden okunanlar: TMK Md.56-62, 5253 Md.1-5 (mevzuat.gov.tr iframe), TRAC
Tüzüğü'nün 19 sayfalık PDF'inin tamamı. GA-CROSS'un "TR Mevzuatı" metnine (Analiz ve Envanter
"Gri Alanlar" E13) dernek ve tüzel kişilik tanımı eklendi; sorun metni ve talep **bilerek**
değişmedi. Tablo B, Oy Pusulası, Sunum ve `maddeler.json` dokunulmadı.

TRAC Tüzüğü'nde not edilenler (yalnız Envanter satırına kısaca işlendi): Md.2/c röle kurmayı
dernek amacı sayıyor, Md.52 ve Md.57 şubelerin röle ruhsat işlemlerini düzenliyor, kapakta IARU
üyeliği için 07.12.1995 tarihli 95/7671 sayılı BKK anılıyor. **Doğrulanmadı:** bu BKK Resmî
Gazete'den okunmadı. Ayrıca tüzükte kamu yararı kararının numarası kapakta "90/1741", Md.1'de
"91/1741" yazıyor; bu tutarsızlık belgelere işlenmedi. **Tarafsızlık notu:** tüzükte üyelerin
başka bir derneğe üye olmasını kısıtlayan Md.7/ı gibi hükümler var; konuyla (röle hükümleri)
doğrudan ilgili olmadıkları için belgelere alınmadı. Bunları eklemek bir derneğin iç düzenini
tartışmaya açmak olur; eklenmesi ayrı bir karar gerektirir.

**Tuzak:** `curl` mevzuat.gov.tr'nin PDF bağlantılarında zaman aşımına uğruyor. Bağlantıyı
yerleşik tarayıcıda mevzuat.gov.tr sayfası açıkken `fetch` ile denetleyin; 4721, 5253 ve 2911
için 200 döndü.

**11 Ekim 2026 — Sürüm 1.12: GA-POTA (Tablo A v1.5, Tablo B v1.7).** İBB
kaynakları (Park ve Bahçeler Kamu Hizmet Envanteri 2026, Deniz Hizmetleri kıyı etkinlikleri sayfası)
ve 2911 sayılı Kanun (Md.2-4, 10) birincil metinden okundu. Eklenenler: belediye parklarında muhatap
alanı yöneten belediye (İBB örneği: dilekçe, 2 hafta / 30 gün, Zabıta takibi); mülki idare (2911 izin
değil bildirim; POTA'nın kapsama girip girmediği yoruma açık); KEGM Md.8 özel etkinlik çağrı işareti
yer izni değil. Kaldırılan: "belediye parklarında bireysel kullanım genellikle serbest" ve "anten
< 3 m sorun çıkmaz" (kaynaksız; İBB'nin "her türlü aktivite" ifadesiyle çelişiyordu). **Dikkat:** İBB
örneği genellenmedi; diğer belediyeler için birincil kaynak yok. Milli park ve orman bölümündeki
benzer kaynaksız ifadeler yalnızca "iddia" diye işaretlendi; bu iddiaları doğrulamak için DKMP ve OGM
kaynakları ayrıca okunmalı.

**28 Eylül 2026 — Sürüm 1.11: Tablo B v1.6, GA-REMOTE öneri olarak eklendi.** `GA-REMOTE` (amatör istasyonun internet üzerinden uzaktan işletilmesi; BTK + KEGM'ye
**C, yazılı görüş**) Tablo B'ye **"4. Oylamaya Girmemiş Öneriler"** adlı yeni bölümde "Öneri Ö1"
olarak ve talep matrisine satır olarak girdi. Konu oylamadaki 22 gri alanda **yoktu**; bölüm başındaki
not bunu açıkça söylüyor. `maddeler.json`, Sayım Raporu, ham veri **bilerek** değişmedi — GA-REMOTE
oylama madde listesinde yok. Çalışma notu `docs/taslaklar/GA-REMOTE_Uzaktan_Istasyon_Gorus_Talebi_v0.1.md`.

v1.6, v1.5'ten kopyalanan paragraflarla üretildi (Taslak 11 ve Ek başlığı kalıp); yalnız
`word/document.xml` değişti, diğer 15 parça bayt bayt aynı. Paragraf farkı: yeni bölüm (21),
matris satırı (6 hücre), sürüm geçmişi ve kapsam satırı. **Tuzak:** `<w:t[^>]*>` düzenli ifadesi
`<w:tc>`/`<w:tcPr>`'ı da yakalar — tablo hücresi metni okurken `<w:t(?:\s[^>]*)?>` kullanın.

Taslakta birincil metinden okunanlar: **FTM 2022 Md.22 (tam metin; §12 "internet-telsiz
arayüzü kullanan … faaliyetler" serbest, §13 TCP/IP'yi amatör yöntem sayıyor)**, KEGM Yön.
Md.23 (2010) ve 2011 değişikliği (Md.23'e dokunmuyor), mülga 2004 Yön. Md.24/a. Açık kalan:
yok; Md.23 mevzuat.gov.tr'deki
birleştirilmiş metinden 31.12.2026'da teyit edildi, 2011'den sonra değişiklik bulunmuyor. Bağlam: `sdr-server` projesinde IC-705'in uzaktan
işletilmesi sorusundan çıktı.

**24 Eylül 2026 — Sürüm 1.8.** Issue #2'nin
**Tablo A'ya düşen kısmı bitti**: Analiz v1.2, Envanter v1.2, `maddeler.json` (GA-3, GA-BAND-3,
GA-AREDN `sorun` metinleri; `surum` 1.1), kaynak listesi, index, README, CHANGELOG. Ayrıntılı liste
CHANGELOG 1.8'de. Bu sürümde birincil metinden okunanlar: 5809 Md.39/40/51/59/60/63, 2813 künyesi
ve Md.26-36, 2873 Md.2, 3621 Md.4-6, 2918 Md.32/72/73, KEGM Yön. tam metni, FTM Teknik Ölçütler
2022 tam metni, T/R 61-01 (18.10.2024) ve T/R 61-02 (16.02.2024) tam metni, ECA CSV (ECA9), TDDDG
§5, 18 USC §2511, WTA 2006 s.48, 47 CFR §90.210 ve §97.307, BTK 27.11.2019 duyurusu (arşiv).

Issue'da olmayan ama bu sürümde düzeltilen bulgular: **Envanter FTM 2022'yi hâlâ "taslak"
gösteriyordu** (CLAUDE.md'deki bilinen hata, Envanter'e hiç işlenmemişti); **T/R 61-01'de "Tier"
yapısı yok**; **FTM Md.24 salt alıcıları muaf tutuyor**; **FTM Md.22 §8 ve KEGM Md.6/5-6 yabancı
amatör usulünü düzenliyor**; **röle-dernek bağı FTM Md.22 §12'de**; **KTK Md.73/1 eller serbest
istisnası içermiyor** (istisna Yönetmelik Md.145/2'de; bkz. 1.16); Şekil 1'deki etiketler (TAD 2021, MFP 2019, EU9, "2004'ten beri").

**24 Eylül 2026 — Sürüm 1.9.** Tablo B'deki GA-BAND-1 talebi yeniden
ifade edildi (v1.4): "Tier 1/Tier 2" yerine "Yönetmeliğin CEPT T/R 61-01 ile uyumlu kapsamlı
güncellenmesi". Yeniden ifade **bilerek dar**: HAREC eşlemesi gibi ayrıntılar GA-3'ün konusu ve
GA-3 toplulukça reddedildi; GA-BAND-1'e bunlar eklenirse reddedilen içerik başka kapıdan girmiş olur.
`maddeler.json` D açıklaması da düzeltildi; sayım raporu ve ham veri dokunulmadı. Aynı sürümde Tablo B'de
kalan TAD 2021/EU9/Tablo 25-1/FTM Taslak ifadeleri Tablo A ile eşitlendi.

Aynı sürümde **GA-AREDN ve GA-DIG** öncülleri de düzeltildi. TAD (2018)
okununca TAD08-01-06'nın tahsisi bulunan mikrodalga bantlarını zaten tanımladığı görüldü (A/B,
75 W / 400 W p.e.p., 21 emisyon tipi; veri ve geniş bantlı sayısal emisyon yok). **Tablo A v1.2 bu konuda
yanlış bir ifadeyi korumuştu**, v1.3'te düzeltildi. Ders: eski metinden devralınan bir öncülü, yeni
yazılan cümlenin içinde de birincil metinden okumadan bırakmayın.

**25 Eylül 2026 — Sürüm 1.10.** GA-BAND-3 düzeltildi (Tablo B v1.5, Tablo A v1.4). Güncel MFP (BTK sitesi, 2023 baskısı)
**sayfa konumlarıyla** yeniden okundu ve **2,4 GHz'de ulusal amatör tahsisi olmadığı kesinleşti**:
s.93, 2300-2450 MHz satırında ITU sütunundaki "Amateur"un hizasında Milli Plan sütununda "HAVA
MOBİL" yazıyor. Bu konu bir daha açılırsa aynı sayfaya bakın; tartışmayı yeniden başlatmayın.
Aynı okumada MFP'nin amatöre verdiği 5,7 / 10 / 24 GHz aralıklarının TAD ve FTM'den geniş olduğu
görüldü (açık aralıklar: 5670-5820 MHz, 10000-10450 / 10452-10500 MHz, 24050-24250 MHz). GA-BAND-3
talebi bu aralıklara yöneltildi; 3,4/10/24 GHz MFP teyidi kapandı.

**24 Eylül 2026 — Sürüm 1.6.** Buğra Canata'nın (@bcanata) 20 Ağustos'tan beri bekleyen PR #1'i
birleştirildi (`b122c0b`, rebase ile, commit onun adıyla), ardından `0cfbb48` CHANGELOG'u ve
sürüm rozetlerini 1.6'ya çekti. PR'a teşekkür yorumu yazıldı. PR yalnız düz metin dosyalarını
düzeltti (`maddeler.json`, `index.html`, `Resmi_Kaynaklar_Linkler.md`): mülga 2813 Md.36 → 5809
Md.39, TAD 2018, MFP 2023, KTK Md.32, T/R 61-01 güncel baskısı, KEGM ücret tarifesi. Her biri
birleştirmeden önce birincil metinden teyit edildi (mevzuat.gov.tr PDF'leri, BTK TAD ve MFP
PDF'leri, CEPT docdb). GA-BAND-2 D etiketi oylanmış haliyle değişti; Sayım Raporu ve ham veri
**bilerek** değiştirilmedi, fark CHANGELOG'da yazılı.

**24 Eylül 2026 — Sürüm 1.7.** Issue #2'nin **Tablo B'ye düşen kısmı bitti** (Tablo B v1.3).
Kurumlara gidecek metinlerdeki beş yanlış atıf, iddiayı doğrulayan birincil metin okunarak
düzeltildi:

| Düzeltme | Doğrulandığı kaynak |
|---|---|
| 6112'de yayın tanımı Md.2 değil **Md.3/1-ff**; "kamuya açık eş zamanlı içerik iletimi" ibaresi kanunda yok; tanım "bireysel iletişim hariç" içeriyor | arşivdeki RG metni |
| KTK'da "**73/c**" bent yok: yasak Md.73/1, ceza Md.73/2 (12/2/2026-7574/25), cihaz kullanımı Md.72, araç değişikliği Md.32 | mevzuat.gov.tr `1.5.2918.pdf` |
| Amatör Telsizcilik Yönetmeliği **18/3/2004-25406**'da yayımlandı, **18/7/2009-27292** ÖTSY Md.6 ile kaldırıldı | resmigazete.gov.tr `20090718-7` |
| KEGM Md.4/1-**e** amaç saymıyor (istasyon tanımı); amatörler için afet haberleşmesini tanımlayan bent **(a)** | arşivdeki RG metni |
| **2,4 GHz'de MFP'de amatör tahsisi yok** — "Amateur" yalnız ITU Bölge-1 sütununda | arşivdeki MFP s.93 |

Ayrıca GA-3'ün HAREC öncülü (Ek'te) doğrulanamadığı için şüpheli olarak işaretlendi.


Önceki durum (11 Eylül):

Uzlaşı oylaması **kapandı, sonuçları yayımlandı ve Tablo B talep yazıları bu sonuçlara göre
yeniden düzenlendi (v1.2)**. Sıradaki iş kurum başvurularının yapılması.

Tablo B v1.2'de ne değişti: GA-3 ve GA-RX/Kanal talepleri (toplulukça "mevcut durumu koru"
oylandı) başvuru metninden çıkarılıp belgenin sonundaki Ek'e alındı — Taslak 12 tümüyle kalktı.
GA-SK açıklama talebine çevrildi. GA-ARAC ve GA-LORA düzenleme talebine yükseltildi, GA-AREDN
yazılı görüşe indirildi, GA-BAND-1'de iki talep birlikte iletiliyor. Kuruma giden talep 22'den
20'ye indi.

- Oylama 9 Ağustos'ta açıldı, duyurulan takvim uyarınca **8 Eylül 2026 23:59 (TSİ)** kapatıldı.
  Kapatma, Cloudflare'de `OYLAMA_ACIK` değişkeninin `0` yapılmasıyla yapıldı.
- **50 pusula, 1117 oy satırı, 22 maddenin tamamı.** Madde başına katılım 41–49.
  13 pusuladan 62 serbest görüş (E) geldi.
- Yayımlananlar: `Uzlasi_Oylamasi_Sayim_Raporu_v1.0.md` ve `Uzlasi_Oylamasi_Ham_Veri.csv`.
  Ham veri yayını oylama açılırken verilmiş bir sözdü.
- Raporu üreten betik depoda tutulmuyor; sayıların nasıl hesaplandığı raporun "Sayım usulü"
  bölümünde yazılı ve ham veriden yeniden hesaplanabilir.

## Açık kalanlar

1. **Kurum başvuruları** Ana Belge v2.0 Ek A'daki taslaklarla yapılacak ve süreç kamuya açık izlenecek.
2. **Issue #2 kapandı (31.12.2026).** Kalan kısmı Düzeltme Notu ile karşılandı.
3. **23 cm bandı.** ECC/DEC/(25)01'in Türkiye'de uygulanıp uygulanmayacağı izlenmeli. Talebe dönüştürülecekse bir sonraki oylama
   turuna veya Ek A'nın oylanmamış öneriler kısmına girmeli.
4. **Denetlenmeyenler:** diğer ülkelere (DE, US, GB vb.) ilişkin bilgilerin bir bölümü yeniden okunmadı; KEGM ve BTK'nın 2027 ücret
   tarifeleri ile TRAC Tüzüğü'nde olası bir değişikliğe bakılmadı.
5. **Birincil metinden okunmamış, belgede iddia olarak duran noktalar:**
   - ARRL "45 Baofeng'in %9'u" rakamı ikincil bir kaynaktan; QST Ocak 2020 metni okunmadı.
   - FT8, FT4 gibi modların Tablo 26-1'deki hangi emisyon sınıfına girdiği BTK tarafından açıklanmamıştır.
   - `maddeler.json` GA-RX seçeneği "5809'a salt alım muafiyeti eklensin" diyor; muafiyet FTM Md.24'te var. Oylanmış seçenek
     olduğu için değiştirilmedi.
6. **Araçta harici hoparlör.** Karayolları Trafik Yönetmeliği Md.144/ç (RG 33299, 03.07.2026) "ilave hoparlör, amplifikatör ve
   benzeri ses sistemlerini" yasaklıyor; telsizin harici hoparlörünü kapsayıp kapsamadığı yazılı değil.
7. **Orman ve milli park.** 6831 sayılı Kanunda "anten" sözcüğü geçmiyor; bu bir serbestlik değildir, uygulama ilgili idareye
   sorulmalı.

## Tuzaklar

- **Office belgelerini düzenlemek:** python-docx/openpyxl yok, LibreOffice yok. `araclar/ooxml_metin.py`
  ham XML'de paragraf metnini bütün olarak arar ve biçimi korur; her kalem için beklenen eşleşme
  sayısı verin, tutmazsa hiçbir şey yazılmaz. İki tuzak yaşandı: (1) `<w:p .../>` gibi kendiliğinden
  kapanan boş paragraflar yığını bozuyordu (düzeltildi); (2) xlsx'te `sharedStrings` dizgeleri
  hücreler arasında paylaşılır: Envanter'deki "Taslak" hem 16. satırda hem lejantta kullanılıyordu.
  Hücreye özgü düzenlemede hücreye yeni `<si>` atanmalı, dizgenin kendisi değiştirilmemeli.
- **Şekiller PNG olarak gömülü**; kaynak SVG'ler `_shared/amator-radyo-mevzuat-arsivi/gorseller/`
  altında. Yeniden çizim: SVG'yi bir HTML'e `<img>` olarak koyup
  `msedge --headless=new --force-device-scale-factor=2.5 --window-size=680,668 --screenshot=...`
  (Şekil 1 için; özgün PNG 1700×1670).
- **Birincil kaynağa erişim:** mevzuat.gov.tr WebFetch'te sertifika hatası veriyor; yerleşik
  tarayıcıda `mevzuat.gov.tr/anasayfa/MevzuatFihristDetayIframe?MevzuatTur=1&MevzuatNo=<no>&MevzuatTertip=5`
  açıp `document.body.innerText` okumak çalışıyor. CEPT docdb için de WebFetch başarısız;
  `curl -L https://docdb.cept.org/download/<id>` ile inen PDF Read aracıyla okunabiliyor (poppler
  yok ama `pages` verilmeden 46 sayfalık FTM de okundu). eCFR engelli; law.cornell.edu kullanın.
  ECA tablosu için EFIS'in CSV indirmesi (`reports/ReportDownloader?reportid=3`) tarayıcıdan `fetch` ile okunabiliyor.
- **MFP'yi okumak:** Planın sütunları "ITU Bölge-1 Planı" (İngilizce) ve "Milli Plan" (Türkçe).
  Ulusal amatör tahsisi "Amatör/AMATÖR" diye yazılır; "Amateur" aramak yalnız ITU sütununu bulur.
  Metin sırası sütunları karıştırdığı için hücreyi **x konumuyla** okuyun (2023 baskısında ITU
  sütunu x≈132, Milli Plan x≈248; bant etiketi satırın ortasına yakın durur). Yöntem: yerleşik
  tarayıcıda btk.gov.tr/milli-frekans-plani açıkken pdf.js'i
  `import('https://cdn.jsdelivr.net/npm/pdfjs-dist@4.4.168/build/pdf.min.mjs')` ile yükleyip PDF'i aynı
  kökenden `fetch` etmek; `getTextContent()` öğelerinin `transform[4]` (x) ve `transform[5]` (y)
  değerleri. Canvas'a çizmek 45 sn sınırını aşıyor; gerekirse ekran görüntüsü yeterli.
- **GA-SK sonucu kırılgan.** Ham veride oy deseni birebir aynı üç pusula çifti var (ikisi bir
  dakikadan kısa arayla gönderilmiş, birinde serbest görüş metinleri de aynı). Kimlik
  toplanmadığı için mükerrer oy kanıtlanamıyor, bu yüzden sonuçlar bütün pusulalarla verildi.
  Ama bu çiftler çıkarılırsa GA-SK **A:22/D:21 yerine A:20/D:20 ile berabere kalıyor**.
  Diğer 21 maddede hiçbir değişiklik yok. Raporda ayrı bölüm olarak yazılı.
- **Süre sonrası bir pusula kabul edildi.** Kapatma anahtarı elle çevrildiği için sistem,
  ilan edilen sınırdan 68 dakika sonra bir pusula daha aldı. Sayıma dahil edildi; çıkarılması
  hiçbir maddede tercihi değiştirmiyor. Bir daha oylama yapılırsa kapanış saatinin otomatik
  olması gerekir.
- **Bir pusula 22 maddenin tamamına aynı metni bıraktı.** Çalışmanın durdurulmasını isteyen bu
  metin, taahhüt gereği rapora aynen girdi ama yirmi iki kez tekrarlanmadı; bir kez, gönderim
  zamanıyla verildi. Benzer durumda aynı yol izlenmeli.
- **Oylama durumu tek kaynaktan okunur.** `index.html` ve `oylama.html` açık/kapalı bilgisini
  Worker'daki `OYLAMA_ACIK`'tan alır. Sayfaların **statik metni kapalı durumu anlatır**, JS
  yalnızca açıkken davet metnine çevirir. HTML'e sabit "oylama açık" yazmayın.
- **`/ham` kapalılık kontrolü yapmıyor.** `worker.js` başlığında ve CLAUDE.md'de "yalnızca
  oylama kapandıktan sonra" yazıyor ama uçta `OYLAMA_ACIK` kontrolü yok. Oylama artık kapalı
  olduğu için pratik sonucu kalmadı; yeni bir oylama açılırsa düzeltilmeli.
- **E görüşleri `/ham` içinde yok.** CSV yalnız `oy` tablosunu veriyor. Serbest metinler
  `not_metni` tablosunda ve ancak D1 konsolundan alınabiliyor:
  `SELECT ga_kodu, metin, zaman FROM not_metni ORDER BY ga_kodu, zaman;`
- **`wrangler.toml` depoda yok** — Worker dashboard'dan yönetiliyor. `wrangler deploy`
  kullanılırsa `[vars]` bloğu dashboard'daki `OYLAMA_ACIK` değerini ezer.
