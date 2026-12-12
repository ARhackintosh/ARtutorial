---
comments: true
description: دليل الهاكنتوش على معالجات AMD Ryzen مع Tahoe: باتشات AMD Vanilla، الإعدادات، كروت الشاشة، والقيود.
---

# دليل AMD

معالجات AMD Ryzen تعمل على macOS عبر باتشات **AMD Vanilla**، وهي باتشات Kernel تسمح للنظام بالعمل على معالجات 15h/16h/17h/19h. النتيجة ليست مطابقة لتجربة Intel: بعض البرامج لا تعمل، وبعض الميزات غير مستقرة. هذه الصفحة تشرح ما تحتاجه لـTahoe.

!!! warning "AMD ≠ Intel"
    لا تفترض أن إعدادات Intel ستعمل كما هي. AMD تحتاج باتشات إضافية، `ProvideCurrentCpuInfo=true`، وكرت شاشة AMD منفصل. لا يوجد iGPU مدعوم.

## 1. المدعوم وغير المدعوم

| الفئة | Tahoe | ملاحظات |
| :--- | :---: | :--- |
| Ryzen 1000/2000/3000 (Zen/Zen+/Zen2) | ✅ | المسار الأكثر توثيقًا. |
| Ryzen 5000 (Zen 3) | ✅ | يعمل مع باتشات حديثة. |
| Ryzen 7000/9000 (Zen 4/5) | ⚠️ | يحتاج باتش IOPCIFamily؛ تحقق من AMD Vanilla. |
| Threadripper | ⚠️ | إعدادات لوحة حساسة؛ TRX40 لها ملاحظات خاصة. |
| APU مع Radeon Graphics | ❌ | iGPU غير مدعوم. |
| FX / Bulldozer (15h) | ❌* | الباتشات تذكره نظريًا، لكن AVX2 يمنع Tahoe عمليًا. |
| لابتوب AMD | ❌ | غير مدعوم. |

## 2. المتطلبات

