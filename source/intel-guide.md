---
comments: true
description: دليل إعداد الهاكنتوش على معالجات Intel من Haswell إلى Comet Lake وHEDT مع Tahoe وOpenCore.
---

# دليل Intel

Intel هو المسار الأكثر توافقًا مع macOS، لكن ليس كل جيل يعمل على Tahoe. هذه الصفحة تركز على الإعداد العملي للمكتبي، مع إشارات للابتوبات في [دليل اللابتوب](laptop-guide.md).

!!! info "الخلاصة السريعة"
    - **Coffee Lake (8/9xxx)** و**Comet Lake (10xxx)** هما الخياران الأفضل لـTahoe.
    - **Haswell/Broadwell/Skylake/Kaby Lake** تعمل مع dGPU، لكن iGPU ليس خيارًا موثوقًا.
    - **Sandy/Ivy Bridge** لا تدعم AVX2، وبالتالي لا تُعدّ مدعومة لـTahoe.
    - **Rocket Lake/Alder Lake/Raptor Lake** تعمل مع dGPU وباتشات إضافية، وiGPU غير مدعوم.

## 1. اختيار الجيل

| الجيل | المعالجات | iGPU في Tahoe | التوصية |
| :--- | :--- | :---: | :--- |
| Haswell | i5-4690K، i7-4790K | ❌ | استخدم كرت AMD منفصل. |
| Broadwell | i5-5675C، i7-5775C | ❌ | dGPU. |
| Skylake | i5-6600K، i7-6700K | ⚠️ | dGPU أو spoof بحذر. |
| Kaby Lake | i5-7600K، i7-7700K | ⚠️ | dGPU أنسب. |
| Coffee Lake | i5-8400، i7-8700K، i9-9900K | ✅ UHD 630 | **الأفضل.** |
| Comet Lake | i5-10400، i7-10700K، i9-10900K | ✅ UHD 630 | **الأفضل.** |
| Rocket Lake | i5-11400، i7-11700K | ❌ Xe | dGPU. |
| Alder Lake | i5-12400، i7-12700K | ❌ Xe | dGPU + باتشات. |
| Raptor Lake | i5-13600K، i7-14700K | ❌ Xe | dGPU + باتشات. |

## 2. المتطلبات الأساسية

- OpenCore 1.0.8 (أو 1.0.5+).
- Lilu 1.7.2+، VirtualSMC 1.3.8+.
- WhateverGreen 1.7.1+ (مع مراعاة ملاحظات Tahoe).
- SSDT-PLUG وSSDT-EC-USBX.
- SMBIOS مناسب.
- USB mapping.
- Ethernet أو Wi-Fi مدعوم.

## 3. إعداد Coffee Lake / Comet Lake

### BIOS

- Above 4G: Enabled.
- Resizable BAR: Disabled.
- VT-d: Disabled مبدئيًا.
- CFG Lock: Disabled إن أمكن.
- DVMT: 64MB أو أكثر.
- SATA: AHCI.
- Secure Boot/CSM/Fast Boot: Disabled.

### DeviceProperties — iGPU فقط

```text
PciRoot(0x0)/Pci(0x2,0x0)
├── AAPL,ig-platform-id = 07009B3E
├── framebuffer-patch-enable = 01000000
├── framebuffer-stolenmem = 00003001
└── framebuffer-fbmem = 00009000
```

- `07009B3E`: لعرض الشاشة عبر iGPU (Coffee Lake وComet Lake).
- إن لم تعمل، جرّب `00009B3E`.
- إذا كنت تستخدم dGPU وتريد iGPU للـQuick Sync فقط: استخدم `0300913E` على Coffee Lake، و`0300C89B` على Comet Lake.

### DeviceProperties — dGPU

- استخدم `AAPL,ig-platform-id = 0300913E` (Coffee Lake) أو `0300C89B` (Comet Lake) للـiGPU headless، أو عطّل iGPU من BIOS.
- كرت AMD المنفصل يعمل عادةً دون خصائص إضافية.
- لكرت Navi، أضف `agdpmod=pikera` إذا ظهرت شاشة سوداء.

### SMBIOS

| الحالة | SMBIOS |
| :--- | :--- |
| iGPU فقط | `iMac20,1` |
| dGPU فقط | `MacPro7,1` |
| iGPU + dGPU | `iMac20,1` أو `MacPro7,1` حسب الكرت الذي يعرض الشاشة |

!!! warning "iMac20,1 مع iGPU فقط"
    `iMac20,1` جهاز حقيقي بكرت Radeon Pro 5300، لذلك قد يتوقع macOS وجود dGPU. في أغلب الحالات يعمل مع iGPU بعد framebuffer patch، لكن إن واجهت مشاكل في النوم أو التسريع، فاستخدم كرت AMD مدعومًا أو فكّر في إصدار macOS أقدم.

### Quirks

| المفتاح | القيمة |
| :--- | :---: |
| `AppleXcpmCfgLock` | True إذا كان CFG Lock مفعّلًا |
| `DisableIoMapper` | True إذا كان VT-d مفعّلًا. لا تفعّله مع `AppleBCMWLANCompanion`. |
| `PanicNoKextDump` | True |
| `PowerTimeoutKernelPanic` | True |
| `XhciPortLimit` | False |

