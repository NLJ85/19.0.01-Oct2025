# Tracking Pixels Configuration Guide

## Quick Reference

### File to Edit
**Location:** `layout/theme.liquid`

---

## Facebook Pixel

**Line:** 395

**Find:**
```javascript
fbq('init','YOUR_FACEBOOK_PIXEL_ID');
```

**Replace with:**
```javascript
fbq('init','1234567890123456');  // Your actual Facebook Pixel ID
```

**How to Find Your Facebook Pixel ID:**
1. Go to Facebook Events Manager: https://business.facebook.com/events_manager
2. Select your Pixel
3. Copy the Pixel ID (format: 1234567890123456)

**Verify Installation:**
- Install Facebook Pixel Helper Chrome Extension
- Visit your website
- Check if pixel fires correctly

---

## Pinterest Tag

**Line:** 400

**Find:**
```javascript
pintrk('load','YOUR_PINTEREST_TAG_ID',{em:'<user_email_address>'});
```

**Replace with:**
```javascript
pintrk('load','2612345678901',{em:'<user_email_address>'});  // Your actual Pinterest Tag ID
```

**How to Find Your Pinterest Tag ID:**
1. Go to Pinterest Business Hub: https://ads.pinterest.com
2. Navigate to Ads > Conversions
3. Select your Tag
4. Copy the Tag ID (format: 2612345678901)

**Optional - Enhanced Matching:**
If you have customer email:
```javascript
pintrk('load','YOUR_PINTEREST_TAG_ID',{em:'{{ customer.email }}'});
```

---

## Google Analytics 4

**Lines:** 404 and 406

**Find:**
```javascript
src="https://www.googletagmanager.com/gtag/js?id=YOUR_GA_MEASUREMENT_ID"
```
```javascript
gtag('config','YOUR_GA_MEASUREMENT_ID',{'anonymize_ip':true,'optimize_id':'YOUR_OPTIMIZE_ID'});
```

**Replace with:**
```javascript
src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"
```
```javascript
gtag('config','G-XXXXXXXXXX',{'anonymize_ip':true});
```

**How to Find Your GA4 Measurement ID:**
1. Go to Google Analytics: https://analytics.google.com
2. Navigate to Admin (gear icon)
3. Select Data Streams under Property
4. Copy your Measurement ID (format: G-XXXXXXXXXX)

**Optional - Google Optimize:**
If using Google Optimize, replace `YOUR_OPTIMIZE_ID` with your Optimize Container ID (format: OPT-XXXXXXX)

---

## Testing Checklist

### Facebook Pixel
- [ ] Pixel ID updated in theme.liquid
- [ ] Facebook Pixel Helper shows pixel firing
- [ ] PageView event tracked
- [ ] Test purchase event on test order

### Pinterest Tag
- [ ] Tag ID updated in theme.liquid
- [ ] Pinterest Tag Helper shows tag firing
- [ ] Page visit tracked in Pinterest Dashboard
- [ ] Test conversion on test order

### Google Analytics
- [ ] Measurement ID updated in theme.liquid
- [ ] Real-time report shows visitors
- [ ] E-commerce tracking enabled
- [ ] Test purchase appears in reports

---

## Event Tracking (Advanced)

### Facebook Pixel Events

Add to product page or product form:
```javascript
<script>
fbq('track', 'ViewContent', {
  content_name: '{{ product.title }}',
  content_ids: ['{{ product.id }}'],
  content_type: 'product',
  value: {{ product.price | money_without_currency }},
  currency: '{{ cart.currency.iso_code }}'
});
</script>
```

Add to add-to-cart button:
```javascript
fbq('track', 'AddToCart', {
  content_name: '{{ product.title }}',
  content_ids: ['{{ product.id }}'],
  value: {{ product.price | money_without_currency }},
  currency: '{{ cart.currency.iso_code }}'
});
```

### Pinterest Events

Add to product page:
```javascript
pintrk('track', 'pagevisit', {
  product_name: '{{ product.title }}',
  product_id: '{{ product.id }}',
  value: {{ product.price | money_without_currency }},
  currency: '{{ cart.currency.iso_code }}'
});
```

Add to add-to-cart:
```javascript
pintrk('track', 'addtocart', {
  value: {{ product.price | money_without_currency }},
  currency: '{{ cart.currency.iso_code }}',
  product_name: '{{ product.title }}'
});
```

### Google Analytics Events

Add to product page:
```javascript
gtag('event', 'view_item', {
  items: [{
    item_id: '{{ product.id }}',
    item_name: '{{ product.title }}',
    price: {{ product.price | money_without_currency }},
    currency: '{{ cart.currency.iso_code }}'
  }]
});
```

---

## Troubleshooting

### Pixels Not Firing

1. **Check Browser Console**
   - Press F12 to open Developer Tools
   - Look for JavaScript errors
   - Verify scripts are loading

2. **Ad Blockers**
   - Test in incognito mode
   - Disable ad blockers temporarily
   - Use different browsers

3. **Verify IDs**
   - Double-check all IDs are correct
   - Remove any extra spaces
   - Ensure quotes are correct

### Data Not Appearing in Dashboard

- **Facebook:** Wait 15-20 minutes for data
- **Pinterest:** Wait 24 hours for full data
- **Google Analytics:** Real-time should be immediate

### Common Mistakes

❌ **Wrong ID Format:**
- Facebook: Should be numbers only (1234567890123456)
- Pinterest: Should start with 261 (2612345678901)
- Google: Should start with G- (G-XXXXXXXXXX)

❌ **Quotes Issues:**
```javascript
// Wrong
fbq('init',YOUR_FACEBOOK_PIXEL_ID);

// Correct
fbq('init','YOUR_FACEBOOK_PIXEL_ID');
```

❌ **Missing Noscript Tags:**
Make sure both `<script>` and `<noscript>` tags are present for each pixel.

---

## GDPR Compliance

### Cookie Consent
Consider implementing cookie consent banner:
- **Shopify Apps:** Cookiebot, Pandectes GDPR
- Update tracking code to wait for consent
- Anonymize IP addresses (already implemented for GA)

### Privacy Policy
Update your privacy policy to include:
- What data you collect
- How you use tracking pixels
- How users can opt out
- Data retention policies

---

## Support

If you need help configuring tracking pixels:

**Facebook Support:** https://www.facebook.com/business/help
**Pinterest Support:** https://help.pinterest.com/en/business
**Google Analytics:** https://support.google.com/analytics

**Shopify Community:** https://community.shopify.com
