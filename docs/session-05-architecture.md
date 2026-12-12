<div dir="rtl" align="right">

# 📘 جلسه ۵ — معماری لایه‌ای و Interfaceها
<p align="center"><img src="https://img.shields.io/badge/Session-05-6C5CE7?style=flat-square"/> <img src="https://img.shields.io/badge/Engineering%20Notes-Structured-00897B?style=flat-square"/></p>

[⬅️ صفحه اصلی مخزن](../README.md) · [جلسه قبل](../README.md) · [دفترچه جلسات](../README.md#-دفترچه-جلسات)

---


## معماری پیشنهادی
```mermaid
flowchart TB
 P["Presentation: داشبورد، مدیریت، گزارش"]
 A["Application: هماهنگی Use Caseها"]
 D["Domain: رخداد، هشدار، قواعد و سیاست‌ها"]
 I["Infrastructure: ذخیره‌سازی، درگاه دریافت، اعلان، Audit"]
 P --> A --> D
 A --> I
 I -. قرارداد/Adapter .-> D
```

## مسئولیت لایه‌ها
| لایه | مسئولیت | ممنوع/نامطلوب |
|---|---|---|
| Presentation | نمایش، فرم و تعامل کاربران | منطق دامنه و دسترسی مستقیم DB |
| Application | هماهنگی Use Case، تراکنش و جریان | تعریف قواعد تخصصی در UI |
| Domain | مدل رخداد/هشدار و سیاست‌های دامنه | وابستگی به فریم‌ورک UI یا DB |
| Infrastructure | پیاده‌سازی ذخیره‌سازی، پیام، اعلان و Audit | تصمیم مستقل درباره معنای ایمنی رخداد |

## Interfaceهای مفهومی
| Interface | عملیات نمونه | ورودی | خروجی |
|---|---|---|---|
| ISensorEventIngestor | accept(envelope) | منبع، زمان، payload، نسخه | eventId یا خطای اعتبارسنجی |
| IEventAssessment | assess(eventId) | شناسه رخداد | نتیجه، علت و نسخه قواعد |
| IAlertService | getAlert(id), recordReview(id, review) | شناسه/نتیجه بررسی | هشدار/تأیید ثبت |
| INotificationService | notify(request) | پیام و گیرنده مجاز | وضعیت و شناسه ارسال |
| IEquipmentRepository | findById(id), listStatus(filter) | شناسه/فیلتر | اطلاعات و وضعیت |
| IAuditWriter | append(record) | عامل، عملیات، زمان و نتیجه | شناسه ثبت |
| IAuthorizationService | authorize(subject, action, resource) | کاربر/عملیات/منبع | تصمیم و دلیل |

این‌ها قراردادهای تحلیلی هستند؛ امضای نهایی و مدل خطا در طراحی تفصیلی مشخص می‌شود.

## اصول و trade-off
- وابستگی کد به سمت Domain و قراردادهای پایدار باشد.
- جزئیات زیرساخت پشت Interface پنهان شوند.
- همه عملیات حساس احراز هویت و مجوز داشته باشند.
- داده نامعتبر یا قطع ارتباط آشکار باشد.
- معماری لایه‌ای آزمون‌پذیری و نگهداشت را بهبود می‌دهد اما سربار و پیچیدگی بیشتری دارد؛ مرزبندی باید متناسب با مقیاس پروژه بماند.


---

[⬅️ بازگشت به صفحه اصلی مخزن](../README.md)

</div>