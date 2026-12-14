# Katkıda Bulunma Rehberi (CONTRIBUTING)

**Külliyât-ı Umran**, tarihçilerin, ilahiyatçıların, sosyologların, filozofların ve hakikat arayışındaki tüm araştırmacıların ortak ilim halkasıdır. Bu rehber, depoya eklenecek her metnin projenin epistemolojik tutarlılığını, ilmi ciddiyetini ve üslup birliğini korumasını sağlamak amacıyla hazırlanmıştır.

---

## 1. Epistemolojik ve Metodolojik İlkeler

Depoya eklenecek her bölüm veya düzeltme, [Tashih ve İktibas Rehberi](00-usul-ve-metodoloji/02-tashih-ve-iktibas-rehberi.md) belgesinde ayrıntılandırılan dört aşamalı süzgeçten geçirilmelidir:

1. **Tevhid ve Akide Kontrolü (Tenzih):** Şirk, mitolojik hurafe, ırkçı üstünlük iddiaları ve vahye aykırı unsurlar hakikat olarak sunulamaz; yalnızca tarihsel bir olgu olarak betimlenir ve eleştirel süzgeçten geçirilir.
2. **Akıl ve Tabiat Kanunları Testi (İbn Haldun İlkesi):** Rivayetler ve kronolojiler sosyolojik imkân, coğrafi gerçeklik ve beşerî tabiatla mukayese edilir.
3. **İslam Kaynaklarıyla Mukayese (Tashih):** Kur'an-ı Kerim, Sahih Sünnet ve güvenilir klasik İslam tarihçilerinin verileriyle çelişmeyen bir çerçeve gözetilir.
4. **Hikmet Entegrasyonu (İktibas ve Terkip):** İslam dışı kültürlerden alınan faydalı, rasyonel ve adalet odaklı bilgiler açıkça gerekçelendirilerek metne dahil edilir.

---

## 2. Bölüm Şablonu ve Yazım Standartları

Her bölüm dosyası aşağıdaki iskelete uygun olarak kaleme alınmalıdır:

```markdown
# Bölüm Başlığı

> *Bölümün ruhunu yansıtan ayet, hadis veya klasik müellif alıntısı.*
> — **Kaynak**

## 1. Giriş ve Tarihsel Çerçeve
...

## 2. Ana Konular ve Umran Analizi
...

## Tashih ve İktibas Notu
- **Ayıklanan / Tenkit Edilen Unsurlar:** ...
- **İktibas Edilen Hikmet ve Veriler:** ...
- **Metodolojik Gerekçe:** ...

## Kaynakça
1. ...

---
[← Önceki Bölüm](...) | [Ana Sayfa](../README.md) | [Sonraki Bölüm →](...)
```

### Üslup Kuralları
- **Dil:** Akıcı, duru ve akademik Türkçe; kavramların klasik karşılıkları ilk geçtiği yerde parantez içinde verilir (ör. *umran*, *asabiyet*, *sünnetullah*).
- **Polemikten Uzak, Hakikat Odaklı:** Diğer medeniyetler küçümsenmez veya karikatürize edilmez; Bîrûnî'nin *Tahkîku mâ li'l-Hind* eserindeki ilmî nesnellik ve hakkaniyet esas alınır.
- **Atıf Disiplini:** Ayetlerde sure adı ve ayet numarası, hadislerde kaynak kitap ve bâb/numara, klasik ve modern eserlerde müellif, eser adı ve varsa cilt/bölüm bilgisi eksiksiz belirtilir.

---

## 3. Git ve Pull Request Süreci

1. **Depoyu Fork Edin ve Klonlayın:**
   ```bash
   git clone https://github.com/<kullanici-adiniz>/kulliyat-i-umran.git
   cd kulliyat-i-umran
   ```

2. **Anlamlı Bir Dal (Branch) Oluşturun:**
   - Yeni bölüm veya genişletme: `bolum/02-kadim-cin-hikmeti`
   - Tashih / kaynak güncellemesi: `tashih/04-endulus-kaynakca`
   - Yazım / biçim düzeltmesi: `duzeltme/kavramlar-sozlugu`

3. **Değişikliklerinizi İşleyin (Commit):**
   Açık ve özetleyici commit mesajları kullanın:
   ```bash
   git commit -m "bolum(02): Kadim Çin liyakat sistemi ve tashih notu eklendi"
   ```

4. **Pull Request Açın:**
   PR açıklamasında şu bilgileri paylaşın:
   - Yapılan değişikliğin özeti
   - Kullanılan birincil ve ikincil kaynaklar
   - Dış kültürlerden aktarım yapıldıysa uygulanan tashih gerekçesi

---

## 4. Lisans Onayı

Depoya gönderilen tüm katkılar, projenin [CC BY-SA 4.0](LICENSE) lisansı altında yayınlanmayı kabul etmiş sayılır.
