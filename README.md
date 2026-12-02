# Güvenli Belge Anonimleştirme Sistemi# 🔐 Güvenli Belge Anonimleştirme Sistemi

## 📌 Proje Hakkında

Güvenli Belge Anonimleştirme Sistemi, PDF belgeleri içerisinde bulunan kişisel ve hassas bilgilerin yapay zekâ ve doğal dil işleme (NLP) teknolojileri kullanılarak otomatik şekilde tespit edilmesini ve anonimleştirilmesini sağlayan web tabanlı bir uygulamadır.

Proje, belgelerdeki kişisel verilerin gizliliğini korurken belgenin orijinal yapısının ve biçimlendirmesinin mümkün olduğunca muhafaza edilmesini amaçlamaktadır.

Sistem, .NET Web API, React ve Python teknolojilerinden oluşan çok katmanlı bir yapı kullanılarak geliştirilmiştir.

## 🚀 Temel Özellikler

- **PDF Belge İşleme:** PDF dosyalarının yüklenmesi ve içeriklerinin analiz edilmesi.
- **Kişisel Veri Tespiti:** NLP ve yapay zekâ destekli yöntemlerle belgelerdeki kişisel bilgilerin belirlenmesi.
- **Otomatik Anonimleştirme:** Tespit edilen hassas bilgilerin otomatik olarak maskelenmesi.
- **Türkçe Metin Analizi:** Türkçe metinlerdeki kişisel verilerin tespit edilmesine yönelik NLP desteği.
- **Koordinat Tabanlı İşleme:** Tespit edilen verilerin sayfa ve koordinat bilgilerinin saklanması.
- **Şifreli Veri Eşleştirme:** Anonimleştirilen veriler ile orijinal değerler arasındaki eşleştirmelerin şifrelenerek saklanması.
- **Belge Geri Yükleme:** Saklanan koordinat ve eşleştirme bilgileri kullanılarak anonimleştirilmiş belgelerin yeniden oluşturulması.

## 🛠️ Kullanılan Teknolojiler

### Backend
- C#
- .NET 8 Web API
- REST API

### Frontend
- React
- JavaScript
- Vite
- HTML / CSS

### Yapay Zekâ ve NLP
- Python
- spaCy
- `en_core_web_trf` NLP modeli
- `en_core_web_sm` alternatif model

### Belge İşleme ve Güvenlik
- PyMuPDF (fitz)
- Cryptography (Fernet)
- JSON tabanlı koordinat ve veri eşleştirme

## ⚙️ Sistem Mimarisi

Proje üç temel bileşenden oluşmaktadır:

**1. React Frontend**

Kullanıcıların PDF belgelerini yükleyebildiği, anonimleştirme işlemlerini başlatabildiği ve işlem sonuçlarını görüntüleyebildiği kullanıcı arayüzüdür.

**2. .NET Web API**

Frontend ile Python tabanlı anonimleştirme bileşenleri arasındaki iletişimi sağlayan backend katmanıdır. API isteklerini yönetir ve uygulama süreçlerini koordine eder.

**3. Python NLP Servisi**

PDF belgelerindeki metinleri analiz ederek kişisel verileri tespit eder. Tespit edilen verilerin sayfa ve koordinat bilgilerini işler, anonimleştirme ve belge geri oluşturma süreçlerine katkı sağlar.

## 🔄 Anonimleştirme İş Akışı

1. Kullanıcı PDF belgesini web arayüzü üzerinden yükler.
2. Backend, belge işleme sürecini başlatır.
3. Python ve spaCy kullanılarak belge içerisindeki metinler analiz edilir.
4. Kişisel ve hassas bilgiler tespit edilir.
5. Tespit edilen bilgilerin sayfa ve koordinat bilgileri belirlenir.
6. Hassas veriler anonimleştirilir.
7. Orijinal değerler ile anonimleştirilmiş değerler arasındaki eşleştirmeler Fernet kullanılarak şifrelenir.
8. Anonimleştirilmiş belge oluşturulur.
9. Gerekli durumlarda saklanan eşleştirme ve koordinat bilgileri kullanılarak belge geri yüklenir.

## 🔐 Güvenlik Yaklaşımı

Projenin temel önceliği belge içerisindeki kişisel ve hassas bilgilerin korunmasıdır.

- Hassas veriler otomatik olarak tespit edilir.
- Orijinal ve anonimleştirilmiş veriler arasındaki eşleştirmeler Fernet ile şifrelenir.
- Sayfa ve koordinat bilgileri JSON formatında saklanır.
- Belge geri yükleme sürecinde ilgili eşleştirme ve koordinat bilgilerinden yararlanılır.

## 📁 Proje Yapısı

Proje, frontend, backend ve Python tabanlı anonimleştirme bileşenlerinden oluşmaktadır.

```text
Guvenli-Belge-Anonimlestirme-Sistemi/
│
├── Backend/
│   └── .NET Web API
│
├── Frontend/
│   └── React + Vite
│
├── Python/
│   └── NLP ve PDF anonimleştirme
│
└── README.md
```

*Not: Dizin isimleri temsili olarak verilmiştir. Mevcut GitHub klasör yapısına göre düzenlenmelidir.*

## 💻 Kurulum ve Çalıştırma

Projenin çalıştırılması için aşağıdaki teknolojilerin kurulu olması gerekir:

- .NET 8 SDK
- Python
- Node.js ve npm

### 1. Repository'yi klonlayın

```bash
git clone https://github.com/opan12/G-venli-Belge-Anonimle-tirme-Sistemi_.git
```

### 2. Backend'i çalıştırın

.NET Web API proje dizinine giderek:

```bash
dotnet restore
dotnet run
```

### 3. Frontend'i çalıştırın

React projesinin bulunduğu dizinde:

```bash
npm install
npm run dev
```

### 4. Python ortamını hazırlayın

Python proje dizininde:

```bash
python -m venv venv
```

Windows:

```bash
venv\Scripts\activate
```

Gerekli Python paketlerini yükleyin:

```bash
pip install -r requirements.txt
```

*Not: Python servisinin başlatma komutu, mevcut uygulama giriş dosyasına göre belirlenmelidir.*

## 🎯 Projenin Amacı

Bu projenin temel amacı, dijital belgelerde bulunan kişisel ve hassas verilerin otomatik olarak tespit edilmesini, güvenli biçimde anonimleştirilmesini ve ihtiyaç duyulduğunda orijinal verilerle ilişkisinin kontrollü şekilde yeniden kurulmasını sağlamaktır.

Yapay zekâ, doğal dil işleme, belge analizi ve şifreleme teknolojilerini bir araya getirerek belge gizliliğini ve veri güvenliğini destekleyen bir sistem geliştirilmiştir.
