# החלטות אופטימיזציה — והסיבות מאחוריהן

המסמך הזה הוא הלב של הסקיל. לא לקפוץ עליו — כל החלטה כאן נלמדה מנזק כסף בקמפיינים אמיתיים.

---

## 1. Attribution: 7d Click + 1d View — לא 7d Click בלבד

**הברירה הנכונה:** `7-day click + 1-day view` (`'7d_click_1d_view'` ב-API).

**Why:** iOS14.5+ ATT (App Tracking Transparency) חוסם 40-60% מאירועי דפדפן (Pixel) — הם פשוט לא מגיעים. ה-1-day view "מציל" אותות View Through שמטא יודעת לקשור גם בלי Pixel נקי, דרך ה-Ad Network.

**מה זה לא:** זה לא view-through של 7 ימים — שהיא הגדרה רעה כי מנפחת attribution. רק 1 יום.

**איך לבדוק:** ב-`mcp__meta-ads__create_ad_set` הוסף `attribution_setting: '7d_click_1d_view'`.

**מתי לסטות:** אם ה-CAPI שלך נקי לחלוטין (יש 90%+ Event Match Quality) — אפשר לחזור ל-7d Click. אבל זה נדיר. דיפולט = 7d Click + 1d View.

---

## 2. Optimization Goal: PURCHASE — אבל עם תוכנית מילוט ל-IC

**הברירה הנכונה לשבוע 1:** `OFFSITE_CONVERSIONS` עם `custom_event_type: 'PURCHASE'`.

**Why:** רוצים optimisation אמיתית ל-$, לא ל-funnel-events. PURCHASE זה האות הכי חזק שמטא יכולה לקבל.

**הבעיה:** מטא צריכה ~30-50 conversions בשבוע ללמוד. אם ה-tripwire $7 ממיר אחד ל-100 visitors, $30/יום נותן 5-10 visitors ביום = 35-70/שבוע = אפשר רק 1-2 רכישות. **לא מספיק.**

**הפתרון — תוכנית מילוט:**
- אם אחרי **7 ימים** יש **0 רכישות** או **< 3 רכישות**: עבור ל-`INITIATE_CHECKOUT` (יש פי 5-10 יותר IC events מ-Purchase).
- IC נותן למטא אות אמיתי לעבוד עליו, מבלי לאבד את הקשר ל-revenue.

**איך לעבור:** **חייבים ליצור Ad Set חדש (V2).** מטא חוסמת עריכת `promoted_object` באד-סט קיים (השגיאה: "Can't Make Edits to Published Ad Set"). שלבים:
1. צור AS חדש V2 עם optimization=IC.
2. צור מודעה חדשה באס החדש (אפשר להשתמש באותם creative_ids — Social Proof עובר).
3. השהה את ה-AS הישן.

---

## 3. Audience: Advantage+ ON תמיד

**הברירה הנכונה:** `targeting_automation: { advantage_audience: 1 }`.

**Why:** ה-ML של מטא ב-2026 חזק יותר מבחירת אינטרסים ידנית. הוא מסנן את ה-non-converters תוך 3-5 ימים. אינטרסים שאתה מגדיר הופכים ל-suggestion (לא פילטר).

**בלי Advantage+:** האד-סט מוגבל לאינטרסים שאתה הגדרת — בדרך כלל קור צר מדי, frequency עולה מהר, CPA קופץ אחרי 5 ימים.

**עם Advantage+:** מטא מתחילה מהאינטרסים שלך אבל מתרחבת לקהל דומה. זה מה שעובד ב-2026.

**מתי לסטות:** אם אתה בנישה מאוד מאוד צרה (B2B SaaS, $5000+ tickets) — Advantage+ מתבזבז על קהל לא רלוונטי. אבל לקורסים דיגיטליים $50-$300 — תמיד ON.

---

## 4. Age: 25-65 (לא 30-50)

**הברירה הנכונה:** `age_min: 25, age_max: 65`.

**Why:** מטא 2026 דורשת `age_min ≤ 25` ו-`age_max ≥ 65` כש-Advantage+ Audience ON. אם תגדיר 30-50, מטא תזרוק שגיאה: "Audience too narrow for Advantage+".

**הפתרון:** הגדר 25-65, וסמוך על ה-ML למצוא את ה-30-50 בתוך הקהל.

**מה לא לעשות:** לכבות Advantage+ כדי לקבל 30-50 — תפסיד ביצועים יותר ממה שתרוויח מהמיקוד.

---

## 5. Placements: Advantage+ — לא Reels בלבד

**הברירה הנכונה:** `targeting: { ... }` בלי `publisher_platforms` או `device_platforms` — ברירת המחדל היא Advantage+ Placements (כל המקומות).

**Why:** Reels-בלבד מגביל את המלאי בצורה דרסטית, במיוחד עם פיקסל קר וקהל קר. CPM ב-Reels-בלבד יכול להיות פי 2-3 מ-Advantage+ Placements.

