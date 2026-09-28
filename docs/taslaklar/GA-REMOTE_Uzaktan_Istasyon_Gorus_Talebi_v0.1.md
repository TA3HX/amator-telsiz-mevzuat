# GA-REMOTE — Amatör telsiz istasyonunun internet üzerinden uzaktan işletilmesi

**Görüş talebi taslağı · v0.1 · 28 Eylül 2026**

> **Güncelleme 28.09.2026:** Tablo B v1.6'ya "4. Oylamaya Girmemiş Öneriler / Öneri Ö1"
> olarak eklendi. Bu dosya çalışma notu olarak kalıyor.
>
> **Durum: çalışma notu.** Bu konu 9 Ağustos – 8 Eylül 2026 uzlaşı oylamasındaki 22 gri alan
> arasında **yer almadı**; topluluk tercihi yoktur. Bu yüzden Tablo B'de oylanmış taleplerden ayrı
> bir bölümde, açık notla duruyor; `maddeler.json`'a eklenmedi (oylama madde listesi). Kuruma
> iletilmeden önce bir sonraki oylama turunda veya kulüp/dernek düzeyinde değerlendirilmesi
> önerilir. Bu metin hiçbir kurumun veya derneğin resmî görüşünü temsil etmez.

| | |
|---|---|
| Önerilen kod | `GA-REMOTE` (yeni; `maddeler.json`'da yok) |
| Hedef kurum | BTK (FTM Teknik Ölçütler) ve KEGM (Sınav ve Belgelendirme Yönetmeliği) |
| Tür | **C — yazılı görüş** (mevzuat değişikliği talep edilmiyor) |
| İlgili gri alan | `GA-NODE` (internet-RF köprüsü; yayın mevzuatı ekseni). GA-REMOTE ondan farklı: konu, belge sahibinin **kendi istasyonunu** internet üzerinden **kendisinin** işletmesi |

## 1. Konu

Amatör telsizciler, istasyonlarını (verici, alıcı, anten ve denetim yazılımı) evde veya sabit
bir yerde kurulu bırakıp internet üzerinden başka bir yerden işletebilmektedir: frekans ve mod
seçimi, verici anahtarlama (PTT), mikrofon sesinin ve alınan sesin ağ üzerinden iletilmesi.
Güncel verici-alıcıların bir kısmı bu işlevi kendi ağ arayüzleriyle sunar. Uygulamada yaygın
olan bu kullanımın mevzuattaki yeri açık değildir.

## 2. Öncüller — birincil metinden okunanlar

Her satır, 28 Eylül 2026'da `_shared/amator-radyo-mevzuat-arsivi/` altındaki metinden okunmuştur.

| # | Kaynak | Hüküm (özet ya da alıntı) |
|---|---|---|
| Ö1 | FTM Teknik Ölçütler (BTK Kurul Kararı 23.09.2022, 2022/İK-SYD/245), **Md.22/12** | "Amatör telsizciler, deneysel ya da internet-telsiz arayüzü kullanan diğer amatör telsizcilik faaliyetlerinde de bulunabilir; bu durumlarda Kurum tarafından yapılan frekans planlamasına uyulur." |
| Ö2 | FTM 2022, **Md.22/1** | Amatör telsiz istasyonları Tablo-26'daki teknik ölçütlere uygun olmak kaydıyla amatör telsizciler tarafından kullanılır. |
| Ö3 | FTM 2022, **Md.22/9** | A sınıfı belge sahipleri tüm amatör istasyonlarda sınıflarına izin verilen frekansları Tablo-26 ölçütleriyle kullanır. |
| Ö4 | FTM 2022, **Md.22/10-11** | B ve C sınıfının başka bir istasyonda geniş yetkiyle çalışması ve belgesizlerin eğitim amaçlı katılımı, istasyonun sorumlu operatörünün **"gözetiminde"** ve **"hazır bulunması halinde"** mümkündür. |
| Ö5 | FTM 2022, **Md.22/13** | Amatör mesajları, sayılan yöntemler (Q kodları, mors, RTTY, …, AMPR, APRS, **TCP/IP** ve benzerleri) dışında, üçüncü şahısların dinlemesini engelleyecek biçimde kriptolu gönderilemez veya alınamaz. |
| Ö6 | KEGM Amatör Telsizcilik Sınav ve Belgelendirme Yönetmeliği (RG 3/2/2010-27482), **Md.23/1-f** | "…kendilerine ait çağrı işaretlerinin veya belgelerin üçüncü şahıslara kullandırılması" yasaktır. |
| Ö7 | KEGM Yön., **Md.23/1-g** | "Amatör telsiz istasyonlarının kendilerini tanıtmadan haberleşme yapmaları" yasaktır. |
| Ö8 | KEGM Yön., **Md.23/1-c** ve **Md.23/1-ı** | Belgesizlerle haberleşme (afet/eğitim hariç) ve belgenin izin verdiği bant, güç ve emisyon dışında çalışma yasaktır. |
| Ö9 | KEGM Yön. değişikliği (RG 20/2/2011-27852) | Md.1, 6, 12, 15, 16, 19, 20, 21 ve geçici maddeleri değiştirir; **Md.23'e dokunmaz**. |
| Ö10 | Amatör Telsizcilik Yönetmeliği (RG 18/3/2004-25406; 18/7/2009-27292 ÖTSY Md.6 ile **mülga**), Md.24/a | "Bir amatör telsiz istasyonu ancak sorumlu bir operatörün bulunması halinde çalıştırılabilir." Bu hükmün yürürlükteki metinlerde doğrudan karşılığı bulunamadı. |

**Doğrulanmayanlar (başvurudan önce kapatılmalı):**

- KEGM Yönetmeliği'nin 2011 sonrası değişiklikleri arşivde yok; Md.23'ün güncel hâli
  mevzuat.gov.tr konsolide metninden teyit edilmeli.
- Arşivdeki FTM dosyasının adı "Güncelleme Taslağı 23.09.2022"; projenin tespitine göre bu
  metin yürürlüktedir (CLAUDE.md, CHANGELOG). Md.22 fıkra numaraları BTK sitesindeki güncel
  metinle karşılaştırılmalı.
- Ö10'un "yürürlükte karşılığı yok" tespiti arşivdeki metinlerle sınırlıdır; BTK'nın
  "Telsiz İşlemlerine İlişkin Usul ve Esaslar" yönetmeliğinde (RG 17/7/2009-27291) ilgili bir
  hüküm aranmış, bulunmamıştır.

## 3. Belirsiz noktalar

1. **Kapsam.** Ö1'deki "internet-telsiz arayüzü kullanan diğer amatör telsizcilik
   faaliyetleri", belge sahibinin kendi istasyonunu internet üzerinden işletmesini kapsar mı?
2. **Operatörün konumu.** Uzaktan işletimde "istasyonun kullanılması" (Ö2) ve Ö4'teki
   "gözetim" / "hazır bulunma" kavramları, operatörün istasyonun fiziksel olarak yanında
   bulunmasını mı, yoksa ağ üzerinden sürekli denetimini mi ifade eder? Mülga Md.24/a'daki
   (Ö10) "bulunması" şartının yürürlükteki karşılığı var mıdır?
3. **Yurt dışından işletim.** Belge sahibinin Türkiye'deki istasyonunu yurt dışındayken
   işletmesi, Türkiye'deki çağrı işaretiyle ve Türkiye'de geçerli teknik ölçütlerle mümkün müdür?
4. **Tanıtım.** Ö7 bakımından uzaktan işletimde çağrı işaretinin bildirilme biçimi (operatörün
   sesi, dijital modlarda yazılım) yeterli midir; "/R" gibi bir ek beklenir mi?
5. **Denetim bağlantısının şifrelenmesi.** Ö5, amatör **mesajların** kriptolanmasını sınırlar.
   Operatör ile istasyon arasındaki internet bağlantısının (telsiz yayını olmayan kısım)
   şifrelenmesi (HTTPS, VPN) bu sınırlamanın dışında mıdır?
6. **Arıza güvenliği.** Bağlantı koptuğunda vericinin açık kalmasını önleyen önlemler
   (vericinin zaman aşımı sayacı, bağlantı kesilince PTT'nin bırakılması) için bir beklenti var mıdır?

## 4. Talep

Mevzuat değişikliği talep edilmemektedir. Talep, yukarıdaki altı noktada **yazılı görüş**
verilmesi ve görüşün amatör camiasına duyurulmasıdır.

## 5. Kuruma örnek yazı

> **BTK ve Kıyı Emniyeti Genel Müdürlüğü (KEGM)**
>
> **Konu:** Amatör telsiz istasyonunun internet üzerinden uzaktan işletilmesi hakkında görüş talebi
>
> **İlgili gri alan:** GA-REMOTE
>
> Sayın Yetkili,
>
> Frekans Tahsisinden Muaf Telsiz Cihaz ve Sistemleri Teknik Ölçütleri'nin (BTK Kurul Kararı
> 23.09.2022, 2022/İK-SYD/245) 22 nci maddesinin on ikinci fıkrası, amatör telsizcilerin
> "internet-telsiz arayüzü kullanan diğer amatör telsizcilik faaliyetlerinde" bulunabileceğini
> hükme bağlamaktadır. Uygulamada amatör telsizciler, kendi adlarına kurulu istasyonlarını
> internet üzerinden, istasyonun bulunduğu yerden farklı bir yerden işletmektedir.
>
> Öte yandan aynı maddenin onuncu ve on birinci fıkraları bazı durumlarda sorumlu operatörün
> "gözetimi"ni ve "hazır bulunması"nı şart koşmakta; 18/7/2009 tarihinde yürürlükten kaldırılan
> Amatör Telsizcilik Yönetmeliği'nin 24 üncü maddesi ise istasyonun "ancak sorumlu bir
> operatörün bulunması halinde" çalıştırılabileceğini öngörmekteydi. Yürürlükteki mevzuatta
> uzaktan işletimin kapsamı ve koşulları açıkça düzenlenmemiştir. Amatör Telsizcilik Sınav ve
> Belgelendirme Yönetmeliği'nin 23 üncü maddesindeki çağrı işaretinin üçüncü şahıslara
> kullandırılmaması, istasyonun kendini tanıtması ve belge sınıfı sınırları hükümleri ise
> uzaktan işletimde de uygulanmaktadır.
>
> Bu çerçevede Kurumunuzdan aşağıdaki hususlarda yazılı görüş talep etmekteyiz:
>
> 1. Belge sahibinin kendi istasyonunu internet üzerinden işletmesinin, Teknik Ölçütler
>    Md.22/12 kapsamında değerlendirilip değerlendirilmediği;
> 2. Uzaktan işletimde operatörün istasyonun fiziksel olarak yanında bulunmasının gerekip
>    gerekmediği;
> 3. Türkiye'de kurulu bir istasyonun, belge sahibince yurt dışından işletilmesinin koşulları;
> 4. Uzaktan işletimde çağrı işaretinin bildirilme biçimi;
> 5. Operatör ile istasyon arasındaki, telsiz yayını niteliği taşımayan internet bağlantısının
>    şifrelenmesinin Teknik Ölçütler Md.22/13 kapsamı dışında olup olmadığı;
> 6. Bağlantı kesilmesine karşı verici tarafında alınması beklenen asgari güvenlik önlemleri
>    (zaman aşımı sayacı vb.).
>
> Gereğinin değerlendirilmesini bilgilerinize saygıyla arz ederiz.
>
> Saygılarımızla,
>
> [Kulüp / Şube adı] — [Dernek / Kulüp adı] adına
> Ad-Soyad: __________________________     Çağrı İşareti: ______________
> Ünvan: ____________________     Tarih: ____________     İmza: ____________

## 6. Tablo B'ye taşınırsa

- Talep matrisine satır: `GA-REMOTE` · Amatör istasyonun internet üzerinden uzaktan
  işletilmesi · BTK + KEGM · FTM 2022 Md.22/1, 9-13; KEGM Yön. Md.23/1-c, f, g, ı · **C**.
- Oylamaya girmediği satırda ve yazının başında belirtilmeli (Tablo B, oylama sonuçlarına göre
  düzenlenmiş bir belge).
- Mevcut Taslak 3 (BTK ve KEGM) ile birleştirilebilir ya da ayrı taslak olarak eklenebilir.
- Tablo B sürümü yükselir (v1.6), CHANGELOG'a işlenir.
