# Software Releases

Windows uygulamalarının resmî kurulum ve güncelleme dağıtım deposu.

Bu depo, [Software Studio](https://github.com/mburakharput/Software-Studio) kataloğunda tanıtılan projelerin yayımlanmış sürümlerini barındırır. Uygulamaların kaynak kodları kendi proje depolarında tutulur.

## 📦 Yayınlanan uygulamalar

Aşağıdaki liste, bu depoda şu anda bulunan yayımlanmış sürümleri gösterir. Yeni sürümler yayımlandıkça liste güncellenir.

| Uygulama | Son yayımlanan sürüm | Yayın |
|---|---:|---|
| MediAsist | 0.1.1 | [Sürümü aç](https://github.com/mburakharput/Software-Releases/releases/tag/MediAsist-v0.1.1) |
| PackPilot | 1.3.28 | [Sürümü aç](https://github.com/mburakharput/Software-Releases/releases/tag/PackPilot-v1.3.28) |
| Öğretmen Asistanı | 1.0.1 | [Sürümü aç](https://github.com/mburakharput/Software-Releases/releases/tag/OgretmenAsistani-v1.0.1) |
| Playlist Studio | 4.3.4 | [Sürümü aç](https://github.com/mburakharput/Software-Releases/releases/tag/PlaylistStudio-v4.3.4) |
| ParaNoya | 1.2.5.8 | [Sürümü aç](https://github.com/mburakharput/Software-Releases/releases/tag/ParaNoya-v1.2.5.8) |
| RunDows | 0.9.31 | [Sürümü aç](https://github.com/mburakharput/Software-Releases/releases/tag/RunDows-v0.9.31) |
| Video Rip Studio | 0.3.1 | [Sürümü aç](https://github.com/mburakharput/Software-Releases/releases/tag/VideoRipStudio-v0.3.1) |
| Kapcatch | 0.3.0 | [Sürümü aç](https://github.com/mburakharput/Software-Releases/releases/tag/v0.3.0) |

**Tüm yayınlar:** [Releases sayfası](https://github.com/mburakharput/Software-Releases/releases)

> Sürüm numaraları bu depodaki mevcut yayımlara göre listelenmiştir. Bir uygulamanın burada henüz yayını yoksa bu, projenin geliştirilmediği veya kaynak deposunun bulunmadığı anlamına gelmez.

## ⬇️ İndirme ve kurulum

1. Yukarıdaki tablodan uygulamanın sürüm sayfasını açın.
2. İhtiyacınız olan kurulum dosyasını veya eklenti paketini **Assets** bölümünden indirin.
3. Varsa aynı bölümdeki SHA-256 dosyasıyla indirdiğiniz dosyanın bütünlüğünü doğrulayın.
4. Uygulama bir imzalı manifest ve imza dosyası yayımlıyorsa, güncelleme istemcisi bu kayıtları uygulamanın yerleşik doğrulama anahtarıyla doğrular.

Her sürümün dosya adları ve dağıtım biçimi farklı olabilir. Bu nedenle indirme bağlantıları sabit dosya adlarına değil, ilgili sürüm sayfasına yönlendirilir.

GitHub'ın otomatik **Source code (zip)** ve **Source code (tar.gz)** arşivleri kurulum dosyası değildir. Son kullanıcılar ilgili yayının **Assets** bölümündeki kurulum veya eklenti dosyalarını kullanmalıdır.

## 🔐 Güvenlik ve bütünlük

- İmzalı manifest yayımlayan uygulamalarda güncelleme bilgileri Ed25519 imzasıyla doğrulanır.
- SHA-256 dosyası bulunan paketlerde indirilen dosyanın özeti karşılaştırılabilir.
- İmzalama özel anahtarları bu depoda yayımlanmaz.
- Kurulum paketlerine kişisel kullanıcı verileri, oturum bilgileri veya erişim anahtarları eklenmemelidir.
- Windows yayıncı sertifikası kullanılmayan uygulamalarda ilk kurulum sırasında bilinmeyen yayıncı uyarısı görülebilir.

Doğrulama yöntemleri uygulamaya ve sürüme göre değişebilir. Her sürümün açıklamasını ve **Assets** listesini kontrol edin.

## 🧭 Proje bağlantıları

- [Software Studio – Proje kataloğu](https://github.com/mburakharput/Software-Studio)
- [Kaynak kod depoları](https://github.com/mburakharput?tab=repositories)

## 📄 Lisans

Kurulum paketlerinin ve uygulamaların lisans koşulları ilgili kaynak kod deposunda belirtilir. Bu dağıtım deposunda bulunmak, tüm uygulamaların aynı lisansa sahip olduğu anlamına gelmez.
