# Mobile Price Range Classification

این پروژه بخش پایتون پروژه درس داده‌کاوی را روی دیتاست دسته‌بندی قیمت موبایل اجرا می‌کند.

## امکانات

- بررسی ساختار داده، مقادیر گمشده و توزیع کلاس‌ها
- تقسیم داده به آموزش و آزمون با نسبت 80/20 و روش stratified
- اجرای 10 حالت درخت تصمیم با معیارهای `gini` و `entropy` و عمق‌های مختلف
- اجرای 12 حالت KNN با مقادیر مختلف K و فاصله‌های Euclidean و Manhattan
- نرمال‌سازی استاندارد برای KNN در قالب Pipeline و بدون نشت اطلاعات
- محاسبه Accuracy، Precision، Recall و F1 به‌صورت Macro و Weighted
- اعتبارسنجی متقاطع 5 بخشی
- ذخیره ماتریس درهم‌ریختگی همه اجراها
- ذخیره بهترین مدل‌های آموزش‌دیده

## اجرا

```bash
python -m venv .venv
# Windows:
.venv\\Scripts\\activate
# Linux/macOS:
source .venv/bin/activate

pip install -r requirements.txt
python src/mobile_price_classification.py
```

تمام خروجی‌ها در پوشه `outputs` ایجاد می‌شوند.

## نتیجه نهایی روی دیتاست تحویلی

- بهترین درخت تصمیم بر اساس اعتبارسنجی متقاطع: `criterion=entropy`, `max_depth=7`
  - CV Accuracy: `0.838125`
  - Test Accuracy: `0.8725`
  - Macro F1: `0.871526`
- بهترین KNN بر اساس اعتبارسنجی متقاطع: `metric=manhattan`, `K=15`
  - CV Accuracy: `0.600625`
  - Test Accuracy: `0.6475`
  - Macro F1: `0.644315`

گزارش فارسی Word و PDF در پوشه `report` قرار دارد.
