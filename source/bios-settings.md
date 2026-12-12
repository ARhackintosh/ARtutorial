---
comments: true
description: إعدادات BIOS/UEFI المطلوبة للهاكنتوش مع OpenCore، مشروحة خيارًا بخيار للمكتبي واللابتوب وAMD.
---

# إعدادات BIOS / UEFI

إعدادات اللوحة تؤثر على الإقلاع أكثر مما يتوقع الكثيرون. إذا كان `CFG Lock` مفعّلًا أو `Secure Boot` نشطًا أو `CSM` يعمل، فقد تفشل حتى مع EFI صحيح. ابدأ من هنا قبل تعديل `config.plist`.

!!! warning "قبل الدخول إلى BIOS"
    - افصل أي قرص يحتوي بيانات مهمة إن كنت غير متأكد من القرص الذي ستحذفه.
    - دوّن الإعدادات الحالية أو التقط صورًا؛ ستحتاجها للعودة.
    - حدّث BIOS إلى آخر إصدار مستقر من الشركة المصنعة **قبل** البدء، إلا إذا كانت اللوحة معروفة بمشاكل مع إصدار معين.
    - بعد تحديث BIOS قد تُعاد الإعدادات إلى الافتراضي؛ أعد ضبطها.

## 1. الإعدادات العامة

| الإعداد | القيمة المطلوبة | السبب |
| :--- | :--- | :--- |
| Fast Boot | **Disabled** | يمنع تهيئة USB وبعض الأجهزة قبل الإقلاع. |
| Secure Boot | **Disabled** | OpenCore غير موقّع بشهادة Apple. يمكن تفعيله لاحقًا عبر `SecureBootModel`، لكن ليس أثناء التثبيت. |
| CSM / Compatibility Support Module | **Disabled** | نريد إقلاع UEFI أصلي. CSM يسبب مشاكل في البطاقات والـGPU. |
| Boot Mode | **UEFI** | لا Legacy. |
| Above 4G Decoding | **Enabled** | ضروري لكروت AMD الحديثة ولأجهزة الذاكرة الكبيرة. |
| Re-Size BAR Support | **Disabled** | macOS لا يدعمه بشكل موثوق، وقد يسبب مشاكل مع كروت AMD. |
| VT-x | **Enabled** | مطلوب للمعالجات الافتراضية والأداء. |
| VT-d / IOMMU | **Disabled** أثناء التثبيت | يمكن تفعيله لاحقًا إذا كنت تستخدم `AppleBCMWLANCompanion` أو أجهزة افتراضية. |
| Hyper-Threading | **Enabled** | يفعّل SMT. |
| Execute Disable Bit (XD/NX) | **Enabled** | مطلوب لأمان النظام. |
| Intel SGX | **Disabled** | غير مستخدم وغير مدعوم. |
| Intel Platform Trust Technology (PTT) / TPM | **Disabled** | لا يستخدمه macOS. |
| Serial/COM Port | **Disabled** | يسبب تعارضات في بعض اللوحات. |
| Parallel Port | **Disabled** | غير مستخدم. |
| Network Stack / PXE | **Disabled** | يقلل وقت الإقلاع والمشاكل. |
| Wake on LAN | **Disabled** (مؤقتًا) | يمكن تفعيله بعد استقرار النوم. |
| Thunderbolt | **Disabled** أثناء التثبيت | قد يسبب مشاكل قبل تجهيز الـSSDT المناسب. |
| SATA Mode | **AHCI** | macOS لا يدعم Intel RST/RAID. |
| USB Legacy Support | **Enabled** | يضمن عمل الكيبورد/الماوس قبل تحميل تعريفات USB. |
| XHCI Hand-off | **Enabled** | يمرر التحكم بوحدات USB للنظام. |
| EHCI Hand-off | **Enabled** (إن وُجد) | للأجهزة القديمة. |
| CFG Lock (MSR 0xE2) | **Disabled** | إذا كان مفعّلًا، فعّل `AppleXcpmCfgLock` و`AppleCpuPmCfgLock` في OpenCore. |
| DVMT Pre-Allocated | **64 MB** أو أكثر | مطلوب لـiGPU Intel. بعض اللوحات لا تسمح بتغييره. |
| Primary Display | **IGFX** أو **PEG/PCIe** حسب كرت الشاشة | يجب أن يطابق الكرت الذي ستستخدمه. |
| iGPU Multi-Monitor | **Enabled** | إذا كنت تستخدم dGPU وتريد iGPU للـQuick Sync. |
| Audio Controller | **Enabled** | لتعريف الصوت. |
| HD Audio | **Enabled** | — |

!!! info "أسماء الخيارات تختلف"
    قد يسمي المصنّع `Above 4G Decoding` باسم `Above 4G MMIO`، و`CSM` باسم `Launch CSM`، و`CFG Lock` باسم `MSR 0xE2 Lock`. ابحث عن المعنى لا عن الاسم الحرفي.

## 2. إعدادات AMD

| الإعداد | القيمة | ملاحظات |
| :--- | :--- | :--- |
| Above 4G Decoding | **Enabled** | ضروري جدًا. إن لم يوجد، استخدم `npci=0x2000` في boot-args. |
| Re-Size BAR | **Disabled** | قد يمنع الإقلاع أو يسبب مشاكل في VRAM. |
| CSM | **Disabled** | إلزامي تقريبًا. |
| IOMMU | **Disabled** (مبدئيًا) | يمكن تفعيله لاحقًا مع `DisableIoMapper`. |
| SATA Mode | **AHCI** | — |
| Fast Boot | **Disabled** | — |
| Secure Boot | **Disabled** | — |
| PBO / Precision Boost Overdrive | **Auto/Disabled** أثناء التثبيت | لتقليل المتغيرات. |
| Memory Profile (EXPO/XMP) | **Default/JEDEC** أثناء التثبيت | يمكن تفعيله بعد استقرار النظام. |
| Resizable BAR | **Disabled** | مكرر للتأكيد؛ من أكثر أسباب مشاكل كروت AMD. |

