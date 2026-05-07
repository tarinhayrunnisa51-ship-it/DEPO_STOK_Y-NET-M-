# Depo ve Stok Yönetim Paneli

Bu proje, işletmelerin veya bireysel kullanıcıların envanterlerini dijital ortamda kolayca takip edebilmeleri için geliştirilmiş, Python tabanlı bir masaüstü uygulamasıdır. Modern bir kullanıcı arayüzü ile stok ekleme, satış yapma ve yeni ürün tanımlama işlemlerini tek bir panelden yönetmenizi sağlar.

## 🚀 Özellikler

*   **Anlık Stok Takibi:** Mevcut tüm ürünleri, stok miktarlarını ve birim fiyatlarını liste üzerinden anlık olarak görüntüleyin.
*   **Yeni Ürün Yönetimi:** Sisteme dinamik olarak yeni ürünler ekleyebilir, isim, stok ve fiyat bilgilerini tanımlayabilirsiniz.
*   **Hızlı Satış Modülü:** Listeden seçilen bir üründen tek tıkla satış yapın. Ürün bittiğinde sistem sizi otomatik olarak uyarır.
*   **Stok Güncelleme:** Azalan stokları "Stok Ekle" butonu ile hızlıca (+5 adet) artırabilirsiniz.
*   **Kullanıcı Dostu Arayüz:** Karanlık tema (Dark Mode) desteği ve Segoe UI yazı tipi ile göz yormayan, profesyonel bir tasarım.
*   **Hata Yönetimi:** Geçersiz girişleri (sayı yerine metin girişi vb.) ve eksik bilgileri denetleyen akıllı uyarı sistemleri.

## 🛠️ Teknik Detaylar

*   **Programlama Dili:** Python 3.x
*   **Arayüz Kütüphanesi:** Tkinter (GUI)
*   **Mimari:** Modüler Yapı (Backend & Frontend ayrımı)

## 📂 Proje Yapısı

Proje iki temel dosyadan oluşmaktadır:

1.  **`Depo_Stok_Yönetimi_beckand.py.py`**: İş mantığının (Business Logic) yürütüldüğü kısımdır. Ürün ve sipariş sınıflarını, stok artırma/azaltma işlemlerini yönetir.
2.  **`Depo_Stok_Yönetimi_frontand.py.py`**: Uygulamanın görsel arayüzünü oluşturur ve kullanıcı etkileşimlerini backend ile bağlar.

## 📦 Kurulum ve Çalıştırma

### Gereksinimler
Uygulamanın çalışması için bilgisayarınızda **Python 3** yüklü olmalıdır. Ek bir kütüphane kurulumuna (Tkinter standart kütüphanedir) gerek yoktur.

### Çalıştırma Adımları
1.  Tüm proje dosyalarını aynı klasöre indirin.
2.  Terminal veya Komut İstemi (CMD) üzerinden proje klasörüne gidin.
3.  Aşağıdaki komutu çalıştırın:

```bash
python Depo_Stok_Yönetimi_frontand.py.py
```

## 📝 Önemli Not
Proje dosyalarındaki içe aktarma (import) yapısının doğru çalışması için backend dosyasının adının `backend.py` olduğundan veya frontend içerisindeki `import` satırının dosya adıyla eşleştiğinden emin olun.

## 📸 Arayüz Önizlemesi
*   **Ana Panel:** Envanter listesi ve hızlı işlem butonları.
*   **Ürün Ekleme:** Yeni stok girişi için açılır pencere formu.

---
