---
comments: true
description: خطوات ما بعد تثبيت الهاكنتوش: نقل EFI، إعداد بدء التشغيل، USB mapping، الصوت، النوم، iCloud، والنسخ الاحتياطي.
---

# ما بعد التثبيت

وصلت إلى سطح المكتب. الآن تبدأ مرحلة التثبيت الحقيقية: نقل EFI إلى القرص الداخلي، ضبط الإقلاع، تعريف USB، الصوت، الشبكة، النوم، والتأكد من أن النظام قابل للاستخدام اليومي.

!!! warning "لا تفرح مبكرًا"
    النظام الذي يقلع من الفلاشة ليس نظامًا مستقرًا. حتى تنقل EFI إلى القرص الداخلي وتختبر إعادة التشغيل والنوم والتحديثات، اعتبره تحت الاختبار.

## 1. نقل EFI إلى القرص الداخلي

### الطريقة الآمنة

1. أقلع من الفلاشة.
2. ثبّت [MountEFI](https://github.com/corpnewt/MountEFI).
3. افتح قسم EFI في الفلاشة.
4. انسخ مجلد `EFI` كاملًا إلى سطح المكتب.
5. افصل الفلاشة.
6. استخدم MountEFI لفتح قسم EFI في القرص الداخلي.
7. انسخ `EFI` إليه.
8. أعد التشغيل واختر القرص الداخلي من BIOS.

### عبر Terminal

```bash
diskutil list
sudo diskutil mount diskXs1
```

ثم:

```bash
cp -R /Volumes/EFI/EFI ~/Desktop/EFI-backup
```

انزع الفلاشة، ثم:

```bash
sudo diskutil mount diskYs1
sudo rsync -a ~/Desktop/EFI-backup/ /Volumes/EFI/EFI/
```

`rsync` ينسخ **محتويات** مجلد النسخة الاحتياطية إلى قسم EFI دون إنشاء مجلد متداخل. تحقق من المسار قبل التنفيذ؛ لا تنسخ إلى قرص خاطئ. إذا كان `~/Desktop/EFI-backup` موجودًا مسبقًا، فسيصبح داخل `EFI-backup/EFI`؛ احذفه أو استخدم اسمًا جديدًا قبل النسخ.

تأكد من أن `EFI/OC/OpenCore.efi` موجود. لا تحذف EFI القديم قبل أخذ نسخة.

!!! tip "احتفظ بالفلاشة"
    لا تمسح فلاشة التثبيت. احتفظ بها كخيار إقلاع احتياطي. الأفضل: فلاشة ثانية بنفس EFI.

## 2. بدء التشغيل من القرص الداخلي

1. افتح **System Settings → General → Startup Disk**.
2. اختر `Macintosh HD` (أو اسم القرص الذي اخترته؛ قد يكون `Untitled` إن لم تسمّه).
3. أعد التشغيل.
4. تأكد من أن OpenCore يقلع من القرص الداخلي، لا من الفلاشة.

إذا لم يظهر القرص، فقد لا يكون EFI منسوخًا بشكل صحيح أو أن قسم EFI غير قابل للقراءة.

## 3. التحويل من Debug إلى Release

بعد استقرار الإقلاع:

1. نزّل نسخة OpenCore **Release** المطابقة.
2. استبدل:
   - `EFI/BOOT/BOOTx64.efi`
   - `EFI/OC/OpenCore.efi`
   - `EFI/OC/Drivers/OpenRuntime.efi`
3. لا تستبدل `config.plist`.
4. شغّل `ocvalidate`.
5. اختبر من فلاشة قبل النسخ إلى القرص الداخلي.

### إخفاء نصوص الإقلاع

في `config.plist`:

- `NVRAM -> Add -> 7C436110-... -> boot-args`: احذف `-v` (وأبقِ `debug=0x100` فقط عند الحاجة).
- `Misc -> Debug -> AppleDebug = False`.
- `Misc -> Debug -> Target = 3`.
- `UEFI -> Output -> TextRenderer = BuiltinGraphics`.
- `UEFI -> Output -> Resolution = Max`.

لا تحذف `keepsyms=1` إن كنت ما زلت تشخّص مشاكل.

## 4. SIP وFileVault

### SIP

| القيمة | الاستخدام |
| :--- | :--- |
| `00000000` | SIP مفعّل — الأفضل. |
| `03000000` | مطلوب لـVoodooHDA. |

لا تستخدم `FF0F0000` إلا إذا كنت تعرف أنك تحتاجه.

### FileVault

**لا تفعّل FileVault على Tahoe Hackintosh.** قد يمنع الإقلاع أو يجعل استعادة النظام صعبة. إذا كنت تحتاج تشفيرًا، استخدم قرصًا خارجيًا مشفرًا أو خيارات أخرى.

## 5. iCloud وiMessage

قبل تسجيل الدخول:

1. تأكد من أن SMBIOS كامل: `SystemProductName`، `SystemSerialNumber`، `MLB`، `SystemUUID`، `ROM`.
2. تحقق من السيريال في [Apple Coverage](https://checkcoverage.apple.com/). يجب ألا يكون سيريال جهاز حقيقي.
3. لا تشارك السيريال في المنتديات.
4. لا تسجّل الدخول قبل استقرار النظام.

إذا فشل iMessage:

- تحقق من `ROM` (6 بايت من MAC Ethernet).
- تحقق من `MLB` و`SystemUUID`.
- قد تحتاج تغيير SMBIOS أو إعادة توليد السيريال.
- لا تستخدم سيريالات جاهزة من الإنترنت؛ قد تؤدي إلى قفل الحساب.

## 6. USB Mapping <a id="usb"></a>

هذه أهم خطوة بعد الإقلاع.

1. نزّل [USBToolBox](https://github.com/USBToolBox/tool).
2. شغّله من Windows أو macOS.
3. اختر **Discover Ports**.
4. أدخل USB2/USB3/Type-C واحدًا تلو الآخر.
5. سمِّ المنافذ (`HS01`, `SS01`, ...).
6. أنشئ `USBMap.kext` أو `UTBMap.kext`.
7. ضعه في `EFI/OC/Kexts`.
8. عطّل `XhciPortLimit`.
9. أعد التشغيل واختبر كل منفذ.

!!! warning "لا تعتمد على USBInjectAll"
    على Tahoe، الخريطة الصحيحة أفضل بكثير. USBInjectAll قد يعمل لكنه ليس حلاً دائمًا.

## 7. إدارة الطاقة

- `SSDT-PLUG` (Intel).
- `AppleXcpmCfgLock` إذا كان CFG Lock مفعّلًا.
- `CPUFriend` اختياري.
- تحقق:

```bash
pmset -g
```

- راقب الحرارة والمراوح عبر `SMCProcessor`/`SMCSuperIO` (Intel).
- لا تفعّل `AppleXcpmForceBoost` بلا سبب.

## 8. الصوت

- AppleALC + `alcid=XX`.
- على Tahoe: الصوت التماثلي لا يعمل عبر AppleALC بسبب غياب AppleHDA.
- HDMI/DP/USB audio يعمل.
- VoodooHDA بديل، لكنه يتطلب `csr-active-config=03000000` وتثبيتًا في `/Library/Extensions`.

## 9. الشبكة والبلوتوث


- Ethernet: تأكد من الكيكست الصحيح.
- Wi-Fi Intel: `itlwm` + HeliPort.
- Wi-Fi Broadcom: `AppleBCMWLANCompanion` (تجريبي).
- Bluetooth Intel: `-ibtcompatbeta` على Tahoe.
- اختبر AirDrop/Handoff إن كنت تستخدم Broadcom؛ قد لا تعمل.

## 10. TRIM

لأقراص SSD غير Apple:

```bash
sudo trimforce enable
```

قد يظهر تحذير. بعض الأقراص لا تحب TRIM، لكنه عادةً يحسن العمر والأداء. خذ نسخة احتياطية قبل التغيير.

## 11. كرت الشاشة

- **Intel iGPU:** تأكد من `AAPL,ig-platform-id` و`framebuffer-*` حسب [دليل Intel](intel-guide.md)، ومن أن كابل الشاشة موصول بلوحة الأم.
- **AMD dGPU:** يعمل عادةً عبر تعريفات Apple المدمجة. أضف `agdpmod=pikera` فقط لكروت Navi عند الشاشة السوداء.
- **NVIDIA Turing+:** لا يوجد تعريف من Apple. يمكن تجربة [تعريف NullMoth](nvidia-gpu.md) التجريبي، وهو غير موصى به للاستخدام اليومي. كروت NVIDIA الأقدم غير مدعومة.
- لا تثبّت تعريفات NullMoth إن كنت تستخدم iGPU أو كرت AMD؛ فهي لكرت NVIDIA فقط.
- إذا لم تظهر الصورة، تحقق من منفذ العرض (HDMI/DP) ومن `-v` قبل تغيير الإعدادات.


## 12. النوم

لابتوب:

```bash
sudo pmset -a hibernatemode 0 standby 0 autopoweroff 0
sudo pmset -a powernap 0
```

مكتبي (اختياري، إذا أردت منع النوم تمامًا):

```bash
sudo pmset -a sleep 0
```

هذا الأمر يعطّل النوم، وليس مجرد إصلاحه. لا تستخدمه إن كنت تريد ميزة النوم.

اختبر:

1. أغلق الغطاء (لابتوب) أو اختر Sleep.
2. انتظر دقيقة.
3. استيقظ.
4. تحقق من USB/Wi-Fi/الصوت.

إذا استيقظ فورًا:

```bash
pmset -g assertions
```

ابحث عن `PreventUserIdleSystemSleep` أو `USB` أو `Wake on LAN`.

## 13. _النسخ_ الاحتياطي

- **Time Machine:** أفضل خيار للبيانات.
- **نسخة EFI:** احتفظ بنسخة على قرص خارجي وسحابة.
- **فلاشة إقلاع:** احتفظ بواحدة تعمل.
- **قبل كل تحديث:** انسخ EFI واختبره.

## 14. الصيانة الدورية

- حدّث OpenCore والكيكستات قبل تحديث macOS.
- لا تحدّث macOS وOpenCore في نفس اليوم.
- راقب [تحديثات macOS](macos-updates.md).
- لا تثبّت كيكستات «لأنها مشهورة»؛ أضف فقط ما تحتاجه.
- احتفظ بسجل لتغييرات EFI.

## 15. قائمة تحقق

- [ ] EFI منسوخ إلى القرص الداخلي.
- [ ] الإقلاع من القرص الداخلي يعمل.
- [ ] Startup Disk مضبوط.
- [ ] Release بدل Debug.
- [ ] `-v` محذوف.
- [ ] SIP مفعّل.
- [ ] FileVault معطّل.
- [ ] iCloud/iMessage يعملان (أو متروكان عمدًا).
- [ ] USB map مكتمل.
- [ ] الصوت/الشبكة/Bluetooth.
- [ ] النوم يعمل.
- [ ] Time Machine/نسخة EFI.
- [ ] فلاشة إقلاع احتياطية

بعد ذلك، اقرأ [تحديثات macOS](macos-updates.md) قبل أي ترقية.
