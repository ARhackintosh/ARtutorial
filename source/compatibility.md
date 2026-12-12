---
comments: true
description: جداول توافق الهاكنتوش مع macOS 26 Tahoe: المعالجات Intel وAMD، كروت الشاشة، الواي فاي، الصوت، والتخزين.
---

# دليل التوافق

!!! warning "اقرأ هذا قبل شراء أي قطعة"
    الجداول هنا هي **خلاصة مصادر مجتمعية**، وليست قائمة رسمية من Apple. حالة القطعة قد تتغير مع تحديث macOS أو كيكست. ما يُشار إليه بـ«جزئي» يعني أن هناك تقارير نجاح وفشل، وليس ضمانًا. عند الشك، ابحث عن تقارير حديثة لنفس الطراز قبل الشراء.

**آخر مراجعة:** 12 ديسمبر 2026.

## دليل الرموز

| الرمز | المعنى |
| :---: | :--- |
| ✅ | مدعوم بشكل موثوق في Tahoe |
| ⚠️ | يعمل جزئيًا أو يحتاج باتشات/شروطًا خاصة، وغير مضمون |
| ❌ | غير مدعوم، أو لا يوجد مسار موثوق |
| ❓ | معلومات غير كافية/غير متحقق منها |

## 1. إصدارات macOS

| الإصدار | الحالة على Hackintosh | ملاحظات |
| :--- | :---: | :--- |
| macOS 26 Tahoe | ✅ | آخر إصدار كبير يدعم Intel. يحتاج OpenCore 1.0.5+ وLilu 1.7.2+. |
| macOS 27 Golden Gate | ❌ | لا يدعم Intel نهائيًا. لا يوجد دليل هاكنتوش. |
| macOS 15 Sequoia | ✅ | يدعم Intel، لكن بعض كروت Broadcom تحتاج حلولًا إضافية. |
| macOS 14 Sonoma | ✅ | توافق أوسع مع العتاد القديم من Tahoe. |
| macOS 13 Ventura | ✅ | مناسب لعتاد أقدم؛ AVX2 مطلوب. |
| macOS 12 Monterey | ✅ | آخر إصدار لبعض معالجات Intel الأقدم. |
| macOS 11 Big Sur | ✅ | نهاية دعم عدة أجيال من كروت الشاشة. |

!!! info "لماذا لا نوصي بـ macOS 27؟"
    macOS 27 Golden Gate صدر في سبتمبر 2026 ولم يعد يدعم أي جهاز Intel. لا توجد تعريفات Intel جديدة، ولا مسار OpenCore موثوق. أي ادعاء بتشغيله على هاكنتوش حتى تاريخ هذه المراجعة غير مثبت.

## 2. المعالجات

### Intel — المكتبي

| الجيل | أمثلة | Tahoe | ملاحظات |
| :--- | :--- | :---: | :--- |
| Sandy Bridge (2xxx) | i5-2500K، i7-2600K | ❌ | لا يدعم AVX2. آخر إصدار عملي Monterey/Big Sur. |
| Ivy Bridge (3xxx) | i5-3570K، i7-3770K | ❌ | لا يدعم AVX2. لا تعتمد على باتشات غير موثوقة. |
| Haswell (4xxx) | i5-4690K، i7-4790K | ⚠️ | المعالج يعمل (AVX2)، لكن iGPU غير مدعوم في Tahoe؛ تحتاج كرت AMD منفصل. |
| Broadwell (5xxx) | i5-5675C، i7-5775C | ⚠️ | نفس وضع Haswell: dGPU مطلوب. |
| Skylake (6xxx) | i5-6600K، i7-6700K | ⚠️ | المعالج يعمل. iGPU يحتاج spoof وقد لا يعمل؛ dGPU أنسب. |
| Kaby Lake (7xxx) | i5-7600K، i7-7700K | ⚠️ | المعالج يعمل. لا توجد SMBIOS حديثة من نفس الجيل؛ استخدم dGPU أو جرّب spoof بحذر. |
| Coffee Lake (8xxx/9xxx) | i5-8400، i7-8700K، i9-9900K | ✅ | **الخيار الأفضل.** UHD 630 مدعوم، وSMBIOS `iMac20,1`/`MacPro7,1` مناسبة. |
| Comet Lake (10xxx) | i5-10400، i7-10700K، i9-10900K | ✅ | **الخيار الأفضل.** UHD 630 مدعوم. |
| Rocket Lake (11xxx) | i5-11400، i7-11700K | ⚠️ | المعالج يعمل مع dGPU؛ iGPU Xe غير مدعوم. |
| Alder Lake (12xxx) | i5-12400، i7-12700K | ⚠️ | يعمل مع dGPU وباتشات إضافية؛ ليس مسارًا مثاليًا. iGPU غير مدعوم. |
| Raptor Lake (13/14xxx) | i5-13600K، i7-14700K | ⚠️ | مشابه لـAlder Lake؛ dGPU مطلوب. |
| HEDT X99/X299 | i7-5820K، i9-10980XE | ⚠️ | يحتاج باتشات وSMBIOS `MacPro7,1`؛ dGPU مطلوب. |

