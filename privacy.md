# ChromaFlow — Privacy Policy / Gizlilik Politikası

**Effective date / Yürürlük tarihi:** `[INSERT LAUNCH DATE — e.g. 2026-06-15]`
**Last updated / Son güncelleme:** `[INSERT DATE]`
**Version / Sürüm:** 1.0
**Source agent:** Legal Compliance Checker (D-15, Pillar 1)
**Cross-references:**
- `project-docs/compliance-brief.md` (regulatory research)
- `project-docs/terms-of-use-template.md` (companion legal doc)
- `project-docs/app-store-privacy-nutrition-label.md` (App Store Connect submission spec)
- `project-docs/manual-user-tasks-pillar1-commerce.md` (hosting + deployment playbook)

> **Hosting note:** This document is a deployment-ready bilingual privacy policy. Host it as a single public web page (GitHub Pages, Notion, or iubenda) so that App Store Connect, Google Play Console, and the in-app Settings → Privacy Policy link can all reference one canonical URL. Keep both languages in the same page (anchor links `#en` and `#tr`) so reviewers can verify both translations.

---

## English Version <a id="en"></a>

# ChromaFlow Privacy Policy

**Effective date:** `[INSERT LAUNCH DATE]`
**Last updated:** `[INSERT DATE]`

## 1. Who We Are

ChromaFlow is an independent puzzle game developed by a solo developer studio based in Istanbul, Türkiye ("we," "us," "our," or "the app"). For all privacy-related questions you may contact us at **privacy@chromaflow.app**.

We respect your privacy and have designed ChromaFlow to collect the minimum data necessary to operate the game. ChromaFlow does **not** require an account, **does not** run its own backend server, and **never** collects your name, email address, phone number, photos, contacts, biometric data, health data, or precise location.

## 2. Data We Collect

**(a) On-device data (never transmitted to us).** ChromaFlow stores the following information locally on your device using Apple's `UserDefaults` storage:
- Game progress (puzzles completed, current pack, best times)
- Settings (haptics on/off, sound, color-blind mode, language)
- In-App Purchase entitlement cache (whether Remove-Ads has been purchased)
- Save-version migration metadata

This data lives only on your device and is removed when you delete the app.

**(b) Advertising Identifier (IDFA) — only with your permission.** After you complete puzzle 11, iOS will display Apple's App Tracking Transparency (ATT) prompt. If — and only if — you tap **Allow**, our advertising partner Google AdMob may use your IDFA to deliver personalized ads, cap frequency, and detect fraud. If you tap **Ask App Not to Track**, AdMob serves non-personalized contextual ads instead.

**(c) AdMob third-party data.** When ads are shown (Flux and Surge packs only — puzzles 61–120), Google AdMob processes the following on its own servers: IP address, coarse (city-level) location, device model, iOS version, and ad-interaction events. Domains involved: `googlesyndication.com`, `doubleclick.net`, `googleadservices.com`, `google-analytics.com`. See Google's Privacy & Terms: https://policies.google.com/privacy.

**(d) StoreKit transaction data.** When you purchase Remove-Ads ($4.99, one-time), Apple's StoreKit handles the entire payment flow. We receive **only** an entitlement signal (purchased / not purchased / refunded). We never see your card, Apple ID, or billing address.

## 3. How We Use Data

| Data | Purpose |
|---|---|
| On-device game progress | To save your place in the game across sessions |
| On-device settings | To remember your preferences |
| IAP entitlement cache | To unlock the ad-free experience |
| IDFA (with ATT consent) | To deliver personalized ads via AdMob |
| AdMob third-party data | To show, measure, and cap ads |
| StoreKit signal | To grant the Remove-Ads entitlement |

We do not perform profiling, automated decision-making, or build advertising profiles ourselves.

## 4. Third Parties

- **Google AdMob** — advertising. Privacy policy: https://policies.google.com/privacy
- **Apple StoreKit / App Store** — In-App Purchases. Privacy: https://www.apple.com/legal/privacy/

We do not use any third-party analytics SDK (no Firebase Analytics, no Adjust, no AppsFlyer).

## 5. Children's Privacy (COPPA)

ChromaFlow is rated 4+ for general audiences but is **not directed at children under the age of 13**. We do not knowingly collect personal data from children under 13. If you believe a child has provided personal information, please contact us at privacy@chromaflow.app and we will delete it.

## 6. Your Rights

**Withdraw ATT consent at any time:** iOS Settings → Privacy & Security → Tracking → ChromaFlow → toggle off.

**Delete all local data:** open ChromaFlow → Settings → Reset Progress, or delete the app entirely.

**GDPR rights (EU / UK / EEA users)** — under Articles 15–22 you have the right to: (a) access, (b) rectification, (c) erasure, (d) restriction of processing, (e) data portability, (f) objection, and (g) not be subject to automated decision-making. As we hold no personal data on our servers, most rights are exercised by deleting the app or revoking ATT consent. To submit a formal request, email privacy@chromaflow.app and we will respond within 30 days.

**CCPA rights (California users)** — right to know, delete, and opt out of the sale of personal information. We do not sell personal information.

