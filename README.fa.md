<div dir="rtl" align="right">

[English](README.md) | [فارسی](README.fa.md)

# دفترچه تلفن آنلاین (Contacts)

<div dir="ltr" align="left">

![Flutter](https://img.shields.io/badge/Flutter-3.50.0-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-%3E%3D3.0.5%20%3C4.0.0-0175C2?logo=dart&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

</div>

یک اپلیکیشن دفترچه تلفن آنلاین فارسی ساخته‌شده با Flutter. این برنامه مخاطبین را از طریق یک REST API مدیریت می‌کند، قبل از همگام‌سازی وضعیت اتصال به اینترنت را بررسی می‌کند و در اولین اجرا دسترسی را از طریق صفحه فعال‌سازی وابسته به شناسه دستگاه کنترل می‌کند.

## اسکرین‌شات‌ها

| صفحه فعال‌سازی | کپی شدن کد سیستم | صفحه اصلی (خالی) |
| :---: | :---: | :---: |
| <img src="assets/screenshots/Activate_Screen.png" width="200" alt="صفحه فعال‌سازی با کد سیستم و فیلد کد فعال‌سازی"/> | <img src="assets/screenshots/Activate_Screen(1).png" width="200" alt="دیالوگ موفقیت کپی شدن کد سیستم"/> | <img src="assets/screenshots/Home_Screen.png" width="200" alt="صفحه اصلی پیش از بارگذاری مخاطبین"/> |

| لیست مخاطبین | افزودن مخاطب جدید | ویرایش مخاطب |
| :---: | :---: | :---: |
| <img src="assets/screenshots/Home_Screen(1).png" width="200" alt="لیست مخاطبین ذخیره شده در صفحه اصلی"/> | <img src="assets/screenshots/Add_Screen.png" width="200" alt="فرم اضافه کردن مخاطب جدید"/> | <img src="assets/screenshots/Edit_Screen.png" width="200" alt="فرم ویرایش اطلاعات مخاطب"/> |

## امکانات اصلی

- **عملیات کامل CRUD روی سرور:** دریافت، ثبت، ویرایش و حذف مخاطبین از طریق درخواست‌های `GET`، `POST`، `PUT` و `DELETE` به REST API.
- **کاربری ساده روی لیست مخاطبین:** افزودن مخاطب با دکمه شناور پایین صفحه، ویرایش هر ردیف با آیکون مداد، حذف مخاطب با نگه‌داشتن طولانی (Long Press) روی ردیف و به‌روزرسانی دستی لیست از طریق دکمه رفرش در نوار بالا.
- **فعال‌سازی وابسته به دستگاه:** دریافت شناسه دستگاه (`androidInfo.id` در اندروید و `identifierForVendor` در iOS)، کپی سریع آن با لمس فیلد و بررسی صحت کد فعال‌سازی با هش `SHA-512/256`. وضعیت فعال‌سازی به‌صورت محلی در `SharedPreferences` ذخیره می‌شود.
- **بررسی وضعیت اینترنت:** پایش تغییرات اتصال Wi-Fi و اینترنت همراه و نمایش دیالوگ خطا در صورت قطع بودن ارتباط.
- **رابط کاربری فارسی و مقیاس‌بندی فونت:** استفاده از فونت `IRANSans` (`assets/fonts/Iransans.ttf`) و تنظیم اندازه متن‌ها متناسب با عرض صفحه از طریق اکستنشن `BuildContext`.

## ساختار پروژه و تکنولوژی‌ها

کد پروژه در پوشه `lib/` به شکل لایه‌ای و ساده دسته‌بندی شده است. برای State Management از ابزارهای داخلی خود فلاتر (`StatefulWidget` و `setState`)، `FutureBuilder` در شروع برنامه برای خواندن وضعیت فعال‌سازی، و لیست استاتیک `Network.contacts` در حافظه استفاده شده و وابستگی جداگانه‌ای برای مدیریت وضعیت وجود ندارد.

<div dir="ltr" align="left">

```text
lib/
├── main.dart                     # نقطه ورود برنامه، تنظیم تم و بررسی وضعیت فعال‌سازی
├── models/
│   └── contact.dart              # مدل Contact به همراه تبدیل JSON
├── screens/
│   ├── license_screen.dart       # دریافت شناسه دستگاه، کپی کد و اعتبارسنجی SHA-512/256
│   ├── home_screen.dart          # نمایش لیست مخاطبین، رفرش دستی و حذف با Long Press
│   └── add_edit_screens.dart     # فرم مشترک و اعتبارسنجی‌شده برای افزودن و ویرایش مخاطب
├── utils/
│   ├── network.dart              # کلاینت REST (GET/POST/PUT/DELETE) و پایش اتصال اینترنت
│   └── responsive.dart           # اکستنشن BuildContext برای دسترسی به ابعاد صفحه
└── widgets/
    ├── my_button_widget.dart     # دکمه تمام‌عرض قابل استفاده مجدد
    └── my_textfiled_widget.dart  # فیلد متنی همراه با اعتبارسنجی فرم
```

</div>

### پکیج‌های اصلی

| پکیج | کاربرد در پروژه |
| --- | --- |
| `http` | ارسال درخواست‌های `GET`، `POST`، `PUT` و `DELETE` به API مخاطبین |
| `connectivity_plus` | پایش وضعیت اتصال به Wi-Fi و اینترنت همراه |
| `device_info_plus` | خواندن شناسه دستگاه در اندروید و iOS برای صفحه فعال‌سازی |
| `crypto` | تولید هش `SHA-512/256` برای تایید کد فعال‌سازی |
| `shared_preferences` | ذخیره کلید `isActive` روی حافظه دستگاه پس از فعال‌سازی |
| `quickalert` | نمایش دیالوگ‌های موفقیت و خطای اتصال اینترنت |
| `material_ui` | تامین ویجت‌ها و تم‌های Material UI |

## راهنمای نصب و اجرا

### پیش‌نیازها

- Flutter SDK (نسخه `3.50.0` یا سازگار؛ Dart SDK در بازه `>=3.0.5 <4.0.0`)
- Android Studio یا Xcode برای اجرا روی شبیه‌ساز یا دستگاه واقعی
- JDK 17 یا بالاتر (بیلد اندروید با Gradle `9.5.0`، AGP `9.3.1` و Kotlin `2.4.20` پیکربندی شده است)

### مراحل اجرا

۱. مخزن پروژه را کلون کنید:

<div dir="ltr" align="left">

```bash
git clone https://github.com/mehrshadkhv/Contacts.git
cd Contacts
```

</div>

۲. پکیج‌های پروژه را دریافت کنید:

<div dir="ltr" align="left">

```bash
flutter pub get
```

</div>

۳. برنامه را روی شبیه‌ساز یا دستگاه متصل اجرا کنید:

<div dir="ltr" align="left">

```bash
flutter run
```

</div>

این پروژه از `build_runner` یا تولید کد خودکار استفاده نمی‌کند؛ بنابراین پس از `flutter pub get` مستقیماً قابل اجراست.

### نکات فعال‌سازی و تنظیم API

- **فعال‌سازی در تست محلی:** در اولین اجرا، برنامه صفحه فعال‌سازی را باز می‌کند و کد سیستم (شناسه دستگاه) را در فیلد اول نشان می‌دهد. با لمس آن فیلد، کد کپی می‌شود؛ کافی است هش `SHA-512/256` آن رشته را بسازید و در فیلد «کد فعال سازی» وارد کنید.
- **آدرس سرور:** آدرس پایه REST API در فایل `lib/utils/network.dart` (متغیر `Network.url` و متد `Network.urlwhithId`) تعریف شده است. در صورت نیاز می‌توانید آن را به سرور اختصاصی خودتان تغییر دهید.

## مجوز (License)

این پروژه تحت مجوز MIT منتشر شده است. برای جزئیات بیشتر فایل [LICENSE](LICENSE) را ببینید.

</div>
