# 🏨🌐 BookingRapidApi | ASP.NET Core 8.0 + RapidAPI + Booking.com API 🚀

Bu proje, **M&Y Yazılım Akademi Eğitim Danışmanlık** bünyesinde, **Murat Yücedağ** eğitmenliğinde geliştirilen bir otel arama ve listeleme uygulamasıdır.  
**BookingRapidApi**, RapidAPI üzerinden sunulan **Booking.com API** ile doğrudan entegre çalışarak, kullanıcıların belirlediği kriterlere uygun otelleri **gerçek zamanlı** olarak listeler.  

> 🎯 **Hedef:** Veritabanı kullanmadan, tüm verileri API üzerinden dinamik olarak çekmek ve kullanıcıya detaylı otel bilgileri ile birlikte sunmak.

---

## 🛠️ Kullanılan Teknolojiler

<p align="center"> 
  <img src="https://img.shields.io/badge/.NET%208-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" /> 
  <img src="https://img.shields.io/badge/ASP.NET%20Core%20MVC-5C2D91?style=for-the-badge&logo=dotnet&logoColor=white" /> 
  <img src="https://img.shields.io/badge/RapidAPI-0095FF?style=for-the-badge&logo=rapid&logoColor=white" /> 
  <img src="https://img.shields.io/badge/Booking.com%20API-003580?style=for-the-badge&logo=booking.com&logoColor=white" /> 
  <img src="https://img.shields.io/badge/Bootstrap%205-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white" /> 
</p>

---

## 📋 Temel Özellikler

### 🏠 Anasayfa
- 📍 **Şehir Adı** (Autocomplete ile ID’ye dönüştürülür)  
- 📅 **Giriş ve Çıkış Tarihleri**  
- 👤 **Yetişkin Sayısı**  
- 👶 **Çocuk Sayısı**  

### 📄 Sonuç Sayfası
- 🖼️ Otel fotoğrafı (yüksek çözünürlüklü)  
- 🏨 Otel adı  
- ⭐ Ortalama puan  
- 🎖️ Puan seviyesine karşılık gelen yorum seviyesi  
- 📝 Toplam değerlendirme sayısı  
- 💵 Gecelik fiyat bilgisi  

---

## 📡 Kullanılan Booking API Endpoint'leri

| Endpoint | Açıklama |
|----------|----------|
| **/stays/auto-complete** | Şehir adı → Şehir ID dönüşümü |
| **/stays/search** | Şehir ID + tarih + kişi bilgilerine göre otel listesi |
| **/stays/detail** | Her otel için puan, yorum sayısı, açıklama vb. detaylar |

---

## 🔄 API Akışı

1️⃣ **AutoComplete Endpoint** → Kullanıcının yazdığı şehir adı, şehir ID’sine dönüştürülür.  
2️⃣ **Search Endpoint** → Şehir ID, giriş/çıkış tarihi ve kişi bilgilerine göre oteller listelenir.  
3️⃣ **Detail Endpoint** → Her otel için detaylı bilgiler (puan, yorum sayısı, açıklama) çekilir.  

💡 **Not:** Sistem tamamen **API tabanlı** çalışır, **veritabanı kullanılmaz**.

---

## 📦 ViewModel Kullanımı
- API’den gelen **JSON verilerini** karşılamak ve yönetmek için ViewModel yapıları oluşturulmuştur.  
- Böylece backend → frontend veri akışı daha düzenli ve tip güvenli şekilde yönetilir.

---

## 🧑‍💻 Kullanım Senaryosu

1. Ana sayfadan şehir adı, tarih ve kişi bilgilerini gir.  
2. Sistem **RapidAPI - Booking.com API** üzerinden uygun otelleri bulur.  
3. Liste ekranında fotoğraflar, puanlar, fiyatlar ve yorum sayıları görüntülenir.  
4. Her sorgu **canlı olarak API’den** çekilir, önbelleğe alınmaz.

---

## 📸 Ekran Görüntüleri 

<img width="1898" height="900" alt="Image" src="https://github.com/user-attachments/assets/4f0daece-ee68-4d14-8942-17134d23a3b8" />

<img width="1901" height="809" alt="Image" src="https://github.com/user-attachments/assets/b5bb7212-73d7-489a-94c9-bd10a16798eb" />

<img width="1895" height="799" alt="Image" src="https://github.com/user-attachments/assets/8e1d4a47-3067-4ecf-bab4-fa563237a2e9" />

<img width="1918" height="784" alt="Image" src="https://github.com/user-attachments/assets/5ed843c7-ba09-4d61-a980-fc31aa6843bc" />

<img width="1891" height="907" alt="Image" src="https://github.com/user-attachments/assets/a58a5ae8-a725-45c5-ba28-b58964e0afbe" />

<img width="1840" height="908" alt="Image" src="https://github.com/user-attachments/assets/8fbd8b0d-28a0-40f3-8a6d-f30d57e564af" />

<img width="1191" height="881" alt="Image" src="https://github.com/user-attachments/assets/f9e88bf8-0676-4d57-b0e1-302f1201f47e" />

---

# 📌 Notlar & Geliştirici Bilgileri

- **.NET 8.0** ile geliştirildi.  
- **Tek katmanlı mimari** kullanıldı.  
- **Tamamen API tabanlı**, veritabanı bağımsız çalışma.  
- **Bootstrap 5** ile responsive tasarım.
 
---

## ✨ Geliştirici  
💻 [Cevdet Karakulak](https://www.linkedin.com/in/cevdet/)
