# מצב טכני — Pixel, CAPI, ופלטפורמות תשלום

המסמך הזה מוודא שהתשתית הטכנית מוכנה לפני השקת קמפיין. **בלי זה — הקמפיין יבזבז כסף.**

---

## Pixel — בסיס דפדפן

### מה צריך להיות מותקן

על **כל** דף נחיתה (Tripwire, VSL, Thank You, ואפילו דפי Privacy/Terms) צריך להיות:

```html
<!-- Meta Pixel Code -->
<script>
!function(f,b,e,v,n,t,s)
{if(f.fbq)return;n=f.fbq=function(){n.callMethod?
n.callMethod.apply(n,arguments):n.queue.push(arguments)};
if(!f._fbq)f._fbq=n;n.push=n;n.loaded=!0;n.version='2.0';
n.queue=[];t=b.createElement(e);t.async=!0;
t.src=v;s=b.getElementsByTagName(e)[0];
s.parentNode.insertBefore(t,s)}(window, document,'script',
'https://connect.facebook.net/en_US/fbevents.js');
fbq('init', 'PIXEL_ID_HERE');
fbq('track', 'PageView');
</script>
<noscript><img height="1" width="1" style="display:none"
  src="https://www.facebook.com/tr?id=PIXEL_ID_HERE&ev=PageView&noscript=1"/></noscript>
<!-- End Meta Pixel Code -->
```

### דרכים להתקין ב-WordPress

1. **PixelYourSite (מומלץ)** — פלאגין חינמי. מתקין Pixel + events + e-commerce. תומך ב-WooCommerce ו-Hotmart.
2. **Insert Headers and Footers** — פלאגין פשוט שמכניס סקריפטים ל-`<head>`. הדבק את הקוד ושמור.
3. **GTM (Google Tag Manager)** — אם כבר מותקן GTM, אפשר להוסיף Pixel דרך טמפלייט. יותר מורכב אבל יותר גמיש.

### Events חיוניים

| Event | מתי | איך |
|---|---|---|
| `PageView` | טעינת כל דף | אוטומטי בקוד הבסיסי |
| `ViewContent` | דף Tripwire | להוסיף `fbq('track', 'ViewContent')` ב-JS |
| `InitiateCheckout` | לחיצה על "קנה עכשיו" | לכוון על ה-button click |
| `Purchase` | דף Thank You | `fbq('track', 'Purchase', {value: 7, currency: 'USD'})` |

**Why חשוב:** Custom Audiences לבנות Retargeting (Visitors, ATC, Purchasers) בנויים מ-events. בלי events מדויקים → אין retargeting אפקטיבי.

---

## CAPI (Conversions API) — בסיס שרת

### למה זה הכרחי

iOS14+ ATT חוסם 40-60% מאירועי Pixel. בלי CAPI, מטא רואה רק חצי מההמרות → אופטימיזציה לא מדויקת → CAC גבוה פי 2.

CAPI עוקף את הדפדפן ושולח אירועים ישירות מהשרת של פלטפורמת התשלום (Hotmart, Stripe) למטא. זה תמיד עובר.

### Hotmart — Setup

1. Hotmart → **Tools → Pixel Tracking** → **Add Pixel**.
2. בחר **Facebook**.
3. הדבק את **Pixel ID**.
4. הדבק את **Conversion API Token** (יוצרים ב-Events Manager → Settings → Conversions API → Generate Access Token).
5. סמן את האירועים: **Purchase**, **Initiate Checkout**, **View Content** (ViewContent מתאים רק אם יש דף ביניים).
6. שמור.
7. ב-Hotmart יש שתי טאבים: **Event via Web** (Pixel) + **Event via API** (CAPI). שניהם צריכים להיות **Configured**.

### Stripe — Setup

Stripe לא תומך ב-CAPI ישירות. דרכים:
- **Zapier:** Stripe webhook → Zapier → Meta Conversions API.
- **Custom backend:** webhook endpoint שמקבל Stripe events ושולח ל-Meta CAPI דרך `https://graph.facebook.com/v19.0/PIXEL_ID/events`.
- **Segment:** אם משתמשים ב-Segment, יש destination ל-Meta CAPI.

### בדיקת CAPI

ב-Events Manager → Test Events → רוץ test purchase:
- צריכים להופיע **שני אירועים** של Purchase: אחד מ-Browser (Pixel) ואחד מ-Server (CAPI).
- שניהם עם אותו `event_id` → מטא מסננת כפילויות.
- **Event Match Quality > 8.0** = טוב. אם פחות — חסרים נתוני user (email, phone, first_name).

### Advanced Matching דרך CAPI

ב-Hotmart, ב-CAPI שדות שמומלץ לכלול:
- `em` (email — מ-Hotmart user)
- `ph` (phone)
- `fn` (first_name)
- `ln` (last_name)
- `ct` (city)
- `zp` (zip)

ככל שיש יותר שדות → Match Quality עולה → אופטימיזציה יותר מדויקת.

