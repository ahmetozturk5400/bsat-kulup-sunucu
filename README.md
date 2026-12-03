# Bilişim Kulübü Sunucusu

**Ad Soyad:** Ahmet Eren Öztürk
**Port:** 8017

## Adımlar
1. **Makineyi tanıyın:** Sistem kaynaklarını (RAM, disk, CPU) ve IP adreslerini öğrendim.
2. **Kulüp klasörü:** /srv/kulup dizinini oluşturup, kulup grubunu tanımlayıp gerekli izinleri (chmod/chown) verdim.
3. **Web sunucusu:** Nginx kurup portu 8017 ve kök dizini /srv/kulup olarak ayarladım.
4. **Duyuru betiği:** Duyuruları HTML'e çeviren bir Bash betiği yazdım ve cron ile her 5 dakikada bir otomatik çalışmasını sağladım.
5. **Ağdan kontrol:** ss komutuyla 8017 portunu dinlediğini doğrulayıp curl ile test ettim.
6. **Günlüklere bakın:** Nginx'in systemd (journalctl) ve erişim (access.log) günlüklerini inceledim.
7. **Yedek alın:** Sayfa klasörünü tar komutuyla tarih damgalı bir şekilde arşivledim.

*Yapay Zekâ Kullanımı:* Hata ayıklama, komut sözdizimini doğrulama ve Adım 4'teki betiğin eksik bölümlerini tamamlamak için Gemini'dan yardım aldım.