!!! warning "AVX2"
    معالجات Sandy/Ivy Bridge لا تملك AVX2، لذا لا تُعدّ مدعومة لـVentura فما فوق. قد تجد تقارير نجاح بباتشات، لكنها ليست مسارًا مستقرًا ولا نوصي بها.

### Intel — اللابتوب

| الجيل | Tahoe | ملاحظات |
| :--- | :---: | :--- |
| Sandy/Ivy Bridge | ❌ | لا AVX2. |
| Haswell/Broadwell | ⚠️ | iGPU غير مدعوم في Tahoe؛ معظم اللابتوبات لا تملك dGPU يعمل. |
| Skylake/Kaby Lake | ⚠️ | يحتاج spoof iGPU وSMBIOS غير مطابقة؛ نتائج متفاوتة. |
| Coffee Lake (9xxx فقط في اللابتوب) | ⚠️ | المدعوم في Tahoe هو MacBook Pro 16 بوصة 2019 (`MacBookPro16,1`). لابتوبات 2018/2019 مقاس 13/15 بوصة غير مدعومة. |
| Comet Lake (10xxx) | ✅ | iGPU UHD 630 مدعوم. |
| Ice Lake (10xxxG) | ✅ | `MacBookPro16,2` (13 بوصة، أربعة Thunderbolt 3). |
| Tiger Lake وما بعده | ❌ | iGPU Xe غير مدعوم. |

### AMD

| الفئة | Tahoe | ملاحظات |
| :--- | :---: | :--- |
| Ryzen المكتبي (Zen/Zen+/Zen2/Zen3) | ✅ | يحتاج باتشات AMD Vanilla و`ProvideCurrentCpuInfo=true`، وكرت AMD منفصل. |
| Ryzen 7000/9000 (Zen 4/5) | ⚠️ | يحتاج باتشات حديثة وباتش IOPCIFamily؛ تحقق من AMD Vanilla قبل الشراء. |
| Threadripper | ⚠️ | يعمل مع باتشات وSMBIOS `MacPro7,1`؛ إعدادات اللوحة حساسة. |
| APU (Ryzen with Radeon Graphics) | ❌ | iGPU غير مدعوم. يمكن استخدام المعالج مع dGPU في بعض الحالات، لكنه ليس الخيار الموصى به. |
| FX / Bulldozer | ❌ | لا AVX2، ودعمها انتهى في إصدارات أقدم. |
| لابتوب AMD | ❌ | غير مدعوم في هذا الدليل. |

## 3. كروت الشاشة

### AMD — المدعومة

