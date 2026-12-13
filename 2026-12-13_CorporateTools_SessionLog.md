Date: 13 Dec 2026
Target Program: Corporate Tools (HackerOne)
Scope Tested: accounts.northwestregisteredagent.com, corporatetools.onlineaccount.net, stageline-api.corporatetools.com, chat-agent.corporatetools.com

VULNERABILITY ATTEMPTED:
IDOR / Broken Access Control (BOLA)
Mass Assignment (Privilege Escalation)
Filter Bypass (Data Exposure)

HYPOTHESIS:
B2B SaaS applications multi-tenant hoti hain. Hum maan rahe the ki API endpoints par account_id ya owner_id change karke dusre organization ka data dekh sakte hain, ya profile update karte waqt role: admin bhej kar privilege escalate kar sakte hain.

EXACT STEPS TAKEN (for reproduction):

1. IDOR (Stageline API & Monitoring):
Request: GET /api/v1/stage_manager/accounts_stages.jsonapi?...&account_id=15e7...&reseller_id=81cb...
Mutation: account_id aur reseller_id ke aakhri characters change kiye.
Observation: API ne 200 OK diya par response mein "records": 0 tha.
Result: Secure. Backend UUIDs ko strictly validate kar raha hai.

2. Filter Bypass (Companies List):
Request: GET /api/v3/client/companies.jsonapi?page[size]=1000&filter[accessible_eq]=true
Mutation: Filter hataya aur size 5000 kiya.
Observation: 200 OK aaya par "records": 0 tha (test account hone ki wajah se).
Result: Secure.

3. Mass Assignment (Profile Update):
Request: PATCH /api/v3/client/person/b2b61ce0-bf14-4442-b49b-1b66d321aa51
Mutation: JSON body mein extra parameters inject kiye: "role":"admin", "is_admin":true, "verified":true, "account_type":"premium".
Observation: API ne 200 OK diya aur first_name update ho gaya, lekin extra parameters ko silently ignore kar diya. UI mein koi role change nahi hua.
Result: Secure. Backend allowlist validation use kar raha hai (Mass Assignment blocked).

OUTCOME:
[x] No Bug (Negative Result) -> What I Learned:
- Modern SaaS platforms APIs par strict object-level authorization aur input validation lagate hain.
- UUIDs (jaise b2b61ce0...) randomly guess karke IDOR dhoondhna practically impossible hai, policy bhi isko allow nahi karti.
- 200 OK aana hamesha success nahi hota; response body ("records": 0 ya silently ignored params) asli sach batati hai.

NEXT 80/20 ACTION:
Corporate Tools ke main APIs secure hain. Agle session mein hum v2.corporatetools.com ya unke Payment/Tokenizer (securepay.onlineaccount-payments.com) endpoints par focus karenge, ya phir ek naya target select karenge jahan Business Logic Flaws (jaise cart manipulation, discount abuse) zyada open hon.
