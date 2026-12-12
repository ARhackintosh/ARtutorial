---
comments: true
description: أرشيف صفحات دليل الهاكنتوش القديمة المبنية على Big Sur وOpenCore 0.7.2، مع روابطها وسبب أرشفتها.
---

# الأرشيف

هذه الصفحات جزء من الإصدارات السابقة للدليل، وكانت مبنية على **macOS 11 Big Sur** و**OpenCore 0.7.2**. نحتفظ بها لأنها قد تفيد من يستخدم إصدارات أقدم، لكنها **ليست مرجعًا لـmacOS 26 Tahoe**.

!!! danger "لا تستخدم إعدادات الأرشيف مع Tahoe"
    `config.plist` القديم قد يبدو صالحًا، لكنه يفتقد مفاتيح جديدة أو يحتوي قيمًا لم تعد مناسبة. ابنِ إعدادك من `Sample.plist` الخاص بـOpenCore 1.0.8، واتبع [دليل الإعداد](efi-configuration.md).

## 1. لماذا أرشفنا هذه الصفحات؟

- محتواها يصف OpenCore 0.7.2 وBig Sur، وليس Tahoe.
- بعض الصور والروابط القديمة قد لا تعمل.
- بعض الإعدادات (مثل `XhciPortLimit`) لم تعد موصى بها.
- قائمة الكيكستات والأدوات تغيرت.
- الحفاظ عليها يساعد من يريد تثبيت إصدار أقدم، لكن خلطها مع الدليل الحديث يسبب أخطاء.

## 2. صفحات الشرح القديمة

| الصفحة | المحتوى | ملاحظة |
| :--- | :--- | :--- |
| [نقل ملفات OpenCore](EFI-setup/Opencore.md) | بنية EFI القديمة وحذف الملفات غير الضرورية. | يعتمد 0.7.2. |
| [اختيار الكيكستات](EFI-setup/gathering-kexts.md) | قائمة كيكستات Big Sur. | استخدم [دليل الكيكستات](kexts-guide.md) بدلًا منه. |
| [ACPI](EFI-setup/ACPI.md) | شرح ACPI وSSDT القديم. | استخدم [دليل ACPI](acpi-guide.md). |
| [الكونفق](EFI-setup/config.md) | إعداد `config.plist` القديم. | استخدم [إعداد الكونفق](efi-configuration.md). |
| [الإقلاع](Installation/booting.md) | إعدادات BIOS والإقلاع. | استخدم [إعدادات BIOS](bios-settings.md). |
| [بعد التثبيت](Installation/post-install.md) | خطوات ما بعد التثبيت. | استخدم [ما بعد التثبيت](post-installation.md). |
| [مثبت Big Sur](making-installer/Big-sur.md) | إنشاء فلاشة Big Sur. | استخدم [دليل المثبت](installation-guide.md). |
| [مثبت Catalina أو أقدم](making-installer/Catalina-or-older.md) | إنشاء فلاشة Catalina وما قبلها. | تاريخي فقط. |

## 3. إعدادات مرجعية قديمة

هذه الملفات كانت تُستخدم كأمثلة `config.plist` لكل جيل. احتفظنا بها للمقارنة، لكنها **ليست جاهزة لـTahoe**.

### Intel مكتبي

- [الجيل الثالث](config-setup/desktop/3rd-gen.md)
- [الجيل الرابع والخامس](config-setup/desktop/4th-gen.md)
- [الجيل السادس](config-setup/desktop/6th-gen.md)
- [الجيل السابع](config-setup/desktop/7th-gen.md)
- [الجيل الثامن والتاسع](config-setup/desktop/8th-gen.md)
- [الجيل العاشر](config-setup/desktop/10th-gen.md)
- [AMD Ryzen](config-setup/desktop/AMD.md)

### Intel لابتوب

- [الجيل الثالث](config-setup/laptops/3rd-gen.md)
- [الجيل الرابع](config-setup/laptops/4th-gen.md)
- [الجيل الخامس](config-setup/laptops/5th-gen.md)
- [الجيل السادس](config-setup/laptops/6th-gen.md)
- [الجيل السابع](config-setup/laptops/7th-gen.md)
- [الجيل الثامن](config-setup/laptops/8th-gen.md)
- [الجيل التاسع وComet Lake](config-setup/laptops/9th-gen.md)
- [Ice Lake](config-setup/laptops/ice-lake.md)

!!! warning "أجيال غير مدعومة في Tahoe"
    إعدادات الجيل الثالث والرابع والخامس والسادس والسابع لا تعني أن العتاد يعمل على Tahoe. راجع [التوافق](compatibility.md) أولًا؛ معظم هذه الأجيال تحتاج كرت شاشة منفصلًا، وبعضها لا يدعم AVX2.

## 4. خريطة الانتقال

| الموضوع القديم | الصفحة الحديثة |
| :--- | :--- |
| تجهيز EFI | [OpenCore](opencore-guide.md) |
| الكيكستات | [الكيكستات](kexts-guide.md) |
| ACPI | [ACPI](acpi-guide.md) |
| الكونفق | [إعداد `config.plist`](efi-configuration.md) |
| BIOS | [إعدادات BIOS](bios-settings.md) |
| إنشاء المثبت | [إنشاء المثبت](installation-guide.md) |
| التثبيت | [إنشاء المثبت والتثبيت](installation-guide.md#install) |
| ما بعد التثبيت | [ما بعد التثبيت](post-installation.md) |
| التحديثات | [تحديثات macOS](macos-updates.md) |
| حل المشاكل | [استكشاف الأخطاء](troubleshooting.md) |

## 5. روابط قديمة قد لا تعمل

بعض الصفحات القديمة تحتوي روابط إلى `forum.هاكنتوش.com` أو `هاكنتوش.com`. قد تكون هذه الروابط معطلة أو تغيّر نطاقها. استخدم المصادر الحديثة في [صفحة المصادر](sources.md) بدلًا منها.

## 6. هل تريد استخدام إصدار أقدم؟

إذا كان جهازك لا يدعم Tahoe وتريد Big Sur أو Monterey:

1. استخدم إصدار OpenCore المناسب لذلك الإصدار، وليس بالضرورة 1.0.8.
2. لا تخلط كيكستات Tahoe مع إعدادات Big Sur.
3. اقرأ دليل Dortania الخاص بالإصدار القديم.
4. توقع أن بعض الأدوات والروابط لم تعد تعمل.

هذا الدليل يركز على Tahoe. الأرشيف موجود للرجوع، وليس كمسار مدعوم.

## 7. تنظيف الأرشيف مستقبلًا

لا نحذف صفحات الأرشيف إلا بعد:

1. التأكد من عدم وجود روابط داخلية إليها.
2. نقل أي معلومة مفيدة إلى الصفحات الحديثة.
3. توثيق سبب الحذف في سجل التغييرات.

إذا وجدت صفحة أرشيفية مفيدة لكنها غير مربوطة، أضف رابطًا لها هنا بدلًا من حذفها.