- OpenCore 1.0.8 (الباتشات تحتاج 0.7.1+).
- Lilu **1.7.2+** (يصلح تعطل AMD على macOS 26).
- VirtualSMC 1.3.8+.
- باتشات [AMD Vanilla](https://github.com/AMD-OSX/AMD_Vanilla) كاملة.
- `ProvideCurrentCpuInfo = True`.
- كرت AMD مدعوم (Polaris/Vega/Navi 21/23).
- SMBIOS `MacPro7,1`.
- `AppleMCEReporterDisabler.kext` غالبًا.

## 3. الباتشات

### ما هي؟

ملف `patches.plist` يحتوي إدخالات `Kernel -> Patch` الجاهزة. تنسخها إلى `config.plist` كما هي، ثم تعدّل **قيمة `Replace` فقط** في باتشات عدد الأنوية.

### الخطوات

1. نزّل AMD Vanilla (Code → Download ZIP).
2. افتح `patches.plist` في ProperTree.
3. افتح `config.plist` بجانبه.
4. انسخ كل إدخالات `Kernel -> Patch` (أو استوردها) إلى `config.plist`.
5. تأكد من `Kernel -> Quirks -> ProvideCurrentCpuInfo = True`.
6. عدّل باتش `algrey - Force cpuid_cores_per_package` المناسب لإصدار macOS لديك.

### تعديل عدد الأنوية

يحتوي `patches.plist` على **أربعة** باتشات باسم:

```text
algrey - Force cpuid_cores_per_package
```

كل واحد منها مخصص نطاق إصدارات مختلف. قيمة `Find` لا تتغير؛ عدّل `Replace` فقط:

| نطاق macOS | `Find` (لا تغيّره) | `Replace` بعد التعديل |
| :--- | :--- | :--- |
| 10.13–10.14 | `C1E81A000000` | `B8 <cores> 000000` |
| 10.15–11 | `C1E81A000000` | `BA <cores> 000000` |
| 12.0–13.2 | `C1E81A000000` | `BA <cores> 000090` |
| 13.3+ (ويشمل Tahoe 26) | `C1E81A0000` | `BA <cores> 0000` |

`<cores>` هو عدد الأنوية بايتين بالنظام الست عشري. إذا كنت تستخدم Tahoe فقط، فعدّل الباتش الرابع (13.3+)؛ الباتشات الأخرى لا تؤثر لأن لكل منها `MinKernel`/`MaxKernel` خاصًا به. لا تنسخ `Find` من صف إلى آخر؛ القيم أعلاه مأخوذة من `patches.plist` الرسمي.

أمثلة لمعالج بـ8 أنوية:

| نطاق macOS | `Replace` |
| :--- | :--- |
| 10.13–10.14 | `B80800000000` |
| 10.15–11 | `BA0800000000` |
| 12.0–13.2 | `BA0800000090` |
| 13.3+ | `BA08000000` |

| عدد الأنوية الفعلية | قيمة `Replace` لـ13.3+ |
| :--- | :--- |
| 4 | `BA04000000` |
| 6 | `BA06000000` |
| 8 | `BA08000000` |
| 12 | `BA0C000000` |
| 16 | `BA10000000` |
| 24 | `BA18000000` |
| 32 | `BA20000000` |

استخدم **عدد الأنوية الفعلية**، لا عدد الخيوط (Threads). مثال: Ryzen 5 5600X له 6 أنوية و12 خيطًا، استخدم `06`.

!!! danger "لا تستخدم عدد الخيوط"
    استخدام 12 بدل 6 سيمنع الإقلاع أو يسبب تعطلًا. راجع مواصفات المعالج من الشركة.

### Zen 4

- باتش IOPCIFamily مفعّل افتراضيًا في `patches.plist`.
- لا تعطّله على Ryzen 7000.
- نفس الباتش يساعد لوحات MSI A520/B550/X570 على الإقلاع منذ Monterey.

### TRX40

- باتشا `mtrr_update_action - fix PAT` غير مطلوبين على TRX40.
- تعطيلهما قد يحسّن أداء كرت الشاشة.
- اختبر من فلاشة USB قبل تطبيق التغيير على القرص الداخلي.

### PAT patch

يوجد خياران:

- **Algrey:** يعمل مع كل كروت الشاشة، دون تحسين أداء.
- **Shaneee:** يحسّن أداء كروت AMD، لكنه قد يمنع إقلاع NVIDIA ويسبب مشاكل صوت HDMI/DP.

لا تفعّل الاثنين معًا. لـTahoe، ابدأ بـAlgrey.

## 4. إعدادات `config.plist`

### Kernel

| المفتاح | القيمة |
| :--- | :---: |
| `Emulate -> DummyPowerManagement` | **True** |
| `Quirks -> ProvideCurrentCpuInfo` | **True** |
| `Quirks -> PanicNoKextDump` | True |
| `Quirks -> PowerTimeoutKernelPanic` | True |
| `Quirks -> XhciPortLimit` | False |
| `Quirks -> AppleXcpmCfgLock` | False |
| `Quirks -> DisableIoMapper` | True إذا كان VT-d مفعّلًا |

### Booter

| المفتاح | القيمة |
| :--- | :---: |
| `DevirtualiseMmio` | False (إلا TRx40) |
| `RebuildAppleMemoryMap` | True |
| `SetupVirtualMap` | False* |
| `SyncRuntimePermissions` | True |

\* False على B550/A520/TRx40، وبعض لوحات B450/X470/X570 المحدثة. إذا توقّف الإقلاع مبكرًا، جرّب العكس.

### DeviceProperties

- احذف أي إدخال لـiGPU.
- لا تحتاج `layout-id` عادةً؛ استخدم `alcid=XX`.
- كرت AMD المنفصل يعمل دون خصائص إضافية في الغالب.

### SMBIOS

| الخيار | ملاحظة |
| :--- | :--- |
| `MacPro7,1` | **الموصى به** لـTahoe. |
| `iMacPro1,1` | لا يوجد في قائمة SMBIOS المدعومة لـTahoe؛ لا تستخدمه. |

### Kexts

- `AppleMCEReporterDisabler.kext` لمنع تعطل AppleMCEReporter مع `MacPro7,1`.
- `RestrictEvents.kext` (لـOTA وأحداث النظام).
- `NVMeFix.kext` إن كان لديك NVMe غير Apple.
- لا تضع `SMCProcessor`/`SMCSuperIO`؛ فهي لا تعمل على AMD.

## 5. BIOS للوحات AMD

| الإعداد | القيمة |
| :--- | :--- |
| Above 4G Decoding | **Enabled** |
| Resizable BAR / SAM | **Disabled** |
| CSM | **Disabled** |
| IOMMU | **Disabled** مبدئيًا |
| SATA | AHCI |
| Secure Boot | Disabled |
| Fast Boot | Disabled |
| XMP/EXPO | Default أثناء التثبيت |

إذا لم يوجد Above 4G، أضف `npci=0x2000` إلى `boot-args`. إذا توقّف الإقلاع عند `PCI Configuration Begin`، جرّب `npci=0x3000`.

## 6. كرت الشاشة

| الكرت | الحالة | ملاحظات |
| :--- | :---: | :--- |
| RX 460/470/480/570/580/590 | ✅ | تجنب 580 2048SP و590 GME. |
| RX Vega 56/64، Radeon VII | ✅ | — |
| RX 5500/5600/5700 | ✅ | `agdpmod=pikera` غالبًا. |
| RX 6600/6600 XT/6650 XT | ✅ | 6650 XT قد يحتاج spoof. |
| RX 6800/6800 XT/6900 XT/6950 XT | ✅ | بعض الطرازات تحتاج spoof. |
| RX 6700/6750 | ⚠️ | NootRX غير مكتمل. |
| RX 7000 | ❌ | غير مدعوم. |

### WhateverGreen <a id="whatevergreen"></a>

على Tahoe، WhateverGreen 1.7.1 يعاني من مشاكل connector patching مع AMD. إذا حدث:

- Kernel Panic عند الإقلاع.
- شاشة سوداء.
- تعطل في تعريف AMD.

فجرّب إزالة `WhateverGreen.kext`. إذا كنت تحتاج `agdpmod=pikera`، طبّق باتش AGDP يدويًا تحت `Kernel -> Patch` وفق مصدر موثوق. لا تخترع باتشًا.

!!! danger "لا تزيل WhateverGreen قبل اختبار فلاشة بديلة"
    احتفظ بنسخة EFI تعمل مع WhateverGreen. إذا فشل الإقلاع بدونه، يمكنك العودة.

## 7. القيود

- **Adobe:** بعض تطبيقات Adobe تحتاج باتشات أو لا تعمل بسبب تعليمات Intel.
- **الأنظمة الوهمية:** macOS لا يدعم AMD-V؛ الأداء قد يكون سيئًا أو غير متاح.
- **Blender/DaVinci:** تقارير عن مشاكل استقرار.
- **صوت USB:** قد يكون غير مستقر مع بعض الأجهزة.
- **النوم:** قد يحتاج ضبطًا إضافيًا.
- **الأمان:** SIP وFileVault لهم قيود على AMD؛ لا تفعّل FileVault على Tahoe.

## 8. قائمة تحقق

- [ ] AMD Vanilla patches مضافة كاملة.
- [ ] `ProvideCurrentCpuInfo = True`.
- [ ] `DummyPowerManagement = True`.
- [ ] عدد الأنوية صحيح في باتش إصدار macOS المستخدم.
- [ ] `SetupVirtualMap` مناسب للوحة.
- [ ] `MacPro7,1`.
- [ ] `AppleMCEReporterDisabler.kext`.
- [ ] كرت AMD مدعوم.
- [ ] `agdpmod=pikera` عند الحاجة.
- [ ] فلاشة EFI احتياطية.

راجع [AMD Vanilla](https://github.com/AMD-OSX/AMD_Vanilla) لأحدث الباتشات، و[استكشاف الأخطاء](troubleshooting.md) عند التعطل.