---

## דפי נחיתה — מה לבדוק לפני השקה

```bash
# בדיקת מהירות
open "https://pagespeed.web.dev/?url=YOUR_LANDING_URL"

# בדיקת Pixel
# 1. התקן Meta Pixel Helper (Chrome extension)
# 2. נכנס לדף הנחיתה
# 3. בדוק שהאייקון נדלק וכחול = Pixel נטען. אם אדום = שגיאה.
```

צ'קליסט:
- [ ] Pixel נטען בכל דף (PageView event מופיע)
- [ ] Mobile PageSpeed ≥ 70
- [ ] Time to First Byte (TTFB) < 1s
- [ ] CTA button בולט, ראשי, יחיד
- [ ] טופס/checkout עובד (תעשה test purchase ב-Hotmart sandbox)
- [ ] Thank You page נטען עם Purchase event
- [ ] דפי Privacy + Terms קיימים (מטא חוסמת מודעה בלי זה)
- [ ] לוגו ושם המוצר מתאימים לדף הפייסבוק (לא חוסר עקביות)

---

## Custom Audiences — בנייה מתי להפעיל

מטא מציעה לבנות אותם **לפני** שיש תעבורה — הם מתחילים להתמלא רק אחרי. בנה את אלה ב-Day 1:

| Audience | תיאור | כמה לחכות |
|---|---|---|
| **Web Visitors 60d** | מי שביקר באתר ב-60 ימים אחרונים | 7-14 ימים = 1,000+ |
| **Tripwire Visitors 30d** | מי שביקר ב-`/`, `/ip2/`, וכו' | 7-14 ימים |
| **VSL Page Visitors 60d** | מי שביקר בדף ה-VSL | 7-14 ימים |
| **Initiate Checkout 90d** | מי שלחץ על Buy | 7-14 ימים = 100+ |
| **Purchasers 180d** | מי שרכש (לבסיס LAL) | 30 ימים = 100+ |

ב-`mcp__meta-ads__create_custom_audience`:
```json
{
  "ad_account_id": "act_XXXXXXX",
  "name": "Padres - Web Visitors 60d",
  "subtype": "WEBSITE",
  "rule": {
    "inclusions": {
      "operator": "or",
      "rules": [
        {"event_sources": [{"id": "PIXEL_ID", "type": "pixel"}],
         "retention_seconds": 5184000,
         "filter": {"operator": "and", "filters": [{"field": "url", "operator": "i_contains", "value": "yoursite.com"}]}}
      ]
    }
  }
}
```

---

## Lookalikes — מתי וכמה

LAL = Lookalike Audience. נבנה מ-Source Audience (לרוב Purchasers).

**מינימום source size:** 100 איש (עדיף 500+).
**גודל LAL:**
- 1% — קרוב ביותר ל-source (איכותי, צר).
- 1-3% — מאוזן (מומלץ לקור קר).
- 3-5% — רחב יותר (לפעולות scale).

**מתי להפעיל:** אחרי 100+ purchasers. לא לפני — LAL מקור קטן = קור איכותי נמוך.

```json
{
  "ad_account_id": "act_XXXXXXX",
  "name": "LAL MX 1-3% Purchasers",
  "subtype": "LOOKALIKE",
  "origin_audience_id": "PURCHASERS_AUDIENCE_ID",
  "lookalike_spec": {"country": "MX", "ratio": 0.03, "type": "similarity"}
}
```

---

## Token + הרשאות — Meta Ads MCP

הסקיל מסתמך על **meta-ads MCP** מותקן. אם לא מותקן:

1. **System User Token:** מטא דורשת token של System User (לא User Token), עם permissions:
   - `ads_management`
   - `business_management`
   - `pages_manage_ads`
   - `instagram_basic`
   - `instagram_manage_insights`
2. **MCP install:** הורד דרך `npx @meta-ads/mcp-server` או clone מ-GitHub.
3. **שמור token ב-`.claude.json`** תחת `mcpServers.meta-ads.env.META_ACCESS_TOKEN`.
4. אמת: `mcp__meta-ads__validate_token`.

---

## דברים שמטא חוסמת — תכין מראש

מטא דוחה מודעות אם חסרים:

- **דף Privacy Policy** — קישור פעיל בדפי הנחיתה.
- **דף Terms of Service** — קישור פעיל.
- **Business Verification** — אם מוכרים מעל $5K/חודש, מטא דורשת אימות עסקי.
- **Domain Verification** — אם הדף שלך לא מאומת ב-Business Manager → Brand Safety → Domains, יש סיכוי שמטא תחסום.
- **Health/Wellness/Money claims** — אם המוצר נוגע בבריאות/כסף, יש Limitations נוספות (אסור "ירידה במשקל מובטחת" או "הרוויח $X בחודש").

**בדוק לפני השקה:** קח את דף הנחיתה והרץ אותו דרך Meta's Ad Library Tool — תראה אם יש דגלים אדומים.
