<div dir="rtl" align="right">

# 📘 جلسه ۳ — UML
<p align="center"><img src="https://img.shields.io/badge/Session-03-6C5CE7?style=flat-square"/> <img src="https://img.shields.io/badge/Engineering%20Notes-Structured-00897B?style=flat-square"/></p>

[⬅️ صفحه اصلی مخزن](../README.md) · [جلسه قبل](../README.md) · [دفترچه جلسات](../README.md#-دفترچه-جلسات)

---


## Use Case Diagram (PlantUML)
```plantuml
@startuml
left to right direction
actor "مسئول ایمنی" as Safety
actor "اپراتور مجاز" as Operator
actor "مدیر سامانه" as Admin
actor "تیم نگهداری" as Maint
actor "درگاه حسگرها" as Gateway
rectangle "سامانه کشف و اطفای حریق هوشمند" {
 usecase "مشاهده وضعیت کلی" as U1
 usecase "دریافت و ثبت رخداد" as U2
 usecase "ارزیابی رخداد" as U3
 usecase "مشاهده و پیگیری هشدار" as U4
 usecase "مشاهده سلامت تجهیزات" as U5
 usecase "مدیریت اطلاعات تجهیزات" as U6
 usecase "گزارش‌گیری" as U7
 usecase "مدیریت کاربران و نقش‌ها" as U8
 usecase "مشاهده سوابق ممیزی" as U9
}
Gateway --> U2
Safety --> U1
Safety --> U4
Safety --> U7
Operator --> U1
Operator --> U4
Operator --> U9
Admin --> U6
Admin --> U8
Admin --> U7
Admin --> U9
Maint --> U5
Maint --> U6
U2 .> U3 : <<include>>
U3 .> U4 : <<include>>
@enduml
```

## Activity Diagram — گردش اطلاعات رخداد
```plantuml
@startuml
start
:دریافت پیام از منبع ثبت‌شده;
if (پیام معتبر است؟) then (بله)
 :ثبت رخداد با شناسه و زمان;
 :ارزیابی با قواعد مصوب;
 if (نیازمند هشدار/بررسی است؟) then (بله)
  :ایجاد هشدار و ثبت علت;
  :اعلان به نقش‌های مجاز;
  :نمایش در پنل;
  :اپراتور مجاز بررسی می‌کند;
  :ثبت نتیجه و پیگیری;
 else (خیر)
  :ثبت نتیجه ارزیابی;
 endif
else (خیر)
 :ثبت پیام نامعتبر یا خطای دریافت;
 :نمایش وضعیت نقص;
endif
:به‌روزرسانی سوابق;
stop
@enduml
```

## Use Case شرح‌یافته: پیگیری هشدار
- بازیگر اصلی: اپراتور مجاز.
- پیش‌شرط: احراز هویت و مجوز مشاهده.
- جریان اصلی: انتخاب هشدار، مشاهده منبع/زمان، بررسی، ثبت نتیجه و مشاهده سابقه.
- جریان جایگزین: داده ناقص یا کهنه به‌وضوح مشخص می‌شود و وضعیت نامعلوم عادی تلقی نمی‌گردد.
- پس‌شرط: نتیجه پیگیری همراه هویت و زمان ثبت می‌شود.

کد نمودارها قابل ویرایش است و در صورت پشتیبانی رندرر، به نمودار تبدیل می‌شود.


---

[⬅️ بازگشت به صفحه اصلی مخزن](../README.md)

</div>