# مكتبة fractions للغة APL

كلمات عربية إضافية للغة APL (fractions).

## التثبيت

```
عمار مكتبة تحميل fractions
```

أو من داخل مشروعك:

```apl
استورد fractions
```

## الاستخدام

المكتبة مكتوبة بـ Python القياسي بس، مفيش أي حزمة خارجية.

## الكلمات اللي بتضيفها

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `كسر` | `fractions.Fraction` | دالة |
| `قيمة_كسر` | `_apl_fraction_value` | دالة |
| `مقلوب_كسر` | `_apl_fraction_recip` | دالة |
| `حد_المقام` | `limit_denominator` | دالة/خاصية |
| `بسط_كسر` | `numerator` | خاصية |
| `مقام_كسر` | `denominator` | خاصية |

## الملفات

- `apl-library.json` — إعدادات المكتبة اللي مدير الحزم بيقراها.
- `fractions_funcs.py` — كود المكتبة.
- `LICENSE` — رخصة PSF-2.0 زي APL وبايثون.

## الرخصة

PSF-2.0. المكتبة دي مكتوبة لـ APL، وAPL نفسها مبنية على Python ومرخّصة بنفس رخصة Python.
