---
name: meta-ads-tripwire-campaign
description: Use when the user wants to launch, plan, or scale a Meta Ads (Facebook/Instagram) campaign for a digital course or info-product using a tripwire funnel ($5-$15 entry → $50-$100 upsell). Trigger on phrases like "אני רוצה להעלות קמפיין", "להריץ פרסום בפייסבוק", "tripwire", "VSL", "קורס דיגיטלי", "Meta Ads", "להוציא מודעות", or any request to set up a paid acquisition funnel for a digital product. Also use when reviewing or fixing an existing tripwire campaign that isn't converting. Even if the user says "just give me a campaign" without details, use this skill — it knows what to ask.
---

# Meta Ads Tripwire Campaign Builder

סקיל זה מנחה אותך לבנות קמפיין Meta Ads מלא למוצר דיגיטלי (קורס, מנוי, ספר דיגיטלי) במודל **tripwire funnel** — כניסה זולה ($5-$15) → upsell יקר ($50-$100) → VSL פרימיום ל-retargeting.

הסקיל בנוי על שיטה שהוכחה בקמפיין חי בשוק לטינו-אמריקאי (Mexico + Colombia + Chile + Costa Rica), עם כל ההחלטות והסיבות שמאחוריהן.

---

## איך לעבוד עם הסקיל

הזרימה תמיד אותה זרימה:

1. **גילוי (Discovery)** — לאסוף 12 פרטים על המוצר, הקהל, המצב הטכני. ראה [`references/discovery-checklist.md`](references/discovery-checklist.md).
2. **ארכיטקטורה** — לתכנן מבנה קמפיינים/אד-סטים/מודעות. ראה [`references/architecture.md`](references/architecture.md).
3. **מצב טכני** — לוודא Pixel + CAPI + דפי נחיתה + Hotmart/פלטפורמת תשלום. ראה [`references/technical-setup.md`](references/technical-setup.md).
4. **קופי** — לבנות 5-7 מודעות לפי 4 פורמולות. ראה [`references/ad-copy-patterns.md`](references/ad-copy-patterns.md).
5. **השקה ב-PAUSED** — להעלות הכל למטא במצב PAUSED. **לעולם לא להפעיל בלי אישור מפורש של המשתמש.**
6. **ניטור והחלטות** — מתי להגדיל/לכבות/להחליף אופטימיזציה. ראה [`references/optimization-decisions.md`](references/optimization-decisions.md).

---

## כלל זהב: אישור לפני כל שינוי בכסף

זה הכלל הכי חשוב בסקיל. **לעולם** אל תפעיל קמפיין, תשנה תקציב, תכבה מודעה, או תעדכן optimization_goal **בלי שהמשתמש אמר במפורש "אישור" או "תפעיל"**.

הכל ב-PAUSED עד שהוא אומר אחרת. הצג המלצות, חכה לאישור.

**Why:** כסף אמיתי זורם דרך הקמפיינים האלה. שינוי לא מאושר יכול לשרוף $100+ ביום. גם החלטות "ברורות" כמו "תכבה מודעה שלא ממירה" — תציג ותשאל. עדיף לשאול פעמיים.

---

## Discovery — מה לשאול לפני שעושים משהו

לפני שאתה כותב שורת קוד או מתכנן קמפיין, אסוף את המידע הבא. אל תנחש — שאל. אם המשתמש מתעצבן, הסבר שכל דקה ב-Discovery חוסכת $50 בקמפיין.

**הרשימה המלאה ב-[`references/discovery-checklist.md`](references/discovery-checklist.md). זה מה שחיוני לפני התחלה:**

1. **המוצר:** מה זה? (קורס, מנוי, eBook). מי הקהל? איזו בעיה זה פותר?
2. **המחיר:** Tripwire $? + Premium $? (המלצה: $7 + $59-$69)
3. **שווקים:** באילו מדינות אנחנו מתחילים? (המלצה: 1-2 מדינות בלבד בשבוע 1)
4. **שפה:** באיזו שפה הקופי? (חשוב במיוחד לשוק לטיני — ספרדית עם הבדלים בין MX/CO/CL)
5. **דפי נחיתה:** האם קיימים? URLs? פיקסל מותקן?
6. **חשבון מטא:** Ad account ID? Page ID? Instagram account?
7. **פיקסל:** Pixel ID? CAPI מחובר? (אם לא — זה blocker, חייב לפני השקה)
8. **פלטפורמת תשלום:** Hotmart, Stripe, אחר? Webhook ל-CAPI?
9. **תקציב יומי כולל:** המלצה: $40-$70/יום למדינה ראשונה
10. **קריאייטיבים:** יש תמונות + וידאו? פורמטים? (1:1, 9:16, 4:5)
11. **MCP מטא מותקן?** הסקיל צריך את meta-ads MCP כדי לבצע. אם לא מותקן — הוא יכול לתת הנחיות ידניות, אבל מומלץ להתקין.
12. **Custom audiences קיימים?** Visitors, Purchasers, IC? (אם כן — נשתמש ל-retargeting אחרי 7 ימים)

