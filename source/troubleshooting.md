---
comments: true
description: استكشاف أخطاء الهاكنتوش على Tahoe: OpenCore، Kernel Panic، كروت الشاشة، USB، الصوت، الشبكة، النوم، والاستعادة.
---

# استكشاف الأخطاء

!!! danger "قبل أي محاولة إصلاح"
    - لا تعدّل أكثر من شيء واحد في كل محاولة؛ وإلا لن تعرف ما الذي أصلح المشكلة أو سببها.
    - احتفظ دائمًا بـ**فلاشة EFI تعمل** ونسخة من EFI الحالي على قرص آخر.
    - لا تفرمت القرص أو تحذف قسم الاسترداد وأنت تحت تأثير الهلع. معظم مشاكل الإقلاع تُحل من EFI، لا بإعادة التثبيت.
    - إن كان لديك بيانات مهمة، أوقف التجارب واستخرج القرص أو استخدم Time Machine أولًا.

## 1. منهجية التشخيص

قبل البحث عن حل جاهز، اجمع ثلاث معلومات:

1. **آخر سطر ظاهر على الشاشة** في وضع `-v` (صوّره بالهاتف).
2. **آخر تغيير** أجريته على EFI أو BIOS.
3. **هل المشكلة قبل macOS أم بعده؟** ظهور شعار Apple أو شاشة سوداء يعني أن OpenCore أقلع، والمشكلة في macOS/GPU/الكيكستات.

### أدوات أساسية

| الأداة | الاستخدام |
| :--- | :--- |
| `-v` في `boot-args` | إظهار سجل الإقلاع بدل شعار Apple. |
| `debug=0x100` | منع إعادة التشغيل التلقائي عند Kernel Panic حتى تقرأ الرسالة. |
| `keepsyms=1` | إبقاء أسماء الدوال في تقرير الـPanic. |
| `ocvalidate` | التحقق من بنية `config.plist`. |
| OpenCore Debug | سجل مفصّل في `EFI/OC/Logs` إن فعّلت `Misc -> Debug -> Target`. |
| فلاشة اختبار | تجربة التغييرات دون المساس بـEFI الداخلي. |

!!! tip "قاعدة الفلاشة"
    اجعل كل تجربة على فلاشة USB. إذا أقلعت بنجاح، انسخ EFI إلى القرص الداخلي. إذا فشلت، أعد الفلاشة إلى الحالة السابقة. هذا يحميك من قفل الجهاز خارج النظام.

## 2. جدول الأعراض السريع

