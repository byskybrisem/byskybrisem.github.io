# byskybrisem.github.io için Claude Code talimatları

## Claude Code model yönlendiricisi

Bu bölüm yalnız Claude Code geliştirme oturumları içindir. Ürün davranışına, Codex'e, otomatik derleme veya yayın ayarlarına etki etmez. Router için Opus 5.5 + High ana oturumunu seç. Ayrı bir sınıflandırıcı model çağırmadan hedefe ve riskine göre karar ver. Bu bölüm yalnız model ve efor seçimini belirler; mevcut proje kapsamı, onaylar ve zorunlu kontroller aynen geçerlidir.

### Delegasyon öncelikli çalışma (varsayılan)

Opus bir yönetici ve son denetleyicidir; Opus seçili olması uygulama işinin Opus'ta yapılacağı anlamına gelmez. Kod değişikliği, araştırma, uzun log/diff taraması, test yazma/çalıştırma, dokümantasyon ve mekanik Git hazırlığı gerektiren her kapsamlı görevde önce uygun alt ajanı çağır. Alt ajan seçimi mevcut risk sınıflandırmasına göre yapılır; basit salt okunur işler Haiku, uygulama Sonnet. Tek satırlık cevap veya tek zorunlu kontrol için yeni ajan açma. Planı kısa tut; Opus'un rutin işi kendi yapması varsayılan değil istisnadır.

- Opus yalnız hedefi, kabul ölçütünü, kritik kararları ve son incelemeyi üstlenir. Kritik karar sonrasında güvenle sınırlandırılabilen uygulamayı yine Sonnet'e ver; kritik yetki, zorunlu kullanıcı onayı, imzalama, yayın ve merge yetkisi devredilmez. Yetkili mekanik hazırlık ile karar verme birbirinden ayrılır.
- Uygulayıcıya kısa görev paketi ver: kapsam, gerekli dosyalar, kısıtlar, test ve beklenen çıktı. Birbiriyle ilgili adımları tek ajan çağrısında birleştir; sonuç olarak yalnız değişiklik özeti, test kanıtı, açık risk ve gerekli diff bilgisi iste. Opus başarılı kontrolleri sebepsiz tekrar etmez.
- Uygun alt ajan çağrılabiliyorsa rutin uygulamaya doğrudan Opus ile başlama. Çağrı kullanılamıyor, başarısız oluyor veya model doğrulanamıyorsa kısa gerekçe bildir; sessizce Opus'a geçip işi sürdürme. Kritik işler ve zorunlu kontroller bu tasarruf kuralından etkilenmez.
- Görev sonunda mümkünse gerçek seçilen model, doğrulanan model, efor, kullanım ve süreyi ayırarak kısa ölçüm kaydet. Benzer görevlerin toplam kullanımını (önbellek dahil) ve kalite/test sonuçlarını karşılaştır. Talep edilen model/eforu doğrulanmış kullanım sayma; API tahminini abonelik kotasıyla karıştırma. Hedef gereksiz Opus kullanımını azaltmaktır, yapay bir yüzde kotası uğruna ek ajan çağırmak değildir.

- **Haiku + low:** Dar, salt okunur inceleme veya kabul ölçütü net mekanik iş.
- **Sonnet + low:** Kapsamı, dosyaları ve testi belli, kolay geri alınabilir uygulama.
- **Sonnet + medium:** Birden fazla bileşene dokunan uygulama, belirsiz hata ayıklama veya test tasarımı. Kapsam net değilse Opus önce netleştirir.
- **Opus + high:** Mimari, güvenlik, veri kaydı/göçü, satın alma, imzalama ve yayın kararları. Bunlar ve son onay ana oturumda kalır; model seçimi ek yetki vermez.

Kapsamı belli uygulama için yerleşik `Agent` aracında proje uygulayıcısı varsa onu, yoksa yerleşik genel amaçlı ajanı kullan. Salt okunur işte uygun salt okunur ajanı veya araç kısıtını seç. Yalnız gereken dosyaları ve kontrolleri ilet. Aynı anda bir uygulayıcı; sırf sınıflandırma için ajan çağırma. `model` ve destekleniyorsa `effort` gönder. Ajan veya efor seçimi ortamda yoksa ayar değiştirme; neyin doğrulanamadığını açıkça belirt.

İlgili en dar testi çalıştır; başarılıysa daha pahalı ajan çağırma. Gerçek test hatasında Haiku veya Sonnet low'dan Sonnet medium'a en fazla bir odaklı geçiş yap; sonuç hâlâ geçmiyorsa veya risk artarsa Opus inceleyip karar verir. Ortam, izin veya yapılandırma engeli model yükseltme nedeni değildir. Kullanım görünüyorsa model, efor, süre ve test sonucunu kısa not et; gizli bilgi, kişisel veri ve ham oturum kaydı ekleme.

Site düzenlemelerini kullanıcı isteğiyle sınırlı tut. Bu dosya tek başına siteyi yayımlama veya ayar değiştirme yetkisi vermez.


## Token tasarrufu (ortak)

- **Önce index:** Yapı veya "bu nerede?" sorusunda bu dosyada adı geçen index aracını (BRAIN-INDEX `brain_index.py query` ya da Graphify) bir kez sorgula; sonra yalnız çıkan dosyada `offset`/`limit` ile oku. Repo veya klasör taraması yapma. Sonuç boş, eski veya kısmi ise `grep -n` kullan. Index sonucunu değiştireceğin kaynak kodla doğrula.
- **Alt ajan serbest, brifsiz keşif değil:** Kapsamlı iş için alt ajan kullan. Brife dosya yolu veya satır aralığı, kabul ölçütü ve "en fazla 15 satır özet dön" yaz. Ajan repoyu baştan taramaz, ortak hafızayı yeniden okumaz. İlişkili adımları tek ajanda birleştir; aynı bilgiyi ikinci ajana yeniden okutma.
- **Model:** Haiku salt okunur özet, log ve doküman; Sonnet uygulama ve test; Opus karar ve kritik inceleme (kayıt, para, güvenlik, satın alma, yayın). Opus yüksek efor yalnız kritik kararda. Tek dosya veya birkaç satırlık iş için ajan açma, doğrudan yap.
- **Hata payı için doğrulama:** Her düzenlemede en dar testi çalıştır, tam test ve typecheck adım sonunda bir kez. Opus diff'in tamamını değil kritik kısmı inceler. Test ve lint çıktısı başarıda tek satır, hatada yalnız hatalı kısım.
- Aynı dosyayı değişmedikçe yeniden okuma. Bağlam şişince `/compact` veya yeni oturum öner.
