---
comments: true
description: دليل الهاكنتوش على اللابتوبات مع Tahoe: iGPU، اللمس، البطارية، السطوع، تعطيل dGPU، والنوم.
---

# دليل اللابتوب

اللابتوبات أصعب من المكتبي لسبب بسيط: كل شيء موصول ببعضه. الشاشة قد تكون موصولة بـiGPU أو dGPU، واللمس قد يكون PS/2 أو I2C، والبطارية والسطوع يمران عبر EC، والواي فاي قد يكون مقفلًا بقائمة بيضاء. هذه الصفحة تفترض أنك قرأت [دليل Intel](intel-guide.md) و[دليل ACPI](acpi-guide.md).

!!! warning "اللابتوبات المدعومة عمليًا"
    - **Intel فقط.** معالجات AMD للابتوبات غير مدعومة.
    - **iGPU مدعوم.** Coffee Lake/Comet Lake/Ice Lake هي الخيارات الواقعية لـTahoe.
    - **dGPU غير مدعوم** في معظم الحالات (NVIDIA Optimus أو AMD switchable).
    - **USB mapping إلزامي**.
    - **Wi-Fi غالبًا غير مدعوم** أو يحتاج استبدالًا.

## 1. اختيار اللابتوب

| الفئة | Tahoe | ملاحظات |
| :--- | :---: | :--- |
| Coffee Lake (9xxx في 16 بوصة) | ⚠️ | `MacBookPro16,1` (16 بوصة 2019) فقط. لابتوبات 2018/2019 مقاس 13/15 بوصة غير مدعومة في Tahoe. |
| Comet Lake (2020) | ✅ | iGPU UHD 630. |
| Ice Lake (2020) | ✅ | `MacBookPro16,2` لـ13 بوصة. |
| Kaby Lake (2017) | ⚠️ | iGPU يحتاج spoof/إعدادات؛ نتائج متفاوتة. |
| Skylake (2016) | ⚠️ | ليس خيارًا موثوقًا لـTahoe. |
| Haswell/Broadwell | ❌ | iGPU غير مدعوم في Tahoe. |
| Tiger Lake وما بعده | ❌ | iGPU Xe غير مدعوم. |

أمثلة شائعة (وليست ضمانًا): ThinkPad T480، X1 Carbon 6th، Dell XPS 13 9370، HP EliteBook 840 G5. ابحث عن تقارير حديثة لنفس الطراز.

## 2. SMBIOS

| الجهاز | SMBIOS |
| :--- | :--- |
| لابتوب 16 بوصة Coffee Lake (2019) | `MacBookPro16,1` |
| لابتوب 13 بوصة Ice Lake | `MacBookPro16,2` |
| لابتوب 13 بوصة Coffee Lake | ⚠️ لا يوجد SMBIOS مدعوم مطابق؛ `MacBookPro16,1` أو `16,2` قد يعمل كـspoof، لكنه غير مضمون. |

لا تستخدم `MacBookPro15,1` أو `MacBookPro14,x`؛ فهي ليست في قائمة Tahoe المدعومة.

## 3. iGPU وdGPU

### iGPU

- استخدم `AAPL,ig-platform-id` المناسب للابتوب (غالبًا `00009B3E` أو `0900A53E` حسب الشاشة).
- `framebuffer-patch-enable = 01000000`.
- قد تحتاج `framebuffer-stolenmem` و`framebuffer-fbmem`.
- إذا ظهرت شاشة سوداء، جرّب `-igfxvesa` مؤقتًا لتحديد ما إذا كانت المشكلة في التسريع.

### dGPU

معظم لابتوبات NVIDIA Optimus لا تشغّل الشاشة الداخلية عبر dGPU. الخيارات:

1. `-wegnoegpu` في `boot-args`.
2. SSDT لتعطيل dGPU.
3. تعطيله من BIOS إن أمكن.

!!! warning "منافذ HDMI/DP"
    في بعض اللابتوبات تكون منافذ العرض الخارجية موصولة بـdGPU. تعطيله قد يعني فقدان HDMI/DP. تحقق من مخطط الجهاز قبل التعطيل.

## 4. لوحة المفاتيح واللمس

### PS/2

- `VoodooPS2Controller.kext` + `VoodooInput.kext`.
- تأكد من الترتيب: `VoodooInput` قبل `VoodooPS2Controller` أو وفق تعليمات الحزمة.

### I2C

- `VoodooI2C.kext` + `VoodooI2CHID.kext` (أو plugin الخاص بالجهاز).
- `VoodooInput.kext`.
- `SSDT-XOSI` + باتش `_OSI` إلى `XOSI` في `ACPI -> Patch`.
- قد تحتاج `gpio-pin` في `DeviceProperties` أو `SSDT-GPIO`.
- `VoodooI2CSynaptics`/`VoodooI2CElan` حسب الجهاز.

!!! tip "كيف تعرف نوع اللمس؟"
    من Windows: Device Manager → Human Interface Devices. من Linux: `dmesg | grep -i i2c` أو `lspci`. ابحث عن `SYNA`/`ELAN`/`PS2`.

### لوحة المفاتيح لا تعمل في المثبت

