---
comments: true
description: شرح شامل لأقسام config.plist في OpenCore 1.0.8 مع قيم Tahoe الموصى بها لمعالجات Intel وAMD.
---

# إعداد `config.plist`

`config.plist` هو عقل OpenCore. كل ملف في EFI يجب أن يكون مذكورًا فيه، وكل قيمة خاطئة قد تمنع الإقلاع. هذه الصفحة تشرح الأقسام الأساسية والقيم الموصى بها لـmacOS 26 Tahoe، لكنها **ليست بديلًا عن قراءة القسم الخاص بجهازك** في [دليل Intel](intel-guide.md) أو [دليل AMD](amd-guide.md) أو [دليل اللابتوب](laptop-guide.md).

!!! warning "ابدأ من Sample.plist"
    لا تبنِ `config.plist` من الصفر. انسخ `Docs/Sample.plist` من إصدار OpenCore نفسه، ثم عدّله. هذا يضمن وجود كل المفاتيح التي يتوقعها الإصدار.

## 1. ACPI

### Add

أضف ملفات SSDT التي تحتاجها فقط. مثال:

| Path | Enabled | Comment |
| :--- | :---: | :--- |
| `SSDT-PLUG.aml` | ✅ | إدارة طاقة المعالج (Intel Haswell+) |
| `SSDT-EC-USBX.aml` | ✅ | EC وUSB power (مكتبي) |
| `SSDT-AWAC.aml` | ✅ | إن كانت اللوحة تحتاجه |
| `SSDT-PMC.aml` | ✅ | NVRAM على 300-series |
| `SSDT-RHUB.aml` | ✅ | بعض لوحات 400-series |
| `SSDT-PNLF.aml` | ✅ | سطوع اللابتوب |

للتفاصيل: [دليل ACPI](acpi-guide.md).

### Delete / Patch

اتركهما فارغين في البداية. نستخدم SSDT بدل باتشات DSDT المباشرة.

### Quirks

| المفتاح | القيمة | ملاحظة |
| :--- | :---: | :--- |
| `FadtEnableReset` | False | إلا إذا كنت تحتاج إعادة تشغيل قديمة. |
| `NormalizeHeaders` | False | — |
| `RebaseRegions` | False | — |
| `ResetHwSig` | False | — |
| `ResetLogoStatus` | False | — |
| `SyncTableIds` | False | — |

## 2. Booter

### MmioWhitelist

اتركها فارغة إلا إذا كنت تعرف أن لوحتك تحتاجها.

### Quirks

| المفتاح | Intel | AMD | ملاحظة |
| :--- | :---: | :---: | :--- |
| `AvoidRuntimeDefrag` | True | True | مطلوب. |
| `DevirtualiseMmio` | True | False* | *TRx40 قد تحتاجه. |
| `DisableVariableWrite` | False | False | — |
| `EnableSafeModeSlide` | True | True | — |
| `EnableWriteUnprotector` | False | False | مع `RebuildAppleMemoryMap=True`. |
| `ProtectMemoryRegions` | False | False | — |
| `ProtectSecureBoot` | False | False | — |
| `ProtectUefiServices` | True* | False | *Z390 وبعض اللوحات. |
| `ProvideCustomSlide` | True | True | — |
| `ProvideMaxSlide` | 0 | 0 | — |
| `RebuildAppleMemoryMap` | True | True | — |
| `SetupVirtualMap` | True | False* | *B550/A520/TRx40 وبعض لوحات B450/X470/X570 المحدثة. |
| `SignalAppleOS` | False | False | — |
| `SyncRuntimePermissions` | True | True | — |
| `ResizeAppleGpuBars` | -1 | -1 | اتركه -1 مع تعطيل Resizable BAR. |

## 3. DeviceProperties

### Intel مع iGPU فقط

```text
PciRoot(0x0)/Pci(0x2,0x0)
├── AAPL,ig-platform-id = 07009B3E   (Data)
├── framebuffer-patch-enable = 01000000
├── framebuffer-stolenmem = 00003001
└── framebuffer-fbmem = 00009000
```

- `07009B3E`: Coffee Lake/Comet Lake desktop، لعرض الشاشة.
- `0300913E`: headless في Coffee Lake (iGPU للQuick Sync فقط مع dGPU).
- `0300C89B`: headless في Comet Lake (iGPU للQuick Sync فقط مع dGPU).
- `00009B3E`: بديل إذا لم يعمل `07009B3E`.
- قد تختلف القيم حسب اللوحة؛ راجع صفحة Dortania الخاصة بجيل معالجك.

### Intel مع dGPU

