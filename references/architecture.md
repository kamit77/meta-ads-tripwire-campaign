# ארכיטקטורת קמפיין — פירוט מלא

## עקרון המבנה

המבנה מבוסס על שלושה עקרונות שעבדו בפועל:

1. **ABO לפני CBO** — תקציב פר אד-סט (Ad Set Budget Optimization), לא תקציב פר קמפיין. שליטה מלאה ב-3-4 שבועות הראשונים, מעבר ל-CBO רק כשיש 30+ ימי data.
2. **הפרדה בין פורמטים** — מודעות תמונה ווידאו לא באותו אד-סט. הן מתחרות על אותם דולרים והאלגוריתם תמיד יעדיף את הזולה (לרוב התמונה).
3. **שוק אחד או שניים בהתחלה** — לא 5. עדיף $40/יום ב-MX יציב מ-$10/יום ב-5 מדינות שאף אחת לא לומדת.

---

## תבנית — שבוע 1 (2 שווקים)

```
CAMP-1: [Country1] Tripwire $7         [OUTCOME_SALES, $40/day]
├── AS-1.1 [Country1]-Image-V1          [$30/day, 2 image ads]
│    ├── Ad: Hook A image
│    └── Ad: Hook B image
└── AS-1.2 [Country1]-Video-V1          [$10/day, 1 video ad]
     └── Ad: Hook A video (All Placements)

CAMP-2: [Country2] Tripwire $7         [OUTCOME_SALES, $30/day]
├── AS-2.1 [Country2]-Image-V1          [$20/day, 2 image ads]
│    ├── Ad: Hook A image (localized)
│    └── Ad: Hook B image (localized)
└── AS-2.2 [Country2]-Video-V1          [$10/day, 1 video ad]
     └── Ad: Hook A video (localized)

CAMP-3: VSL Premium $59                [OUTCOME_SALES, PAUSED]
└── AS-3.1 Retargeting Visitors 60d    [$20/day כשמופעל]
     ├── Ad: VSL hook 1
     └── Ad: VSL hook 2
```

**סה"כ שבוע 1:** $70/יום, 7 מודעות, 4 אד-סטים פעילים. CAMP-3 מחכה ל-1,000+ visitors.

---

## תבנית — שבוע 2-3 (הוספת ניסויים)

אחרי 7 ימים אם יש סימני חיים (CTR > 1.5%, IC > 0):

- **Cross-pollination test:** קח את הקריאייטיב המנצח ב-Country1 ושכפל ל-Country2 (עם URL ומטבע מקומיים). זה מבודד אם הבעיה היא הקריאייטיב או השוק.
- **+2 שווקים נוספים בתקציב מבחן** — $20/יום למדינה, אוטו-סטופ אחרי 3-5 ימים. זה ניסוי של $60-$100 שעונה על "האם הבעיה זה הצעה או שוק?"
- **CAMP-3 retargeting** — אם יש 1,000+ visitors, להפעיל ב-$20/יום על קהל "Web Visitors 60d" exclude purchasers.

---

## תבנית — שבוע 4+ (Scale)

- **CBO מבוקר** — מעבר ל-Campaign Budget Optimization עם 3 ad sets פנימיים (winning + 2 ניסויים).
- **Lookalikes** — אחרי 100+ purchasers: LAL 1-3% מ-Purchasers (per market).
- **Frequency Cap** — אם frequency > 3.5 לשבוע, להוסיף cap של 2/שבוע.
- **Premium VSL Cold** — נסה $30/יום על קהל קר ל-VSL רק אם יש 30+ purchases/חודש מהtripwire.

---

## Targeting — חוקי אצבע

### גיל
**25-65** עם Advantage+ Audience ON. זה לא 30-50 כי:
- מטא 2026 דורשת age_min ≤ 25 ו-age_max ≥ 65 כש-Advantage+ ON.
- ה-ML של מטא מסנן את הלא-converters תוך 3-5 ימים.

### מין
**כל המגדרים** כברירת מחדל. אם יש סיבה מהותית (מוצר ל"אמהות בלבד") — לפצל לאד-סטים שונים, לא לסנן בתוך אד-סט אחד.

### אינטרסים
מקסימום 5 אינטרסים, כסיגנל ל-Advantage+ (לא כפילטר). לדוגמה לקורס הורות-ספורטיבית:
- Soccer/Fútbol
- Parenting / Crianza
- Child development / Desarrollo infantil
- Sports psychology / Psicología deportiva
- Fatherhood / Motherhood

**אל תוסיף 15 אינטרסים.** זה רעש, לא איכות.

