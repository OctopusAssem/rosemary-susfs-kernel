# سجل جلسة 2026-12-22 — تعزيز SUSFS الكامل + سبب تعطّل تنزيل الموديولات | Session Log 2026-12-22 — Full SUSFS Hardening + Module-Download Root Cause

الجهاز: Redmi Note 10S (`rosemary`) — MIUI 14 / Android 13 — الكيرنل: `rosemary-miui_a13-seccomp-v5base-AnyKernel3_2.zip` (فرع `seccomp-real`) — المدير المستقر: `systemui-manager-v4.2.0-rc3-spoofed-v4-v2only.apk` (`com.miui.system.components`).

---

## 1) ما تم إنجازه وتأكيده فعليًا اليوم | Completed and verified today

### 1a) تعزيز SUSFS الأقصى على الجهاز — مكتمل 100% | Maximum SUSFS hardening on device — 100% complete

جميع المراحل الإلزامية مكتملة ومُثبتة بعد إعادة التشغيل:

| العنصر | الحالة | التفاصيل |
|---|---|---|
| SUSFS Standard | ✅ | `avc_log_spoofing=true`, `logging=false`, `hide_sus_mnts=true`, cmdline مزوّر |
| SUS Path | ✅ 8 مسارات | `/data/adb`, `/data/adb/ksu`, `/data/adb/modules`, `/data/adb/tricky_store`, `/data/recovery`, `/data/recovery/Fox`, `/data/adb/zygisksu`, `/debug_ramdisk` (كلها loop) |
| SUS Kstat | ✅ 9 مسارات | المسارات الثمانية + `/data/adb/ksu/bin` — النوع Normal (يديره ksud عند الإقلاع) |
| SUS Map | ✅ 7 | مكتبات zygisk |
| Open Redirect | ⬜ فارغ | مقصود — لا يُستخدم |
| `/proc/cmdline` مزوّر | ✅ مثبت بعد الريستارت | `verifiedbootstate=green` يُقرأ فعليًا من `/proc/cmdline` |

**وصفة سبووف الـcmdline (المكتشفة اليوم):** حقل المدير «Path to fake cmdline/bootconfig file» يقبل **مسار ملف** فقط، ليس النص. الطريقة الصحيحة:

```sh
su
cat /proc/cmdline > /data/adb/ksu/fake_cmdline.txt
sed -i 's/verifiedbootstate=orange/verifiedbootstate=green/g' /data/adb/ksu/fake_cmdline.txt
chmod 644 /data/adb/ksu/fake_cmdline.txt
# ثم ضع المسار /data/adb/ksu/fake_cmdline.txt في المدير واحفظ وأعد التشغيل
```

بعد إعادة التشغيل: `/proc/cmdline` يعرض `verifiedbootstate=green` بينما `secureboot=1` و`fuse_state=0x4e` تبقى كما هي، والمسافة المزدوجة بعد `root=/dev/ram` محفوظة (دليل أن الكيرنل يخدم الملف المزوّر). **الملف دائم — لا يُحذف.**

### 1b) تدقيق Duck Detector — النتيجة كاملة | Duck Detector audit — full results

**الحصيلة: 22 جاهز / 2 خطر / 4 تحذير.**

- **نظيف بالكامل:** فحوص SU، بصمة الكيرنل، حالة البوتلودر (attested: locked + green + Verified)، الخصائص من 3 مصادر، Mounts/Zygisk/Memory/CustomROM/PIF، وفحوص المدير العميقة (supercall، prctl، setresuid، mount drift) كلها فشلت/انحُجبت كما يجب.
- **خطر #1 — SELinux:** قناة Netlink تكشف أن السياقات `u:r:ksu:s0` و`u:object_r:ksu_file:s0` و`u:object_r:lsposed_file:s0` معرّفة في السياسة الحية (التمييز عبر EACCES vs EINVAL). هذا مستوى كيرنل (BakaSU/LSPosed يعرّفون الأنواع) — **غير قابل للإصلاح من SUSFS Manager**؛ يظهر فقط في أدوات الفحص البحثية، لا في التطبيقات العادية أو البنوك.
- **خطر #2 — TEE/RKP:** سجل تزويد Key Attestation التقط قبل أيام يحمل `vb_state="orange"` (لحظة تاريخية — الجهاز كان مفتوح البوتلودر عند التزويد). `com.android.rkpdapp` **غير موجود** على الروم (التزويد عبر Google Play services)؛ القرار: **لا مسح يدوي** — شهادة التزويد تنتهي 2026-12-30 والتجديد تلقائي؛ يُعاد الفحص بعد 3-5 أيام من التجديد.
- **تحذيرات:** ADB مفعّل (يُقفل بعد الانتهاء)، Termux مثبت (قرار مستخدم)، المدير يُكشف عبر anchors تقنية (`libksud.so` payload + كلاسات) لا بالاسم، وفحص inode في `/data/local/tmp` (تجميلي).

### 1c) السبب الجذري لتعطّل تنزيل تحديثات الموديولات — مُشخَّص ومُصلَح في السورس | Module-download root cause — diagnosed and fixed in source