استخدم iGPU headless:

```text
PciRoot(0x0)/Pci(0x2,0x0)
└── AAPL,ig-platform-id = 0300913E
```

أو عطّل iGPU من BIOS إذا لم تكن تحتاجه. لا تضع إعدادات framebuffer كاملة لكرت لا تعرض عليه الشاشة.

### الصوت

```text
PciRoot(0x0)/Pci(0x1F,0x3)
└── layout-id = 0B000000   (مثال: layout 11)
```

الأفضل غالبًا استخدام `alcid=XX` في `boot-args` بدل `layout-id`، لأن AppleALC يقرأه مباشرة. تأكد من أن عنوان PCI للصوت هو `1F,3` في جهازك؛ بعض اللوحات القديمة تستخدم عنوانًا مختلفًا.

### AMD

احذف كل إدخالات `PciRoot` المتعلقة بـiGPU. لا يوجد iGPU مدعوم. كرت AMD المنفصل يعمل عادةً دون `DeviceProperties` إضافية، إلا إذا كنت تحتاج spoof أو `ATY,Rom#`.

## 4. Kernel

### Add

ترتيب الكيكستات مهم. القاعدة:

1. `Lilu.kext` أولًا.
2. `VirtualSMC.kext` ثم إضافاته.
3. `WhateverGreen.kext` (إن استخدمته).
4. كيكستات الصوت والشبكة وUSB.
5. كيكستات اللابتوب.

كل كيكست يجب أن يكون:

- `BundlePath` صحيحًا.
- `ExecutablePath` صحيحًا (داخل `Contents/MacOS`).
- `PlistPath` = `Contents/Info.plist`.
- `Enabled` = true.
- `Arch` = `Any`.

### Emulate

| المفتاح | Intel | AMD |
| :--- | :---: | :---: |
| `DummyPowerManagement` | False | **True** |
| `Cpuid1Data` | فارغ | فارغ |
| `Cpuid1Mask` | فارغ | فارغ |

### Patch

