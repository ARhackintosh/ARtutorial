---
comments: true
description: دليل ACPI وSSDT للهاكنتوش: ما تحتاجه لكل منصة، وكيفية استخدام SSDTTime دون كسر الإقلاع.
---

# ACPI وSSDT

ACPI هو الوصف الذي يقدمه العتاد لنظام التشغيل: المعالجات، النواة، الساعات، الـEC، النوم، البطارية، وغيرها. macOS لا يعرف كل تفاصيل لوحات PC، لذلك نضيف جداول **SSDT** صغيرة لتصحيح ما ينقص.

!!! warning "قاعدة ذهبية"
    لا تضع `DSDT.aml` في `EFI/OC/ACPI`. OpenCore يستخدم DSDT اللوحة من firmware، ونحن نضيف SSDT فقط. وضع DSDT معدّل قد يسبب تعارضات خطيرة.

## 1. المصطلحات

| المصطلح | المعنى |
| :--- | :--- |
| `DSDT` | الجدول الأساسي الذي تصف به اللوحة عتادها. |
| `SSDT` | جدول إضافي يضيف/يصحح تعريفًا. |
| `AML` | الصيغة المترجمة التي يفهمها OpenCore. |
| `DSL` | الصيغة المصدرية (غير مستخدمة مباشرة). |
| `EC` | Embedded Controller؛ يتحكم بالبطارية والسطوع والحرارة في اللابتوب. |
| `AWAC` | ساعة نظام حديثة لا يدعمها macOS في بعض اللوحات. |
| `PMC` | وحدة إدارة الطاقة؛ تؤثر على NVRAM. |
| `HPET` | مؤقت عتاد قد يسبب تعارض IRQ. |
| `RHUB` | Root Hub في USB؛ بعض لوحات 400-series تكسره. |

## 2. SSDTTime

