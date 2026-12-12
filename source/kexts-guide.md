---
comments: true
description: دليل الكيكستات للهاكنتوش على Tahoe: الأساسية والاختيارية، الإصدارات، الترتيب، وقيود الصوت والواي فاي وكروت AMD.
---

# الكيكستات (Kexts)

الكيكست هو امتداد للنواة يضيف تعريفًا أو وظيفة. في الهاكنتوش نستخدمه لتعريف الأجهزة التي لا تدعمها macOS أصلًا، أو لتصحيح سلوكها. **لا تضع كيكستًا لا تحتاجه**؛ كل كيكست إضافي يزيد احتمالية التعارض.

!!! info "آخر تحقق من الإصدارات"
    12 ديسمبر 2026. راجع صفحات الإصدارات قبل التنزيل؛ قد تتغير.

## 1. الكيكستات الأساسية

| الكيكست | الإصدار | الوظيفة | مطلوب؟ |
| :--- | :--- | :--- | :---: |
| [Lilu](https://github.com/acidanthera/Lilu/releases) | **1.7.2** | إطار للباتشات؛ أساس لـWhateverGreen وAppleALC وغيرها. | ✅ |
| [VirtualSMC](https://github.com/acidanthera/VirtualSMC/releases) | **1.3.8** | محاكاة SMC؛ بدونه لن يقلع النظام. | ✅ |
| [WhateverGreen](https://github.com/acidanthera/WhateverGreen/releases) | **1.7.1** | تصحيحات GPU وframebuffer وDRM. | ✅* |
| [AppleALC](https://github.com/acidanthera/AppleALC/releases) | **1.9.8** | تعريف الصوت عبر AppleHDA. | ⚠️** |
| [RestrictEvents](https://github.com/acidanthera/RestrictEvents/releases) | **1.1.6** | إخفاء/تعديل أحداث النظام؛ مطلوب لـOTA على Tahoe. | ✅*** |
| [NVMeFix](https://github.com/acidanthera/NVMeFix/releases) | **1.1.3** | إدارة طاقة NVMe غير Apple. | اختياري |
| [FeatureUnlock](https://github.com/acidanthera/FeatureUnlock/releases) | **1.1.8** | ميزات إضافية على أجهزة قديمة. | اختياري |
| [CPUFriend](https://github.com/acidanthera/CPUFriend/releases) | — | إدارة طاقة مخصصة. | اختياري |

\* WhateverGreen مطلوب لمعظم كروت AMD وiGPU، لكن Tahoe يعاني من مشاكل connector patching مع AMD. راجع القسم أدناه.

\** AppleALC يعمل للصوت الرقمي فقط على Tahoe؛ الصوت التماثلي لا يعمل بسبب غياب AppleHDA.

\*** RestrictEvents مطلوب إذا أردت تحديثات OTA؛ راجع [تحديثات macOS](macos-updates.md).

### إضافات VirtualSMC

| الكيكست | الاستخدام |
| :--- | :--- |
| `SMCProcessor.kext` | حرارة المعالج (Intel فقط). |
| `SMCSuperIO.kext` | سرعة المراوح (Intel فقط). |
| `SMCLightSensor.kext` | حساس الإضاءة في اللابتوبات. |
| `SMCBatteryManager.kext` | البطارية في اللابتوبات. |
| `SMCDellSensors.kext` | مراوح Dell. |

لا تضع `SMCBatteryManager` على مكتبي، ولا `SMCLightSensor` إن لم يكن لديك حساس إضاءة.

## 2. Ethernet

| الكيكست | الشرائح | ملاحظة |
| :--- | :--- | :--- |
| [IntelMausi](https://github.com/acidanthera/IntelMausi/releases) 1.0.8 | Intel I217/I218/I219 | الأكثر شيوعًا. عند مشاكل مع الإصدار الرسمي أو شرائح غير مدعومة فيه، جرّب [Mieze/IntelMausiEthernet](https://github.com/Mieze/IntelMausiEthernet/releases). |
| [AppleIGB](https://github.com/donatengit/AppleIGB/releases) | Intel I211 وبعض شرائح لوحات AMD | بديل SmallTree على Monterey+. |
| [AppleIGC](https://github.com/SongXiaoXi/AppleIGC/releases) | Intel I225/I226 | بديل عندما لا يعمل AppleIntelI210Ethernet. المشروع اختُبر أساسًا على Monterey؛ استخدمه بحذر. |
| [RealtekRTL8111](https://github.com/Mieze/RTL8111_driver_for_OS_X/releases) | RTL8111/8168 | استخدم أحدث إصدار. |
| [LucyRTL8125Ethernet](https://github.com/Mieze/LucyRTL8125Ethernet/releases) | RTL8125 2.5G | — |
| [RealtekRTL8100](https://github.com/Mieze/RealtekRTL8100) | RTL810x | 10/100. |
| [AtherosE2200Ethernet](https://github.com/Mieze/AtherosE2200Ethernet/releases) | Atheros/Killer | تحقق من Device ID. |
| `SmallTreeIntel82576` | Intel I211 | لا يعمل على Monterey+؛ استخدم AppleIGB بدلًا منه. |

استخدم **كيكست Ethernet واحدًا فقط**. وجود اثنين قد يسبب تعارضًا.

## 3. USB

| الكيكست/الأداة | الوظيفة |
| :--- | :--- |
| [USBToolBox](https://github.com/USBToolBox/tool) | إنشاء USB map من Windows/macOS. |
| `USBMap.kext` | الخريطة الناتجة؛ توضع في Kexts. |
| [USBInjectAll](https://github.com/Sniki/OS-X-USB-Inject-All) | قديم؛ لا يُنصح به مع Tahoe إلا للحالات الخاصة. |
| `XHCI-unsupported.kext` | لوحدات USB غير المدعومة (H370/B360/H310/X79/X99 وبعض ASRock). |

**USB mapping ضروري** على Tahoe. `XhciPortLimit` لم يعد حلاً بعد macOS 11.3، وقد يسبب boot loop. راجع [ما بعد التثبيت](post-installation.md#usb).

## 4. الصوت

| الكيكست | الحالة على Tahoe | ملاحظة |
| :--- | :---: | :--- |
| `AppleALC.kext` | ⚠️ | لا يستطيع تشغيل الصوت التماثلي بسبب إزالة AppleHDA. HDMI/DP/USB غالبًا تعمل عبر تعريفات Apple، وليست بديلًا عن AppleALC. |
| `VoodooHDA.kext` | ⚠️ | بديل للصوت التماثلي، جودة أقل، يحتاج SIP مخففًا. |
| NullMoth HD Audio | ⚠️ | تعريف صوت تجريبي يأتي ضمن حزمة تعريف NVIDIA من NullMoth على Tahoe؛ لا يُستخدم إلا مع تلك الحزمة. |
| `AppleHDADisabler.kext` | ❌ | لا حاجة له على Tahoe (AppleHDA غير موجود). |

### AppleALC على Tahoe

- استخدم `alcid=XX` في `boot-args`، حيث `XX` هو layout رقم الكودك.
- قائمة Layouts: [AppleALC Supported Codecs](https://github.com/acidanthera/AppleALC/wiki/Supported-codecs).
- إذا لم يعمل الصوت التماثلي، فهذا متوقع. لا تقضِ ساعات في تغيير Layouts؛ المشكلة في غياب AppleHDA.
- HDMI/DP audio قد يحتاج `HDAU`/connector patch على بعض كروت AMD؛ راجع [دليل AMD](amd-guide.md).

### VoodooHDA <a id="voodoohda"></a>

1. اضبط `csr-active-config = 03000000`.
2. ثبّت `VoodooHDA.kext` في `/Library/Extensions` (وليس في EFI).
3. ثبّت `VoodooHDA.prefpane` في `~/Library/PreferencePanes`.
4. اسمح بتحميل الكيكست من **System Settings → Privacy & Security**.
5. أعد التشغيل.

هذه الطريقة تخفف SIP وتختلف عن كيكستات EFI. لا تخلطها مع AppleALC في نفس الوقت.

## 5. Wi-Fi وBluetooth

### Intel

| المكوّن | الكيكست/التطبيق | ملاحظة |
| :--- | :--- | :--- |
| Wi-Fi | [itlwm](https://github.com/OpenIntelWireless/itlwm/releases) 2.3.0 + [HeliPort](https://github.com/OpenIntelWireless/HeliPort/releases) | يعمل، لكن بدون AirDrop/Handoff. |
| Wi-Fi (تكامل أفضل) | `AirportItlwm.kext` | مرتبط بإصدار macOS؛ تحقق من دعم Tahoe قبل استخدامه. |
| Bluetooth | [IntelBluetoothFirmware](https://github.com/OpenIntelWireless/IntelBluetoothFirmware/releases) + `BlueToolFixup` | على Tahoe أضف `-ibtcompatbeta`. |

### Broadcom

| المكوّن | الكيكست | ملاحظة |
| :--- | :--- | :--- |
| Wi-Fi | `AirportBrcmFixup.kext` | لا يعيد تعريفات Wi-Fi المحذوفة على Sonoma+؛ استخدمه فقط مع نظام/كرت ما زال مدعومًا. |
| Bluetooth | `BrcmPatchRAM3.kext` + `BrcmFirmwareData.kext` + `BrcmBluetoothInjector.kext` | استخدم الإصدار المناسب. |
| Wi-Fi على Sequoia/Tahoe | [AppleBCMWLANCompanion](https://github.com/0xFireWolf/AppleBCMWLANCompanion/releases) 1.1.0 | **تجريبي**؛ يدعم BCM43602 وBCM4350 فقط، ويتطلب VT-d وfirmware وDeviceProperties. |

!!! warning "Broadcom على Tahoe"
    `AppleBCMWLANCompanion` ليس حلاً سحريًا ولا يدعم كل كروت Broadcom. الشرائح المدعومة هي BCM43602 وBCM4350 فقط، وتحتاج firmware من مستودع المشروع وخصائص `bcmc-*` في `DeviceProperties`، مع `wlan.pcie.detectsabotage=0` في `boot-args`. قد يعمل بشكل متقطع أو يفشل بعد التحديثات، وآخر إصدارات macOS المختبرة في README المشروع هي 26.0–26.1. لا تعتمد عليه في جهاز عمل.

    الخصائص المطلوبة في `DeviceProperties` هي `bcmc-firmware-path` و`bcmc-firmware-hash`، ويضاف `bcmc-srom-slide = 40000000` لـBCM4350 فقط. لا يحتاج BCMC تعطيل SIP، لكنه يحتاج VT-d وAppleVTD (أو خاصية `bcmc-disable-io-mapper` إن تعذّر ذلك).

### USB Wi-Fi

تعمل بعض اللواقط عبر تعريفات الشركة (Realtek/Ralink/MediaTek)، لكنها:
- لا تدعم AirDrop/Handoff/Continuity.
- تحتاج تعريفًا منفصلًا لكل شريحة.
- قد تنكسر بعد تحديث macOS.

## 6. اللابتوبات

| الكيكست | الوظيفة |
| :--- | :--- |
| `VoodooPS2Controller.kext` | كيبورد/لمس PS/2. |
| `VoodooI2C.kext` + plugins | لمس I2C. |
| `VoodooInput.kext` | مكوّن مشترك لأجهزة الإدخال. |
| `BrightnessKeys.kext` | مفاتيح السطوع. |
| `ECEnabler.kext` | قراءة البطارية عبر EC. |
| `SMCBatteryManager.kext` | حالة البطارية. |
| `SMCLightSensor.kext` | حساس الإضاءة. |
| `YogaSMC.kext` | ميزات Lenovo Yoga (اختياري). |

ترتيب كيكستات الإدخال مهم: `VoodooInput` قبل الكيكست الذي يعتمد عليه، و`VoodooI2C` قبل إضافاته. استخدم Snapshot في ProperTree واحذف التكرارات.

## 7. AMD

| الكيكست/الملف | الوظيفة |
| :--- | :--- |
| `AMD Vanilla` patches | باتشات Kernel لدعم Ryzen. |
| `AppleMCEReporterDisabler.kext` | يمنع تعطل AppleMCEReporter مع بعض SMBIOS. |
| `RestrictEvents.kext` | مفيد أيضًا لـAMD. |
| `NootRX.kext` | لدعم Navi 22 (RX 6700/6750) — **غير مكتمل**. |
| `NootedRed.kext` | لـAPU Vega — **ليس لـTahoe**. |

## 8. WhateverGreen <a id="whatevergreen"></a>

### لماذا تحتاجه؟

- framebuffer patches لـiGPU.
- إصلاحات HDMI/DP audio.
- DRM وBoard ID.
- دعم كروت AMD.

### مشكلة Tahoe

WhateverGreen 1.7.1 يعاني من مشاكل **AMD connector patching** على macOS 26. الأعراض:

- Kernel Panic عند الإقلاع مع كروت AMD.
- شاشة سوداء بعد التقدم في الإقلاع.
- تعطل في تعريف AMD GPU.

**الحل المؤقت:** إزالة `WhateverGreen.kext` بالكامل. إذا كنت تحتاج `agdpmod=pikera`، فأضف باتش AGDP يدويًا تحت `Kernel -> Patch` وفق مصدر موثوق. لا تخترع باتشًا.

!!! warning "لا تزيل WhateverGreen على iGPU Intel"
    المشكلة الأساسية مع كروت AMD. إذا كنت تستخدم iGPU Intel، فقد تحتاج WhateverGreen لإعداد framebuffer. لا تزيله إلا إذا كنت تعرف ما تفعل.

## 9. NVIDIA (تجريبي)

لا يوجد تعريف من Apple لكروت NVIDIA على Tahoe. المشروع الوحيد الموثق هنا هو **NullMoth NVIDIA Driver 3.4.1** (9 ديسمبر 2026)، وهو تعريف طرف ثالث مفتوح المصدر يستهدف Turing وما بعده (GTX 16/RTX 20–50).


| البند | الحالة |
| :--- | :--- |
| الكروت | Turing/Ampere/Ada/Blackwell حسب جدول الجهاز، لكن التحقق الفعلي أساسًا على RTX 5060. |
| macOS | 15.5+ و26 Tahoe؛ لم يُختبر على كل تحديث فرعي. |
| التثبيت | كيكستات في `/Library/Extensions` وليس في EFI، مع AMFIPass وSIP مخفف. |
| الاستقرار | تجريبي؛ قد يتعطل WindowServer أو يفشل بعد التحديثات. |

!!! danger "ليس بديلًا عن كرت AMD المدعوم"
    لا تخطّط لجهاز عمل يعتمد على هذا التعريف. اقرأ [دليل NVIDIA](nvidia-gpu.md) كاملًا، واحتفظ بطريقة إزالة التعريف وفلاشة EFI تعمل. لا يعمل مع لابتوبات Optimus التي لا تملك مسار عرض من كرت NVIDIA، ولا مع FileVault.

## 10. ترتيب الكيكستات

ترتيب مقترح (عدّله حسب جهازك):

```text
1. Lilu.kext
2. VirtualSMC.kext
3. SMCProcessor.kext        (Intel)
4. SMCSuperIO.kext          (Intel)
5. WhateverGreen.kext       (إن استخدمته)
6. AppleALC.kext            (أو VoodooHDA خارج EFI)
7. RestrictEvents.kext
8. NVMeFix.kext
9. Ethernet.kext
10. USBMap.kext
11. Wi-Fi/Bluetooth kexts
12. Laptop kexts
```

القاعدة: **التبعيات أولًا**، ثم الكيكستات التي تعتمد عليها. الكيكستات الإضافية داخل حزمة واحدة (PlugIns) تُضاف تلقائيًا بواسطة Snapshot، لكنها تظهر كمدخلات منفصلة.

## 11. التنزيل والتركيب

1. نزّل ملف **Release** من صفحة GitHub، لا Source Code.
2. فك الضغط. ستجد ملف `.kext` (مجلد).
3. انسخه إلى `EFI/OC/Kexts`.
4. في ProperTree: `Ctrl/Cmd + Shift + R` واختر `EFI/OC`.
5. تحقق من `Kernel -> Add` أن كل كيكست مذكور.
6. شغّل `ocvalidate`.
7. أعد الإقلاع.

!!! warning "لا تضع ملفات .zip أو .dSYM في Kexts"
    OpenCore يتوقع مجلد `.kext` كاملًا. الملفات الأخرى تُهمَل أو تسبب أخطاء.

## 12. التحقق بعد الإقلاع

```bash
kextstat | grep -v com.apple
```

يجب أن ترى الكيكستات التي حمّلتها. إن لم يظهر كيكست:

- تأكد من `Enabled = true` في `config.plist`.
- تأكد من `BundlePath` الصحيح.
- راجع سجل OpenCore (`Misc -> Debug -> Target = 67`).
- تحقق من أن الكيكست متوافق مع إصدار macOS.

## 13. أخطاء شائعة

| المشكلة | السبب | الحل |
| :--- | :--- | :--- |
| Kernel Panic بعد إضافة كيكست | تعارض أو إصدار قديم | أزل آخر كيكست وأعد الإقلاع. |
| الصوت لا يعمل | AppleHDA غائب على Tahoe | استخدم HDMI/USB أو VoodooHDA. |
| Wi-Fi لا يعمل | كرت غير مدعوم | راجع [التوافق](compatibility.md). |
| USB لا يعمل | لا يوجد USB map | أنشئ خريطة USB. |
| بطارية لا تظهر | لا يوجد patch EC | استخدم ECEnabler/SSDT. |
| كرت AMD يعطل الإقلاع | WhateverGreen connector | أزل WhateverGreen أو طبّق باتش AGDP. |

بعد تجهيز الكيكستات، انتقل إلى [دليل ACPI](acpi-guide.md).