!!! warning "لوحات MSI 500-series"
    بعض لوحات MSI B550/X570 تحتاج إعدادات خاصة أو إصدار BIOS معين. راجع تقارير المستخدمين لنفس اللوحة قبل تحديث BIOS.

## 3. إعدادات اللابتوب

اللابتوبات غالبًا لا تعرض كل الخيارات. رتّب الأولويات كالتالي:

1. **Secure Boot = Disabled**.
2. **Fast Boot = Disabled**.
3. **CSM = Disabled** إن وُجد.
4. **SATA = AHCI**.
5. **VT-d = Disabled** مبدئيًا (إلا إذا كنت ستستخدم AppleBCMWLANCompanion).
6. **CFG Lock = Disabled** إن أمكن؛ وإلا استخدم `AppleXcpmCfgLock`.
7. **DVMT = 64MB** أو أكثر لـiGPU.
8. **Graphics = Discrete/Hybrid** حسب ما إذا كان dGPU موصولًا بالشاشة.
9. **USB Legacy = Enabled**.
10. **Wake on Lid Open / USB Wake** حسب الحاجة.

!!! warning "Whitelist في بعض اللابتوبات"
    بعض أجهزة HP وLenovo تمنع تركيب كروت Wi-Fi غير معتمدة. تغيير الكرت قد لا يعمل حتى لو كان مدعومًا في macOS. تحقق من قوائم Whitelist قبل الشراء.

## 4. CFG Lock: الشرح الكامل

`CFG Lock` (أو `MSR 0xE2 write protection`) يمنع النظام من تعديل سجل الطاقة في المعالج. macOS يحتاج هذا التعديل لإدارة الطاقة.

- **الأفضل:** تعطيله من BIOS.
- **إن لم يوجد الخيار:** فعّل في OpenCore:
  - `Kernel -> Quirks -> AppleXcpmCfgLock = True`
  - `Kernel -> Quirks -> AppleCpuPmCfgLock = True` (للأجهزة الأقدم)
- لا تفعّل الاثنين مع تعطيل CFG من BIOS بلا داعٍ.

## 5. Above 4G وResizable BAR

- **Above 4G Decoding:** يجب أن يكون مفعّلًا. إذا لم يكن موجودًا في اللوحة، أضف `npci=0x2000` إلى `boot-args`. إذا توقّف الإقلاع عند `PCI Configuration Begin`، جرّب `npci=0x3000`.
- **Resizable BAR:** عطّله. macOS لا يستفيد منه، وقد يسبب شاشة سوداء أو فشل إقلاع مع كروت AMD.
- **SAM (Smart Access Memory):** عطّله أيضًا؛ هو الاسم التجاري لنفس الميزة.

## 6. VT-d / IOMMU

- أثناء التثبيت: **Disabled**.
- بعد التثبيت: يمكن تفعيله إذا احتجت:
  - `AppleBCMWLANCompanion` (يتطلب VT-d).
  - أجهزة افتراضية (VMware/VirtualBox/QEMU) مع passthrough.
- عند تفعيله، قد تحتاج `Kernel -> Quirks -> DisableIoMapper = True` (أو `DisableIoMapperMapping` في الإصدارات الحديثة) لتجنب مشاكل DMA.
- **استثناء:** `AppleBCMWLANCompanion` يحتاج `AppleVTD` فعّالًا. لا تفعّل `DisableIoMapper` معه، وإلا فقد يتوقف Wi-Fi. إذا كانت لوحتك لا تدعم AppleVTD، فلن يعمل BCMC أصلًا.

## 7. إعدادات ما بعد التثبيت

لا تغيّر كل شيء مرة واحدة. بعد نجاح التثبيت:

1. ثبّت EFI على القرص الداخلي أولًا.
2. اختبر النوم والاستيقاظ.
3. فعّل USB mapping.
4. جرّب تفعيل VT-d أو Thunderbolt إذا كنت تحتاجهما.
5. لا تفعّل FileVault على Tahoe.

## 8. استعادة الإعدادات الافتراضية

إذا فشل الإقلاع بعد تغيير BIOS:

1. ادخل BIOS واضغط **Load Optimized Defaults**.
2. أعد ضبط الإعدادات الأساسية فقط (Secure Boot off، CSM off، AHCI، Above 4G on).
3. أعد المحاولة.
4. إذا استمر الفشل، أعد فلاشة EFI الاحتياطية.

## 9. قائمة تحقق سريعة

- [ ] Secure Boot معطّل.
- [ ] CSM معطّل.
- [ ] Fast Boot معطّل.
- [ ] SATA = AHCI.
- [ ] Above 4G مفعّل.
- [ ] Resizable BAR معطّل.
- [ ] CFG Lock معطّل أو Quirks مفعّلة.
- [ ] VT-d معطّل مبدئيًا.
- [ ] USB Legacy/XHCI Hand-off مفعّل.
- [ ] تم حفظ الإعدادات والخروج.

بعد ذلك، انتقل إلى [دليل OpenCore](opencore-guide.md).
