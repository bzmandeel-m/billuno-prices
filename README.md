# Billuno price list

The approved list of subscription services and prices used by the Billuno app's amount search.

- The app downloads `MerchantCatalogue.json` from this repository when someone taps **Check for price updates** (and quietly once a week).
- The app only uses a file that passes all of its checks, has a **newer** `catalogueVersion`, and isn't much smaller than the current list. Otherwise it keeps the list built into the app.
- To publish a change: edit prices, raise `catalogueVersion` (e.g. `2026.12.13.1` → `2026.12.20.1`), commit to `main`.

Prices marked `"confidence": "reported"` / `"region": "global"` are usually US list prices before tax, not Bahrain prices.

---

# قائمة أسعار Billuno

القائمة المعتمدة للخدمات وأسعار الاشتراكات التي يستخدمها تطبيق Billuno للبحث بالمبلغ. يحمّل التطبيق هذا الملف عند الضغط على «تحقق من تحديث الأسعار» (ومرة أسبوعياً تلقائياً)، ولا يستخدمه إلا إذا كان صالحاً وأحدث من القائمة الموجودة.