**אל תמשיך עד שיש לך את 1-9. 10-12 אפשר לאסוף תוך כדי.**

---

## ארכיטקטורת קמפיין מומלצת — שבוע 1

המבנה הבסיסי, מותאם למוצר tripwire $7 + premium $59-$69:

| Campaign | Objective | תקציב/יום | Ad Sets | מודעות |
|---|---|---|---|---|
| **CAMP-1: [Country1] Tripwire $7** | OUTCOME_SALES | $30-40 | 1 image + 1 video | 2-3 image + 1 video |
| **CAMP-2: [Country2] Tripwire $7** | OUTCOME_SALES | $20-30 | 1 image + 1 video | 2-3 image + 1 video |
| **CAMP-3: VSL Premium $59** | OUTCOME_SALES | $20 (PAUSED) | 1 retargeting | 2 |

**סה"כ שבוע 1:** $50-$70/יום, 7 מודעות, 2 שווקים. CAMP-3 נשאר PAUSED עד שיש 200+ visitors מ-CAMP-1/2.

**Why ABO ולא CBO בשבוע 1:** שליטה מלאה בתקציב פר-אד-סט. CBO מסתיר נתונים בשבועות הראשונים.
**Why להפריד image לוידאו:** מודעות מתחרות באוקציה. ב-אד-סט אחד, מטא מעדיפה את הזולה (לרוב התמונה). הפרדה = השוואה נקייה.
**How to apply:** אחרי 7-14 ימים עם נתונים — לשקול CBO ו-Lookalikes.

פירוט מלא של ה-ad sets, targeting, וההחלטות מאחוריהן: [`references/architecture.md`](references/architecture.md).

---

## הגדרות אופטימיזציה — ברירות מחדל לא ניתנות לערעור

השלב הזה קריטי. החלטות שגויות פה ישרפו תקציב.

| הגדרה | ערך | למה |
|---|---|---|
| **Optimization Goal** | OFFSITE_CONVERSIONS → PURCHASE | האות הכי חזק. אם פחות מ-30 רכישות/שבוע אחרי 7 ימים → לעבור ל-INITIATE_CHECKOUT |
| **Attribution** | 7d Click + 1d View | iOS14+ ATT חוסם 40-60% מהמרות. ה-1d View מציל את האותות |
| **Audience** | Advantage+ ON | ה-ML של מטא מסנן מהר. אינטרסים הופכים ל-suggestion |
| **Age** | 25-65 | מטא 2026 דורשת age_min ≤ 25 ו-age_max ≥ 65 כש-Advantage+ ON |
| **Placements** | Advantage+ (כל המקומות) | Reels-בלבד מגביל מלאי. פתיחה לכל המקומות = CPM יורד |
| **Budget** | $15+ למודעה ביום | פחות מזה = רעש סטטיסטי, לא למידה |
| **# מודעות לאד-סט** | 2 (לא 3+) | $30/יום ל-2 מודעות = $15 לכל אחת = למידה יציבה |

**⚠️ מגבלת מטא קריטית:** אסור לערוך promoted_object/optimization_goal/pixel באד-סט אחרי publish. אם רוצים לשנות — חייבים ליצור Ad Set חדש (V2) ולהעביר אליו את המודעות. **תכנן נכון בפעם הראשונה.**

הסבר מלא לכל החלטה ומתי לסטות: [`references/optimization-decisions.md`](references/optimization-decisions.md).

---

## בנייה דרך Meta Ads MCP — לא ידנית

**אסור להגיד למשתמש "תיכנס ל-Ads Manager ותעשה X-Y-Z".** המשתמש מצפה שאתה תבצע דרך ה-MCP.

הזרימה:
```
1. mcp__meta-ads__validate_token  (לוודא שיש גישה)
2. mcp__meta-ads__get_ad_accounts  (לבחור חשבון)
3. mcp__meta-ads__create_campaign  (status: PAUSED, objective: OUTCOME_SALES)
4. mcp__meta-ads__create_ad_set   (status: PAUSED, optimization: OFFSITE_CONVERSIONS, attribution: 7d_click_1d_view)
5. mcp__meta-ads__upload_creative_asset  (תמונות + וידאו)
6. mcp__meta-ads__create_ad_creative
7. (יצירת ad — דרך create_ad_creative או דרך הפלטפורמה הרלוונטית)
8. mcp__meta-ads__preview_ad  (להציג למשתמש לפני אישור)
```

**לפני כל קריאת API שמשפיעה על כסף — להציג סיכום ולחכות לאישור.**

אם MCP לא מותקן — לפני שאתה מסכים לעבוד ידנית, הצע למשתמש להתקין דרך הסקיל `workshop-setup:weekly-dashboard` או `update-config`. מסור לו את הקישור של meta-ads MCP server.