| السلسلة | أمثلة | Tahoe | ملاحظات |
| :--- | :--- | :---: | :--- |
| Polaris 10/20/30 | RX 460/470/480/550/560/570/580/590 | ✅ | تجنب RX 580 2048SP وRX 590 GME. تجنب بعض طرازات XFX/PowerColor/HIS/VisionTek ذات VBIOS معروف. |
| Vega 10/20 | RX Vega 56/64، Radeon VII | ✅ | Radeon VII مدعوم. XFX غير محبذ. |
| Navi 10 | RX 5500/5600/5700 | ✅ | غالبًا يحتاج `agdpmod=pikera`. |
| Navi 21 | RX 6800/6800 XT/6900 XT/6950 XT | ✅ | بعض الطرازات تحتاج spoof إلى 6900 XT. |
| Navi 23 | RX 6600/6600 XT/6650 XT | ✅ | 6650 XT غالبًا يحتاج spoof. |
| Navi 22 | RX 6700/6750 | ⚠️ | غير مدعوم أصلاً؛ `NootRX` مشروع غير مكتمل. لا تعتمد عليه. |
| Navi 24 | RX 6400/6500 XT | ❌ | غير مدعوم. |
| Navi 3x | RX 7600/7800/7900 | ❌ | غير مدعوم، ومن غير المرجح أن يُضاف. |
| R7/R9 وHD 7000/8000 | R9 290/390، HD 7970 | ❌ | آخر دعم عملي Monterey. |

