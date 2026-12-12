---
comments: true
description: دليل OpenCore 1.0.8 للهاكنتوش: التنزيل، بنية EFI، التعريفات، الأدوات، والترقية بأمان.
---

# OpenCore

OpenCore هو محمّل الإقلاع (Bootloader) الذي يهيئ العتاد ويمرر المعلومات إلى macOS. هو المسؤول عن تحميل SMBIOS وACPI والكيكستات وتطبيق الباتشات قبل أن يبدأ النظام. في هذا الدليل نستخدم **OpenCore 1.0.8**، و**1.0.5** هو الحد الأدنى لـmacOS 26 Tahoe.

!!! info "آخر تحقق"
    OpenCore 1.0.8 صدر في **27 سبتمبر 2026**. تحقق من [صفحة الإصدارات](https://github.com/acidanthera/OpenCorePkg/releases) قبل التنزيل؛ قد يكون هناك إصدار أحدث.

## 1. OpenCore أم Clover؟

| | OpenCore | Clover |
| :--- | :--- | :--- |
| الحالة | المعيار الحالي | قديم، دعمه محدود |
| الأمان | يدعم SIP وSecure Boot وFileVault | محدود |
| الإعداد | `config.plist` صريح | ملفات متعددة وقديمة |
| التحديثات | منتظمة | نادرة |
| التوصية | **استخدمه** | لا تستخدمه لمشروع جديد |

## 2. ماذا تحتاج؟

- نسخة OpenCore **Debug** أثناء التثبيت.
- [ProperTree](https://github.com/corpnewt/ProperTree) لتعديل `config.plist`.
- [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) لتوليد SMBIOS.
- [SSDTTime](https://github.com/corpnewt/SSDTTime) لملفات ACPI.
- [MountEFI](https://github.com/corpnewt/MountEFI) أو أمر `diskutil` للوصول إلى قسم EFI.
- فلاشة USB 16 GB أو أكبر.

## 3. تنزيل OpenCore

1. افتح [OpenCorePkg Releases](https://github.com/acidanthera/OpenCorePkg/releases).
2. نزّل `OpenCore-1.0.8-DEBUG.zip` (أو أحدث إصدار مستقر).
3. فك الضغط. ستجد مجلدات `IA32` و`X64` و`Docs` و`Utilities`.
4. استخدم **`X64`** لأجهزة 64-bit الحديثة.

!!! warning "Debug أم Release؟"
    - **Debug:** يعرض تفاصيل الإقلاع ويساعد في التشخيص. أبطأ قليلًا. استخدمه أثناء التثبيت وحل المشاكل.
    - **Release:** أسرع، لكنه لا يعطي معلومات مفيدة عند الفشل. انتقل إليه بعد استقرار النظام.
    - لا تبدأ بـRelease ثم تشكو من عدم معرفة سبب التوقف.

## 4. بنية EFI

```text
EFI/
├── BOOT/
│   └── BOOTx64.efi
└── OC/
    ├── ACPI/          # ملفات .aml فقط
    ├── Drivers/       # ملفات .efi
    ├── Kexts/         # ملفات .kext
    ├── Tools/         # أدوات مثل OpenShell.efi
    ├── OpenCore.efi
    └── config.plist
```

### ما الذي تحتفظ به من مجلد Drivers؟

| الملف | الحالة | الوظيفة |
| :--- | :---: | :--- |
| `OpenRuntime.efi` | **مطلوب** | يدعم quirks والذاكرة وNVRAM. |
| `HfsPlus.efi` | **مطلوب** غالبًا | قراءة أقراص HFS+ (بما فيها بعض أقراص الريكفري). نزّله من [OcBinaryData](https://github.com/acidanthera/OcBinaryData/blob/master/Drivers/HfsPlus.efi). |
| `OpenCanopy.efi` | اختياري | واجهة رسومية للـPicker. |
| `ResetNvramEntry.efi` | موصى به | إضافة خيار Reset NVRAM في القائمة. |
| `OpenPartitionDxe.efi` | اختياري | للإقلاع من أقراص macOS القديمة (10.7–10.9). |
| `OpenUsbKbDxe.efi` | اختياري | للأجهزة غير UEFI القديمة. |
| `AudioDxe.efi` | اختياري | صوت في الـPicker (لا علاقة له بصوت macOS). |

احذف بقية ملفات `.efi` إن لم تكن تعرف وظيفتها. كل ملف إضافي قد يسبب تعارضًا.

### Tools

اترك `OpenShell.efi` فقط. هو مفيد لتشخيص الأقراص وEFI من داخل OpenCore.

### المجلدات الأخرى

- `ACPI`: ضع ملفات `.aml` فقط. لا تضع `.dsl` ولا `DSDT.aml`.
- `Kexts`: ضع `.kext` كاملة (مجلدات)، لا ملفات `.zip`.
- `Drivers`: ملفات `.efi` فقط.

## 5. تركيب EFI على الفلاشة

### على macOS

```bash
diskutil list
sudo diskutil mount diskXs1
```

ثم انسخ مجلد `EFI` إلى قسم EFI. استخدم `diskutil list` لتحديد رقم القرص الصحيح؛ لا تخمّن.

### على Windows

1. افتح `diskpart` كمسؤول.
2. `list disk` ثم `select disk N` (احذر: N هو قرص الفلاشة).
3. `list partition` ثم `select partition 1`.
4. `assign letter=X`.
5. انسخ `EFI` إلى `X:\EFI`.

أو استخدم [MountEFI](https://github.com/corpnewt/MountEFI) إن كنت تستطيع تشغيل Python.

### على Linux

```bash
lsblk
sudo mkdir -p /mnt/efi
sudo mount /dev/sdX1 /mnt/efi
sudo cp -r EFI /mnt/efi/
sync
sudo umount /mnt/efi
```

## 6. إنشاء `config.plist`

1. من مجلد OpenCore، افتح `Docs/Sample.plist`.
2. انسخه إلى `EFI/OC/config.plist`.
3. افتحه في ProperTree.
4. أضف الكيكستات وACPI وDrivers عبر **Clean Snapshot** (`Ctrl/Cmd + Shift + R`) واختر مجلد `EFI/OC`.
5. أكمل التعديلات حسب [دليل الإعداد](efi-configuration.md).

!!! danger "لا تستخدم Configurator"
    برامج مثل OpenCore Configurator قد تُفسد `config.plist` أو تضيف مفاتيح غير صحيحة. استخدم ProperTree أو محرر plist موثوق.

## 7. التحقق من `config.plist`

بعد كل تعديل:

```bash
./Utilities/ocvalidate/ocvalidate EFI/OC/config.plist
```

يجب أن ينتهي بلا أخطاء. تحذيرات `ocvalidate` ليست دائمًا قاتلة، لكن الأخطاء يجب إصلاحها.

تحقق أيضًا من:

- كل كيكست مذكور في `Kernel -> Add` موجود فعليًا في `Kexts`.
- كل SSDT مذكور في `ACPI -> Add` موجود في `ACPI`.
- كل Driver مذكور في `UEFI -> Drivers` موجود في `Drivers`.
- `SecureBootModel` مناسب: `Default` عادةً، أو `Disabled` لتحديثات OTA.
- `Misc -> Security -> Vault = Optional`.

## 8. ترقية OpenCore

1. خذ نسخة احتياطية من EFI الحالي.
2. نزّل الإصدار الجديد.
3. استبدل:
   - `EFI/BOOT/BOOTx64.efi`
   - `EFI/OC/OpenCore.efi`
   - `EFI/OC/Drivers/OpenRuntime.efi`
   - `EFI/OC/Tools/OpenShell.efi` (إن تغيّر)
4. لا تستبدل `config.plist` مباشرة. قارن `Sample.plist` الجديد بإعدادك وأضف المفاتيح الجديدة يدويًا.
5. شغّل `ocvalidate`.
6. أقلع من فلاشة اختبار أولًا، لا من القرص الداخلي.

!!! warning "لا تحدّث OpenCore قبل تحديث macOS مباشرة"
    حدّث OpenCore والكيكستات أولًا، واختبر الإقلاع، ثم قم بتحديث macOS. لا تفعل الاثنين في نفس الخطوة.

## 9. أخطاء شائعة

| الخطأ | السبب المحتمل | الحل |
| :--- | :--- | :--- |
| `OCB: StartImage failed - Already started` | إقلاع متكرر أو ملف تالف | أعد تشغيل الجهاز، تحقق من EFI، أعد نسخ `BOOTx64.efi`. |
| `Failed to load kext` | كيكست ناقص/تالف/غير مذكور | تحقق من `Kexts` و`Kernel -> Add`. |
| `No schema for ...` | `config.plist` من إصدار مختلف | أعد بناءه من `Sample.plist` المطابق. |
| `Halting on critical error` | خطأ في الإعداد | شغّل Debug، واقرأ آخر سطر قبل التوقف. |
| شاشة سوداء بعد الاختيار | GPU/framebuffer | جرّب `-v`، تحقق من `agdpmod=pikera` أو إعدادات iGPU. |
| `OC: Configuration requires vault` | Vault مضبوط | اجعله `Optional` أثناء الإعداد. |

## 10. هل تحتاج OCLP؟

لا. OCLP ليس جزءًا من OpenCore ولا من الهاكنتوش. لا تخلط بين `OpenCore.efi` و`OpenCore Legacy Patcher`. إذا كنت على جهاز Mac حقيقي قديم وتريد Tahoe، فاستخدم OCLP؛ أما على PC، فاستخدم OpenCore.

بعد تجهيز EFI، انتقل إلى [إعداد `config.plist`](efi-configuration.md).