[SSDTTime](https://github.com/corpnewt/SSDTTime) أداة تولّد SSDT من DSDT جهازك. لا تستخدم ملفات SSDT جاهزة من جهاز آخر.

### التشغيل

=== "Windows"

    1. نزّل المشروع (Code → Download ZIP).
    2. فك الضغط.
    3. شغّل `SSDTTime.bat` كمسؤول.

=== "Linux"

    ```bash
    python3 SSDTTime.py
    ```

=== "macOS"

    ```bash
    python3 SSDTTime.py
    ```

    قد تحتاج صلاحيات إضافية لقراءة DSDT. إن فشل dump، نفّذ الخطوات من Windows أو Linux على نفس الجهاز.

### الخطوات

1. اختر **Dump DSDT**.
2. اختر نوع الجهاز: مكتبي أو لابتوب.
3. اختر الملف المطلوب من القائمة (EC، PLUG، AWAC، PMC، RHUB، PNLF، إلخ).
4. ستجد الناتج في مجلد `Results`.
5. انسخ ملف `.aml` إلى `EFI/OC/ACPI`.
6. في ProperTree: `Ctrl/Cmd + Shift + R` لتحديث `config.plist`.

!!! tip "احتفظ بنسخة من DSDT"
    احتفظ بـ`DSDT.aml` الأصلي في مجلد خارج EFI. قد تحتاجه لإعادة توليد SSDT لاحقًا أو للمقارنة.

## 3. الجداول المطلوبة — Intel مكتبي

| الجدول | Haswell/Broadwell | Skylake/Kaby Lake | Coffee Lake | Comet Lake | الوظيفة |
| :--- | :---: | :---: | :---: | :---: | :--- |
| `SSDT-PLUG` | ✅ | ✅ | ✅ | ✅ | إدارة طاقة المعالج. |
| `SSDT-EC-USBX` | ✅ | ✅ | ✅ | ✅ | EC زائف + USB power. |
| `SSDT-AWAC` | — | — | ✅* | ✅ | استبدال ساعة AWAC. |
| `SSDT-PMC` | — | — | ✅** | — | NVRAM على 300-series. |
| `SSDT-RHUB` | — | — | — | ✅*** | إصلاح USB root hub. |

\* فقط إذا كانت اللوحة تستخدم AWAC؛ SSDTTime سيخبرك إن لم يكن مطلوبًا.

\** 300-series باستثناء Z370 غالبًا.

\*** بعض لوحات 400-series فقط؛ ASUS/ASRock غالبًا لا تحتاج.

### ملاحظات

- `SSDT-PLUG` يحتاج `plugin-type=1` للمعالج الأول. SSDTTime يولد القيم الصحيحة.
- `SSDT-EC-USBX` جدول مدمج من Dortania يجمع EC وUSBX. إذا ولّدت الجداول بـSSDTTime، فستحصل على `SSDT-EC` و`SSDT-USBX` منفصلين؛ استخدمهما بدلًا من المدمج ولا تضع الثلاثة معًا.
- لوحات X99/X299 تحتاج إعدادات إضافية وSMBIOS `MacPro7,1`؛ راجع [دليل Intel](intel-guide.md).

## 4. الجداول المطلوبة — Intel لابتوب

| الجدول | Haswell/Broadwell | Skylake/Kaby Lake | Coffee Lake/Comet Lake/Ice Lake | الوظيفة |
| :--- | :---: | :---: | :---: | :--- |
| `SSDT-PLUG` | ✅ | ✅ | ✅ | إدارة الطاقة. |
| `SSDT-EC` | ✅ | ✅ | ✅ | EC زائف. |
| `SSDT-USBX` | ✅ | ✅ | ✅ | USB power. |
| `SSDT-PNLF` أو `SSDT-PNLF-CFL` | ✅ | ✅ | ✅ (CFL) | السطوع. |
| `SSDT-XOSI` | ✅* | ✅* | ✅* | لمس I2C. |
| `SSDT-AWAC` | — | — | ✅** | ساعة AWAC. |
| `SSDT-HPET` | ✅*** | ✅*** | — | تعارض IRQ. |
| `SSDT-IMEI` | — | — | — | Ivy Bridge مع لوحات 6x فقط. |

\* إذا كان اللمس I2C ويحتاج `_OSI` patch.

\** حسب اللوحة.

\*** للأجهزة الأقدم التي تعاني تعارض IRQ.

### تعطيل كرت الشاشة المنفصل

في اللابتوبات ذات NVIDIA Optimus أو AMD switchable، الكرت المنفصل لا يشغّل الشاشة الداخلية. الخيارات:

- `-wegnoegpu` في `boot-args` (الأبسط).
- SSDT مخصص لتعطيله (مثل `SSDT-DDGPU`) إن كان موجودًا في مصدر موثوق.
- تعطيله من BIOS إن أمكن.

لا تفترض أن تعطيله سيعطل منافذ HDMI/DP؛ قد تكون موصولة به.

## 5. الجداول المطلوبة — AMD

| الجدول | الوظيفة | ملاحظة |
| :--- | :--- | :--- |
| `SSDT-CPUR` | تعريف أنوية CPU | **B550/A520 فقط** حسب Dortania. |
| `SSDT-EC-USBX` | EC + USB power | غير مطلوب عادةً على مكتبي Ryzen؛ لا تضفه إلا إذا كان SSDTTime يطلبه. |
| `SSDT-PLUG` | إدارة طاقة | لا يستخدم عادة على AMD بنفس طريقة Intel. |
| `SSDT-SBUS-MCHC` | تعريف ناقل النظام | اختياري، حسب اللوحة. |

باتشات AMD Vanilla هي الأساس، وليست SSDT. راجع [دليل AMD](amd-guide.md).

## 6. إضافة SSDT إلى `config.plist`

```text
ACPI -> Add
├── Path = SSDT-PLUG.aml
├── Enabled = true
├── Comment = CPU power management
└── ...
```

بعد إضافة الملفات:

1. افتح `config.plist` في ProperTree.
2. `Ctrl/Cmd + Shift + R` واختر `EFI/OC`.
3. تأكد من ظهور كل SSDT في `ACPI -> Add`.
4. شغّل `ocvalidate`.
5. أقلع من فلاشة اختبار.

!!! danger "ملف في EFI وغير مذكور في config = خطأ"
    إذا نسخت SSDT إلى `ACPI` ولم تضفه إلى `config.plist`، فلن يُحمّل. وإذا ذكرته في `config.plist` وحذفت الملف، سيتوقف OpenCore.

## 7. أخطاء شائعة

| المشكلة | السبب | الحل |
| :--- | :--- | :--- |
| الإقلاع يتوقف بعد إضافة SSDT | SSDT من جهاز آخر أو نسخة خاطئة | أزل آخر SSDT وأعد التوليد من DSDT جهازك. |
| `SSDT-AWAC not needed` | اللوحة لا تستخدم AWAC | لا تضف الملف. |
| البطارية لا تظهر | لا يوجد EC patch أو SSDT مناسب | راجع ECEnabler/SSDT-EC. |
| السطوع لا يعمل | لا يوجد PNLF | أضف SSDT-PNLF المناسب. |
| USB لا يعمل بعد النوم | USB mapping ناقص | أنشئ خريطة USB. |
| NVRAM لا يُحفظ | PMC/AWAC غير صحيح | راجع SSDT-PMC وSSDT-AWAC. |

## 8. هل تحتاج كل هذه الجداول؟

لا. ابدأ بالحد الأدنى:

1. `SSDT-PLUG` (Intel) أو `SSDT-CPUR` (AMD B550).
2. `SSDT-EC-USBX` (مكتبي) أو `SSDT-EC` + `SSDT-USBX` (لابتوب).
3. أضف `SSDT-AWAC`/`SSDT-PMC`/`SSDT-RHUB` فقط إذا كان SSDTTime يقول إنها مطلوبة أو إذا ظهرت مشكلة.
4. أضف جداول اللابتوب (PNLF/XOSI/HPET) حسب الحاجة.

كل جدول إضافي هو احتمال خطأ إضافي. لا تضع «كل شيء» لمجرد أنك رأيت قائمة.

بعد ACPI، انتقل إلى [إعداد `config.plist`](efi-configuration.md) أو [إنشاء المثبت](installation-guide.md).
