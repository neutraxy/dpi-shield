# DPI Shield

**DPI Shield**, Türkiye'deki internet servis sağlayıcılarının (ISS) uyguladığı **DPI (Derin Paket İncelemesi)** tabanlı bant genişliği kısıtlamalarını (throttling) engellemek amacıyla geliştirilmiş bir koruma yazılımıdır.

---

## Neden DPI Shield?

Türkiye'de pek çok ISS, Discord, Steam, YouTube gibi platformlara yönelik trafik tanımlayarak kasıtlı olarak bağlantı hızını düşürmektedir. Bu durum:

- Discord'da ses/görüntü kalitesinin bozulması
- Steam indirmelerinin yavaşlaması
- Oyun içi yüksek ping ve paket kaybı
- Genel internet deneyiminin kötüleşmesi

gibi sonuçlara yol açar. DPI Shield, bu kısıtlamaların önüne geçerek stabil ve hızlı bir bağlantı sağlar.

---

## Özellikler

- ISS kaynaklı DPI tabanlı bant daraltmalarını engeller
- Discord, Steam, oyun sunucuları ve daha fazlası için optimize edilmiş koruma
- **Kurulum boyutu yalnızca birkaç MB** — disk alanı kaplamaz
- **VPN, proxy veya tünel kullanmaz** — tamamen yerel, şeffaf bir çözümdür
- Arka planda neredeyse sıfır CPU ve RAM kullanır, sistem kaynaklarını yormaz
- Oyunlarda **ping düşürür, paket kaybını azaltır**, genel performansı artırır
- İnternetinizi yavaşlatmaz; aksine ISS tarafından kısıtlanan bağlantıyı **özgün hızına kavuşturur**
- Kurulumu kolay, tek tıkla aktif
- Türkiye ISS'lerine özel profiller

> DPI Shield bir VPN **değildir**. IP adresinizi değiştirmez, trafiğinizi yabancı sunuculardan geçirmez. Doğrudan ağ paketleri üzerinde çalışarak ISS engelini kaldırır — bu sayede gecikme (ping) artmaz, hız düşmez.

---

## Sistem Gereksinimleri

| Bileşen | Gereksinim |
|---|---|
| İşletim Sistemi | Windows 10 / 11 (64-bit) |
| Mimari | x64 |
| İzin | Yönetici (Administrator) ayrıcalığı |

---

## Kurulum Öncesi Hazırlık

DPI Shield, ağ katmanında çalışan bir uygulama olduğu için Windows güvenlik bileşenleri kurulumu engelleyebilir. Kurulumdan **önce** aşağıdaki adımları tamamlayın.

### 1. Windows SmartScreen Kapatma

**Yol:** `Başlat` → `Ayarlar` → `Gizlilik ve Güvenlik` → `Windows Güvenliği` → `Uygulama ve Tarayıcı Denetimi`

1. **Uygulamalar ve dosyalar için itibar tabanlı koruma** bölümünü açın
2. **SmartScreen'i Denetle** seçeneğini `Kapalı` yapın

> Alternatif yol: `Windows Güvenliği` uygulamasını açın → `Uygulama ve Tarayıcı Denetimi` → `İtibar tabanlı koruma ayarları` → SmartScreen ayarlarını kapatın

---

### 2. Windows Defender Güvenlik Duvarı Kapatma (Geçici)

**Yol:** `Başlat` → `Ayarlar` → `Gizlilik ve Güvenlik` → `Windows Güvenliği` → `Güvenlik Duvarı ve Ağ Koruması`

1. **Etki alanı ağı**, **Özel ağ** ve **Genel ağ** seçeneklerinin her birine girerek
2. `Windows Defender Güvenlik Duvarı` anahtarını **Kapalı** konuma getirin

> Kurulum tamamlandıktan sonra güvenlik duvarını tekrar açabilirsiniz. DPI Shield kurulduktan sonra kendi kurallarını otomatik olarak tanımlar.

---

### 3. Virüs & Tehdit Koruması (Opsiyonel)

Kurulum sırasında Windows Defender dosyayı tehdit olarak işaretlerse:

**Yol:** `Windows Güvenliği` → `Virüs ve Tehdit Koruması` → `Ayarları Yönet`

- **Gerçek zamanlı koruma** → Geçici olarak `Kapalı` yapın
- Kurulum bittikten sonra tekrar açın

---

## Kurulum

1. `DPI Shield_1.0.0_x64-setup.exe` dosyasını indirin
2. Kurulum sihirbazını **Yönetici olarak çalıştır** seçeneğiyle başlatın
3. Ekrandaki adımları takip ederek kurulumu tamamlayın
4. Lisans aktivasyonu için aşağıdaki Discord sunucusuna katılın

---

## Lisans

DPI Shield **lisans gerektiren** bir üründür. Ücretsiz deneme veya lisans satın almak için:

**Discord Sunucusu:** [discord.gg/FBvqc2Nxue](https://discord.gg/FBvqc2Nxue)

Lisanssız kullanım desteklenmemektedir.

---

## Destek

Sorun yaşıyor musunuz? Discord sunucumuzdan destek alabilirsiniz:

[discord.gg/FBvqc2Nxue](https://discord.gg/FBvqc2Nxue)

---

## Yasal Uyarı

DPI Shield, yalnızca kişisel kullanım amaçlı geliştirilmiştir. Yazılım, kötü amaçlı kullanım için tasarlanmamıştır. Kullanıcılar, yerel yasalara uygun hareket etmekten sorumludur.

---

*v1.0.0 — 2026*