### שפה
**חובה לסמן את שפת הקופי** (locale 6 = Spanish, locale 1003 = Hebrew, locale 6 = Spanish (Spain)).
זה לא רק אסתטי — זה מסנן out דוברי שפה אחרת באותה מדינה.

### Geo — Tier-1 Cities לעומת ארצי

**ברירת מחדל מומלצת: Tier-1 cities עם רדיוסים.** זה משתלם יותר לקורס דיגיטלי בגלל הון פנוי גבוה ומודעות מנטלית.

דוגמת cities (ספציפי לשוק לטיני):
| מדינה | ערים | רדיוס |
|---|---|---|
| MX | CDMX (50km), Monterrey (40km), Guadalajara (40km), Querétaro (30km), Puebla (30km) | ~32M |
| CO | Bogotá (50km), Medellín (40km), Cali (40km) | ~17.6M |
| CL | Santiago (50km), Viña del Mar (30km) | ~8M |
| CR | San José + Heredia + Alajuela + Cartago (25km כל אחד) | ~3M |
| AR | CABA (50km), Córdoba (40km), Rosario (30km) | ~15M |
| PE | Lima (50km), Arequipa (30km) | ~12M |

**מתי לעבור לארצי:** אם אחרי 14 ימים יש 50+ purchasers, ה-LAL+הארצי יחד יכולים לתת scale נוסף. אבל לא לפני זה.

---

## גודל קהל — מה לחפש

ב-`mcp__meta-ads__estimate_audience_size`:
- **קור קר אידיאלי:** 1M-10M (מדינה ממוצעת + tier-1 + אינטרסים).
- **קור צר מדי:** < 500K → סבירות גבוהה ל-overlap, frequency עולה מהר.
- **קור רחב מדי:** > 30M → Advantage+ "מתבזבז" על non-converters.

אם קטן מדי → להוריד אינטרסים או להוסיף עיר. אם גדול מדי → להוסיף אינטרס ספציפי או לצמצם ערים.

---

## תקציב — חוקי אצבע

### תקציב מינימלי לאד-סט
**$15/יום למודעה.** זאת הסף שמאפשר למטא ללמוד.
- אד-סט עם מודעה אחת: $15/יום מינימום.
- אד-סט עם 2 מודעות: $30/יום מינימום.
- אד-סט עם 3 מודעות: $45/יום (אבל אנחנו מעדיפים 2).

### חישוב CPA חזוי
```
CPA חזוי = (מחיר tripwire × 0.7)
לדוגמה: tripwire $7 → CPA יעד $5
```
זה האזור הריאלי לשבוע 1-2. אחרי upsells, ה-Customer Value עולה ל-$15-$25 ואז CPA $10-$15 גם רווחי.

### 50/שבוע rule
מטא צריכה **50 conversions בשבוע** כדי לצאת מ-Learning Phase. אם זה לא קורה תוך 7 ימים:
- **אם CPA סביר:** הגדל תקציב +30% (לא כדי לקנות יותר, כדי לתת לאד-סט יותר וולום).
- **אם CPA לא סביר:** עבור ל-IC optimization (ראה optimization-decisions.md).

---

## מבנה שמות — קונבנציה

זה חשוב לדאשבורדים ולסקריפטים אוטומטיים. השתמש בקונבנציה הזאת:

```
Campaign:  CAMP-{NUM}-{COUNTRY}-{OFFER}
           דוגמה: CAMP-1-MX-Tripwire7

Ad Set:    {COUNTRY}-{OFFER}-{COLD/WARM}-V{VERSION}
           דוגמה: MX-TW-FRIO-V3

Ad:        Ad {NUM} - {Hook Name} - {COUNTRY}
           דוגמה: Ad 02 - Lo Peor No Se Ve - MX
```

V1, V2, V3 = גרסת אד-סט. אם שינית optimization_goal/pixel — צריך V חדש (Meta חוסמת עריכה).

---

## כשעוברים לקמפיין שני — מה לשמור

אם מוסיפים מדינה חדשה (CAMP-7 = Chile, למשל), אסור לשכפל את האד-סט הקיים. במקום:

1. **קריאייטיבים חדשים** — אפילו אם התמונה זהה, image_hash זהה — צריך creative_id חדש כי URL ומטבע שונים.
2. **טקסט מותאם** — תרגום למטבע מקומי. דוגמה: ב-CL "$7.000 CLP", ב-CR "₡3.500 CRC".
3. **לתת auto-stop** — לקמפיין ניסיוני, להגדיר תאריך סיום (3-5 ימים) דרך `mcp__meta-ads__update_campaign` עם `stop_time`.
4. **Custom audiences נפרדים** — Visitors-CL שונה מ-Visitors-CO, אחרת ה-retargeting יערבב שווקים.