!!! warning "`DisableIoMapper` مع AppleBCMWLANCompanion"
    إذا كنت تستخدم `AppleBCMWLANCompanion` لواي فاي Broadcom، فأبقِ VT-d مفعّلًا في BIOS واضبط `DisableIoMapper = False`، لأن التعريف يحتاج AppleVTD. هذا استثناء عن القاعدة العامة.

### SSDT

- `SSDT-PLUG`
- `SSDT-EC-USBX`
- `SSDT-AWAC` إن كانت اللوحة تحتاجه
- `SSDT-PMC` للوحات 300-series (باستثناء Z370 غالبًا)
- `SSDT-RHUB` لبعض لوحات 400-series

## 4. إعداد Haswell / Broadwell / Skylake / Kaby Lake

هذه الأجيال تعمل كمعالجات، لكن تسريع iGPU في Tahoe غير موثوق. الخيار العملي:

1. عطّل iGPU من BIOS أو استخدمه headless.
2. استخدم كرت AMD مدعوم (Polaris/Vega/Navi).
3. SMBIOS: `MacPro7,1` (dGPU) أو `iMac20,1` إن كنت تستخدم iGPU.
4. SSDT-PLUG وSSDT-EC-USBX.
5. `AppleXcpmCfgLock` إذا لزم.

!!! warning "Kaby Lake وSMBIOS"
    لا توجد SMBIOS من Kaby Lake في قائمة Tahoe المدعومة. استخدام `iMac20,1` مع Kaby Lake قد يعمل لكنه ليس مطابقة مثالية. إن كنت تحتاج استقرارًا، فاستخدم dGPU و`MacPro7,1`.

## 5. إعداد Rocket Lake / Alder Lake / Raptor Lake

- iGPU غير مدعوم (Xe).
- استخدم dGPU AMD.
- SMBIOS `MacPro7,1`.
- قد تحتاج باتشات إضافية لإدارة الطاقة والأنوية الهجينة (P/E cores).
- `SSDT-PLUG` قد يحتاج نسخة `SSDT-PLUG-ALT` لـAlder Lake.
- تحقق من تقارير حديثة لنفس اللوحة؛ هذه الأجيال أقل توثيقًا في مجتمع الهاكنتوش.

## 6. HEDT: X99 وX299

- SMBIOS `MacPro7,1`.
- dGPU AMD مطلوب.
- SSDT-PLUG وSSDT-EC-USBX.
- قد تحتاج باتشات إضافية للـXCPM أو `AppleXcpmExtraMsrs`.
- إعدادات BIOS للوحات HEDT حساسة؛ ابدأ من إعدادات افتراضية ولا ترفع XMP/OC أثناء التثبيت.

## 7. إدارة الطاقة

1. `SSDT-PLUG` هو الأساس.
2. عطّل `CFG Lock` من BIOS إن أمكن.
3. إن لم تستطع، فعّل `AppleXcpmCfgLock`.
4. بعد التثبيت، تحقق:

```bash
pmset -g
```

5. إن كانت الحرارة أو المراوح غير طبيعية، راجع `CPUFriend` و`CPUFriendDataProvider` (متقدم).
6. لا تفعّل `AppleXcpmForceBoost` إلا إذا كنت تعرف ما تفعل.

## 8. USB

- أنشئ خريطة USB باستخدام [USBToolBox](https://github.com/USBToolBox/tool).
- لا تستخدم `XhciPortLimit` على Tahoe.
- اختبر كل المنافذ: USB2/USB3/Type-C.
- في اللوحات التي تحتوي ASMedia أو وحدات إضافية، قد تحتاج `XHCI-unsupported.kext` أو mapping منفصل.

## 9. الصوت

- AppleALC مع `alcid=XX`.
- على Tahoe، الصوت التماثلي لا يعمل.
- HDMI/DP audio يعمل عبر كرت الشاشة.
- إن كنت تستخدم iGPU للصوت HDMI، قد تحتاج `framebuffer` patch أو `hda-gfx`.
- VoodooHDA بديل بجودة أقل.

## 10. قائمة تحقق

- [ ] الجيل مدعوم أو لديك dGPU.
- [ ] BIOS مضبوط.
- [ ] SSDT-PLUG + SSDT-EC-USBX.
- [ ] framebuffer صحيح (إن استخدمت iGPU).
- [ ] SMBIOS مدعوم في Tahoe.
- [ ] USB map.
- [ ] AppleALC/البديل.
- [ ] `ocvalidate` بلا أخطاء.

لمزيد من التفاصيل لكل جيل، راجع صفحات Dortania الخاصة بـ[Coffee Lake](https://dortania.github.io/OpenCore-Install-Guide/config.plist/coffee-lake.html) و[Comet Lake](https://dortania.github.io/OpenCore-Install-Guide/config.plist/comet-lake.html). الصفحات القديمة في [الأرشيف](archive.md) مبنية على Big Sur ولا تُستخدم كمرجع مباشر لـTahoe.
