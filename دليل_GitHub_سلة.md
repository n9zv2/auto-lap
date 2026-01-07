# 🚀 AutoLab - دليل رفع CSS على GitHub واستيراده في سلة

---

## 📋 الخطوة 1: إنشاء حساب GitHub (إذا لم يكن لديك)

1. اذهب إلى **[github.com](https://github.com)**
2. اضغط **Sign up**
3. أدخل بياناتك (الإيميل، كلمة المرور، اسم المستخدم)
4. فعّل حسابك من الإيميل

---

## 📁 الخطوة 2: إنشاء Repository جديد

1. بعد تسجيل الدخول، اضغط على **+ (علامة الزائد)** في الأعلى
2. اختر **New repository**
3. املأ البيانات:
   - **Repository name**: `autolab-salla-theme`
   - **Description**: `تصميم متجر سلة لـ AutoLab`
   - اختر **Public** (عام)
   - ✅ فعّل **Add a README file**
4. اضغط **Create repository**

---

## 📤 الخطوة 3: رفع ملف CSS

### الطريقة السهلة (من المتصفح):

1. من صفحة الـ Repository، اضغط **Add file** ← **Upload files**
2. اسحب ملف `autolab_salla_css.css` أو اضغط **choose your files**
3. في خانة **Commit changes** اكتب: `إضافة تصميم AutoLab`
4. اضغط **Commit changes**

### أو أنشئ الملف مباشرة:

1. من صفحة الـ Repository، اضغط **Add file** ← **Create new file**
2. اكتب اسم الملف: `autolab-style.css`
3. انسخ كامل محتوى ملف CSS والصقه
4. اضغط **Commit new file**

---

## 🔗 الخطوة 4: الحصول على رابط Raw

1. اضغط على اسم ملف CSS في GitHub
2. اضغط على زر **Raw** (في الأعلى على اليمين)
3. انسخ الرابط من المتصفح

**سيكون الرابط بهذا الشكل:**
```
https://raw.githubusercontent.com/اسم_المستخدم/autolab-salla-theme/main/autolab-style.css
```

---

## 🔄 الخطوة 5: تحويل الرابط لـ CDN (مهم جداً!)

GitHub Raw لا يعمل مباشرة كـ CSS، لذلك نحتاج تحويله:

### الطريقة 1: استخدام jsDelivr (الأفضل ✅)

حوّل الرابط من:
```
https://raw.githubusercontent.com/USER/REPO/main/FILE.css
```

إلى:
```
https://cdn.jsdelivr.net/gh/USER/REPO@main/FILE.css
```

**مثال:**
```
https://cdn.jsdelivr.net/gh/اسم_المستخدم/autolab-salla-theme@main/autolab-style.css
```

### الطريقة 2: استخدام raw.githack.com

1. اذهب إلى **[raw.githack.com](https://raw.githack.com)**
2. الصق رابط Raw من GitHub
3. انسخ رابط **Production** (الأسفل)

---

## 🛒 الخطوة 6: إضافة الرابط في سلة

### الطريقة الأولى: عبر @import في CSS

1. من لوحة تحكم سلة ← **تصميم المتجر**
2. اضغط **تخصيص النسخة** ← **تخصيص الثيم** ← **CSS**
3. أضف هذا الكود في **بداية** مربع CSS:

```css
@import url('https://cdn.jsdelivr.net/gh/اسم_المستخدم/autolab-salla-theme@main/autolab-style.css');
```

4. اضغط **حفظ**

---

### الطريقة الثانية: عبر JavaScript (في حال لم تعمل الأولى)

1. من لوحة تحكم سلة ← **تصميم المتجر**
2. اضغط **تخصيص النسخة** ← **تخصيص الثيم** ← **JavaScript**
3. أضف هذا الكود:

```javascript
// استيراد تصميم AutoLab من GitHub
(function() {
    var link = document.createElement('link');
    link.rel = 'stylesheet';
    link.type = 'text/css';
    link.href = 'https://cdn.jsdelivr.net/gh/اسم_المستخدم/autolab-salla-theme@main/autolab-style.css';
    document.head.appendChild(link);
})();
```

4. اضغط **حفظ**

---

## ⚠️ ملاحظات مهمة

### 🔄 تحديث التصميم
- عند تعديل الملف في GitHub، قد يستغرق jsDelivr بعض الوقت لتحديث الكاش
- لفرض التحديث، غيّر `@main` إلى `@latest` أو أضف رقم نسخة مثل `@v1.1`

### 🔒 المتطلبات
- باقة **سلة برو** أو **سبيشل**
- **دومين مدفوع** للمتجر

### 🧪 اختبار الرابط
- افتح رابط CDN في متصفح جديد
- إذا ظهر كود CSS = الرابط يعمل ✅
- إذا ظهر خطأ = راجع الخطوات

---

## 🎯 مثال كامل

### رابط GitHub Raw:
```
https://raw.githubusercontent.com/autolab-sa/salla-theme/main/style.css
```

### رابط jsDelivr:
```
https://cdn.jsdelivr.net/gh/autolab-sa/salla-theme@main/style.css
```

### كود الاستيراد في سلة:
```css
@import url('https://cdn.jsdelivr.net/gh/autolab-sa/salla-theme@main/style.css');
```

---

## 🔧 حل المشاكل الشائعة

| المشكلة | الحل |
|---------|------|
| التصميم لا يظهر | تأكد من أن الـ Repository عام (Public) |
| خطأ 404 | تأكد من صحة اسم الملف والمسار |
| التحديثات لا تظهر | امسح الكاش أو غيّر رقم النسخة |
| الرابط لا يعمل | استخدم raw.githack.com بدلاً من jsDelivr |

---

## ✅ قائمة التحقق النهائية

- [ ] إنشاء حساب GitHub
- [ ] إنشاء Repository عام
- [ ] رفع ملف CSS
- [ ] الحصول على رابط Raw
- [ ] تحويل الرابط لـ jsDelivr
- [ ] إضافة @import في سلة
- [ ] اختبار المتجر
- [ ] مسح الكاش

---

## 📞 الدعم

إذا واجهت أي مشكلة، تأكد من:
1. الـ Repository عام وليس خاص
2. اسم الملف صحيح (بدون مسافات)
3. الرابط يعمل عند فتحه في المتصفح

---

*تم إعداد هذا الدليل لـ AutoLab 🚀*
