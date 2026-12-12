---
comments: true
description: دليل عربي شامل لتثبيت macOS 26 Tahoe على أجهزة Intel وAMD باستخدام OpenCore، مع تغطية اللابتوبات والتحديثات وحل المشاكل.
---

# دليل الهاكنتوش بالعربي

<div align="center" markdown>

<img src="img/artutorial-logo.webp" alt="ARtutorial" style="width: 180px; max-width: 40%;" loading="lazy">

**دليل عملي لتثبيت macOS 26 Tahoe على أجهزة Intel وAMD**

مبني على **OpenCore {{ oc.version }}** — آخر مراجعة: **ديسمبر 2026**

[:material-rocket-launch: ابدأ من هنا](start.md){ .md-button .md-button--primary }
[:material-format-list-checks: تحقق من التوافق](compatibility.md){ .md-button }
[:material-lifebuoy: حل المشاكل](troubleshooting.md){ .md-button }

</div>

!!! danger "تحذير أساسي"
    تثبيت نظام غير رسمي على عتاد غير مدعوم قد يؤدي إلى **فقدان البيانات** أو تعطّل الإقلاع أو تلف تثبيت Windows. خذ نسخة احتياطية كاملة من كل الأقراص المهمة، واحتفظ بفلاشة إقلاع تعمل. لا تستخدم هذا الدليل على جهاز يحتوي بياناتك الوحيدة.

## حالة الإصدارات

| المكوّن | الإصدار المدعوم | ملاحظة |
| :--- | :--- | :--- |
| macOS | **26 Tahoe** | آخر إصدار كبير يدعم معالجات Intel |
| OpenCore | **1.0.8** | صدر في 27 سبتمبر 2026 |
| الحد الأدنى لـ Tahoe | OpenCore 1.0.5 | الإصدارات الأقدم لا تُقلع Tahoe بشكل موثوق |
| Lilu | **1.7.2** | يصلح تعطل AMD على macOS 26 |
| macOS 27 | غير مدعوم | لا يوجد Hackintosh رسمي لـ Golden Gate |

!!! info "لماذا Tahoe تحديدًا؟"
    macOS 26 Tahoe هو آخر إصدار من macOS يدعم أجهزة Intel. macOS 27 Golden Gate انتقل بالكامل إلى Apple Silicon، لذلك لا يوجد مسار هاكنتوش موثوق له. إذا كنت تخطط لمشروع طويل الأمد، فاعتبر Tahoe نهاية الطريق على عتاد Intel.

## ماذا تريد أن تفعل؟

<div class="grid cards" markdown>

- :material-clipboard-check: **أريد معرفة إن كان جهازي مدعومًا**

    ---

    راجع جداول المعالجات وكروت الشاشة والواي فاي والصوت قبل تحميل أي ملف.

    [:octicons-arrow-left-24: دليل التوافق](compatibility.md)

- :material-usb-flash-drive: **أريد تجهيز فلاشة التثبيت**

    ---

    إنشاء مثبت macOS من macOS أو Windows أو Linux، مع ملف EFI الجاهز.

    [:octicons-arrow-left-24: إنشاء المثبت](installation-guide.md)

- :material-cog: **أريد بناء EFI من الصفر**

    ---

    OpenCore، الكيكستات، SSDT، و`config.plist` بالتفصيل.

    [:octicons-arrow-left-24: دليل OpenCore](opencore-guide.md) · [:octicons-arrow-left-24: إعداد الكونفق](efi-configuration.md)

- :material-cpu-64-bit: **لدي جهاز Intel**

    ---

    إعدادات الجيل الثامن والتاسع والعاشر، وتسريع الرسوميات والصوت.

    [:octicons-arrow-left-24: دليل Intel](intel-guide.md)

- :material-amd: **لدي جهاز AMD Ryzen**

    ---

    باتشات AMD Vanilla، إعدادات اللوحة، وقيود النظام.

    [:octicons-arrow-left-24: دليل AMD](amd-guide.md)

- :material-laptop: **لدي لابتوب**

    ---

    اللمس، البطارية، السطوع، الكيبورد، وتعطيل كرت الشاشة المنفصل.

    [:octicons-arrow-left-24: دليل اللابتوب](laptop-guide.md)

</div>

## خريطة الدليل

