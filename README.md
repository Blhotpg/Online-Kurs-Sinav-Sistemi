# 🎓 Online Kurs, Sınav ve Eğitim Yönetim Sistemi

ASP.NET MVC tabanlı, kapsamlı bir **Çevrimiçi Eğitim ve Sınav Yönetim Platformu** (LMS - Learning Management System).

## 📋 Proje Özellikleri

### ✅ Ana Modüller
- 📚 Kurs Yönetimi
- 📖 Ders İçerikleri (Video, PDF, Metin)
- ❓ Soru Bankası
- 🧪 Online Sınav Sistemi
- 📊 Sınav Sonuç Hesaplama
- 🔐 Kullanıcı Kayıt/Giriş
- 👨‍🎓 Öğrenci Paneli
- 👨‍🏫 Eğitmen Paneli
- ⚙️ Admin Paneli
- 📜 Sertifika Oluşturma (Opsiyonel)

### 🎯 Kullanıcı Rolleri
- **Admin**: Sistem yönetimi, tüm modüllere erişim
- **Eğitmen**: Kurs ve sınav oluşturma, öğrenci takibi
- **Öğrenci**: Kurslara kayıt, sınavlara katılma

## 🏗️ Proje Yapısı

```
Online-Kurs-Sinav-Sistemi/
├── ASP.NET MVC Project/
│   ├── Models/
│   │   ├── User.cs
│   │   ├── Course.cs
│   │   ├── Lesson.cs
│   │   ├── Exam.cs
│   │   ├── Question.cs
│   │   ├── QuestionOption.cs
│   │   ├── ExamResult.cs
│   │   ├── UserAnswer.cs
│   │   ├── Enrollment.cs
│   │   └── Certificate.cs
│   ├── Controllers/
│   │   ├── AccountController.cs
│   │   ├── CourseController.cs
│   │   ├── LessonController.cs
│   │   ├── ExamController.cs
│   │   ├── AdminController.cs
│   │   ├── TeacherController.cs
│   │   └── StudentController.cs
│   ├── Views/
│   │   ├── Account/
│   │   ├── Course/
│   │   ├── Lesson/
│   │   ├── Exam/
│   │   ├── Admin/
│   │   └── Shared/
│   ├── ViewModels/
│   ├── Data/
│   │   └── ApplicationDbContext.cs
│   ├── Services/
│   │   ├── CourseService.cs
│   │   ├── ExamService.cs
│   │   ├── CalculationService.cs
│   │   └── CertificateService.cs
│   ├── Migrations/
│   └── App_Start/
├── Database/
│   ├── ERDiagram.md
│   └── SeedData.sql
├── Documentation/
│   ├── INSTALLATION.md
│   ├── DATABASE_DESIGN.md
│   ├── API_ENDPOINTS.md
│   └── SECURITY.md
└── README.md
```

## 🗄️ Veritabanı Şeması

### Ana Tablolar
- **Users**: Kullanıcı bilgileri
- **Roles**: Kullanıcı rolleri (Admin, Eğitmen, Öğrenci)
- **Courses**: Kurslar
- **Lessons**: Dersler
- **Enrollments**: Kurs kayıtları
- **Questions**: Soru bankası
- **QuestionOptions**: Çoktan seçmeli şıklar
- **Exams**: Sınavlar
- **ExamResults**: Sınav sonuçları
- **UserAnswers**: Öğrenci cevapları
- **Certificates**: Sertifikalar

## 🛠️ Teknoloji Stack

- **Backend**: ASP.NET MVC 5
- **Database**: SQL Server
- **ORM**: Entity Framework
- **Frontend**: Bootstrap 4 / AdminLTE
- **Chart**: Chart.js (İstatistikler için)
- **Auth**: ASP.NET Identity

## 📦 Kurulum Adımları

1. **Gereksinimler**
   - Visual Studio 2019+
   - SQL Server 2016+
   - .NET Framework 4.7+

2. **Depo Klonla**
   ```bash
   git clone https://github.com/Blhotpg/Online-Kurs-Sinav-Sistemi.git
   ```

3. **NuGet Paketlerini Yükle**
   - Visual Studio Package Manager'da çalıştır:
   ```
   Update-Database
   ```

4. **Veritabanı Migrasyonları**
   - Migrations klasöründeki SQL scriptlerini çalıştır

5. **Projeyi Çalıştır**
   - Visual Studio'da **F5** tuşuna bas veya **Run** butonuna tıkla

## 📖 Dokümantasyon

Detaylı bilgi için lütfen bakınız:
- [Installation Guide](Documentation/INSTALLATION.md)
- [Database Design](Documentation/DATABASE_DESIGN.md)
- [API Endpoints](Documentation/API_ENDPOINTS.md)
- [Security Guidelines](Documentation/SECURITY.md)

## 🚀 Geliştirme Sürecü

Aşağıdaki sırayla modüller geliştirilecek:

1. ✅ Gereksinim Analizi ve Modül Belirleme
2. ✅ Veritabanı Tasarımı
3. ⏳ Proje Yapısının Oluşturulması
4. ⏳ Entity Framework Code First Kurulumu
5. ⏳ Kullanıcı Yönetimi (Identity)
6. ⏳ Kurs Modülü
7. ⏳ Soru Bankası Modülü
8. ⏳ Online Sınav Modülü
9. ⏳ Sınav Sonuçları ve Raporlama
10. ⏳ Admin Paneli
11. ⏳ Sertifika Oluşturma
12. ⏳ Güvenlik ve Validasyon
13. ⏳ Yayınlama (Deploy)

## 📧 İletişim & Destek

Herhangi bir soru veya sorun için lütfen bir **Issue** açınız.

---

**Geliştirici**: Blhotpg  
**Başlangıç Tarihi**: 2026-05-15  
**Lisans**: MIT