استخدم كيبورد وماوس USB خارجيين. بعد التثبيت أضف كيكستات PS/2 أو I2C.

## 5. البطارية

المكونات:

- `SMCBatteryManager.kext`
- `ECEnabler.kext` (يقرأ حقول EC دون patching معقد)
- `SSDT-EC` أو `SSDT-EC-USBX`
- أحيانًا SSDT مخصص للبطارية حسب DSDT.

!!! warning "لا تضع SMCBatteryManager بدون EC"
    قد يسبب Kernel Panic أو قراءات خاطئة. تأكد من EC أولًا.

## 6. السطوع

- `SSDT-PNLF` أو `SSDT-PNLF-CFL` (Coffee Lake+).
- `WhateverGreen.kext`.
- `BrightnessKeys.kext` لمفاتيح F1/F2.
- إذا لم يعمل السطوع، جرّب `-igfxblr` (Backlight brightness fix) على Kaby Lake+.
- قد تحتاج `applbkl=0` أو `applbkl=3` حسب الجهاز؛ لا تجربها عشوائيًا.

## 7. الصوت

- AppleALC مع `alcid=XX`.
- على Tahoe، الصوت التماثلي لا يعمل عبر AppleALC (باستثناء تعريف NullMoth التجريبي).
- HDMI/DP/USB audio يعمل.
- بعض اللابتوبات تحتاج `layout-id` في `DeviceProperties` بدل `alcid`.

## 8. Wi-Fi وBluetooth

- **Intel:** `itlwm` + HeliPort أو `AirportItlwm` (إصدار Tahoe غير مضمون).
- **Broadcom:** على Tahoe، `AppleBCMWLANCompanion` يدعم BCM43602/BCM4350 فقط، وهو تجريبي.
- **Whitelist:** بعض HP/Lenovo تمنع كروت غير معتمدة.
- **USB dongle:** حل أخير، بدون AirDrop/Handoff.

## 9. USB

1. أنشئ خريطة USB عبر [USBToolBox](https://github.com/USBToolBox/tool) من Windows أو macOS.
2. ضع `USBMap.kext` في `EFI/OC/Kexts`.
3. عطّل `XhciPortLimit`.
4. اختبر كل منفذ: USB2/USB3/Type-C/المنافذ المخفية.
5. تأكد من أن الكاميرا والبلوتوث يعملان بعد النوم.

## 10. النوم والاستيقاظ

بعد استقرار النظام:

```bash
sudo pmset -a hibernatemode 0 standby 0 autopoweroff 0
sudo pmset -a powernap 0
```

- `hibernatemode 0`: نوم RAM فقط، لا حفظ على القرص.
- `standby 0`: يمنع النوم العميق.
- `autopoweroff 0`: يمنع الإطفاء التلقائي.

تحقق من:

```bash
pmset -g assertions
```

إذا استيقظ الجهاز فورًا، فغالبًا USB أو Wi-Fi أو Ethernet يوقظه. عطّل `Wake on LAN` و`USB Wake` للاختبار.

## 11. إعدادات BIOS للابتوب

- Secure Boot: Disabled.
- Fast Boot: Disabled.
- CSM: Disabled إن وُجد.
- SATA: AHCI.
- VT-d: Disabled مبدئيًا.
- CFG Lock: Disabled إن أمكن.
- DVMT: 64MB أو أكثر.
- USB Legacy: Enabled.
- Graphics: iGPU/UMA إن أمكن.

## 12. مشاكل شائعة

| المشكلة | السبب المحتمل | الحل |
| :--- | :--- | :--- |
| شاشة سوداء بعد الإقلاع | framebuffer/iGPU | `-igfxvesa` للتشخيص، ثم عدّل `AAPL,ig-platform-id`. |
| اللمس لا يعمل | I2C/PS2 غير مهيأ | أضف VoodooI2C/PS2 وSSDT-XOSI. |
| البطارية لا تظهر | EC/SMC | ECEnabler + SMCBatteryManager. |
| السطوع لا يعمل | PNLF | SSDT-PNLF/CFL + WEG. |
| النوم لا يعمل | USB/Wi-Fi | USB map، تعطيل Wake on LAN. |
| Wi-Fi لا يعمل | كرت غير مدعوم/Whitelist | استبدال الكرت أو USB dongle. |
| الصوت لا يعمل | AppleHDA غائب | HDMI/USB أو VoodooHDA. |
| HDMI لا يعمل | موصول بـdGPU | لا تعطّل dGPU إن كنت تحتاجه. |

## 13. قائمة تحقق

- [ ] iGPU مدعوم (Coffee Lake/Comet Lake/Ice Lake).
- [ ] dGPU معطّل أو غير مؤثر.
- [ ] SMBIOS `MacBookPro16,1` أو `16,2`.
- [ ] USB map.
- [ ] VoodooPS2 أو VoodooI2C.
- [ ] SSDT-PNLF.
- [ ] SMCBatteryManager + ECEnabler.
- [ ] Wi-Fi/BT حسب الكرت.
- [ ] النوم مختبر.
- [ ] فلاشة EFI احتياطية.

راجع [استكشاف الأخطاء](troubleshooting.md) عند التعطل، و[ما بعد التثبيت](post-installation.md) لضبط النظام.
