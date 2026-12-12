---
comments: true
description: دليل تحديثات macOS على الهاكنتوش: تحديثات OTA في Tahoe، تجهيز OpenCore والكيكستات، والاستعادة عند الفشل.
---

# تحديثات macOS

تحديث macOS على الهاكنتوش ليس مثل التحديث على Mac حقيقي. قد يعمل بسلاسة، وقد يوقف الإقلاع. القاعدة: **حدّث OpenCore والكيكستات أولًا، واختبر من فلاشة، ثم حدّث macOS**.

!!! danger "قبل أي تحديث"
    - خذ نسخة Time Machine أو نسخة كاملة من البيانات.
    - انسخ EFI الحالي إلى قرص خارجي.
    - احتفظ بفلاشة إقلاع تعمل.
    - لا تفعّل FileVault.
    - لا تحدّث macOS وOpenCore في نفس الخطوة.

## 1. حالة Tahoe

| العنصر | الحالة |
| :--- | :--- |
| macOS 26 Tahoe | آخر إصدار كبير يدعم Intel |
| آخر تحديث معروف | **26.7.3** (9 نوفمبر 2026) |
| macOS 27 Golden Gate | غير مدعوم على Intel |
| OpenCore الأدنى لـTahoe | 1.0.5 |
| OpenCore الموصى به | 1.0.8 |

!!! info "تحقق دائمًا"
    أرقام الإصدارات تتغير. افتح **System Settings → General → Software Update** أو نفّذ:

    ```bash
    sw_vers
    ```

    لا تعتمد على جدول قديم.

## 2. قبل التحديث: حدّث البنية

### OpenCore

1. نزّل أحدث إصدار مستقر.
2. استبدل `BOOTx64.efi` و`OpenCore.efi` و`OpenRuntime.efi`.
3. قارن `Sample.plist` الجديد بإعدادك وأضف المفاتيح الجديدة.
4. شغّل:

```bash
./Utilities/ocvalidate/ocvalidate EFI/OC/config.plist
```

### الكيكستات

- Lilu 1.7.2+.
- VirtualSMC 1.3.8+.
- WhateverGreen 1.7.1+ (مع ملاحظات AMD).
- AppleALC 1.9.8+.
- RestrictEvents 1.1.6+.
- كيكستات الشبكة والصوت.
- إذا كنت تستخدم تعريف NullMoth لـNVIDIA، فتحقق من إصداره وتوافقه قبل التحديث؛ قد يحتاج إعادة تثبيت بعد الترقية.
- لا تضع كيكستات لا تحتاجها.

### اختبر من USB

انسخ EFI المحدث إلى فلاشة، وأقلع منها. لا تلمس EFI الداخلي حتى تتأكد.

## 3. تحديثات OTA في Tahoe

منذ macOS 14.4، تحتاج تحديثات OTA إلى:

1. `RestrictEvents.kext` مفعّل.
2. `boot-args` يحتوي `revpatch=sbvmm`.
3. `Misc -> Security -> SecureBootModel = Disabled`.

مثال `boot-args`:

```text
-v debug=0x100 keepsyms=1 revpatch=sbvmm
```

بعد استقرار الإقلاع، احذف `-v`.

### الحفاظ على Secure Boot