المدير (والمرجعية أعلى BakaSU نفسها) كان يستدعي نقاطًا **يائسة** من موقع موديولات KernelSU:

- `https://modules.kernelsu.org/modules.json` → **404**
- `https://modules.kernelsu.org/module/<id>.json` → **404**

الموقع هاجر إلى Registry API v1 (تم التحقق من كل النقاط التالية مباشرة — كلها **200**):

| القديم (ميت) | الجديد (شغال) |
|---|---|
| `/modules.json` (مصفوفة مباشرة) | `/api/v1/index.json` ثم `/api/v1/modules.json` (مغلّف بـ `{schemaVersion, buildId, modules:[…]}`) |
| `/module/<id>.json` | `/api/v1/modules/<id>.json` (تفاصيل + `releases[].zip{url,name,size,sha256}` + `changelogHtml`؛ الـreadme = مسار نسبي `api/v1/modules/<id>/readme` يرجع HTML) |

**الإصلاح مرفوع** على ريبو المدير `OctopusAssem/MiuiSystem` (فرع `main`):

- `9a0cadb5` — إعادة كتابة `ModuleCatalogRepository.kt` على api/v1 (مع الحفاظ على نماذج البيانات والواجهة العامة) + رابط صفحة الموديول في `OnlineModuleDetail.kt` → `https://modules.kernelsu.org/en/modules/<id>/`
- `70b5d18e` — إصلاح خطأ ترجمة Kotlin (`Inapplicable candidate: CharSequence.isEmpty`)
- `89b38f40` — رفع versionCode (`+1100` بدل `+700`) → البناء الجديد = 35626 > 35265 المثبت

البناء عبر `manager-custom.yml` نجح، والـdex الناتج يحتوي فعليًا `api/v1/modules` ولم يعد يحتوي المسار القديم.

---

## 2) ما لم يكتمل اليوم — بصراحة | What did NOT complete today — stated plainly

**بناء مدير جديد موقّع فشل عند التثبيت/التشغيل على الجهاز**، وأُوقفت المحاولة قبل تشخيص السبب.

- الملف: `rosemary-manager-35626-modfix.apk` (SHA-256 `61c62ef4e6094a8fd6c7878a23c843c506b4d3ea0788788b19b53d2070e294ec`)
- الهوية مطابقة للمثبت: نفس الباكدج `com.miui.system.components`، نفس الاسم SystemUI، versionCode 35626 > 35265، توقيع v2-only بشهادة الكيرنل `eac9123b…` نفسها، `resources.arsc` مخزنة ومنزاحة على 4 بايت، وبنفس سياسة الإخفاء (بدون payload خارجي).
- رسالة الخطأ الدقيقة **لم تُسجَّل** (لم يُلتقط ناتج `adb install` ولا logcat).
- **المانجر المثبت المستقر لم يُمس** — الجهاز يعمل بالقرينة القديمة المثبتة، والروت والإخفاء كاملان كما في القسم 1a.
- **ملاحظة مهمة:** إصلاح الكتالوج نفسه غير متهم بالفشل — النقاط الجديدة مُتحقق منها مباشرة (200) والكود يُترجم ويُبنى بنجاح. المشكلة في خطوة التغليف/التثبيت، وستُشخَّص في جلسة قادمة بناءً على رسالة الخطأ الفعلية.

---

## 3) خطوات قادمة | Next steps

1. تشخيص فشل تثبيت/تشغيل `rosemary-manager-35626-modfix.apk` (ناتج `adb install` + logcat) ومقارنته هيكليًا بالـAPK المستقر المثبت.
2. إعادة فحص Duck بعد تجديد RKP التلقائي (بعد 2026-12-30) للتأكد من اختفاء خطر #2.
3. قفل USB debugging بعد استقرار الجهاز.

---

## 4) مراجع | References

- الكيرنل المستقر: release [`v5-verified-pair-2026-09-30`](https://github.com/OctopusAssem/rosemary-susfs-kernel/releases/tag/v5-verified-pair-2026-09-30) (كيرنل + مدير، شهادة `eac9123b…` مسجلة في جدول الكيرنل)
- ريبو الكيرنل: `OctopusAssem/NonGKI_Kernel_Build_2nd` (فرع `seccomp-real`)
- ريبو المدير (سور الإصلاح): `OctopusAssem/MiuiSystem` — commits `9a0cadb5`, `70b5d18e`, `89b38f40`
- Registry API الجديد: https://modules.kernelsu.org/api/v1/index.json
- قيود لا تُلمس: `su_compat=1`, `sulog=0`, `adb_root=0`, `logging=false`, `uname=default`, Open Redirect فارغ، لا تثبيت مدير 35341/35348، الملف `/data/adb/ksu/fake_cmdline.txt` دائم.

---

*Device: Redmi Note 10S (`rosemary`), MIUI 14 / Android 13. Stable kernel: `rosemary-miui_a13-seccomp-v5base-AnyKernel3_2.zip` (`seccomp-real`). Stable manager: `systemui-manager-v4.2.0-rc3-spoofed-v4-v2only.apk` (`com.miui.system.components`, v2-only, cert `eac9123b…` registered in the v5 kernel table).*
