# VirtualBox Bridged Ağ (Köprü Adaptörü) ve DHCP Sorunu Çözümü

Bu yazıda, sanal makinelerde (özellikle Kali Linux gibi) sıkça karşılaşılan **Bridged (Köprü) Ağ Adaptörü** sorununu, farklı ağlardaki davranış farklılıklarını ve bu sorunu çözmek için kullanılan ağ (network) komutlarının arka planındaki mantığı inceleyeceğiz.

---

## Karşılaşılan Sorun

Kali Linux sanal makinemizi (VirtualBox/VMware) **Bridged Adapter** moduna alarak yerel ağa (örneğin `192.168.0.X` bloğuna) dahil etmek istedik. Ancak Wi-Fi üzerinden bağlandığımızda, sanal makine modemden IP adresi (DHCP) alamadı. Kabloyu (Ethernet) taktığımızda ise sorun anında çözüldü.

Peki bu davranış farklılığının arkasındaki sebep neydi?

---

## İki Farklı Konum, İki Farklı Ağ Davranışı

Aynı sanal makine ayarlarına sahip olsak da, iki farklı ağda (router/modem) farklı sonuçlar aldık. İşte nedeni:

*   **Önceki Konum (192.168.1.X Ağı):** Oradaki modem/router, tek bir Wi-Fi bağlantısı (`wlan0`) üzerinden hem ana bilgisayarın gerçek MAC adresine hem de içindeki sanal makinenin (Kali) sanal MAC adresine ayrı ayrı DHCP IP adresi vermeye izin veriyordu. Bu yüzden kablosuz üzerinden köprü (Bridged) modu sorunsuz çalışıyordu.
*   **Şu Anki Konum (192.168.0.X Ağı):** Buradaki modem/router (veya 802.11 kablosuz erişim noktası kuralı), güvenlik ve paket yönetimi gereği **tek bir kablosuz istemciden gelen ikinci bir MAC adresini engelliyor**. Kali modemden IP istemek için paket gönderiyor (`TX packets` artıyor) ama modem bu isteği çöpe atıp cevap dönmüyor (`RX packets 0` kalıyor).
*   **Ethernet (Kablolu) Farkı:** Kabloyu taktığında Wi-Fi'nin bu "tek MAC adresi" kısıtlaması devre dışı kalır. Kablolu port doğrudan bir switch gibi davrandığı için modem Kali'nin sanal MAC adresini tanır ve anında `192.168.0.X` bloğundan IP verir.

---

##  2. Çözüm: IP Gelmediğinde Kullanılan Komutlar ve Mantığı

Kabloyu taktığımızda bile bazen eski ağdan kalan IP kalıntıları veya takılan DHCP süreçleri yüzünden IP alınamayabilir. Bu durumda uyguladığımız iki temel komut ve arka planındaki mantık şudur:

### A. Arayüzü Temizleme
```bash
sudo ip addr flush dev eth0
```

### (Not: Arayüz isminiz eth0, eth1 veya enp4s0 gibi farklılık gösterebilir. ip a komutu ile kontrol edebilirsiniz.)

Mantığı: Bir ağ kartının üzerinde eski konumdan kalan bir IP (örneğin 192.168.1.X), askıda kalmış yarım bir DHCP kaydı veya elle verdiğimiz geçici bir statik IP varsa, NetworkManager yeni ağa uyum sağlamakta zorlanır veya çakışma yaşar. flush komutu eth0 üzerindeki tüm eski IPv4/IPv6 adreslerini ve yönlendirme kalıntılarını sıfırlar, kartı tertemiz hale getirir.

### B. Yeni DHCP İsteği Tetikleme
```bash
sudo nmcli connection up "Wired connection 1"
```

Mantığı: Temizlenen ağ kartını yeniden ayağa kaldırır ve bağlı olduğu yeni ağdaki modeme (DHCP sunucusuna) sıfırdan "Bana bu ağa uygun yeni bir IP, alt ağ maskesi, ağ geçidi (gateway) ve DNS ver" (DHCP Discover/Request) paketi gönderir. Modem de 192.168.0.106 gibi güncel IP'yi atar.

### 3. İpucu: Zorunlu DHCP Yenileme (dhclient)
Bazen fiziksel arayüz değiştiğinde veya DHCP kiralama süreci takıldığında, NetworkManager yeterli olmayabilir. Böyle durumlarda doğrudan DHCP istemcisini (dhclient) kullanarak modeme yeni IP kiralama isteği attırabilirsiniz:

```bash
sudo dhclient -r eth0 && sudo dhclient eth0
```
dhclient -r eth0: Mevcut (eski) IP adresini bırakır (release).
dhclient eth0: Yeni bir IP adresi talep eder (renew).

### NOTLAR 

1 - Bridged Mod Her Zaman Wi-Fi'de Çalışmaz: Kablosuz ağlarda (özellikle kurumsal veya güvenliği sıkı ev modemlerinde) MAC filtreleme veya AP izolasyonu olabilir. Sanal makinenin IP almaması, bir yapılandırma hatası değil, ağ politikası olabilir.

2 - Sorunları Katman Katman Çözün: IP alınamadığında önce ip a ile MAC adresinin ve arayüzün ayakta olup olmadığına bakın. Paket gidip gelmiyorsa (TX/RX farkı) sorun IP/DHCP değil, Layer 2 (MAC) seviyesindedir.

3 - Arayüzü Temizlemek Hayat Kurtarır: Ağlar arası geçişlerde (roaming) veya farklı Wi-Fi/Ethernet ağlarına geçişlerde ip addr flush komutu, arka planda kalan "hayalet" ayarları temizleyerek sorunları saniyeler içinde çözer.