**KVKK rights (Türkiye users)** — Madde 11 hakları aşağıda Türkçe sürümde listelenmiştir.

## 7. Data Retention

On-device data is retained until you delete the app or use Reset Progress. AdMob retains data according to Google's retention policies. StoreKit transaction records are retained by Apple per Apple's policies.

## 8. International Data Transfers

Google AdMob may transfer data outside of the EU or Türkiye (including to the United States). Google relies on Standard Contractual Clauses (SCCs) approved by the European Commission for EU transfers. By using ChromaFlow with ATT enabled, you acknowledge this transfer.

## 9. Security

ChromaFlow runs entirely inside Apple's iOS sandbox. We do not maintain a custom server, so we cannot suffer a server-side breach of your data. StoreKit and AdMob handle their own data through their providers' encrypted infrastructure.

## 10. Changes to This Policy

If we make material changes, we will update the **Last updated** date above, post an in-app notice, and where required give at least 30 days advance notice before the changes take effect.

## 11. Contact

Questions, requests, or complaints: **privacy@chromaflow.app**

You also have the right to lodge a complaint with your local data protection authority (e.g. KVKK in Türkiye, ICO in the UK, your national DPA in the EU).

---

## Türkçe Sürüm <a id="tr"></a>

# ChromaFlow Gizlilik Politikası

**Yürürlük tarihi:** `[YAYIN TARİHİNİ EKLEYİN]`
**Son güncelleme:** `[TARİHİ EKLEYİN]`

## 1. Biz Kimiz

ChromaFlow, İstanbul merkezli tek geliştiriciden oluşan bağımsız bir stüdyo tarafından geliştirilen bir bulmaca oyunudur ("biz", "uygulama"). Gizlilikle ilgili tüm soru ve talepleriniz için **privacy@chromaflow.app** adresinden bize ulaşabilirsiniz.

Gizliliğinize saygı duyuyoruz ve ChromaFlow'u oyunu çalıştırmak için gereken minimum veriyi toplayacak şekilde tasarladık. ChromaFlow **hesap açmanızı gerektirmez**, **kendi sunucusunu çalıştırmaz** ve **hiçbir zaman** adınızı, e-posta adresinizi, telefon numaranızı, fotoğraflarınızı, kişilerinizi, biyometrik verinizi, sağlık verinizi veya hassas konum bilginizi toplamaz.

## 2. Topladığımız Veriler

**(a) Cihaz üzerinde tutulan veriler (bize iletilmez).** ChromaFlow, aşağıdaki bilgileri Apple'ın `UserDefaults` depolama mekanizması ile yalnızca cihazınızda saklar:
- Oyun ilerlemesi (tamamlanan bulmacalar, mevcut paket, en iyi süreler)
- Ayarlar (titreşim, ses, renk körü modu, dil)
- Uygulama içi satın alma yetkisi önbelleği (Reklamları Kaldır satın alındı mı)
- Kayıt sürümü taşıma meta verisi

Bu veriler yalnızca cihazınızda yer alır ve uygulamayı sildiğinizde silinir.

**(b) Reklam Tanımlayıcısı (IDFA) — yalnızca izninizle.** Bulmaca 11'i tamamladıktan sonra iOS, Apple'ın Uygulama İzleme Şeffaflığı (ATT) iznini gösterir. Yalnızca **İzin Ver** seçeneğine dokunduğunuzda reklam ortağımız Google AdMob, kişiselleştirilmiş reklam sunmak, sıklık sınırlaması uygulamak ve dolandırıcılık tespiti için IDFA'nızı kullanabilir. **Uygulamadan İzleme İzni İstememesini İste** seçeneğine dokunursanız, AdMob bunun yerine kişiselleştirilmemiş bağlamsal reklamlar sunar.

**(c) AdMob üçüncü taraf verileri.** Reklamlar gösterildiğinde (yalnızca Flux ve Surge paketleri — bulmaca 61–120) Google AdMob, kendi sunucularında şu verileri işler: IP adresi, kaba (şehir düzeyinde) konum, cihaz modeli, iOS sürümü ve reklam etkileşim olayları. İlgili alan adları: `googlesyndication.com`, `doubleclick.net`, `googleadservices.com`, `google-analytics.com`. Google'ın Gizlilik ve Şartlar sayfası: https://policies.google.com/privacy.

**(d) StoreKit işlem verisi.** Reklamları Kaldır ($4.99, tek seferlik) satın aldığınızda tüm ödeme akışını Apple StoreKit yürütür. Biz **yalnızca** bir yetki sinyali alırız (satın alındı / alınmadı / iade edildi). Kart bilginizi, Apple ID'nizi veya fatura adresinizi asla görmeyiz.

## 3. Verileri Nasıl Kullanırız