**טעות נפוצה:** לחשוב ש"וידאו = Reels בלבד". זה לא נכון. וידאו ב-Advantage+ Placements ייצא ב-Reels (אם זה הפורמט הכי טוב) אבל גם ב-Stories, Feed, Explore, Marketplace, Audience Network — לפי מה שעובד.

**ההיסטוריה:** קמפיין Padres התחיל עם Reels-only ($10/יום, וידאו). אחרי 3 ימים — מלאי מאוד נמוך, CPM גבוה. הרחבה ל-All Placements הורידה CPM ב-40% וקיבלה את אותו וידאו ל-Stories שזה היה Hit.

---

## 6. Pixel + CAPI: שניהם, אחרת אופטימיזציה כוזבת

**Pixel לבד:** iOS14+ חוסם 40-60% מהאירועים. מטא רואה רק חצי מההמרות → אופטימיזציה לא מדויקת → CAC גבוה.

**CAPI לבד:** מאבדים אירועי דפדפן עשירים (PageView, ViewContent, Add To Cart). מטא רואה רק רכישות, לא יודעת לבנות retargeting.

**שניהם — Deduplication:** מטא יודעת לסנן כפילויות אם יש `event_id` זהה בין Pixel ו-CAPI.

**הצ'קליסט:**
1. PixelYourSite (או Pixel manual code) על כל דפי הנחיתה — Header.
2. Hotmart/Stripe webhook ל-CAPI עם access token + Pixel ID.
3. בדיקה ב-Events Manager → Test Events: PageView מ-Pixel + Purchase מ-CAPI מגיעים.
4. **Event Match Quality > 8.0** — אם פחות מזה, חסרים נתונים (email, phone) ב-CAPI.

---

## 7. # מודעות לאד-סט: 2 (לא 3+, לא 1)

**Why 2:**
- $30/יום ל-2 מודעות = $15 לכל אחת = למידה יציבה.
- 5 מודעות עם $6/יום כל אחת = רעש סטטיסטי, אף אחת לא יוצאת מ-Learning.
- מודעה אחת = אין השוואה, אין יכולת לזהות winner.

**מתי להוסיף שלישית:** רק אחרי שמודעה אחת **הוכיחה כשל** (CTR < 1.0% עם 2,000+ impressions). אז להחליף, לא להוסיף.

**איך להחליף:** השהה את הכושלת, צור חדשה. אל תשנה את הקיימת — חבל על Social Proof שצברה.

---

## 8. Frequency Cap

**ברירת מחדל:** **בלי cap** בשבוע 1-2.

**Why:** למטא יש frequency capping פנימי לקהל גדול (>1M). הוספת cap ידני בשבוע 1 מגבילה את הלמידה.

**מתי להוסיף:** אם אחרי 14 ימים frequency > 3.5 שבועי, להוסיף `frequency_control_specs: [{ event: 'IMPRESSIONS', interval_days: 7, max_frequency: 2 }]`.

---

## 9. Bid Strategy

**הברירה הנכונה:** `LOWEST_COST_WITHOUT_CAP` (ברירת מחדל של מטא).

**מה לא לבחור בשבוע 1:** `COST_CAP` או `BID_CAP`. אלה דורשים נתונים שאין לך עדיין.

**מתי לעבור ל-COST_CAP:** אחרי 30+ ימים עם CPA יציב, אם אתה רוצה לעצור scaling שמעלה CPA — להגדיר cost_cap קצת מעל ה-CPA הממוצע שלך.

---

## 10. Budget Optimization: ABO ב-1-3 שבועות, CBO אחר כך

**ABO** = Ad Set Budget. אתה קובע $X/יום לכל אד-סט. **תקציב מובטח, נתונים נקיים.**

**CBO** = Campaign Budget. מטא מחלקת תקציב בין אד-סטים אוטומטית. **scale טוב, אבל מסתיר נתונים.**

**הכלל:** ABO בשבועות 1-3, אז יש לך נתונים. CBO משבוע 4 ואילך אם רוצים scale.

**טעות נפוצה:** לפתוח עם CBO. מה שקורה: מטא מעדיפה אד-סט אחד, השאר רעבים, אתה לא יודע אם הם רעים או רק לא קיבלו תקציב. ABO פותר את זה.

---

## טבלת החלטה מהירה — שבוע 1

| הגדרה | ערך |
|---|---|
| Budget level | ABO (Ad Set) |
| Optimization | OFFSITE_CONVERSIONS → PURCHASE |
| Attribution | 7d Click + 1d View |
| Audience | Advantage+ ON |
| Age | 25-65 |
| Placements | Advantage+ (כל המקומות) |
| Bid strategy | LOWEST_COST_WITHOUT_CAP |
| Ads/Ad Set | 2 |
| Frequency cap | אין |
| Pixel + CAPI | שניהם |

**אל תסטה מהטבלה הזאת בלי סיבה ספציפית מתועדת.**