بديل `SecureBootModel=Disabled` هو إضافة [iBridged](https://github.com/Carnations-Botanica/iBridged) (1.0.1) مع إعداد Secure Boot. هذا الخيار موثّق من Dortania، لكنه أقل اختبارًا على الهاكنتوش. لا تستخدمه إلا إذا كنت تحتاج Secure Boot فعلاً.

!!! warning "لا تخلط بين OTA والتحديث الكامل"
    OTA هو تحديث صغير. التحديث الكامل (Full Installer) أكبر لكنه أكثر موثوقية عند فشل OTA.

## 4. خطوات التحديث

1. حدّث OpenCore والكيكستات.
2. أضف `revpatch=sbvmm` و`RestrictEvents`.
3. تأكد من `SecureBootModel=Disabled`.
4. أقلع من فلاشة الاختبار.
5. افتح **Software Update**.
6. نزّل التحديث.
7. دع الجهاز يعيد التشغيل عدة مرات.
8. اختر `macOS Installer` ثم `macOS`.
9. بعد الدخول، أعد اختبار الصوت/Wi-Fi/GPU/USB/النوم.
10. انسخ EFI المحدث إلى القرص الداخلي.

## 5. إذا لم يظهر التحديث

| السبب | الحل |
| :--- | :--- |
| `RestrictEvents` غير موجود | أضفه إلى Kexts وconfig. |
| `revpatch=sbvmm` غير مضاف | أضفه إلى boot-args. |
| `SecureBootModel` ليس Disabled | عدّله. |
| SMBIOS غير مدعوم | استخدم SMBIOS من قائمة Tahoe. |
| مشكلة شبكة | جرّب Ethernet. |

## 6. التحديث الكامل (Full Installer)

إذا فشل OTA:

1. نزّل المثبت الكامل من macOS:

```bash
softwareupdate --list-full-installers
sudo softwareupdate --fetch-full-installer --full-installer-version 26.7.3
```

إذا لم يظهر `26.7.3` في القائمة، فاستخدم أحدث إصدار كامل متاح. ليس كل تحديث أمني فرعي يُنشر كمثبت كامل.

2. أنشئ فلاشة باستخدام `createinstallmedia`.
3. أقلع منها.
4. اختر **Install macOS Tahoe**.
5. ثبّت فوق النظام الحالي (يحافظ على البيانات عادةً).
6. لا تفرمت القرص إلا إذا كنت تريد تثبيتًا نظيفًا.

!!! danger "التثبيت فوق النظام ليس نسخة احتياطية"
    قد يفشل التثبيت ويترك النظام غير قابل للإقلاع. خذ نسخة احتياطية دائمًا.

## 7. الاستعادة عند فشل التحديث

1. أقلع من فلاشة OpenCore الاحتياطية.
2. اختر النظام القديم إن كان لا يزال يعمل.
3. استعد EFI السابق.
4. إذا فشل النظام نفسه:
   - استخدم Time Machine من Recovery.
   - أو ثبّت macOS من جديد.
5. لا تحاول «إصلاح» النظام بباتشات عشوائية قبل استعادة الإقلاع.

## 8. OCLP: لا تخلطه بالتحديثات

| | OpenCore | OCLP |
| :--- | :--- | :--- |
| الاستخدام | Hackintosh | Mac حقيقي قديم |
| Root patches | لا | نعم |
| Tahoe Hackintosh | ✅ | ❌ |

OCLP 2.5.1 مستقر ويدعم حتى Sequoia. دعم Tahoe في OCLP 3.0.0 لا يزال **pre-release** (rc.5 وقت المراجعة) وغير مخصص للهاكنتوش. لا تستخدم Root Patches على Hackintosh.

## 9. macOS 27

macOS 27 Golden Gate:

- صدر في سبتمبر 2026.
- لا يدعم أجهزة Intel.
- لا يوجد مسار OpenCore موثوق.
- أي دليل أو أداة تدّعي دعمه على الهاكنتوش حتى ديسمبر 2026 غير مثبت.

اعتبر Tahoe نهاية الطريق على عتاد Intel. إذا كنت تحتاج macOS 27+، فانتقل إلى Apple Silicon.

## 10. أخطاء شائعة بعد التحديث

| المشكلة | السبب | الحل |
| :--- | :--- | :--- |
| Boot loop | كيكست غير متوافق | أقلع بـ`-v`، أزل آخر كيكست. |
| شاشة سوداء | GPU/WhateverGreen | جرّب `-wegnoegpu` أو أزل WEG. |
| الصوت اختفى | AppleHDA | متوقع على Tahoe؛ استخدم HDMI/USB. |
| Wi-Fi اختفى | Broadcom/Intel | تحقق من الكيكستات والإصدار. |
| NVIDIA توقف | NullMoth غير متوافق | أعد تثبيت آخر إصدار أو استعد EFI السابق؛ راجع [دليل NVIDIA](nvidia-gpu.md). |
| USB لا يعمل | map قديم | أعد إنشاء USB map. |
| النوم تعطل | USB/Wi-Fi | راجع `pmset -g assertions`. |
| iMessage توقف | SMBIOS/Secure Boot | تحقق من السيريال و`ROM`. |

## 11. قائمة تحقق

- [ ] Time Machine/نسخة بيانات.
- [ ] نسخة EFI على قرص خارجي.
- [ ] فلاشة إقلاع تعمل.
- [ ] OpenCore محدث.
- [ ] الكيكستات محدثة.
- [ ] `ocvalidate` بلا أخطاء.
- [ ] `RestrictEvents` + `revpatch=sbvmm`.
- [ ] `SecureBootModel=Disabled`.
- [ ] FileVault معطّل.
- [ ] اختبار من USB.
- [ ] خطة استعادة.

بعد التحديث، راجع [استكشاف الأخطاء](troubleshooting.md) عند أي مشكلة.