| المرحلة | الصفحات |
| :--- | :--- |
| **1. التحضير** | [البداية](start.md) · [التوافق](compatibility.md) · [إعدادات BIOS](bios-settings.md) |
| **2. بناء EFI** | [OpenCore](opencore-guide.md) · [الكيكستات](kexts-guide.md) · [ACPI](acpi-guide.md) · [config.plist](efi-configuration.md) |
| **3. التثبيت** | [إنشاء المثبت](installation-guide.md) · [Intel](intel-guide.md) · [AMD](amd-guide.md) · [NVIDIA (تجريبي)](nvidia-gpu.md) · [لابتوب](laptop-guide.md) |
| **4. ما بعد التثبيت** | [الخطوات الأساسية](post-installation.md) · [تحديثات macOS](macos-updates.md) |
| **5. عند المشاكل** | [استكشاف الأخطاء](troubleshooting.md) · [المصطلحات](glossary.md) |
| **المراجع** | [المصادر](sources.md) · [الطريقة القديمة (Catalina أو أقدم)](legacy-installer.md) |

## مبادئ هذا الدليل

1. **الوضوح قبل الاختصار:** نشرح سبب كل خيار، لا نطلب منك نسخ ملفات بلا فهم.
2. **لا نخترع:** كل إصدار أو باتش موثق بمصدر، وما لم يُتحقق منه يُذكر صراحةً.
3. **النسخ الاحتياطي أولًا:** أي خطوة قد تغيّر الأقراص أو الـEFI تبدأ بتحذير ونسخة احتياطية.
4. **لا نخلط بين OpenCore وOCLP:** OpenCore هو محمّل الإقلاع الذي نستخدمه. OpenCore Legacy Patcher مشروع مختلف لأجهزة Mac الحقيقية.
5. **لا نعد بنظام «كامل»:** بعض الميزات (FileVault، صوت تماثلي، Wi-Fi قديم، تعريفات NVIDIA غير الرسمية) لا تعمل أو تعمل بشكل جزئي على Tahoe.

## تنبيهات Tahoe المهمة

!!! warning "قيود يجب معرفتها قبل البدء"
    - **FileVault:** لا يُنصح بتفعيله على الهاكنتوش في Tahoe؛ قد يسبب فشل إقلاع يصعب استرجاعه.
    - **الصوت التماثلي:** AppleHDA أُزيل من macOS 26، لذلك AppleALC لا يشغّل مكبرات الصوت أو منفذ السماعات التماثلي. HDMI/DP/USB audio يعمل. البديل VoodooHDA بجودة أقل.
    - **WhateverGreen وAMD:** توجد مشاكل connector patching على Tahoe. عند حدوث Kernel Panic متعلق بـAMD، قد يكون الحل إزالة WhateverGreen وتطبيق باتش AGDP يدويًا.
    - **تحديثات OTA:** تحتاج RestrictEvents مع `revpatch=sbvmm` و`SecureBootModel=Disabled`.
    - **واي فاي Broadcom:** الدعم الأصلي أُزيل منذ Sonoma. `AppleBCMWLANCompanion` يعيد الدعم جزئيًا لشرائح محددة (BCM43602/BCM4350)، وهو تجريبي ويتطلب VT-d وملفات firmware (لا يعمل على AMD).
    - **NVIDIA:** كروت Turing وما بعده (GTX 16/RTX 20–50) يمكن أن تعمل عبر تعريف NullMoth التجريبي، لكن التحقق الفعلي محدود جدًا. الكروت الأقدم بلا دعم.
    - **macOS 27:** لا يدعم أجهزة Intel، ولا يوجد دليل هاكنتوش لها.

## المساهمة

هذا المشروع مجتمعي. إذا وجدت خطأً أو معلومة قديمة، افتح Issue أو Pull Request مع المصدر وتاريخ التحقق. لا تحذف صفحات قديمة قبل نقلها إلى الأرشيف.

## المصادر الأساسية

- [Dortania OpenCore Install Guide](https://dortania.github.io/OpenCore-Install-Guide/)
- [Dortania: macOS 26 Tahoe](https://dortania.github.io/OpenCore-Install-Guide/extras/tahoe.html)
- [Acidanthera OpenCorePkg](https://github.com/acidanthera/OpenCorePkg)
- [AMD-OSX AMD Vanilla](https://github.com/AMD-OSX/AMD_Vanilla)
- [NullMoth NVIDIA Driver](https://github.com/nullmoth/nvidia-macos-driver) — تعريف NVIDIA تجريبي
- [CorpNewt Tools](https://github.com/corpnewt)

القائمة الكاملة مع تواريخ التحقق في [صفحة المصادر](sources.md).
