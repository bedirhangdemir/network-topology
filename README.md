# Kurumsal Ağ Topolojisi ve Altyapı Tasarımı

Bu proje, tek katlı bir ofis planı (58 m²) üzerine tasarlanmış, güvenlik ve performans odaklı bir ağ altyapısı projesidir. Kapsama alanı hesaplamaları yapılarak kablolama rotaları ve sistem odası (kabinet) yerleşimleri 2D topoloji şemasına aktarılmıştır.

![Ağ Topolojisi](Ag_Topolojisi.jpg)

## 🏢 Fiziksel Ağ Mimarisi
* **Kabinet Konumu:** Ağ trafiğinin merkez noktası olan yönlendirici ve anahtarlar (Switch) merkez holde bulunan kabinette konumlandırılmıştır.
* **Kablolama Dağılımı:** SW-Port 4 ile SW-Port 11 aralığındaki bağlantılar kullanılarak 4 farklı ofis odasındaki masaüstü bilgisayarlara (PC1, PC2) RJ45 hatları çekilmiştir[cite: 1].
* **Kablosuz Ağ (WLAN):** Ofis genelinde kablosuz erişim sağlamak amacıyla merkez hol tavanına AP-01 (Access Point) cihazı entegre edilmiştir[cite: 1].

## 🛡️ Güvenlik ve Sistem Konfigürasyonları
* **Firewall / IDS / IPS:** Ağ sınır güvenliği pfSense/OPNsense yazılımsal güvenlik duvarı ile sağlanmış, derin paket incelemesi için çok çekirdekli CPU tercih edilmiştir[cite: 1].
* **Erişim Kontrol Listesi (ACL):** İç ağdan (LAN) sadece standart web trafiğine izin verilmiş, dış ağdan (WAN) gelen başlatılmamış bağlantı istekleri tamamen engellenmiştir[cite: 1].
* **Ağ İzolasyonu:** Kablosuz ağ (WLAN) misafir ve ofis cihazları arasında izole edilmiş, WLAN cihazlarının ofis PC'lerine doğrudan erişimi kısıtlanmıştır[cite: 1].
* **Kimlik Doğrulama:** Ağa bağlanacak cihazlar için FreeRADIUS kullanılarak MAC ve Kullanıcı Adı doğrulaması zorunlu kılınmıştır[cite: 1].
* **Veri Depolama:** Dosya paylaşımı ve veri yedekleme işlemleri için ECC bellek modülleriyle desteklenen TrueNAS/Samba sunucusu kullanılmıştır[cite: 1].
