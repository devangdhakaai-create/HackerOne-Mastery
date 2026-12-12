Date: 12 Dec 2026
Target Program: Unico IDtech (HackerOne)
Scope Tested: dashboard.unico.app, api.you.unico.app, unicoext.cloud.looker.com

VULNERABILITY ATTEMPTED:
1. IDOR / Broken Access Control
2. Privilege Escalation (Mass Assignment)
3. Stored XSS (Text & File Upload)
4. Authentication Bypass (Third-Party Looker BI)

HYPOTHESIS:
Bade organizations (jaise Unico) apne API endpoints aur third-party integrations (Looker) ko misconfigure karte hain, jisse hum parameters tamper karke Admin ban sakte hain ya dusre organization ka data dekh sakte hain.

EXACT STEPS TAKEN (for reproduction):

1. IDOR (Cross-Tenant Testing):

Request: GET /api/console/v1/organization/{UUID}
Mutation: Apni organizationId (e.g., fa31c613...) ke aakhri characters ko change karke random UUID daal diya.
Observation: Backend ne valid ID nahi milne par 404 Not Found return kiya.
Result: Secure. Guessable IDs reject ho rahi hain. (Account B banane mein OAuth verification fail ho rahi thi, toh cross-tenant test ruka).

2. Privilege Escalation / Mass Assignment:

Request: POST /api/console/v1/access-keys & POST /api/console/v1/organization/users
Mutation: Body mein {"role": "admin"} ya {"role": 1} add kiya. Gmail block hone par corporate email (hackerone.com) daala.
Observation: Pehle 400 Bad Request aaya (JSON formatting error). Format theek karne par 200 OK mila, par response empty {} tha aur UI mein naya user/role reflect nahi hua.
Result: Backend ne extra parameters ko silently ignore kar diya (Mass Assignment blocked).

3. Stored XSS (Business Logic):

Request: PUT /organization/branches & Logo Upload Endpoint.
Mutation: Organization Name mein <img src=x onerror=alert(document.domain)> daala. Logo mein SVG file upload ki jisme XSS payload tha.
Observation: Page reload par alert nahi aaya. Backend ne input ko sanitize/escape kar diya (ya SVG ko static image treat kiya).
Result: Output encoding aur file validation secure hai.

4. Authentication Bypass (Looker BI):

Request: GET /api/internal/core/4.0/page_events/...
Mutation: URL mein current_user_id change kiya aur Cookie + X-Csrf-Token header ko delete kiya.
Observation: 403 Forbidden aaya.
Result: Third-party embed session verification strict hai. (Bina cookies ke access nahi mila).


OUTCOME:
[x] No Bug (Negative Result) → What I Learned:
Bade targets (Unico/Flipkart) par OAuth (Accesso) aur Cloudflare WAF bahut strict hota hai.
Burp Repeater mein JSON payload test karte waqt strict single-line syntax zaroori hai warna backend parser fail ho jata hai.
Third-party iframes (jaise Looker) ke API endpoints test karne se pehle unke signature tokens analyze karne chahiye.