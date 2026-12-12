---
comments: true
description: مصادر دليل الهاكنتوش العربية، إصدارات OpenCore والكيكستات مع تواريخ التحقق، وما لم يتم التحقق منه.
---

# المصادر

هذه الصفحة توثق من أين جاءت المعلومات، ومتى تم التحقق منها، وما الذي لم نتمكن من تأكيده. الهدف ليس سرد روابط فقط، بل تمكينك من التحقق بنفسك عندما تتغير الإصدارات.

!!! info "آخر تحقق شامل"
    **12 ديسمبر 2026**. الإصدارات أدناه مأخوذة من GitHub Releases الرسمية. قد تتغير في أي وقت؛ تحقق من الروابط قبل التنزيل.

## 1. حالة الإصدارات

| المكوّن | الإصدار الموثق | تاريخ الإصدار | المصدر |
| :--- | :--- | :--- | :--- |
| OpenCore | **1.0.8** | 2026-09-27 | [OpenCorePkg Releases](https://github.com/acidanthera/OpenCorePkg/releases) |
| Lilu | **1.7.2** | 2026-03-20 | [Lilu Releases](https://github.com/acidanthera/Lilu/releases) |
| WhateverGreen | **1.7.1** | 2026-09-27 | [WhateverGreen Releases](https://github.com/acidanthera/WhateverGreen/releases) |
| VirtualSMC | **1.3.8** | 2026-09-27 | [VirtualSMC Releases](https://github.com/acidanthera/VirtualSMC/releases) |
| AppleALC | **1.9.8** | 2026-09-27 | [AppleALC Releases](https://github.com/acidanthera/AppleALC/releases) |
| RestrictEvents | **1.1.6** | 2025-07-07 | [RestrictEvents Releases](https://github.com/acidanthera/RestrictEvents/releases) |
| NVMeFix | **1.1.3** | 2025-07-07 | [NVMeFix Releases](https://github.com/acidanthera/NVMeFix/releases) |
| IntelMausi | **1.0.8** | 2024-12-03 | [IntelMausi Releases](https://github.com/acidanthera/IntelMausi/releases) |
| FeatureUnlock | **1.1.8** | 2025-07-07 | [FeatureUnlock Releases](https://github.com/acidanthera/FeatureUnlock/releases) |
| itlwm | **2.3.0** | 2024-06-09 | [itlwm Releases](https://github.com/OpenIntelWireless/itlwm/releases) |
| AppleBCMWLANCompanion | **1.1.0** | 2025-11-21 | [AppleBCMWLANCompanion](https://github.com/0xFireWolf/AppleBCMWLANCompanion/releases) |
| iBridged | **1.0.1** | 2025-07-18 | [iBridged Releases](https://github.com/Carnations-Botanica/iBridged/releases) |
| NullMoth NVIDIA Driver | **3.4.1** | 2026-12-09 | [nvidia-macos-driver Releases](https://github.com/nullmoth/nvidia-macos-driver/releases) |
| OCLP (مستقر) | **2.5.1** | 2026-09-19 | [OCLP Releases](https://github.com/dortania/OpenCore-Legacy-Patcher/releases) |
| OCLP (Tahoe) | **3.0.0-rc.5** | 2026-10-28 | إصدار تجريبي، غير مخصص للهاكنتوش |

!!! warning "OCLP ليس جزءًا من دليلنا"
    نذكر OCLP فقط للتوضيح والتفريق. لا تستخدم إصداراته التجريبية أو Root Patches على هاكنتوش.

## 2. المصادر الأساسية

### Dortania

- [OpenCore Install Guide](https://dortania.github.io/OpenCore-Install-Guide/) — الدليل المرجعي لإعداد OpenCore.
- [macOS 26 Tahoe](https://dortania.github.io/OpenCore-Install-Guide/extras/tahoe.html) — قيود Tahoe، الصوت، Wi-Fi، OTA، وSMBIOS.
- [Prerequisites](https://dortania.github.io/OpenCore-Install-Guide/prerequisites.html) — المتطلبات العامة.
- [GPU Buyers Guide](https://dortania.github.io/GPU-Buyers-Guide/) — توافق كروت الشاشة.
- [Config.plist Guides](https://dortania.github.io/OpenCore-Install-Guide/config.plist/) — إعدادات كل جيل.
- [SMBIOS](https://dortania.github.io/OpenCore-Install-Guide/config.plist/#smbios) — اختيار SMBIOS.
- [Installer Creation](https://dortania.github.io/OpenCore-Install-Guide/installer-guide/) — إنشاء المثبت.
- [OpenCore Post-Install](https://dortania.github.io/OpenCore-Post-Install/) — ما بعد التثبيت.

### Acidanthera

- [OpenCorePkg](https://github.com/acidanthera/OpenCorePkg) — المحمّل والوثائق (`Docs/Configuration.pdf`).
- [Lilu](https://github.com/acidanthera/Lilu) — إطار الباتشات.
- [VirtualSMC](https://github.com/acidanthera/VirtualSMC) — محاكاة SMC.
- [WhateverGreen](https://github.com/acidanthera/WhateverGreen) — تصحيحات GPU.
- [AppleALC](https://github.com/acidanthera/AppleALC) — الصوت، مع [قائمة الكودكات](https://github.com/acidanthera/AppleALC/wiki/Supported-codecs).
- [RestrictEvents](https://github.com/acidanthera/RestrictEvents) — تحديثات OTA وأحداث النظام.
- [NVMeFix](https://github.com/acidanthera/NVMeFix) — إدارة طاقة NVMe.
- [OcBinaryData](https://github.com/acidanthera/OcBinaryData) — Drivers وموارد OpenCore.

### AMD

- [AMD-OSX/AMD_Vanilla](https://github.com/AMD-OSX/AMD_Vanilla) — باتشات AMD الأصلية.
- [AMD OSX Forum](https://forum.amd-osx.com/) — تقارير مجتمعية (تحقق من التاريخ).

### أدوات CorpNewt

- [ProperTree](https://github.com/corpnewt/ProperTree) — تحرير `config.plist`.
- [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) — توليد SMBIOS.
- [SSDTTime](https://github.com/corpnewt/SSDTTime) — توليد SSDT.
- [MountEFI](https://github.com/corpnewt/MountEFI) — تركيب قسم EFI.
- [USBMap](https://github.com/corpnewt/USBMap) — خريطة USB.

### الشبكة واللابتوب

- [USBToolBox](https://github.com/USBToolBox/tool) — خريطة USB من Windows/macOS.
- [itlwm / HeliPort](https://github.com/OpenIntelWireless/itlwm) — Wi-Fi Intel.
- [IntelBluetoothFirmware](https://github.com/OpenIntelWireless/IntelBluetoothFirmware) — Bluetooth Intel.
- [VoodooPS2](https://github.com/acidanthera/VoodooPS2) — كيبورد/لمس PS/2.
- [VoodooI2C](https://github.com/VoodooI2C/VoodooI2C) — لمس I2C.
- [ECEnabler](https://github.com/1Revenger1/ECEnabler) — قراءة EC.
- [YogaSMC](https://github.com/zhen-zen/YogaSMC) — ميزات Lenovo.

### Apple

- [Apple Support](https://support.apple.com/) — متطلبات macOS الرسمية وتوافق أجهزة Mac.
- [Apple Security Releases](https://support.apple.com/en-us/100100) — تحديثات الأمان.
- [OpenCore Legacy Patcher](https://github.com/dortania/OpenCore-Legacy-Patcher) — مرجع للتفريق فقط.

### NullMoth

- [NVIDIA Driver for macOS](https://github.com/nullmoth/nvidia-macos-driver) — تعريف طرف ثالث تجريبي لكرت NVIDIA Turing وما بعده على Sequoia/Tahoe. راجع [دليل NVIDIA](nvidia-gpu.md).
- [الإصدارات](https://github.com/nullmoth/nvidia-macos-driver/releases) — آخر إصدار موثق هنا **3.4.1** (9 ديسمبر 2026).
- [توثيق دعم الكروت](https://github.com/nullmoth/nvidia-macos-driver/blob/main/docs/CARD-SUPPORT.md) — يوضح أن التحقق الفعلي محدود.

## 3. ادعاءات Tahoe ومستوى الثقة

| الادعاء | المصدر | الثقة |
| :--- | :--- | :---: |
| macOS 26 Tahoe آخر إصدار يدعم Intel | Dortania Tahoe + Apple | عالية |
| macOS 27 لا يدعم Intel | Apple / تقارير الإصدار | عالية |
| OpenCore 1.0.5 الحد الأدنى لـTahoe | Dortania Tahoe | عالية |
| Lilu 1.7.2 يصلح تعطل AMD على macOS 26 | ملاحظات إصدار Lilu | عالية |
| AppleHDA أُزيل من macOS 26 | Dortania Tahoe | عالية |
| OTA يحتاج RestrictEvents + `revpatch=sbvmm` + `SecureBootModel=Disabled` | Dortania Tahoe | عالية |
| FileVault غير موصى به على Tahoe Hackintosh | ممارسة مجتمعية + قيود استعادة النظام | متوسطة |
| WhateverGreen يعاني من connector patching مع AMD على Tahoe | Dortania Tahoe | متوسطة–عالية |
| `AppleBCMWLANCompanion` يعيد دعم Broadcom جزئيًا | المستودع + Dortania | متوسطة |
| NullMoth 3.4.1 يشغّل NVIDIA Turing+ على Tahoe | README + إصدارات المشروع | متوسطة (تجريبي) |
| AVX2 مطلوب لـVentura+ | Dortania + توثيق Apple | عالية |
| دعم iGPU في Tahoe يقتصر عمليًا على Coffee Lake/Comet Lake | Dortania + SMBIOS | متوسطة–عالية |
| آخر تحديث Tahoe هو 26.7.3 (9 نوفمبر 2026) | [Apple Security 26.7.3](https://support.apple.com/en-us/149719) | عالية |
| Ryzen 7000/9000 يحتاج باتش IOPCIFamily | AMD Vanilla README | عالية |
| Navi 22 غير مدعوم أصلاً وNootRX غير مكتمل | GPU Buyers Guide | متوسطة |

## 4. ما لم نتحقق منه

نذكر هذه النقاط صراحةً لأنها قد تتغير أو تعتمد على جهازك:

- **توافق طراز لابتوب محدد:** لا توجد قائمة رسمية شاملة. أمثلة مثل ThinkPad T480 أو XPS 13 هي نقاط بداية، وليست ضمانًا.
- **I225/I226 Ethernet:** بعض الإصدارات تحتاج كيكستًا مجتمعيًا أو إعدادًا خاصًا. لم نتحقق من كل لوحة.
- **كروت Broadcom مع `AppleBCMWLANCompanion`:** النتائج تختلف حسب الشريحة وإصدار firmware. المشروع يدعم عمليًا BCM43602/BCM4350، وآخر إصدارات Tahoe المختبرة في README هي 26.0–26.1.
- **NullMoth NVIDIA:** التحقق الفعلي أساسًا على RTX 5060، وبقية عائلات Turing/Ampere/Ada «قيد الانتظار». لم نتحقق من عمله على Tahoe 26.7.3 ولا مع `MacPro7,1`.
- **spoof كروت Navi 21/23:** يعمل لدى بعض المستخدمين، لكنه ليس مطلوبًا أو مضمونًا لكل طراز.
- **أداء AMD في تطبيقات معينة:** تقارير Adobe/Blender تتغير مع الإصدارات. لا نضمن سلوكًا محددًا.
- **CPUFriend وإصداره:** لم نثبت رقم إصدار محددًا في هذا الدليل.
- **التحديثات الأمنية الفرعية لـTahoe:** رقم `26.7.3` هو آخر إصدار وقت المراجعة، لكنه قد يتغير. تحقق من `sw_vers` أو Software Update.
- **دعم Thunderbolt:** يعتمد على اللوحة والـSSDT، ولم نغطِّ كل الحالات.
- **بعض قيم framebuffer للابتوبات:** تحتاج مطابقة دقيقة للجهاز؛ لا نقدم قيمًا عشوائية.

## 5. كيف تتحقق من الإصدارات بنفسك؟

### من GitHub API

```bash
curl -s https://api.github.com/repos/acidanthera/OpenCorePkg/releases/latest \
  | grep -E '"tag_name"|"published_at"'
```

### من Terminal على macOS

```bash
sw_vers
system_profiler SPSoftwareDataType
```

### من OpenCore

```bash
nvram 4D1EDE05-38C7-4A6A-9CC6-4BCCA8B38C14:OC_VERSION
```

أو راجع ملف `EFI/OC/OpenCore.efi` وتاريخ نسخه.

### من داخل النظام

```bash
kextstat | grep -v com.apple
```

## 6. سياسة التحديث

- كل معلومة إصدار في هذا الدليل مرتبطة بتاريخ تحقق.
- عند تحديث OpenCore أو كيكست، حدّث الجدول أعلاه والصفحة ذات الصلة.
- لا نضيف باتشًا أو إعدادًا بدون مصدر.
- لا نعتبر إصدارًا تجريبيًا (pre-release) مستقرًا.
- لا نخلط بين OpenCore وOCLP.

## 7. مصادر عربية

المحتوى العربي في هذا المجال محدود، وكثير منه قديم. إذا استخدمت شرحًا عربيًا أو فيديو:

1. تحقق من تاريخ النشر.
2. تحقق من إصدار OpenCore وmacOS المستخدم.
3. لا تنسخ `config.plist` جاهزًا من جهاز آخر.
4. قارن أي خطوة مع مصدر إنجليزي محدث.

هذا الدليل نفسه ليس بديلًا عن الوثائق الرسمية. هو محاولة لتنظيمها بالعربية مع توضيح القيود.

## 8. الإبلاغ عن خطأ

إذا وجدت معلومة قديمة أو رابطًا معطلًا:

- افتح Issue في [مستودع المشروع](https://github.com/ARhackintosh/ARtutorial).
- اذكر الصفحة والمصدر البديل وتاريخ التحقق.
- لا ترفق بيانات SMBIOS أو EFI كاملًا.
- أرفق مواصفات الابتوب كاملة أو الجهاز الخاص بك.
- آخر التغييرات التي قمت بها فعليًا على الابتوب أو الجهاز قبل وقوع المشكلة.