| Veri | Amaç |
|---|---|
| Cihaz üzerinde oyun ilerlemesi | Kaldığınız yerden devam etmenizi sağlamak |
| Cihaz üzerinde ayarlar | Tercihlerinizi hatırlamak |
| IAP yetki önbelleği | Reklamsız deneyimi açmak |
| IDFA (ATT izniyle) | AdMob üzerinden kişiselleştirilmiş reklam sunmak |
| AdMob üçüncü taraf verileri | Reklamları göstermek, ölçmek ve sıklığı sınırlamak |
| StoreKit sinyali | Reklamları Kaldır yetkisi tanımak |

Profil oluşturma, otomatik karar verme veya kendi reklam profillerimizi oluşturma faaliyeti yürütmüyoruz.

## 4. Üçüncü Taraflar

- **Google AdMob** — reklam. Gizlilik politikası: https://policies.google.com/privacy
- **Apple StoreKit / App Store** — Uygulama İçi Satın Alma. Gizlilik: https://www.apple.com/legal/privacy/

Üçüncü taraf analiz SDK'sı kullanmıyoruz (Firebase Analytics, Adjust veya AppsFlyer yok).

## 5. Çocukların Gizliliği (COPPA)

ChromaFlow genel kitle için 4+ olarak derecelendirilmiştir, ancak **13 yaşın altındaki çocuklara yönelik değildir**. 13 yaşın altındaki çocuklardan bilerek kişisel veri toplamayız. Bir çocuğun kişisel bilgi sağladığını düşünüyorsanız privacy@chromaflow.app adresine yazın, bilgileri silelim.

## 6. Haklarınız

**ATT iznini istediğiniz zaman geri çekme:** iOS Ayarlar → Gizlilik ve Güvenlik → İzleme → ChromaFlow → kapatın.

**Tüm yerel veriyi silme:** ChromaFlow → Ayarlar → İlerlemeyi Sıfırla, ya da uygulamayı tamamen silin.

**GDPR hakları (AB / Birleşik Krallık / AEA kullanıcıları)** — 15–22. Maddeler kapsamında: (a) erişim, (b) düzeltme, (c) silme, (d) işlemeyi kısıtlama, (e) taşınabilirlik, (f) itiraz ve (g) otomatik karara tabi tutulmama haklarına sahipsiniz. Sunucularımızda kişisel veri tutmadığımız için çoğu hak uygulamayı silerek veya ATT iznini iptal ederek kullanılır. Resmi talep için privacy@chromaflow.app adresine yazın; 30 gün içinde yanıt veririz.

**KVKK hakları (Türkiye kullanıcıları) — Madde 11 uyarınca:**
1. Kişisel verilerinizin işlenip işlenmediğini öğrenme,
2. İşlenmişse buna ilişkin bilgi talep etme,
3. İşlenme amacını ve amaca uygun kullanılıp kullanılmadığını öğrenme,
4. Yurt içi / yurt dışı aktarıldığı üçüncü kişileri öğrenme,
5. Eksik veya yanlış işlenmişse düzeltilmesini isteme,
6. KVKK 7. madde şartları çerçevesinde silinmesini veya yok edilmesini isteme,
7. Düzeltme / silme işlemlerinin aktarıldığı üçüncü kişilere bildirilmesini isteme,
8. Otomatik sistemler aracılığıyla aleyhinize sonuç doğmasına itiraz etme,
9. Kanuna aykırı işleme nedeniyle zarara uğramanız hâlinde tazminat talep etme.

Talepler için: privacy@chromaflow.app. KVKK Kuruluna şikâyet hakkınız da saklıdır (kvkk.gov.tr).

## 7. Veri Saklama Süresi

Cihaz üzerindeki veriler, uygulamayı silene veya İlerlemeyi Sıfırla'yı kullanana kadar saklanır. AdMob, verileri Google'ın saklama politikalarına göre tutar. StoreKit işlem kayıtları Apple'ın politikaları kapsamında Apple tarafından saklanır.

## 8. Yurt Dışına Veri Aktarımı

Google AdMob, verileri AB veya Türkiye dışına (ABD dahil) aktarabilir. Google, AB aktarımları için Avrupa Komisyonu onaylı Standart Sözleşme Hükümlerine (SCC) dayanır. ChromaFlow'u ATT izniyle kullanarak bu aktarımı kabul etmiş olursunuz.

## 9. Güvenlik

ChromaFlow tamamen Apple'ın iOS kum havuzu (sandbox) içinde çalışır. Kendi sunucumuzu işletmediğimiz için sunucu tarafında veri ihlali yaşanması mümkün değildir. StoreKit ve AdMob, kendi verilerini sağlayıcılarının şifreli altyapısı üzerinden işler.

## 10. Politikadaki Değişiklikler

Önemli değişiklikler yaptığımızda yukarıdaki **Son güncelleme** tarihini güncelleyecek, uygulama içi bildirim yayınlayacak ve gerekli yerlerde değişiklikler yürürlüğe girmeden en az 30 gün önceden duyuracağız.

## 11. İletişim

Soru, talep veya şikâyetleriniz için: **privacy@chromaflow.app**

Yerel veri koruma otoritenize şikâyet hakkınız saklıdır (Türkiye için Kişisel Verileri Koruma Kurumu — kvkk.gov.tr).

---

**End of document / Belge sonu**