!!! warning "WhateverGreen على Tahoe"
    توجد مشاكل معروفة في connector patching لكروت AMD على macOS 26. إذا حدث Kernel Panic متعلق بـWhateverGreen أو تعريف AMD، فقد يكون الحل الوحيد إزالة WhateverGreen وتطبيق باتش AGDP يدويًا تحت `Kernel -> Patch`. راجع [دليل الكيكستات](kexts-guide.md#whatevergreen) و[دليل AMD](amd-guide.md).

### NVIDIA

| الفئة | Tahoe | ملاحظات |
| :--- | :---: | :--- |
| Kepler (GT 710/730/740، GTX 680/780) | ❌ | آخر دعم أصلي Big Sur. |
| Maxwell/Pascal (GTX 9xx/10xx) | ❌ | Web Drivers آخرها High Sierra. |
| Turing (GTX 16xx/RTX 20) | ⚠️ | تعريف NullMoth 3.4.1 تجريبي؛ يدعم الجهاز نظريًا لكن التحقق الفعلي لم يكتمل. |
| Ampere (RTX 30) | ⚠️ | نفس الوضع؛ قد يعمل، لكن لا توجد تغطية اختبار كافية. |
| Ada (RTX 40) | ⚠️ | نفس الوضع؛ يحتاج تجربة على نفس الطراز. |
| Blackwell (RTX 50) | ⚠️ | الأكثر اختبارًا (RTX 5060)، لكنه يبقى تعريفًا غير رسمي. |
| Quadro RTX/T-series | ⚠️ | مشمولة في جدول التعريف، بدون تحقق فعلي كافٍ. |
| الأقدم من Turing | ❌ | لا تعريفات. |

**لا يوجد تعريف من Apple لكروت NVIDIA على Tahoe.** يوجد تعريف طرف ثالث تجريبي من NullMoth (3.4.1، ديسمبر 2026) يستهدف Turing وما بعده، ويتطلب تعطيل SIP جزئيًا وAMFIPass وكيكستات في `/Library/Extensions`، وأغلب التحقق الفعلي جرى على RTX 5060. راجع [دليل NVIDIA](nvidia-gpu.md) قبل الشراء أو التثبيت. إن كنت تريد استقرارًا أكبر، فاستخدم iGPU مدعومًا أو كرت AMD.

### Intel iGPU

| iGPU | Tahoe | ملاحظات |
| :--- | :---: | :--- |
| HD 4000/5000 | ❌ | خارج دعم الإصدارات الحديثة. |
| HD 530 (Skylake) / HD 620 (Kaby Lake) | ⚠️ | قد تعمل عبر spoof مع SMBIOS أحدث، لكنها غير مضمونة في Tahoe. |
| UHD 630 (Coffee Lake/Comet Lake) | ✅ | المدعوم الأساسي. استخدم `iMac20,1` مع iGPU فقط. |
| Iris Plus (Ice Lake) | ✅ | عبر `MacBookPro16,2` في اللابتوبات. |
| UHD/Xe (Tiger Lake وما بعده) | ❌ | غير مدعوم. |
| Intel Arc | ❌ | غير مدعوم. |

## 4. الشبكة <a id="network"></a>

### Ethernet

| الشريحة | الكيكست/الحالة | ملاحظات |
| :--- | :--- | :--- |
| Intel I217/I218/I219 | `IntelMausi.kext` | الأكثر شيوعًا. |
| Intel I225/I226 | ⚠️ | ليست مدعومة من IntelMausi؛ قد تحتاج patch لـAppleIntelI210Ethernet أو كيكستًا مجتمعيًا. تحقق من لوحتك. |
| Realtek RTL8111/8168 | `RealtekRTL8111.kext` | شائع جدًا. |
| Realtek RTL8125 (2.5G) | `LucyRTL8125Ethernet.kext` | يحتاج Catalina+. |
| Realtek RTL810x | `RealtekRTL8100.kext` | شبكات 10/100. |
| Atheros/Killer | `AtherosE2200Ethernet.kext` أو كيكست مناسب | تحقق من Device ID. |
| Aquantia AQC107/113 | ⚠️ | بعضها يعمل بباتشات/كيكستات مجتمعية، وليست كلها مضمونة. |

### Wi-Fi

| النوع | Tahoe | ملاحظات |
| :--- | :---: | :--- |
| Broadcom المدعومة تقليديًا (BCM94360/94352/94350) | ⚠️ | الدعم الأصلي أُزيل منذ Sonoma. `AppleBCMWLANCompanion` يدعم عمليًا BCM43602 وBCM4350 فقط، ويتطلب VT-d وملفات firmware. الشرائح الأخرى غير مدعومة. |
| Intel (AX200/AX201/9560/7265...) | ⚠️ | `itlwm` + HeliPort يعمل، لكن بدون AirDrop/Handoff/Continuity. `AirportItlwm` يعطي تكاملًا أفضل لكنه مرتبط بإصدار macOS. |
| Atheros القديمة | ❌ | آخر دعم High Sierra. |
| Qualcomm | ❌ | غالبًا غير مدعوم. |
| USB Wi-Fi | ⚠️ | يعتمد على الشركة والموديل؛ لا يدعم ميزات Apple. |

!!! warning "واي فاي Broadcom على Tahoe"
    `AppleBCMWLANCompanion` ليس بديلاً كاملاً. يدعم فقط BCM43602 (مثل BCM943602CS) وBCM4350 (مثل DW1820A)، ويحتاج firmware وخصائص DeviceProperties. قد يعمل بشكل متقطع أو يفشل بعد التحديثات. إن كان Wi-Fi ضروريًا، ففكر في كرت Intel مع `itlwm` أو Ethernet، أو ابقَ على إصدار macOS أقدم.

### Bluetooth

| النوع | Tahoe | ملاحظات |
| :--- | :---: | :--- |
| Broadcom المدمج مع Wi-Fi | ⚠️ | يعتمد على الكيكستات وحالة الدعم. |
| Intel | ⚠️ | يحتاج `IntelBluetoothFirmware` و`BlueToolFixup`، وعلى Tahoe أضف `-ibtcompatbeta` للبث. |
| USB Bluetooth | ⚠️ | قد يعمل، لكن دون Handoff. |

## 5. الصوت

| الحالة | Tahoe | ملاحظات |
| :--- | :---: | :--- |
| صوت تماثلي (مكبرات/سماعات Realtek) | ❌ عبر AppleALC | AppleHDA أُزيل من macOS 26. |
| صوت رقمي HDMI/DP | ✅ | يعمل عبر كرت الشاشة. |
| صوت USB | ✅ | يعمل دون كيكستات عادة. |
| VoodooHDA | ⚠️ | بديل بجودة أقل، يحتاج `csr-active-config=03000000` وتثبيتًا في `/Library/Extensions`. |

قائمة Codecs المدعومة في AppleALC موجودة في [مستودع AppleALC](https://github.com/acidanthera/AppleALC/wiki/Supported-codecs). لكن على Tahoe، كون الكودك مدعومًا لا يعني أن الصوت التماثلي سيعمل، بسبب غياب AppleHDA.

## 6. التخزين

| النوع | الحالة | ملاحظات |
| :--- | :---: | :--- |
| SATA AHCI SSD/HDD | ✅ | يجب أن يكون الوضع AHCI، لا RAID/RST. |
| NVMe | ✅ | معظم الأقراص تعمل. `NVMeFix` يحسن إدارة الطاقة. |
| Samsung PM981/PM991 وبعض OEM NVMe | ⚠️ | مشاكل معروفة في بعض الإصدارات؛ ابحث عن تقارير محدثة. |
| Intel RST/RAID | ❌ | غير مدعوم. |
| أقراص Apple الأصلية | ✅ | تعمل، لكنها غالية وغير ضرورية. |
| HDD كنظام أساسي | ⚠️ | يعمل لكن التجربة بطيئة جدًا مع APFS. SSD موصى به. |

## 7. اللابتوبات

اللابتوبات هي أصعب فئة. القاعدة العامة:

- **Intel only.** معالجات AMD للابتوبات غير مدعومة.
- **iGPU فقط.** كرت الشاشة المنفصل (NVIDIA Optimus أو AMD switchable) لا يعمل مع الشاشة الداخلية في الغالب.
- **USB mapping ضروري**، وإلا قد لا يعمل الكيبورد/الماوس أو النوم.
- **Wi-Fi غالبًا Intel أو Qualcomm**، وليس Broadcom.
- **البطارية والسطوع واللمس** تحتاج كيكستات وSSDT خاصة.

أمثلة شائعة (وليست ضمانًا): ThinkPad T480/X1 Carbon 6th، Dell XPS 13 9370، HP EliteBook 840 G5، Lenovo Yoga 730. تحقق من تقارير حديثة لنفس الطراز قبل الشراء.

## 8. ما لا يعمل عادةً

- كروت NVIDIA الأقدم من Turing، وتعريف NullMoth غير الناضج لـTuring وما بعده.
- iGPU لمعالجات Intel الأقدم من Coffee Lake في Tahoe.
- iGPU لمعالجات AMD (Vega/Navi APU).
- معالجات AMD للابتوبات.
- Thunderbolt بدون تجهيز خاص ( وقد يعمل جزئيًا).
- Fingerprint readers.
- بعض كاميرات اللابتوب (تعتمد على USB).
- AirDrop/Handoff مع Wi-Fi غير Broadcom.
- FileVault على Tahoe Hackintosh (غير موصى به).
- التحديثات الكبرى بدون تجهيز مسبق.

## 9. كيف تتحقق من عتادك؟

=== "Windows"

    1. افتح **Task Manager → Performance → CPU** لمعرفة الجيل.
    2. افتح **Device Manager** وابحث عن:
       - `Network adapters` لمعرفة Ethernet/Wi-Fi.
       - `Display adapters` لمعرفة GPU.
       - `Sound, video and game controllers` لمعرفة كودك الصوت.
    3. استخدم [HWiNFO](https://www.hwinfo.com/) للحصول على Device IDs.

=== "Linux"

    ```bash
    lscpu
    lspci -nn | grep -Ei 'vga|3d|network|ethernet|audio'
    lsusb
    sudo dmidecode -t system
    ```

=== "macOS"

    - **About This Mac → System Report**.
    - `system_profiler SPHardwareDataType` لمعرفة SMBIOS الحالي.
    - `ioreg -l | grep -i "product-name"` للتأكد من طراز الجهاز.

## 10. عندما تكون غير متأكد

1. ابحث عن طراز جهازك + `Tahoe` + `OpenCore` في منتديات مثل r/Hackintosh أو Dortania.
2. تحقق من تاريخ التقارير؛ تقرير من 2020 لا يفيد في Tahoe.
3. لا تشترِ عتادًا بناءً على جدول واحد. ابحث عن حالتين أو ثلاث حالات نجاح مستقلة.
4. إن كان العتاد غير مدعوم، فالأفضل تغييره أو استخدام إصدار macOS أقدم بدلًا من محاولة باتشات عشوائية.

بعد التأكد، انتقل إلى [إعدادات BIOS](bios-settings.md).
