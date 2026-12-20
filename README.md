# İklim Değişikliği Etkileşimli Öğrenme & Quiz Platformu (Python Final Projesi)
Bu proje, iklim değişikliği farkındalığını artırmak için Discord botu (discord.py) ile Flask tabanlı web quiz sitesini tek bir öğrenme akışında birleştirir. Kullanıcı önce botla sohbet edip kademeli ısınma sorularını geçer, ardından kişiye özel bağlantıyla web sitesindeki quize yönlendirilir.

## Proje Özeti
* Discord Botu (bot.py): İklimle ilgili soruları yanıtlar, öğrenme kontrolü yapar ve arka arkaya 5 hatasız doğru serisinde kullanıcıya web quiz bağlantısı üretir.
* Web Quiz Sitesi (Flask): Quiz öncesi zorluk seçimi sunar, sonuç ekranında tebrik mesajı ile yanlış soruların açıklamalarını gösterir ve isteğe bağlı olarak sonucu Discord Webhook üzerinden kanala geri bildirir.
* Opsiyonel Genişletmeler: Google Teachable Machine tabanlı görsel doğrulama/bonus görev ve ortak veritabanı (SQLite/JSON) üzerinden kullanıcı-rozet eşleştirmesi.

## Kullanıcı Akışı
1. Soru-Cevap & Isınma (Discord): Kullanıcı botla iklim konularını konuşur ve ısınma sorularını çözer.
   * Kolay seviye: Bot bir fotoğraf gönderir ve fotoğrafa dair soru sorar.
   * Zor seviye: Bot fotoğraf vermeden yalnızca metin tabanlı soru sorar.
2. 5'te 5 Kapısı: Arka arkaya 5 doğru yapıldığında seri tamamlanır ve bot tek kullanımlık/imzalı http://.../quiz/<token> bağlantısını paylaşır. Hata yapılırsa seri sıfırlanır.
3. Zorluk Seçimi (Flask Web Sitesi): Bağlantı açıldığında kullanıcı Kolay, Orta veya Zor seviyeyi seçer.
4. Zor Seviye İpucu Mekaniği: İpucu hakkı yalnızca Zor seviyede aktiftir. Zor quiz içinde arka arkaya 5 doğruda +1 isteğe bağlı ipucu hakkı kazanılır; Kolay ve Orta seviyelerde ipucu bulunmaz.
5. Sonuç, Hata Analizi & Rozetler: Quiz sonunda tebrik mesajı, hatalı soruların doğru yanıtları ve açıklamaları gösterilir. Zor seviyeyi hiç ipucu kullanmadan (hints_used == 0) bitirenler için İklim Ustası (Saf Seri) özel tebrik ve rozeti verilir.

## Kurulum ve Çalıştırma (Planlanan Yapı)
  Not: Kodlama aşamasına henüz geçilmedi; aşağıdaki adımlar nihai mimariye göre referans olarak hazırlanmıştır.
1. Bağımlılıkları kurun (flask, discord.py, requests / python-dotenv).
2. Ortam değişkenlerini ayarlayın (DISCORD_TOKEN, FLASK_SECRET_KEY, isteğe bağlı DISCORD_WEBHOOK_URL).
3. app.py (Flask quiz sunucusu) ve bot.py (Discord botu) süreçlerini başlatın.

## Jüri Sunumunda Öne Çıkan Noktalar
* Kademeli doğrulama: Rastgele link paylaşımı yerine 5/5 ısınma şartıyla ön öğrenme kontrolü.
* Dengeli ödüllendirme: Yalnızca Zor seviyede açılan opsiyonel ipucu ve ipucusuz tamamlamaya ayrılan özel rozet.
* Çift yönlü döngü: Discord'dan web'e geçiş ve Webhook ile sonucu topluluğa geri taşıma.