| العرض | القسم |
| :--- | :--- |
| لا تظهر قائمة OpenCore | [3](#no-picker) |
| خطأ من OpenCore قبل شعار Apple | [4](#opencore-errors) |
| توقف عند `PCI Configuration Begin` | [5](#pci-begin) |
| شعار Apple ثم شاشة سوداء | [6](#black-screen) |
| إعادة تشغيل متكررة أو Kernel Panic | [7](#kernel-panic) |
| USB لا يعمل أو ينقطع بعد النوم | [8](#usb) |
| لا يوجد صوت | [9](#audio) |
| لا يوجد Wi-Fi أو Bluetooth | [10](#network) |
| النوم أو الاستيقاظ لا يعمل | [11](#sleep) |
| iCloud أو iMessage لا يعمل | [12](#icloud) |
| فشل تحديث macOS | [13](#after-update) |
| النظام لا يقلع بعد تغيير | [14](#recovery) |

## 3. لا تظهر قائمة OpenCore <a id="no-picker"></a>

1. تأكد أن الفلاشة مهيأة **GPT + FAT32**، وأن مجلد `EFI` في جذر قسم EFI.
2. تأكد من وجود `EFI/BOOT/BOOTx64.efi` و`EFI/OC/OpenCore.efi`.
3. من BIOS: عطّل Secure Boot وFast Boot وCSM، وفعّل UEFI فقط.
4. جرّب منفذ USB 2.0 إن كان متاحًا؛ بعض المنافذ 3.0 لا تعمل قبل تهيئة متحكم USB.
5. أعد نسخ EFI من جديد؛ قد يكون الملف تالفًا أثناء النسخ.
6. بعض اللوحات تحتاج إضافة مسار الإقلاع يدويًا من قائمة Boot أو `bcfg` في UEFI Shell.

!!! warning "الفلاشة ليست المشكلة دائمًا"
    إذا كان الجهاز يقلع Windows مباشرة، فقد يكون ترتيب الإقلاع أو `Fast Boot` هو السبب. ادخل قائمة الإقلاع يدويًا (F12/F8/F11/Esc) بدل الاعتماد على الترتيب الافتراضي.

## 4. أخطاء OpenCore قبل الإقلاع <a id="opencore-errors"></a>

| الرسالة | المعنى | الحل |
| :--- | :--- | :--- |
| `OCB: StartImage failed - Already started` | محاولة إقلاع مكررة أو ملف تالف | أعد التشغيل، أعد نسخ `BOOTx64.efi`، تحقق من الفلاشة. |
| `Failed to load kext` | كيكست مفقود أو تالف أو غير مذكور | تحقق من `Kernel -> Add` ووجود المجلد في `Kexts`. |
| `No schema for ...` | `config.plist` من إصدار OpenCore مختلف | أعد البناء من `Sample.plist` المطابق. |
| `OC: Configuration requires vault` | Vault مضبوط | اجعل `Misc -> Security -> Vault = Optional`. |
| `Halting on critical error` | خطأ قاتل في الإعداد | شغّل Debug واقرأ آخر سطر قبل التوقف. |
| `OC: Driver ... failed to load` | Driver مفقود أو غير متوافق | أزل الـDriver أو أعد نسخه من الإصدار نفسه. |
| `Invalid image` | ملف EFI/AML تالف أو بصيغة خاطئة | أعد التنزيل، وتأكد أن ACPI بصيغة `.aml`. |

بعد كل تعديل:

```bash
./Utilities/ocvalidate/ocvalidate EFI/OC/config.plist
```

الأخطاء يجب أن تكون صفرًا. التحذيرات ليست كلها قاتلة، لكن لا تتجاهلها دون فهم.

## 5. التوقف عند PCI Configuration Begin <a id="pci-begin"></a>

هذه من أشهر نقاط التوقف، وترتبط عادةً بـAbove 4G أو الذاكرة أو كرت الشاشة.

1. تأكد من `Above 4G Decoding = Enabled`.
2. عطّل `Resizable BAR` و`SAM`.
3. أضف `npci=0x2000` إلى `boot-args`.
4. إن استمر التوقف، جرّب `npci=0x3000`.
5. إن كنت على AMD، راجع `SetupVirtualMap` و`DevirtualiseMmio` حسب لوحتك.
6. أزل أي كيكست GPU إضافي مؤقتًا.

!!! warning "لا تجمع npci مع Above 4G بلا داعٍ"
    `npci` بديل عند غياب الخيار أو فشله، وليس إضافة دائمة. بعد حل المشكلة، جرّب إزالته.

## 6. شاشة سوداء أو مشاكل كرت الشاشة <a id="black-screen"></a>

### قبل شعار Apple

- تأكد من أن الشاشة موصولة بالكرت الذي أعددته في BIOS (`Primary Display`).
- جرّب منفذ HDMI بدل DisplayPort، أو العكس.
- أضف `-v` لمعرفة هل الإقلاع يتقدم أم يتوقف مبكرًا.

### بعد شعار Apple

| الحالة | الحل |
| :--- | :--- |
| iGPU Intel لا يعطي صورة | راجع `AAPL,ig-platform-id` و`framebuffer-*`، وجرّب `-igfxvesa` للتشخيص. |
| كرت Navi شاشة سوداء | أضف `agdpmod=pikera`. |
| كرت AMD مع WhateverGreen يتعطل | جرّب إزالة WhateverGreen وفق [دليل AMD](amd-guide.md#whatevergreen). |
| لابتوب بشاشة داخلية سوداء | جرّب `-igfxvesa`، ثم صحّح framebuffer، وتأكد أن dGPU لا يملك الشاشة. |
| شاشة سوداء بعد تحديث | أعد إقلاعًا بـ`-v` و`-x`، وتحقق من تحديث WhateverGreen/Lilu. |

!!! danger "لا تخترع framebuffer"
    قيم `AAPL,ig-platform-id` يجب أن تأتي من Dortania أو من تقرير موثوق لنفس المعالج ونفس نوع العرض. قيمة عشوائية قد تعطي شاشة سوداء أو وميضًا.

## 7. Kernel Panic وإعادة التشغيل المتكررة <a id="kernel-panic"></a>

1. أضف `debug=0x100 keepsyms=1 -v` مؤقتًا.
2. صوّر آخر 10 أسطر قبل إعادة التشغيل.
3. ابحث عن اسم الكيكست الظاهر في الرسالة.
4. أزل **آخر كيكست** أضفته، ثم أعد الإقلاع.
5. تحقق من إصدار Lilu؛ على Tahoe يجب أن يكون **1.7.2+**.
6. على AMD، تحقق من:
   - باتشات AMD Vanilla كاملة.
   - `ProvideCurrentCpuInfo = True`.
   - عدد الأنوية الصحيح في باتشات `cpuid_cores_per_package`.
7. على أجهزة `MacPro7,1`، أضف `AppleMCEReporterDisabler.kext`.
8. إن كان الـPanic يتعلق بـWhateverGreen وAMD، راجع القسم الخاص به.

### سجلات مفيدة بعد الدخول

```bash
log show --last boot --predicate 'process == "kernel"' --style compact | tail -100
ls -la /Library/Logs/DiagnosticReports | tail
```

ملفات `*.panic` في `DiagnosticReports` تحتوي تفاصيل الـPanic. لا تشاركها علنًا دون مراجعة البيانات الشخصية.

## 8. USB <a id="usb"></a>

### لا يعمل في المثبت

- استخدم كيبورد وماوس USB خارجيين.
- فعّل `USB Legacy Support` و`XHCI Hand-off`.
- جرّب منفذ USB 2.0.
- لا تفعّل `XhciPortLimit` كحل دائم؛ لم يعد موثوقًا بعد macOS 11.3.

### بعد التثبيت

1. أنشئ خريطة USB باستخدام [USBToolBox](https://github.com/USBToolBox/tool).
2. ضع `USBMap.kext` في `EFI/OC/Kexts`.
3. أضفه إلى `config.plist` عبر Snapshot.
4. أعد التشغيل واختبر كل منفذ.

### USB ينقطع بعد النوم

- غالبًا خريطة USB ناقصة أو `XHCI-unsupported.kext` مطلوب.
- راجع `pmset -g assertions` لمعرفة ما يمنع النوم.
- عطّل `Wake on LAN` و`USB Wake` للاختبار.

## 9. الصوت <a id="audio"></a>

### لا يوجد صوت تماثلي

هذا **متوقع** على Tahoe. أُزيل `AppleHDA` من macOS 26، لذلك AppleALC لا يستطيع تشغيل مكبرات الصوت أو منفذ السماعات التماثلي.

الخيارات:

1. استخدم **HDMI/DP/USB audio** إن كان متاحًا.
2. استخدم `VoodooHDA` مع `csr-active-config = 03000000` وتثبيت في `/Library/Extensions`، وفق [دليل الكيكستات](kexts-guide.md#voodoohda).
3. استخدم DAC خارجي عبر USB.

### HDMI/DP لا يوجد به صوت

- تأكد من أن الصوت الرقمي يظهر في **System Settings → Sound**.
- على كروت AMD، قد تحتاج connector patch أو إعداد `hda-gfx`.
- على iGPU Intel، قد تحتاج `framebuffer` صحيحًا.
- جرّب كابلًا أو منفذًا آخر قبل تعديل EFI.

## 10. الشبكة والبلوتوث <a id="network"></a>

### Ethernet

- تأكد من الكيكست الصحيح فقط، لا اثنين معًا.
- تحقق من Device ID عبر Windows/Linux.
- I225/I226 قد تحتاج كيكستًا إضافيًا؛ راجع [التوافق](compatibility.md#network).

### Intel Wi-Fi

- `itlwm` يحتاج **HeliPort** لاختيار الشبكة.
- لا يوجد AirDrop/Handoff.
- إن استخدمت `AirportItlwm`، تأكد من إصداره المطابق لـTahoe.

### Broadcom Wi-Fi

- الدعم الأصلي أُزيل منذ Sonoma.
- `AppleBCMWLANCompanion` تجريبي ويتطلب VT-d؛ لا يعمل على AMD.
- إن كان Wi-Fi ضروريًا للعمل، فكر في Ethernet أو كرت Intel.

### Bluetooth

- Intel: `IntelBluetoothFirmware` + `BlueToolFixup`، وعلى Tahoe أضف `-ibtcompatbeta` للبث.
- Broadcom: استخدم حزمة `BrcmPatchRAM` المناسبة.
- بعد التحديث، قد تحتاج إعادة إقران الأجهزة.

## 11. النوم والاستيقاظ <a id="sleep"></a>

### الجهاز لا ينام

```bash
pmset -g assertions
```

ابحث عن `PreventUserIdleSystemSleep` أو `PreventSystemSleep`. أغلق التطبيقات التي تمنع النوم، وعطّل `Wake on LAN`.

### الجهاز يستيقظ فورًا

- عطّل `USB Wake` و`Wake on LAN`.
- تحقق من أن لوحة المفاتيح/الماوس لا ترسل إشارة.
- على اللابتوب، قد يكون الغطاء أو حساس الإضاءة سببًا.
- راجع خريطة USB.

### إعدادات مساعدة

```bash
sudo pmset -a hibernatemode 0 standby 0 autopoweroff 0
sudo pmset -a powernap 0
```

هذه إعدادات شائعة، لكنها ليست ضمانًا. بعض الأجهزة تحتاج تعديلات إضافية.

## 12. iCloud وiMessage <a id="icloud"></a>

1. تحقق من اكتمال SMBIOS: `SystemProductName`، `SystemSerialNumber`، `MLB`، `SystemUUID`، `ROM`.
2. `ROM` يجب أن يكون 6 بايت من عنوان MAC Ethernet، لا صفرًا.
3. تحقق من السيريال في [Apple Coverage](https://checkcoverage.apple.com/) — يجب ألا يكون سيريال جهاز حقيقي.
4. لا تستخدم سيريالات جاهزة من الإنترنت؛ قد تؤدي إلى قفل الحساب.
5. لا تسجّل الدخول قبل استقرار النظام.
6. إن فشل iMessage، أعد توليد SMBIOS كاملًا (سيريال + MLB + UUID) ولا تغيّر السيريال كل يوم.

!!! warning "لا تشارك بيانات SMBIOS"
    السيريال وMLB وUUID تعرّف جهازك. لا تنشرها في المنتديات أو لقطات الشاشة.

## 13. بعد تحديث macOS <a id="after-update"></a>

| العرض | السبب | الحل |
| :--- | :--- | :--- |
| Boot loop | كيكست غير متوافق | أقلع بـ`-v`، أزل آخر كيكست. |
| شاشة سوداء | GPU/WhateverGreen | جرّب `-igfxvesa` أو أزل WhateverGreen وفق الحالة. |
| الصوت اختفى | AppleHDA | متوقع على Tahoe؛ استخدم HDMI/USB. |
| Wi-Fi اختفى | كيكست/إصدار | تحقق من تحديث الكيكست. |
| USB لا يعمل | خريطة قديمة | أعد إنشاء الخريطة. |
| النوم تعطل | USB/Wi-Fi | راجع `pmset -g assertions`. |
| التحديث لا يظهر | RestrictEvents/SecureBootModel | راجع [تحديثات macOS](macos-updates.md). |

## 14. الاستعادة <a id="recovery"></a>

### إذا كان النظام لا يقلع

1. أقلع من فلاشة OpenCore الاحتياطية.
2. اختر النظام الداخلي من القائمة.
3. إن لم يظهر، فالمشكلة في EFI أو القرص، لا في macOS نفسه.
4. استعد EFI السابق من النسخة الاحتياطية.
5. جرّب `-x` (وضع آمن) و`-v`.

### إذا كان macOS نفسه تالفًا

1. أقلع من **Recovery** (فلاشة التثبيت أو قسم Recovery).
2. افتح **Disk Utility** واختبر القرص (`First Aid`).
3. استعد من **Time Machine** إن كان متاحًا.
4. أعد تثبيت macOS فوق النظام الحالي (غالبًا يحافظ على البيانات).
5. لا تفرمت إلا كخيار أخير، وبعد محاولة استخراج البيانات.

### إذا كنت خارج النظام وتحتاج ملفات

- استخدم فلاشة Linux Live لنسخ الملفات إلى قرص خارجي.
- على macOS Recovery، يمكنك استخدام Terminal للوصول إلى `/Volumes`.
- لا تشغّل `fsck` أو أدوات إصلاح عشوائية على قرص APFS قبل أخذ نسخة إن أمكن.

## 15. جمع المعلومات لطلب المساعدة

عند نشر مشكلة، أرفق:

- المعالج واللوحة وكرت الشاشة.
- إصدار macOS وOpenCore والكيكستات.
- نتيجة `ocvalidate`.
- صورة لآخر شاشة `-v`.
- وصف آخر تغيير.
- EFI **بدون** SMBIOS (احذف السيريال وMLB وUUID وROM قبل النشر).

!!! warning "لا تنشر EFI كاملًا"
    EFI يحتوي بيانات تعريف جهازك. نظّفه قبل مشاركته، أو شارك `config.plist` مع إخفاء قسم `PlatformInfo`.

## 16. قائمة تحقق أخيرة

- [ ] آخر تغيير معروف.
- [ ] `-v` مفعّل وصورة للسجل.
- [ ] `ocvalidate` بلا أخطاء.
- [ ] Lilu 1.7.2+.
- [ ] `SecureBootModel` مناسب (`Default` عادةً، أو `Disabled` لـOTA).
- [ ] فلاشة EFI احتياطية.
- [ ] نسخة من EFI على قرص خارجي.
- [ ] بيانات SMBIOS محمية.

إذا لم تجد الحل هنا، راجع [المصادر](sources.md) وابحث في تقارير حديثة لنفس العتاد. لا تطبّق باتشًا لم تفهم مصدره.