- **Intel:** فارغ في البداية.
- **AMD:** أضف باتشات [AMD Vanilla](https://github.com/AMD-OSX/AMD_Vanilla) كاملة. لا تعدّل `Replace` إلا وفق جدول عدد الأنوية.
- **بدون WhateverGreen:** قد تحتاج باتش AGDP يدويًا إذا كنت تستخدم `agdpmod=pikera`. راجع [دليل AMD](amd-guide.md#whatevergreen).

### Quirks

| المفتاح | Intel | AMD | ملاحظة |
| :--- | :---: | :---: | :--- |
| `AppleCpuPmCfgLock` | False* | False | *True للأجهزة القديمة إن لم تستطع تعطيل CFG. |
| `AppleXcpmCfgLock` | True* | False | *فقط إذا كان CFG Lock مفعّلًا. |
| `AppleXcpmExtraMsrs` | False | False | — |
| `AppleXcpmForceBoost` | False | False | — |
| `CustomSMBIOSGuid` | False | False | — |
| `DisableIoMapper` | True* | True* | *إذا كان VT-d مفعّلًا. لا تفعّله مع `AppleBCMWLANCompanion` لأنه يحتاج AppleVTD. |

!!! warning "VT-d وBCMC"
    إذا كنت تستخدم `AppleBCMWLANCompanion`، فأبقِ VT-d مفعّلًا في BIOS و`DisableIoMapper = False`، وإلا لن يعمل التعريف. لباقي الإعدادات، `DisableIoMapper = True` مع VT-d مفعّل يقلل مشاكل DMA.
| `DisableLinkeditJettison` | True | True | يحسن توافق Lilu. |
| `DisableRtcChecksum` | False | False | — |
| `ExtendBTFeatureFlags` | False | False | — |
| `ExternalDiskIcons` | False | False | — |
| `ForceAquantiaEthernet` | False | False | — |
| `ForceSecureBootScheme` | False | False | — |
| `IncreasePciBarSize` | False | False | — |
| `LapicKernelPanic` | False | False | True لبعض أجهزة HP. |
| `LegacyCommpage` | False | False | — |
| `PanicNoKextDump` | True | True | — |
| `PowerTimeoutKernelPanic` | True | True | — |
| `ProvideCurrentCpuInfo` | False | **True** | مطلوب لباتشات AMD. |
| `SetApfsTrimTimeout` | -1 | -1 | — |
| `XhciPortLimit` | False | False | لا تستخدمه بعد macOS 11.3. |
| `ThirdPartyDrives` | False | False | True لتفعيل TRIM تلقائيًا (اختياري). |

## 5. Misc

### Boot

| المفتاح | القيمة | ملاحظة |
| :--- | :---: | :--- |
| `HideAuxiliary` | False | اجعله True بعد التثبيت لإخفاء أدوات الاسترداد. |
| `PickerMode` | `Builtin` | أو `External` مع OpenCanopy. |
| `PickerAttributes` | 17 | يظهر الأيقونات والنصوص. |
| `ShowPicker` | True | — |
| `Timeout` | 5 | ثوانٍ. |
| `TakeoffDelay` | 0 | — |
| `PollAppleHotKeys` | True | — |

### Debug

| المفتاح | القيمة | ملاحظة |
| :--- | :---: | :--- |
| `AppleDebug` | True | أثناء التثبيت. |
| `ApplePanic` | True | — |
| `DisableWatchDog` | True | — |
| `Target` | 67 | سجل مفصل. |
| `DisplayDelay` | 0 | — |
| `DisplayLevel` | 2147483650 | قيمة Dortania الافتراضية. |

### Security

| المفتاح | القيمة | ملاحظة |
| :--- | :---: | :--- |
| `AllowNvramReset` | True | — |
| `AllowSetDefault` | True | — |
| `BlacklistAppleUpdate` | True | — |
| `ScanPolicy` | 0 | يعرض كل الأقراص. |
| `SecureBootModel` | `Default` | الإعداد الافتراضي. استخدم `Disabled` إذا أردت تحديثات OTA (انظر [تحديثات macOS](macos-updates.md)). |
| `Vault` | `Optional` | — |
| `DmgLoading` | `Signed` | — |
| `ExposeSensitiveData` | 6 | — |

### Tools

أضف `OpenShell.efi` فقط، مع `Enabled = true`.

## 6. NVRAM

### Add

**GUID:** `7C436110-AB2A-4BBB-A880-FE41995C9F82`

| المفتاح | النوع | القيمة | ملاحظة |
| :--- | :--- | :--- | :--- |
| `boot-args` | String | `-v debug=0x100 keepsyms=1` | أثناء التثبيت. |
| `csr-active-config` | Data | `00000000` | SIP مفعّل. |
| `run-efi-updater` | String | `No` | يمنع تحديثات firmware الوهمية. |
| `prev-lang:kbd` | String | `en-US:0` | أو اتركه فارغًا. |

**GUID:** `4D1EDE05-38C7-4A6A-9CC6-4BCCA8B38C14`

| المفتاح | النوع | القيمة | ملاحظة |
| :--- | :--- | :--- | :--- |
| `UIScale` | Data | `01` | `02` لـHiDPI. |
| `DefaultBackgroundColor` | Data | `00000000` | أسود. |

### Delete

| المفتاح | القيمة |
| :--- | :---: |
| `WriteFlash` | True |

### boot-args

| الأمر | الوظيفة |
| :--- | :--- |
| `-v` | وضع تفصيلي؛ يعرض أين توقف الإقلاع. |
| `debug=0x100` | يمنع إعادة التشغيل عند Kernel Panic. |
| `keepsyms=1` | يحافظ على الرموز في تقرير الـPanic. |
| `alcid=XX` | يحدد layout الصوت لـAppleALC. |
| `agdpmod=pikera` | يعالج الشاشة السوداء في كروت Navi. |
| `-wegnoegpu` | يعطّل كرت الشاشة المنفصل (لابتوب). |
| `revpatch=sbvmm` | يظهر تحديثات OTA على SMBIOS غير مدعومة. |
| `-ibtcompatbeta` | بلوتوث Intel على Tahoe. |
| `npci=0x2000` | بديل عند غياب Above 4G. |
| `-igfxsklaskbl` | spoof Skylake إلى Kaby Lake. |
| `-igfxvesa` | تعطيل تسريع الرسوميات مؤقتًا. |
| `-x` | وضع آمن. |
| `-s` | وضع المستخدم الواحد. |
| `-lilubetaall` | **غير مطلوب** مع Lilu 1.7.1+ إلا لإصدارات beta قديمة. |

!!! warning "لا تكدّس الأوامر"
    كل أمر إضافي يزيد التعقيد. أضف فقط ما تحتاجه، واحذف `-v` بعد استقرار النظام.

### SIP

| القيمة | المعنى |
| :--- | :--- |
| `00000000` | SIP مفعّل (الأفضل). |
| `03000000` | تخفيف القيود؛ مطلوب لـVoodooHDA. |
| `430A0000` | قيمة NullMoth NVIDIA (`0x0A43`)؛ تضعف SIP بشدة. لا تستخدمها إلا مع [دليل NVIDIA](nvidia-gpu.md). |
| `FF0F0000` | SIP معطّل بالكامل؛ لا يُنصح به. |

## 7. PlatformInfo

### Generic

| المفتاح | القيمة |
| :--- | :--- |
| `SystemProductName` | حسب المنصة (جدول أدناه) |
| `SystemSerialNumber` | من GenSMBIOS |
| `MLB` | من GenSMBIOS |
| `SystemUUID` | من GenSMBIOS |
| `ROM` | 6 بايت من عنوان MAC Ethernet |
| `ProcessorType` | 0 |

### اختيار SMBIOS

| المنصة | SMBIOS الموصى به | ملاحظة |
| :--- | :--- | :--- |
| Intel مكتبي مع iGPU | `iMac20,1` | Tahoe يدعم iMac 2020. |
| Intel مكتبي مع dGPU | `MacPro7,1` | مناسب لكرت AMD منفصل. |
| AMD Ryzen مكتبي | `MacPro7,1` | أو `iMacPro1,1`، لكن `MacPro7,1` مدعوم في Tahoe. |
| لابتوب 16 بوصة (2019) | `MacBookPro16,1` | Coffee Lake في MacBook Pro 16 المدعوم. |
| لابتوب 13 بوصة Ice Lake | `MacBookPro16,2` | أربعة Thunderbolt 3. |

!!! danger "لا تستخدم SMBIOS غير مدعومة في Tahoe"
    `iMac19,1` و`MacBookPro15,1` و`iMacPro1,1` كانت مدعومة في إصدارات سابقة، لكنها ليست في قائمة SMBIOS المدعومة لـTahoe. استخدامها قد يمنع التحديثات أو يسبب مشاكل في الإقلاع.

### iMessage وiCloud

- استخدم سيريالًا فريدًا من GenSMBIOS.
- تحقق من السيريال في [Apple Coverage](https://checkcoverage.apple.com/) — يجب أن يكون «غير صالح» أو غير معروف، لا سيريال جهاز حقيقي.
- لا تشارك السيريال علنًا.
- لا تسجّل الدخول إلى iCloud قبل استقرار النظام، لتقليل خطر قفل الحساب.

## 8. UEFI

### Drivers

| Path | Enabled | ملاحظة |
| :--- | :---: | :--- |
| `OpenRuntime.efi` | ✅ | مطلوب. |
| `HfsPlus.efi` | ✅ | لقراءة HFS+. |
| `OpenCanopy.efi` | اختياري | واجهة رسومية. |
| `ResetNvramEntry.efi` | ✅ | خيار Reset NVRAM. |

### APFS

| المفتاح | القيمة |
| :--- | :---: |
| `MinDate` | -1 |
| `MinVersion` | -1 |

هذه القيم مناسبة لـBig Sur وما بعده، وتشمل Tahoe.

### Output

| المفتاح | القيمة |
| :--- | :--- |
| `TextRenderer` | `BuiltinGraphics` |
| `Resolution` | `Max` |
| `ProvideConsoleGop` | True |
| `UIScale` | 0 (تلقائي) |

### Quirks

| المفتاح | القيمة | ملاحظة |
| :--- | :---: | :--- |
| `RequestBootVarRouting` | True | — |
| `ResizeGpuBars` | -1 | — |
| `UnblockFsConnect` | False* | *True لأجهزة HP. |
| `EnableVectorAcceleration` | True | — |
| `IgnoreInvalidFlexRatio` | False* | *True لبعض Haswell/Broadwell. |
| `ReleaseUsbOwnership` | False | — |
| `DisableSecurityPolicy` | False | — |

## 9. قائمة تحقق نهائية

- [ ] `config.plist` مبني من `Sample.plist` المطابق لإصدار OpenCore.
- [ ] كل الكيكستات موجودة ومذكورة بالترتيب الصحيح.
- [ ] `Lilu` أول كيكست.
- [ ] `SecureBootModel = Default` (أو `Disabled` إن أردت OTA).
- [ ] `Vault = Optional`.
- [ ] `ScanPolicy = 0`.
- [ ] `csr-active-config = 00000000` (أو `03000000` لـVoodooHDA).
- [ ] `boot-args` مناسبة لعتادك.
- [ ] SMBIOS مدعوم في Tahoe.
- [ ] `ocvalidate` بلا أخطاء.
- [ ] EFI الاحتياطي جاهز.

بعد ذلك، انتقل إلى [دليل الكيكستات](kexts-guide.md) أو [إنشاء المثبت](installation-guide.md).