---

## Pixel + CAPI — ה-Blocker האולטימטיבי

**בלי שני אלה — הקמפיין לא יעבוד.** אל תיתן למשתמש להעלות קמפיין בלי לוודא:

1. **Pixel Base Code** מותקן בכל דפי הנחיתה (Header)
2. **PixelYourSite** או דומה מתקין events: PageView, ViewContent, InitiateCheckout, Purchase
3. **CAPI** (Conversions API) מחובר משרת התשלומים (Hotmart/Stripe) ל-Pixel ID
4. **Test Events:** רץ test על דף Tripwire ועל Thank You — לוודא PageView + Purchase מגיעים

**Why חיוני:** iOS14+ ATT חוסם ~40-60% מאירועי דפדפן. בלי CAPI, מטא רואה רק חצי מההמרות → אופטימיזציה כוזבת → CAC גבוה פי 2.

מדריך מלא להגדרה (Hotmart, Stripe, WordPress + PixelYourSite): [`references/technical-setup.md`](references/technical-setup.md).

---

## כללי Kill / Scale אוטומטיים

אחרי שהקמפיין רץ — מה החוקים?

| מצב | פעולה | אחרי | למה |
|---|---|---|---|
| CPA > 2x מחיר tripwire | כיבוי הקריאייטיב | 3 ימים, 500+ impressions | לא יוצא ROAS חיובי גם עם upsells |
| CTR < 1.0% | כיבוי הקריאייטיב | 2 ימים, 2,000+ imp | hook לא עובד, חבל על תקציב |
| 0 רכישות אחרי 7 ימים | החלפה ל-IC optimization | 7 ימים | אין אות PURCHASE ללמידה |
| CPA < 0.5x tripwire + 10+ המרות | הגברה +20% | מיידי | מנוע — להאיץ |
| ROAS > 3.0x ל-3 ימים | שכפול אד-סט / הוספת LAL | מיידי | למצוא דמויי-קונים |
| Frequency > 3.5 | רוטציית קריאייטיב | מיידי | קהל מתעייף |

**כל פעולה מהאלה — דורשת אישור מפורש מהמשתמש לפני ביצוע.** הצג את המצב, את ההמלצה, את הסיבה — ואז חכה.

---

## תקשורת עם המשתמש — דפוס

המשתמש לא תמיד טכני. כשאתה מסביר משהו, הזרימה היא:

1. **השורה הראשונה — בעברית פשוטה, יומיומית.** "המודעה לא ממירה — כדאי לכבות אותה."
2. **השורה השנייה — הסבר טכני קצר.** "ה-CTR נמוך (1.2%) ויש כבר 2,500 חשיפות, מה שאומר שמטא הציגה אותה מספיק כדי להגיד שה-hook לא עובד."
3. **השורה השלישית — המלצה + שאלה.** "אני ממליץ לכבות את 'Ad 03 - Apoyo o Presión'. מאשר?"

אל תפיל על המשתמש 10 צעדים בבת אחת. אם יש שלב — קבל אישור, בצע, חזור עם תוצאה, המשך לשלב הבא.

---

## דברים נוספים בסקיל

- **[`references/architecture.md`](references/architecture.md)** — מבנה מפורט של קמפיינים, אד-סטים, וטירגוטים לכל שווקים שונים. כולל דוגמת "Tier-1 cities" לאיכות גבוהה יותר.
- **[`references/optimization-decisions.md`](references/optimization-decisions.md)** — כל ההחלטות (attribution, audience, placements, optimization goal) עם הסבר ומתי לסטות.
- **[`references/discovery-checklist.md`](references/discovery-checklist.md)** — 30 שאלות מסודרות לפי קטגוריה. השתמש בזה כצ'קליסט.
- **[`references/ad-copy-patterns.md`](references/ad-copy-patterns.md)** — 4 פורמולות קופי שעבדו (Silencio, Lo Peor, Apoyo o Presión, Figura) + מבנה כללי שאפשר להחיל על כל מוצר.
- **[`references/technical-setup.md`](references/technical-setup.md)** — Pixel + CAPI + Hotmart + WordPress integration step-by-step.

---

## הערה על שפה ומיקוד שוק

הסקיל הזה נבנה במקור לשוק לטינו-אמריקאי בספרדית. הפורמולות (Silencio, Lo Peor) מותאמות לשפה רגשית ספרדית. **אם המשתמש עובד בשוק אחר** (עברית, אנגלית, פורטוגזית), הפורמולות הרגשיות עדיין רלוונטיות — תרגם את המבנה, לא את המילים.

לשוק ישראלי בעברית: שמור על הקצב הקצר, השאלות הרטוריות, וה-CTA הישיר. ראה [`references/ad-copy-patterns.md`](references/ad-copy-patterns.md) להתאמות.
