# NEXORA — Buyer বিভাগ সম্পূর্ণকরণ তালিকা

Updated: 2026-11-25
Branch: `nexora-development`  
Status: **Core Buyer Demand quotation/order flow staged; full Buyer completion blocked by integration/security/E2E tests**

এই নথি Buyer বিভাগের একক সমন্বিত checklist। এটি বর্তমান GitHub কোড ও migration chain পর্যালোচনার ভিত্তিতে তৈরি। কোনো Hosted Supabase বা Production পরিবর্তন/পরীক্ষা করা হয়নি।

## 1. Buyer-এর স্থায়ী ব্যবসায়িক নিয়ম

- Buyer-এর কোনো Wholesale/Retail account category থাকবে না; সব Buyer সব approved Wholesale ও Retail পণ্য দেখতে ও অর্ডার করতে পারবে।
- Buyer account তৈরি ও ব্যবহার করতে Admin approval লাগবে না (email confirmation বা platform-এর সাধারণ authentication শর্ত প্রযোজ্য)।
- Buyer Dashboard-এ কোনো category switch থাকবে না; Buyer visibility সবসময় universal।
- Seller প্রতিটি Product Listing-এ Wholesale অথবা Retail নির্বাচন করবে; এই নির্বাচন Buyer-এর দেখার অধিকার সীমিত করবে না।
- Buyer Demand প্রকাশ্য হতে পারে, কিন্তু Buyer-এর নাম, পূর্ণ Profile, email, phone বা ব্যক্তিগত যোগাযোগের তথ্য প্রকাশ করা যাবে না।
- Buyer Demand-এ প্রয়োজনীয় পণ্যের বিবরণ, পরিমাণ, গন্তব্য এবং **প্রয়োজনের তারিখ** থাকবে।
- যোগাযোগের অনুরোধ গ্রহণ না করা পর্যন্ত ব্যক্তিগত কথোপকথন শুরু হবে না।
- Buyer নিজের অর্ডার দেখতে, অনুমোদিত অবস্থায় বাতিল করতে এবং পণ্য/সেবা পাওয়ার পর completion নিশ্চিত করতে পারবে।

## 2. বর্তমান বাস্তবায়নের পর্যালোচনা

| ক্ষেত্র | বর্তমান অবস্থা | পর্যালোচনার ফল |
|---|---|---|
| Buyer signup | Frontend staged | Buyer category selector নেই; universal Buyer access; tests pending |
| OAuth signup | Migration staged | Google/Facebook signup Buyer হিসেবে শুরু করার নিয়ম আছে; final trigger chain পরীক্ষা বাকি |
| Buyer account activation | Partially verified | Buyer profile active করার migration logic আছে; hosted Auth flow পরীক্ষা বাকি |
| Category switch | Removed | Buyer account-level category নেই; কোনো category-specific policy নেই |
| Product discovery | Frontend staged | সব approved Wholesale ও Retail listing সব Buyer এবং public visitor দেখতে পারে |
| Product visibility | Database migration staged | সব active Buyer উভয় market_category-এর approved listing দেখতে পারবে |
| Product details | Frontend staged | Product ID, Business Display Name, specification, price, MOQ/stock/tiers দেখায় |
| Buyer Demand form | Frontend staged | Product, category, subcategory, description, specifications, quantity, optional budget, currency, destination এবং required date |
| Public Demand Board | Migration + frontend staged | Open demands প্রকাশ; identity/contact fields view-তে নেই বলে migration-এ নির্ধারিত |
| Buyer Demand privacy | Partially verified | Public view security_invoker; anon column grants সীমিত; hosted DB-তে grants/RLS পরীক্ষা বাকি |
| Seller quotations | Source implementation staged | Buyer/Seller offer view, counter-offer, accept/reject, turn-taking, expiry and order conversion RPC/UI staged; SQL/JWT/RLS/browser tests pending |
| Product inquiry/chat | Frontend + migration staged | Inquiry RPC conversation ও invitation তৈরি করে; গ্রহণের পর chat |
| Orders | Source implementation staged | Product/service and Buyer Demand order lifecycle, delivery-inclusive total display, status actions staged; full database/RLS/E2E verification pending |
| Verified reviews | Frontend + migration staged | Completed verified purchase ছাড়া review নয়; duplicate review block |
| Profile privacy | Foundation staged | Public identity projection সীমিত; Buyer-এর full profile অন্যদের কাছে প্রকাশ নয় |
| Wallet/payment | Not implemented / placeholder | Buyer Dashboard-এ wallet balance UI আছে, কিন্তু প্রকৃত wallet ledger/payment integration প্রমাণিত নয় |
| Delivery tracking | Not fully verified | Buyer-এর order form-এ delivery address আছে; Porter assignment/tracking Buyer UI integration আলাদাভাবে পরীক্ষা করতে হবে |
| Browser/mobile E2E | Pending | কোনো বর্তমান browser বা hosted integration test run হয়নি |

## 3. Buyer-এর কাজের সম্পূর্ণ প্রবাহ

1. Homepage থেকে Buyer নির্বাচন করে signup; কোনো Wholesale/Retail account category নির্বাচন নেই।
2. Authentication সম্পন্ন করে Buyer Dashboard-এ প্রবেশ।
3. সব approved Wholesale ও Retail product খোঁজা, filter করা ও details দেখা।
4. Seller-এর সঙ্গে inquiry পাঠানো; invitation গ্রহণের পর chat/call/file sharing।
5. পণ্য অর্ডার request পাঠানো; Seller-এর order response দেখা।
6. Seller পণ্য পাঠানোর/সেবা সম্পন্নের পর Buyer receipt/completion নিশ্চিত করা।
7. Verified purchase-এর ভিত্তিতে review দেওয়া।
8. বিকল্পভাবে Buyer Demand পোস্ট করা, required date ও destination দেওয়া, Seller quotations তুলনা করা, Demand close/cancel করা।
9. Delivery/transport status ও support flow Buyer Dashboard-এ সংযুক্ত করা.

## 4. এখনো সমাধান/পরীক্ষা বাকি

### B-01 — Auth trigger ও migration chain
- [x] Final staged `public.handle_new_user()` definition Buyer-এর legacy category NULL এবং Seller-এর legacy categories empty রাখে; legacy Buyer/Seller category metadata profile-এ সংরক্ষণ করে না।
- [x] Social OAuth provider-কে Buyer-only করা হয়েছে—শুধু Google/Facebook নয়, email/phone ছাড়া যেকোনো provider Buyer হবে। Backend role allowlist শুধু Buyer/Seller/Porter; user-editable metadata দিয়ে Admin/Director role তৈরি করা যায় না।
- [x] Porter registration profile-কে pending করে এবং আলাদা pending `porter_account_reviews` row তৈরি করে; Admin approval workflow আলাদা।
- [x] Buyer ও Seller signup profile active হয়; Seller public listing/business visibility আলাদা Admin approval gate-এ থাকে।
- [x] Trigger function SECURITY DEFINER, empty search_path এবং PUBLIC/anon/authenticated EXECUTE revoke যোগ করা হয়েছে।
- [x] Frontend source review: signup role allowlist Buyer/Seller/Porter; Google/Facebook UI Buyer-only; non-active account sign-out, pending Porter exception সহ।
- [x] Local B-01 alignment/regression script চালানো হয়েছে: Buyer/Seller category metadata ignore, OAuth provider Buyer-only, Admin/Director rejection, Porter pending, trigger SECURITY DEFINER/empty search_path এবং anon/authenticated EXECUTE revoke — সব PASS; test users ROLLBACK হয়েছে।
- [ ] Real Supabase Auth signup/confirmation, JWT, hosted trigger attachment, RLS and browser E2E পরীক্ষা; migration history reconcile না হওয়া পর্যন্ত deploy নয়।

### B-02 — Product visibility ও sale-type integrity
- [x] Public Buyer Product cards ও Product detail-এর escaped Bengali Wholesale/Retail label এবং legacy-unclassified fallback regression test `tests/marketplace-listing-category.test.js`-এ যুক্ত; exact-HEAD Development CI [#45865182543](https://github.com/shaifrony/nexora-platform1/actions/runs/45865182543)-এ 172/172 dependency-free tests, 10 focused disposable PostgreSQL suites, 52 migration filename/order validation এবং source snapshotসহ PASS করেছে. Browser/mobile acceptance এখনো pending.
- [x] Buyer signup ও Dashboard থেকে account-level Wholesale/Retail selector সরানো হয়েছে।
- [x] Marketplace, Product Detail এবং Buyer Dashboard থেকে Buyer-category filter সরানো হয়েছে।
- [x] Seller Product Listing-এ Wholesale/Retail দুটো sale type-ই বেছে নিতে পারে; account-level Seller category gate সরানো হয়েছে।
- [x] Product SELECT RLS-এ সব authenticated user-কে approved Wholesale ও Retail listing দেখার অনুমতি দেওয়া হয়েছে।
- [x] Anonymous visitor-এর জন্য approved listing-এর safe column projection এবং সীমিত public Business Display Name/Location access যোগ করা হয়েছে; seller_id ও admin review fields anon-এর জন্য grant করা হয়নি।
- [x] Authenticated Product and Service listing reads are now column-allowlisted too; Admin review metadata is excluded from direct table reads. Service review notes are returned only to the owning active Seller or an active Admin with AAL2 through a protected RPC. Development CI [#43648182187](https://github.com/shaifrony/nexora-platform1/actions/runs/43648182187) passed 96/96 source tests; JWT/role-based runtime privilege tests remain pending.
- [x] Product Inquiry RPC থেকে Buyer category matching gate সরানো হয়েছে।
- [x] পরবর্তী Inventory/MOQ migration-এর Product Order RPC-তেও থাকা legacy `buyer_category = market_category` gate সরানো হয়েছে; active Buyer, approved listing/business, MOQ ও stock validation বজায় আছে।
- [x] Local-only read-only visibility verification script তৈরি হয়েছে: `supabase/recovery-not-for-deployment/local-setup/20_dual_market_visibility_read_only_verification.sql`; সীমিত fixture-এ চালানো হয়েছে: ৭টি catalog/policy/safe-column check PASS। Active Buyer/Seller profile ও sample listing না থাকায় account-level listing count comparison SKIP; full Marketplace schema, RPC, JWT/PostgREST ও hosted RLS এতে পরীক্ষা হয়নি।
- [x] Buyer Demand matching থেকে Buyer/Seller account category condition সরানো হয়েছে; product category/subcategory ও approved Business Profile matching বজায় আছে।
- [x] সর্বশেষ কার্যকর Seller listing edit/review RPC-তে account-level `seller_categories` gate নেই; per-product sale type ও commercial validation থাকে।
- [x] Auth trigger-এ legacy Buyer/Seller account market category NULL/empty রাখা হয়েছে।
- [ ] Read-only verification script চালিয়ে anonymous, Buyer, Seller ও Admin listing counts, safe-column grants এবং policy/RPC definitions যাচাই; marketplace schema না থাকলে script নিরাপদে SKIP করবে।
- [ ] Product Inquiry, order creation, listing edit/review ও Buyer Demand routing local DB এবং real authenticated session-এ পরীক্ষা.

### B-03 — Buyer Demand privacy ও lifecycle
- [x] Staged source review: `public_buyer_demands` SECURITY INVOKER view-তে Buyer ID/name/email/phone/profile/contact fields নেই; anonymous base-table grants are column-limited and omit `buyer_id`.
- [x] Staged RLS review: Buyer Demand INSERT/SELECT/UPDATE owner-scoped; Seller can read open Demand only through own inbox; Admin path remains separate.
- [x] Staged inbox review: `buyer_demand_inbox` RLS + Seller-owned SELECT; authenticated direct INSERT/UPDATE/DELETE revoked.
- [x] Staged quotation INSERT requires active Seller, approved public Business Profile, own inbox row and open Demand; one offer per Seller/Demand unique constraint.
- [x] Buyer UI closes/cancels only own open Demand; quotation INSERT policy blocks closed/cancelled Demand; public board view filters open only.
- [x] Required date is NOT NULL and constrained to current_date or later; subcategory constraints and public projection field are present in final migration.
- [x] Demand routing source uses approved Product category/subcategory + active Seller + approved public Business Profile; no Buyer/Seller account-category or Wholesale/Retail market_category gate.
- [x] Read-only catalog audit 24 initially executed and correctly SKIPped because full Demand schema was absent from visibility fixture 21. A separate local-only Demand fixture 25, behavior tests 26 and Termux runner 27 are now staged to enable focused local validation; user execution pending.
- [x] On a disposable local PostgreSQL 17 stack, replayed all 38 active migrations with the Foundation/RLS/Governance recovery candidates, then ran read-only audit 24 and transactional behavior suite 26. The complete migration chain already supplied Demand schema, so fixture 25 was not applied.
- [ ] Verify privacy, ownership, Seller inbox, quotations and status transitions under real JWT/PostgREST sessions and browser E2E.
- [x] Buyer/Seller quotation acceptance, counter-offer, rejection turn-taking, offer expiry and source-linked Buyer Demand order conversion are implemented in staged frontend + migration source. Buyer acceptance creates a pending Seller-confirmation order; Seller acceptance of a Buyer counter-offer creates an accepted order and event.
- [x] Disposable local SQL behavior suite 26 covers both acceptance paths (Seller accepts Buyer counter → accepted order; Buyer accepts Seller counter → pending order then Seller confirmation), counter turn-taking, same-side repeat-counter denial, rejection, expired quote denial, source-linked order and accepted event.
- [x] Expanded local behavior suite 26: inactive Buyer cannot negotiate; inactive Seller cannot accept; Seller pending → accepted → ready; Buyer ready → completed; Buyer can cancel pending; Seller rejection requires a reason and transitions pending → rejected.
- [x] Two-session PostgreSQL race test: simultaneous Buyer acceptance of one quotation produced exactly one order, one accepted negotiation turn and one created event; second transaction waited on row lock then was rejected because quotation was already ordered.
- [x] Real local Supabase Auth signup/password JWT + PostgREST integration passed: Buyer Demand create/read/update; anonymous safe public projection; unrelated Buyer isolation; Buyer ID column denied (403); approved Seller Inbox routing and quotation insert; Buyer quotation/history visibility through private ownership helper; unrelated Buyer quote/order isolation; Buyer counter + Seller acceptance RPC; Seller ready + Buyer completion RPC; repeat completion denied (403); Seller direct Inbox insert denied (403).
- [x] Local SQL security audit after full 38-migration replay: 41/41 public tables have RLS; 0 SECURITY DEFINER functions without explicit search_path; Buyer ID SELECT denied to anon/authenticated; anon cannot execute private ownership helper; authenticated cannot directly INSERT/DELETE Demand Inbox; public Demand view is SECURITY INVOKER.
- [ ] Browser/mobile UI E2E remains pending; local JWT/PostgREST integration is not a browser test.
- [x] Added source-level regression coverage for quotation INSERT state hardening: client-supplied negotiation status/current terms/accepted terms/order linkage are overwritten by a BEFORE INSERT trigger; initial quote actor/status/terms are derived from the Seller's quote.
- [x] Added server-side Buyer Demand quantity ceilings: every Buyer/Seller counter-offer and final accepted order is capped at the lower of Seller availability and the Buyer's posted required quantity. Buyer and Seller dashboard controls apply the same ceiling.
- [x] Final Development CI [#43646918669](https://github.com/shaifrony/nexora-platform1/actions/runs/43646918669) passed 70/70 dependency-free source regression tests, JavaScript syntax and migration filename/order guard. This does not replace database execution, JWT/RLS/PostgREST or browser E2E.
- [x] Quotation creation locks the Buyer Demand row and rejects closed/cancelled Demand; negotiation locks Demand before Offer using the same order to avoid a concurrent insert/negotiation lock inversion. Source regression coverage verifies this lock order.
- [x] Latest Development CI [#43647210267](https://github.com/shaifrony/nexora-platform1/actions/runs/43647210267) passed 77/77 dependency-free source tests, including the above Demand protections and seven Private Chat invitation/participant-isolation checks. No hosted Auth/JWT/PostgREST or browser E2E claim is made.
- [x] Public identity regression tests verify the `public_profiles` view contains only ID/name, `public_businesses` is an approved-only limited projection, and the public Demand view is security-invoker and omits Buyer identity/contact. Latest Development CI [#43647857697](https://github.com/shaifrony/nexora-platform1/actions/runs/43647857697) passed 93/93 source tests; this is not live RLS/HTTP testing.

### B-04 — Orders, stock ও pricing
- [x] Buyer Demand quotation conversion and Buyer/Seller order status source paths are staged; Buyer order card shows delivery-inclusive `grand_total` with charge breakdown when non-zero.
- [ ] Buyer account category ছাড়া যেকোনো approved product order করতে পারে—full-schema/runtime verification pending.
- [ ] MOQ, Retail single-unit default, quantity tiers, stock reservation ও insufficient-stock rejection একই নিয়মে কাজ করে।
- [x] Source-level tests cover active assigned Buyer/Seller checks on Product/Service order transitions, role-specific state changes, stock reservation/release/deduction, MOQ/available-stock validation and tier-price snapshots. The expanded suite [#43647857697](https://github.com/shaifrony/nexora-platform1/actions/runs/43647857697) passed 93/93 tests; hosted runtime/RLS and browser E2E remain pending.
- [x] Source regression guard added for both Product/Service and Buyer Demand order transition RPCs: assigned active Buyer/Seller identity, allowed prior states, action-specific actor, rejection reason, stock release/deduction and completion eligibility are asserted. This is static source coverage only; full database/JWT/RLS/browser verification remains pending.
- [ ] Order cancel/complete শুধুমাত্র অনুমোদিত status transition-এ হয়।
- [x] Buyer order card স্পষ্টভাবে জানায়—order request মানেই payment সম্পন্ন বা delivery booking নয়; `tests/payment-finance-foundation.test.js`-এ regression assertion যোগ করা হয়েছে। Hosted payment collection চালু নয়.
- [ ] Buyer order list-এ প্রয়োজনীয় order detail ও delivery progress দেখানো।

### B-05 — Quotations, communications, reviews ও support
- [x] Buyer/Seller quotation accept, counter and reject actions and server-side turn-taking rules are staged; accepted quotation creates a source-linked Commerce Order with negotiated quantity/price.
- [ ] End-to-end competing-offer, concurrency, expiry, inactive-account, RLS and browser behavior tests remain pending.
- [ ] Seller invitation accept না করা পর্যন্ত Buyer message পাঠাতে পারে না।
- [x] Source regression checks verify accepted-participant-only Chat membership, creator-only invitations, accepted-only message/file/call-signal access, Product inquiry Buyer/approved Seller eligibility, and hidden composer/call controls while an invitation is pending. Full runtime verification remains pending.
- [ ] Audio/video/file sharing এবং history শুধু conversation participants দেখতে পারে।
- [ ] Admin ব্যক্তিগত chat-এর content দেখতে পারে না—পূর্বের privacy decision অনুযায়ী।
- [x] Verified Review source tests cover completion-only purchase eligibility, active Buyer/approved listing checks, one-review uniqueness and consumed eligibility. Public review SELECT is now column-allowlisted so Buyer ID and moderation metadata are not exposed. Development CI [#43647560156](https://github.com/shaifrony/nexora-platform1/actions/runs/43647560156) passed 90/90 source tests; hosted role/RLS and browser E2E remain pending.
- [ ] Verified review কেবল completed purchase-এর পর; একজন Buyer এক listing-এ একবার।
- [ ] Complaint/support escalation এবং Buyer-এর support status দেখা।

### B-06 — Dashboard completeness
- [x] Product listing card, Product detail এবং Seller/Admin product surfaces-এ নির্বাচিত Wholesale/Retail label যথাক্রমে পাইকারি/খুচরা হিসেবে escaped rendering হয়; legacy value স্পষ্টভাবে “ধরন নির্ধারিত হয়নি” দেখায়। `tests/marketplace-listing-category.test.js`-এ regression guard যোগ হয়েছে; নতুন test-এর exact-HEAD CI এখনো pending।
- [x] Buyer Dashboard wallet/payment area-তে স্পষ্ট `এখনো চালু হয়নি` এবং `Order request মানেই Payment নয়` disclosure আছে; regression assertion যোগ করা হয়েছে। এটি প্রকৃত wallet/payment integration নয়।
- [x] Buyer Order History-তে customer-safe delivery tracking RPC, escaped customer status/message/location, প্রকাশিত update না থাকলে neutral empty state, এবং Buyer receipt OTP flow যুক্ত; source regression guard ও isolated PostgreSQL ownership/privacy suite আছে। Browser/mobile E2E এখনো বাকি.
- [x] Buyer Order History-তে customer-safe delivery status অনুযায়ী escaped “আপনার করণীয়” guidance যোগ হয়েছে: preparing/pickup handoff, transit, out-for-delivery OTP safety, partial receipt, delivered-but-not-complete, issue, return ও cancellation। Worker/Provider private identity/contact field ব্যবহার করা হয়নি; source regression test exact HEAD CI [#45542239610](https://github.com/shaifrony/nexora-platform1/actions/runs/45542239610)-এ 170/170 dependency-free tests, 10 focused disposable PostgreSQL suites, 52 migration filename/order validation এবং source snapshotসহ PASS করেছে।
- [x] Buyer-এর customer-safe tracking RPC সাময়িকভাবে ব্যর্থ হলে Buyer Order History-তে accessible retry control যোগ হয়েছে; এটি একই own-order loader/RPC পুনরায় চালায়, raw delivery table বা private worker তথ্য ব্যবহার করে না। Regression test exact-HEAD CI [#45751994115](https://github.com/shaifrony/nexora-platform1/actions/runs/45751994115)-এ 171/171 dependency-free tests, 10 focused disposable PostgreSQL suites, 52 migration filename/order validation এবং source snapshotসহ PASS করেছে.
- [ ] বাস্তব Buyer-facing Porter handoff/dispatch journey এবং সম্পূর্ণ responsive browser/mobile delivery E2E যাচাই; Provider-এর private identity/contact তথ্য প্রকাশ নয়।
- [x] Buyer Order History refresh-এ `role="status"` loading message ও `aria-busy` lifecycle যোগ করা হয়েছে; unauthenticated, success ও error path-এ busy state clear হয়। Source regression guard আছে; এটি screen-reader/browser/mobile E2E pass নয়।
- [ ] Mobile responsive, keyboard accessibility, loading/error/empty states পরীক্ষা।
- [ ] Browser E2E: signup, browse both sale types, direct URL, demand, offers, inquiry consent, order, completion, review।

## 5. বর্তমান কোডে পাওয়া নির্দিষ্ট নোট

1. Buyer signup-এ Wholesale/Retail account category নেই; OAuth registrations Buyer-only থাকে।
2. Buyer Dashboard-এ category switcher নেই।
3. `marketplace.js`-এর product query, detail page এবং Buyer Dashboard উভয় sale type দেখায়।
4. Product SELECT policy-তে approved public listings-এর safe columns anon visitor-কে এবং approved listings authenticated users-কে দেয়; Buyer category gate নেই।
5. Product Inquiry ও Order RPC active Buyer এবং approved listing/business যাচাই করে, কিন্তু sale type অনুযায়ী Buyer restriction নেই।
6. Buyer Demand routing approved product category/subcategory ও Seller Business Profile অনুযায়ী হয়; Wholesale/Retail category দিয়ে Demand visibility ভাগ করা হয় না।
7. Seller signup-এ account-level sale category নেই; Seller প্রতিটি Product Listing-এ Wholesale অথবা Retail নির্বাচন করে.

## 6. সমাপ্তির শর্ত

Buyer বিভাগকে **সম্পূর্ণ** বলা হবে কেবল যখন:
- সব B-01 থেকে B-06 critical checks সমাধান হয়েছে;
- migration history নিরাপদে reconcile করে isolated DB-তে rehearsal হয়েছে;
- Buyer-এর happy-path ও negative authorization tests পাস করেছে;
- Buyer privacy, Demand privacy, public product safe-column RLS, order state এবং chat consent বাস্তব authenticated session-এ যাচাই হয়েছে;
- mobile/browser E2E-এর ফল নথিভুক্ত হয়েছে;
- কোনো unresolved blocker গোপন না রেখে চূড়ান্ত closeout report তৈরি হয়েছে।

## 7. নিরাপত্তা ও deployment সীমা

- এই checklist তৈরির সময় কোনো SQL চালানো হয়নি।
- কোনো Live Supabase, Production, DNS বা `main` পরিবর্তন করা হয়নি।
- Migration history divergence unresolved; migration replay/deploy এখনো blocked।
- Local superuser SQL tests hosted Supabase Auth/JWT/PostgREST/RLS-এর বিকল্প নয়।


## 8. Updated Buyer visibility and Seller sale-type rule (2026-11-13)

- Buyer account has no Wholesale/Retail category; signup and dashboard category selectors are removed.
- Every active Buyer can discover all Admin-approved Wholesale and Retail product listings.
- Buyer product detail, inquiry, order creation and product dashboard no longer reject a listing based on Buyer category.
- Seller selects Wholesale or Retail separately on each Product Listing. This sale type remains visible as product information; it does not restrict who can view the listing.
- Buyer Demand matching is based on product category/subcategory and Seller's approved public Business Profile, not Buyer/Seller account market categories.
- Legacy profiles.buyer_category and profiles.seller_categories fields are retained only for migration compatibility, cleared to NULL/empty, and must not be used for authorization.
- The later inventory migration originally retained a legacy Buyer-category order gate; this was removed from the final Product Order RPC definition.
- A local read-only verification script is staged at `supabase/recovery-not-for-deployment/local-setup/20_dual_market_visibility_read_only_verification.sql`. It checks catalog policy/grants and, when the complete marketplace schema and an active Buyer exist, compares anon, Buyer, Seller and Admin-visible approved listings. It creates no data and changes no schema.
- This is staged source-code work only. No migration was run, no local SQL/browser tests were run in this turn, and Hosted Supabase remains untouched.



## 9. B-03 Buyer Demand local behavior verification (2026-11-13)

- User ran the immutable Termux runner at commit `f202a630dc4e2503daada8ef2130cab90f3b88a6` successfully on local `nexora_test`.
- Local Demand privacy/routing catalog audit: 8 PASS checks.
- Local transactional behavior suite: 12 PASS checks covering category/subcategory routing independent of Wholesale/Retail, approved-product update routing, anonymous safe projection, Buyer ownership/isolation, Wholesale and Retail Seller inbox access, unmatched Seller denial, direct inbox-write denial, duplicate quotation prevention, Buyer quotation visibility/isolation, Buyer ID spoof prevention, past required-date rejection, and retained RLS/private ACL boundaries.
- Final output: `=== LOCAL B-03 DEMAND BEHAVIOR TESTS PASSED; ALL TEST DATA ROLLED BACK ===` and `All runner steps completed.` Test rows were rolled back.
- A local-only policy dependency repair adds private boolean SECURITY DEFINER helpers for approved-business eligibility and Buyer Demand ownership; helper EXECUTE is restricted to authenticated and anon is denied. Seller identity remains unexposed. This is local fixture/test code, not a production deployment approval.
- B-03 local fixture logic is PASS. Hosted Supabase JWT/RLS/PostgREST, Data API exposure, Storage/Realtime/Edge Functions, and browser E2E remain unverified. Do not claim production readiness.
- No migration was applied; Live Supabase, Production and `main` remain untouched.


## 10. Product-linked private Conversation (Buyer + Seller)
- [x] Staged frontend Chat List cards show Product thumbnail, Product name, counterpart name, original price snapshot, last-message preview, and direct Product Page link for both Buyer and Seller.
- [x] Staged conversation header displays the Product thumbnail/name, price snapshot at conversation creation, and Product Page link.
- [x] Staged database source adds Product/Seller context to a private conversation and enforces one active Product conversation per Buyer + Seller + Product.
- [x] Existing Buyer-to-Seller product inquiry RPC is staged to reuse the same active thread rather than create duplicates; invitation consent remains required before the Seller can message or call.
- [x] Public Product price is not modified by private negotiation; conversation context price is a snapshot only.
- [ ] Run migration and RLS behavior tests in an isolated, reconciled development database.
- [ ] Verify Buyer and Seller each see only their own participant conversations under real Supabase JWT/PostgREST.
- [ ] Browser/mobile E2E: open Product from Marketplace, create thread, Seller accepts, both see same image/name/link, multiple products create separate threads, repeat click reuses same active thread, unrelated accounts cannot read thread.
- [ ] Verify Realtime, attachments, Audio/Video call and history in hosted-compatible environment.
- This source work is not a deployment approval. Migration history divergence remains a blocker; no Hosted Supabase/Production/main changes were made.

### 10.1 Cross-department hardening update (2026-11-13)
- [x] Product inquiry can include an optional first message; it is saved only when a new thread is created, not duplicated when an existing thread is reused.
- [x] Product conversation identity and original Product snapshot fields are guarded against participant updates by a database trigger.
- [x] Product Detail offers Buyer an optional first inquiry message field (500-character maximum).
- [x] Seller invitation remains pending until Seller accepts; existing RLS rules continue to block messaging/calling before acceptance.
- [x] Admin receives no new private-conversation content access; Porter/Delivery unchanged in this package.
- [ ] Integrate product price negotiation offers/counter-offers/acceptance into the same Buyer–Seller Product conversation message history; keep offer privacy and order conversion server-enforced.
- [ ] Review Seller chat list, Buyer/Seller consent, unread/last-message refresh, and Product deep-link behavior in an isolated DB + browser E2E.
- [ ] Rehearse migration and real authenticated RLS/JWT/PostgREST checks only after migration history reconciliation.
- Source updates are staged only; no database tests or deployment performed.


## 11. Multilingual Chat foundation — cross-department
- [x] Staged per-user preferred-language table with own-row RLS.
- [x] Staged private translation-cache schema tied to the exact message and conversation; accepted conversation participants can read translations.
- [x] Added a shared preferred-language selector in Private Chat for Buyer, Seller, Porter and Admin; preference is saved per user.
- [x] No client-side write permission to translation cache; future translation writes must use a trusted server-side path with participant validation.
- [ ] Implement and test automatic text translation while preserving original message body.
- [ ] Translate Chat List last-message previews and structured system/negotiation events for each recipient.
- [ ] Add per-message original/translated toggle and clear translation-provider/error states.
- [ ] Privacy, consent, retention, rate limits, provider cost and cross-border data handling review.
- [ ] Browser/mobile and real authenticated RLS tests after migration history reconciliation.
- Voice message transcription/translation and live audio/video translation are future phases, not part of this foundation.
- Current UI explicitly says automatic translation is not active yet. No database test, hosted test or browser E2E was run; no deployment approval.


## 12. Multilingual Chat — translation engine architecture update (2026-11-13)
- [x] Defined recipient-specific translation flow for Buyer, Seller, Porter and Admin using each recipient's saved language preference.
- [x] Original message remains the source of truth; translation is a separate cache and failures fall back to original.
- [x] Translation cache remains client read-only; future writes require a trusted server-side endpoint with JWT and accepted-participant checks.
- [x] Defined privacy boundary: no message-body logging, no provider/API secret in browser, no provider calls before provider and consent approval.
- [x] Defined first-release scope as text-only; attachments and voice/video are excluded.
- [x] Defined structured templates for negotiation/system events so prices, currency, quantities, IDs and dates are not translated or altered.
- [ ] Select and approve a provider/hosting model; verify license, language-pair quality (especially Bangla↔Arabic), retention, cross-border processing, consent and operating cost. LibreTranslate/Argos is only an evaluation candidate; self-hosting still needs compute/hosting.
- [ ] Implement authenticated server-side translation endpoint, provider adapter, idempotent cache writes, rate limits, timeouts and privacy-safe errors.
- [ ] Implement translated Chat List previews, per-message Original/Translation toggle and non-blocking fallback/error states.
- [ ] Implement structured translation for negotiation, Demand, Order and Delivery/Porter notifications.
- [ ] Run provider quality tests, local SQL/RLS tests, real JWT/PostgREST, Realtime and browser/mobile E2E across all four roles after migration history reconciliation.
- Automatic translation remains disabled. No provider, key, consent toggle or Edge Function was configured; no SQL or browser test was run. No Live Supabase, Production, DNS or `main` changed.

## 11. Multilingual Chat — provider evaluation
- [x] Shared language preference and private translation-cache foundation staged (not deployed).
- [x] Provider research recorded: Argos has Bengali/Arabic ↔ English packages; direct Bangla ↔ Arabic availability is not established; pivot route requires quality testing.
- [x] NLLB-200 distilled 600M excluded from production selection pending compatible commercial licensing (current model card is CC-BY-NC and research-only).
- [ ] Confirm a self-hosting target and operating cost before running Argos; no always-free hosting assumed.
- [ ] Build consented bilingual pilot set and human-review Bangla ↔ Arabic/English quality, especially commercial facts and negation.
- [ ] Only after provider + privacy approval: implement disabled-by-default server-side adapter, JWT/accepted-participant checks, cache writes, rate limits, fallback and original/translation toggle.
- [ ] Verify structured negotiation, Demand, Order and Porter events without translating numeric/identifier fields; run local, hosted JWT/RLS and browser/mobile E2E tests.
- **Current status:** automatic translation remains disabled; no provider has been configured and no external private chat text has been transmitted.

## 12. Bengali ↔ English translation model review
- [x] Confirm Argos `bn→en` and `en→bn` packages exist; no model-specific quality benchmark found for exact packages.
- [x] Identify IndicTrans2 as preferred Bengali-English pilot candidate; official project supports Bengali and English both directions and provides FLORES/IN22 evaluation tooling.
- [ ] Verify license and revision for both IndicTrans2 directional checkpoints before commercial deployment.
- [ ] Run same 100+ consented examples per direction through IndicTrans2 and Argos; human review plus chrF++/COMET where references exist.
- [ ] Measure server RAM, CPU/GPU, latency, throughput and hosting cost.
- [ ] Approve privacy/consent, implement trusted server adapter and test protected values (price, quantity, currency, dates, IDs).
- **Status:** research/source review only. Neither model was run here; translation remains disabled.


## 13. Bengali ↔ English pilot corpus
- [x] Added 24 synthetic bilingual seed cases for both translation directions, including commercial chat and protected values (`docs/NEXORA_BN_EN_PILOT_CORPUS.md`).
- [x] Added reviewer instructions, critical-token checks, per-direction scoring protocol and an unfilled results matrix.
- [ ] Obtain two independent bilingual reviews of seed references before model scoring.
- [ ] Execute the same frozen corpus on exact IndicTrans2 and Argos checkpoint/package versions; record raw output and hardware/runtime details.
- [ ] Compute optional chrF++/COMET and compare critical-error rate, human scores, latency and hosting cost.
- **Status:** test corpus prepared only. Neither model was run; no quality winner or score is claimed. Automatic translation remains disabled.


## 14. Bengali ↔ English exact checkpoint and local runner
- [x] Identify official IndicTrans2 En→Bn and Bn→En distilled checkpoint IDs; upstream cards display MIT license.
- [x] Record Hugging Face gating: operator must accept access conditions and pin immutable 40-character revisions before downloading.
- [x] Record Argos package index versions (1.9 / Argos 1.9.0) in both directions; artifact license is not stated in index and remains a production approval blocker.
- [x] Add local-only runner and runbook: `scripts/translation_pilot/run_bn_en_pilot.py`, `docs/NEXORA_BN_EN_MODEL_RUNBOOK.md`.
- [ ] Run on a suitable Linux/macOS host after model access, exact revisions and dependency environment are prepared; do not run on Android phone.
- [ ] Two bilingual reviewers validate references and score outputs; record latency, peak memory, critical-token errors and package versions.
- **Status:** source preparation complete; runner not executed/runtime-tested. No model winner or quality score claimed; automatic translation remains disabled.


## 15. Colab inference execution option
- [x] Add phone-friendly Colab notebook `notebooks/NEXORA_BN_EN_Model_Pilot.ipynb`.
- [x] Notebook uses synthetic corpus only, secure hidden Hugging Face token prompt, per-session immutable checkpoint SHA pinning and CSV download.
- [ ] User/operator must accept gated model access conditions and run the notebook on available free Colab resources.
- [ ] Review CSV with two bilingual reviewers and record critical errors, quality and runtime.
- **Status:** notebook prepared, not executed. Free Colab resources are not guaranteed; no paid compute or production translation enabled.


## 9. 2026-11-14 — Buyer quotation/order source implementation correction

- The earlier B-05 statement that quotation acceptance/counter-offer/order conversion was unimplemented is superseded. Current staged source includes Buyer/Seller offer actions, shared `respond_to_demand_offer` RPC, negotiation history, server-side turn-taking, offer expiry checks, source-linked `buyer_demand` Commerce Order creation, and role/state-guarded order transitions.
- Buyer acceptance of the Seller's latest proposal creates a pending order for Seller confirmation. Seller acceptance of the Buyer’s latest counter-offer creates an accepted order and records the accepted event.
- Buyer and Seller order cards now display delivery-inclusive `grand_total` and the delivery-charge breakdown when non-zero.
- JavaScript syntax-only checks and isolated required-date/order-total logic checks passed as documented in `NEXORA_BUYER_DEMAND_PROGRESS.md`. These are not SQL runtime, full database, JWT/PostgREST/RLS, concurrency or browser E2E tests.
- The local installed-contract audit `29_local_buyer_demand_order_contract_audit.sql` is staged but has not been run because the reconstructed local fixtures do not include the complete commerce/negotiation schema. No full isolated migration rehearsal is currently safe; migration-history/version reconciliation and a trusted schema baseline remain blockers.
- No hosted migration, Live Supabase, Production, `main`, DNS or deployment changed.


## 9. 2026-11-14 — Buyer completion execution re-audit

- Buyer-first priority reaffirmed; non-Buyer module work remains deferred unless required to unblock Buyer functionality or safe testing.
- Source inspection reconfirmed the staged Buyer journeys for signup/login, approved product discovery, product detail, Buyer Demand, required-by date, Buyer-owned Demand/offer list, product-price negotiation, order list and consent-based chat. These remain source-level findings, not end-to-end proof.
- Buyer profile gap: the current Buyer menu opens the account section, but the current HTML/JS contains no Buyer profile-edit form or profile-change-request submission flow. Do not write directly to protected profile fields; first reconcile the exact trusted Foundation/RPC contract, then implement only permitted self-service fields through the approved workflow.
- Buyer wallet/payment gap: no wallet ledger or payment integration exists. The misleading “WALLET BALANCE / Available Balance” presentation was replaced with an explicit “WALLET & PAYMENTS — এখনো চালু হয়নি — Order request মানেই Payment নয়” disclosure in index.html (commit 7c79161248193c2aac996e968d4897bc850dab37).
- Buyer order gap: current Buyer order cards show order state and total but do not yet prove end-to-end delivery tracking or buyer-visible shipment events.
- Syntax-only JavaScript compilation of auth.js, marketplace.js and chat.js passed after the wallet UI change; index.html script opening/closing tag counts are balanced (7/7). This is not browser/runtime, database, Auth, RLS or mobile acceptance testing.
- Critical test/deployment blocker remains: NEXORA-TEST is empty and the exact original Foundation DDL plus migration-history reconciliation are not yet available. Do not invent/replay a Foundation or active migration chain. No hosted SQL or real user data may be used.
- Buyer Module remains INCOMPLETE / NOT ACCEPTANCE-TESTED. Next steps: obtain/reconcile trusted Foundation contract, implement safe Buyer profile-change request, validate Buyer data/API contracts in an isolated Supabase-compatible runtime, then run synthetic two-account browser/mobile acceptance tests for the complete Buyer journey.


## 10. 2026-11-14 — Buyer account settings implementation

- Added Buyer-only Account Security & Contact settings in index.html: change login email and change password with confirmation fields.
- Added auth.js handlers using Supabase Auth updateUser({ email }) and updateUser({ password }); handlers require an active signed-in Buyer, validate distinct email, require a 10+ character password and matching confirmation, show accessible status feedback, and do not write protected profile columns.
- UI is hidden for non-Buyer roles; handlers independently enforce Buyer + active account checks.
- Commits: index.html e48a5da4409ee388fcfaeb3fad62f2bc8011cc02; auth.js b7d81c66c769c4a96f2d3154344500240fd589c1.
- Source verification: JavaScript syntax compilation PASS; both forms present; 7 opening/7 closing script tags; Buyer and active-account guards present; Auth email/password update calls present.
- Not runtime-tested: email confirmation workflow, password update, session behavior, Auth rate limits and actual UI interaction require isolated Supabase Auth + browser E2E.
- Display/legal name changes remain blocked: the approved Foundation design names profile_change_requests, but no active migration/table/RPC currently defines it. Do not update public.profiles directly or fake a request. Implement only after Foundation contract and migration history are safely reconciled.
- No schema/migration or hosted DB was changed; NEXORA-TEST remains empty; no Live/Production/main/DNS/paid service/deployment changes.


## 11. 2026-11-14 — Password minimum length preference update

- User preference: Password পরিবর্তনে কমপক্ষে ৬ অক্ষর; ১০ অক্ষর বাধ্যতামূলক নয়।
- Buyer account password form ও client-side validation ৬ অক্ষরে নামানো হয়েছে; confirmation field-এও একই HTML minimum আছে। দুই Password না মিললে Auth update বন্ধ থাকে; সফল/ব্যর্থ ফলাফল status message-এ দেখানো হয়।
- Password recovery/reset form-ও ৬ অক্ষরের সঙ্গে সামঞ্জস্য করা হয়েছে, যাতে একই অ্যাকাউন্টের নতুন Password সেট করার দুই পথে ভিন্ন minimum না থাকে।
- Static source checks: Buyer min 6, recovery min 6, both input minimums 6, mismatch guard and success/failure feedback all PASS. Runtime Auth test এখনও হয়নি।
- Commits: auth.js `460dffab7fad5828fbbd424560347d8b236fab2b`; index.html `17aad13356b613e1f56c4d90f77464c7502019ee`.
- No database/migration, NEXORA-TEST, Live/Production, `main`, DNS, paid service or deployment changed.


## NEXORA Product & Revenue Principle — Buyer-first, Seller-funded

**মূলনীতি (ব্যবহারকারীর নির্দেশ, 2026-11-14): NEXORA-এর আয় মূলত Seller-দের কাছ থেকে আসবে; কিন্তু Buyer না থাকলে Seller-দেরও থাকার কারণ থাকবে না। তাই Buyer acquisition, trust, repeat use এবং সহজ অভিজ্ঞতাকে সর্বোচ্চ অগ্রাধিকার দিতে হবে।**

Implementation rules:
- Buyer-এর জন্য Marketplace browse/search, product details এবং public Buyer Demand discovery সহজ ও friction-light থাকবে; যেখানে নিরাপদ ও সম্ভব, শুধু দেখার জন্য account বাধ্যতামূলক করা হবে না।
- Buyer account, Demand posting, inquiry, quotation response এবং order request-এ প্রয়োজনের অতিরিক্ত বাধ্যতামূলক ধাপ/তথ্য চাওয়া যাবে না। প্রয়োজনীয় তথ্যের কারণ UI-তে সহজ ভাষায় বোঝাতে হবে।
- Buyer-এর কাছ থেকে platform access, browsing, Demand posting বা quotation গ্রহণের জন্য কোনো fee নেওয়া হবে না—আলাদা অনুমোদিত business model সিদ্ধান্ত না হওয়া পর্যন্ত।
- Buyer-এর কাছে wallet/payment চালু আছে এমন ভ্রান্ত ধারণা দেওয়া যাবে না; Order request-কে payment বা delivery booking হিসেবে দেখানো যাবে না।
- Price, currency, quantity, delivery charge, required-by date, seller response এবং order status স্পষ্টভাবে দেখাতে হবে; hidden fee বা অস্পষ্ট commitment নয়।
- Buyer-এর ব্যক্তিগত পরিচয়/যোগাযোগ গোপন থাকবে; Seller-এর সঙ্গে যোগাযোগে consent/authorization বজায় থাকবে।
- Mobile-first, বাংলা-সহজ ভাষা, কম field, sensible defaults, clear validation/error/success feedback এবং duplicate-submit protection হবে UX acceptance criteria।
- Seller monetization হবে value-linked এবং transparent; Buyer experience-এ বিজ্ঞাপন/fee/forced payment দিয়ে বাধা সৃষ্টি করা যাবে না।

এই নীতি architecture, feature prioritization, UX, pricing, QA এবং future monetization decisions-এ প্রযোজ্য। নিরাপত্তা, privacy বা transaction correctness কমিয়ে Buyer friction কমানো যাবে না।


### Buyer friction audit — current source observations
- Product detail currently exposes separate price-negotiation, direct-order and Seller-chat actions. Review the hierarchy and simplify wording/decision-making without removing meaningful buyer choice or consent.
- Buyer Demand currently marks product name, category, subcategory, description, specifications, quantity, currency, destination country/city and required date as required. Some may be operationally necessary, but must be checked against schema constraints before relaxing. Budget remains optional.
- Demand quotation acceptance/counter flow uses browser prompt/confirm dialogs for quantity, price and note. This is functional source but not an easy/mobile-friendly experience; replace only after preserving all server-side constraints and adding accessible inline controls.
- No source change to these flows in this audit; the exact Foundation/migration and runtime test blockers still apply.


### Buyer Demand form simplification — 2026-11-14
- Following the Buyer-first principle, made Subcategory, Description and Specifications optional in the Buyer Demand form. Core matching/fulfilment fields remain required: product name, category, quantity, currency, destination country/city and required-by date. Budget remains optional.
- Confirmed from the active Marketplace schema: description is NOT NULL but accepts an empty string; specifications_quality is nullable; subcategory is added as nullable and the demand-to-Seller matching logic treats blank subcategory as broad category matching. Frontend submission already sends trimmed empty strings; no schema mutation needed.
- Static checks: marketplace.js compiles; form exists; three optional fields no longer required; essential fields and required date remain required; script tags balanced. No browser/runtime test performed.
- Commit: index.html `7f9249e406a87dc1c5b583e224375ffda48212fc`.


### Buyer quotation response UX — 2026-11-14
- Replaced Buyer-side browser prompt() sequence for quotation acceptance and counter-offers with inline accessible forms embedded in the relevant quotation card. Buyer can enter quantity, unit price and optional note without browser dialogs; quantity is validated against Seller's maximum available amount and counter price must be positive. Submit button disables during request; inline status displays progress/errors; cancel restores the original action buttons.
- Reject still asks for confirmation. Existing server RPC `respond_to_demand_offer` remains the authoritative state/permission validator; no database logic was weakened or changed.
- Static verification: marketplace.js compiles; inline form exists; max quantity and positive price guards present; Buyer accept/counter handler no longer uses prompt(); duplicate-submit guard present. No browser/runtime test performed.
- Commit: marketplace.js `19e3e553a80ffb891df954c12a984fd05d69245f`.


### Product Detail — direct Chat consent safety — 2026-11-14
- Audited the Buyer Product Detail direct-contact path. The frontend called `create_product_inquiry` and immediately opened the returned conversation. The available repository evidence did not establish whether this RPC creates a Seller-visible invitation requiring acceptance or directly creates/opens a conversation; the RPC SQL definition could not be verified from the accessible migration sources in this pass.
- To avoid implying Seller consent or bypassing an unverified consent gate, removed the direct Chat button and its RPC call from Product Detail. The page now explains that Buyers can contact Sellers through an explicit price negotiation or order request; direct Chat remains temporarily unavailable until the server-side invitation/acceptance contract is verified.
- Preserved price negotiation (`start_product_price_negotiation`) and order request (`create_commerce_order`) paths. A negotiation is initiated by the Buyer and its conversation is opened only after the Buyer explicitly submits the price proposal.
- Static verification: marketplace.js syntax compilation PASS; no `create_product_inquiry` call or old direct Chat button remains; consent explanation present; negotiation and order paths remain. No browser/runtime or DB integration test performed.
- Commit: `89a78e69f9e53b5db7a94e092114b714335ee3a7`.
- No SQL/migration or hosted database was changed. NEXORA-TEST remains untouched; no Live/Production, `main`, DNS, paid service or deployment change.


## 2026-11-14 — Buyer Order Dashboard clarity pass

- Improved Buyer order cards with plain-language status labels and a next-step explanation for each supported order state: pending, accepted, ready for confirmation, completed, cancelled and rejected.
- Added a real timestamp timeline from the existing Commerce Order fields: created_at, accepted_at, ready_at, completed_at and cancelled_at. No synthetic events or guessed dates are displayed.
- Made the financial summary explicit: agreed/item subtotal, delivery charge (including zero), and delivery-inclusive grand total with currency. The order card states clearly that an order request is not payment and does not imply delivery booking.
- Added a safety reminder that the Buyer should confirm completion only after actually receiving the product/service. Seller note is shown as Seller update, not as verified courier tracking.
- Delivery tracking remains unavailable in the Buyer order card: the staged delivery_tracking_events policy currently exposes events to authorized Admin/provider roles, not Buyers. No Buyer tracking query was added and no privacy/RLS policy was weakened. The UI discloses that separate Delivery Tracking is not currently shown.
- Static validation: marketplace.js compiles with `new Function`; the query uses only columns present in the Commerce Order table plus the later staged delivery-charge/total extension; state actions remain the existing server-validated cancel/complete RPCs. No browser, Auth, PostgREST, RLS or DB runtime test was performed.
- Source commit: fc7e9d0a6d2f2d440110f8b6198bb70f1d6c4dc0.
- No SQL/migration, NEXORA-TEST, Live/Production, main, DNS, paid service or deployment changed. Buyer Module remains incomplete and not acceptance-tested.


## 2026-11-14 — Buyer Order History filters & safe Delivery Tracking design

- Buyer Order panel now shows a compact summary and filters for all, pending, accepted, ready for Buyer confirmation, completed, cancelled and rejected orders. The UI explicitly labels the result set as the latest 50 orders, newest first; it does not imply the summary is a lifetime count. Empty filter results are handled.
- Existing real order timestamps and Seller update remain visible. No product title, Seller identity or delivery state is fabricated; the polymorphic listing schema does not currently provide a safe product-title snapshot on the order row.
- Added `docs/NEXORA_BUYER_DELIVERY_TRACKING_ACCESS_DESIGN.md` defining a customer-safe, append-only tracking projection, narrow Buyer-owned-order RPC, split-shipment handling, no raw contact/address/internal-note exposure, and synthetic negative authorization tests.
- Tracking is intentionally not enabled in UI or SQL: current raw tracking policies are Admin/Provider only and raw operational tables contain private contact/address fields. The design does not weaken those policies.
- Static verification: `marketplace.js` compiles with `new Function`; latest-50 label/limit, seven filter states, real status filtering, empty state, timeline fields, Seller update and no raw delivery table query verified. No browser, PostgREST, RLS, Auth or database runtime tests performed.
- Buyer source commit: cce44c4359ad6429192198dcd429aac8c7f2a793. Tracking design commit: 825e1390b180de253bec5ab949a54e75add22672.
- No SQL/migration, NEXORA-TEST, Live/Production, `main`, DNS, paid service or deployment changed. Foundation/migration-history blockers remain.


## 2026-11-14 — Buyer Order item + Seller identity snapshot audit

- Reviewed the staged Commerce Order table and final direct order creation function. The current order row has a polymorphic listing reference but no item-name or Seller public-display-name snapshot columns; the Buyer order query correctly avoids guessing a listing join or reading private Seller profile fields.
- Confirmed the direct Product/Service order creation path can capture server-validated listing identity, but the final Buyer Demand quotation-conversion function and exact public Business projection schema still require source-level verification.
- Added `docs/NEXORA_BUYER_ORDER_IDENTITY_SNAPSHOT_DESIGN.md` with an additive snapshot contract for item name, approved public Seller display name and capture timestamp; server-only writes; immutable historical values; explicit NULL fallback for legacy orders; and negative authorization/privacy tests.
- No frontend query or UI was changed because the snapshot columns do not exist yet. No current listing/business name is backfilled into historical orders as if it were the original value.
- Static source review only; no runtime/DB tests. Migration history/Foundation blockers remain. No SQL, NEXORA-TEST, Live/Production, `main`, DNS, paid service or deployment changed.
- Design document commit: `b64b02b3f50e0e0cf0d68635acf66a526986cafe`.


## Buyer Department progress snapshot — 2026-11-14

- B-01 to B-06 checklist: **29 of 51 checks marked complete (57%)**. This is a staged-source/checklist progress measure, not a claim that 57% has passed production acceptance.
- The remaining 22 checks include migration reconciliation, full schema/runtime authorization tests, order/inventory behavior, Buyer communications/reviews/support, payment/wallet, delivery integration and browser/mobile E2E.
- The latest Order identity snapshot task is **design documented, implementation pending**; the current Commerce Order schema has no historical item/Seller display-name snapshot columns.
- Release/acceptance status remains **not complete** until the completion gates in Section 6 are met.


### Buyer Order item + Seller identity snapshot — all writer paths audited (2026-11-22)
- [x] Verified Commerce Order has no historical item/Seller identity snapshot columns; current Buyer order query intentionally does not guess a polymorphic listing join.
- [x] Verified item-name sources: `products.product_name`, `service_listings.service_name`, and `buyer_demands.product_name`.
- [x] Located and reviewed all three effective Commerce Order INSERT writers: `private.create_commerce_order` (direct Product/Service, latest replacement in migration `20261114150000`), `private.respond_to_product_price_negotiation` (mutually accepted Product negotiation, migration `20261115110000`), and `private.respond_to_demand_offer` (Buyer Demand quotation conversion, migration `20261115100000`).
- [x] Verified `public.public_businesses.display_name` is the only permitted Seller name source. Product/Service must match both listing `business_id + seller_id`; Demand conversion maps by responding `seller_offers.seller_id`. No private `profiles` identity fallback is permitted.
- [x] Found an important gap in the Product Price Negotiation writer: its acceptance path inserts directly into `commerce_orders` (does not call `create_commerce_order`) and does not revalidate the approved public Business projection at acceptance. The future migration must replace this writer and fail closed unless the projection matches the Product's exact Business + Seller pair.
- [x] Updated `docs/NEXORA_BUYER_ORDER_IDENTITY_SNAPSHOT_DESIGN.md` with all three writer paths, the acceptance-time approval guard, legacy NULL handling and synthetic security tests.
- [ ] Reconcile Foundation and complete migration history before generating/applying a natural-timestamp migration; NEXORA-TEST remains empty.
- [ ] Add immutable server-captured snapshot columns to all three INSERT writers; preserve stock, pricing, negotiation, totals and transition behavior.
- [ ] Update Buyer Order History to display snapshots with escaped text and neutral fallback for historical NULL values.
- [ ] Run synthetic SQL, PostgREST/JWT/RLS, browser and mobile E2E tests. No runtime test was performed in this source-verification pass.
- No SQL, database, NEXORA-TEST, Live/Production, `main`, DNS, paid service or deployment was changed.


### Buyer Demand quotation SELECT privacy fix — local verification (2026-11-14)
- [x] Corrected audit 24 to inspect the final effective policy names (demands_insert_buyer_or_admin, demands_update_owner_or_admin); the read-only catalog audit passes.
- [x] Updated behavior test 26 for the current schema: business_profiles primary key is id, public identity projection is populated by the existing sync trigger, Product has no sale-channel column, and Seller available quantity is numeric text.
- [x] Local behavior suite exposed a real RLS dependency: offers_select_buyer_seller_or_admin directly queried buyer_demands.buyer_id, a deliberately private column unavailable to API roles. That caused quotation reads to fail during policy evaluation.
- [x] Added recovery-only patch 30: a narrowly scoped SECURITY DEFINER helper returns only whether the authenticated active Buyer owns the specific Demand. Both Seller-offer SELECT and negotiation-history SELECT policies use it; anon cannot execute it, authenticated can, and Buyer ID remains unavailable to both API roles.
- [x] After applying patch 30 to the disposable local database, audit 24 and transactional behavior test 26 passed with 34 PostgreSQL PASS notices; post-test rollback checks confirmed zero synthetic users, Demands or offers remained. Additional disposable two-session race test confirmed duplicate concurrent acceptance cannot create a second order. The behavior test verifies Buyer owner quotation/history visibility, unrelated Buyer denial, Seller inbox routing, unmatched Seller denial, duplicate offer rejection, Demand owner spoof prevention, required-date validation, both order-conversion paths, negotiation turn-taking, rejection, expiry and private-column/grant boundaries.
- [ ] Buyer Demand verified-review eligibility is not yet mapped: current verified-review schema supports product/service/logistics listing subjects, while a Demand quotation order has no guaranteed Seller product ID. Do not broaden review types or invent a listing reference; design a business-level review subject or explicit product association before enabling reviews for this order path.
- [ ] Convert patch 30 into a genuine forward migration only after a naturally generated timestamp sorts after the latest active migration; do not edit historical migration files or invent timestamps.
- [x] Real Supabase Auth JWT/PostgREST integration was run against the disposable local native stack; signup trigger, RLS, safe public view, Buyer/Seller RPCs, order lifecycle and private-column boundaries passed.
- [ ] Browser/mobile UI E2E remains open. The local Auth/PostgREST integration is not a browser test.
- Hosted NEXORA-TEST, Live/Production, main, DNS and deployment were not changed.

## 2026-11-14 — Corrected frontend and migration audit

- **Correction to the previous appended audit:** the statement that Buyer Demand frontend handlers and queries were missing was incorrect. The existing `marketplace.js` already contains the `#demandForm` submit handler, Buyer Demand creation and dashboard loading, Seller Demand Inbox loading, Seller quotation insertion, and public Demand projection reads.
- Confirmed active migration `20261112153000_publish_open_demands_without_buyer_identity.sql` creates the anonymous open-Demand RLS policy and grants only safe public columns; it excludes `buyer_id`.
- Confirmed active migration `20261114160000_demand_inbox_quotations_subcategories.sql` adds Buyer Demand subcategory, recreates `public.public_buyer_demands` as a `security_invoker=true` view including subcategory, revokes broad view privileges, grants view SELECT to anon/authenticated, and grants anon only the required base-table columns.
- Seven shipped JavaScript files pass `node --check`. Standard HTML parser accepted `index.html`; 175 IDs, no duplicates. All local script paths resolve; the only unresolved parser path is the external Supabase JS CDN URL, not a local file.
- Demand form fields found: name, category, subcategory, description, specifications, quantity, budget, currency, country, destination, requiredDate. Static source checks confirmed corresponding submit handler, Buyer create/dashboard, Seller inbox, quotation insert, public view read, and active subcategory migration.
- Browser/mobile E2E remains unverified because this sandbox has no browser binary or Playwright/Cypress runtime. Static checks do not count as browser E2E.
- The previous statement that the public projection was supplied only by recovery patch #30 was also incorrect; it is in the active migration chain as detailed above. Recovery patch #30 is a separate local-only Buyer Demand offer SELECT-policy correction and remains non-deployable.
- Verified review scope remains unresolved for Buyer Demand orders without a guaranteed product association. A distinct Business-level review subject remains the conservative design direction; no review schema changes were made.

## 2026-11-14 — Business review security gate
- [ ] Add Business as a verified-review subject using `business_profiles.id` for completed Buyer Demand orders; never fabricate a Product ID.
- [ ] Harden `listing_reviews` API column grants before further review rollout. Current table-level SELECT grants plus published-row RLS expose private columns (`buyer_id`, `reviewed_by`, `reviewed_at`, `moderation_note`, `updated_at`) to direct API selection. Recovery hardening now revokes table-level and independent column-level grants before allowlisting public columns.
- [ ] Generate eligibility server-side only after a Buyer Demand order actually transitions to completed; backfill eligible completed orders idempotently.
- [ ] Extend existing review eligibility/submit RPCs with Buyer/Business ownership, self-review, active Buyer, atomic consume, and one-review-per-Buyer/Business enforcement.
- [ ] Add Business detail review UI using public Business ID and neutral reviewer label; do not reveal Buyer identity or order data.
- [ ] Pass 20 isolated replay/API cases in `docs/NEXORA_BUSINESS_VERIFIED_REVIEW_DESIGN.md`, including concurrent completion/submission and explicit denied private-column reads.
- Business review design is documented only; no schema/frontend change or hosted DB operation has occurred.
- Recovery-only candidates prepared but not executed: `31_listing_reviews_column_grants_recovery_candidate.sql` and `32_listing_reviews_column_grants_recovery_test.sql`. The review privacy gate remains open until isolated replay and Auth JWT/PostgREST tests pass.

## 2026-11-15 — Current evidence boundary and superseded historical test notes

- Current active migration inventory is **39 migrations / 39 unique timestamps**, latest `20261115120000_multilingual_chat_foundation.sql`. Earlier statements in this checklist referring to a 38-migration replay or a 38-migration local Supabase integration describe a historical chain and must not be treated as verification of the current 39-migration HEAD.
- The latest reproducible full-chain rehearsal recorded in the Work Tracker is PGlite 0.5.16 / PostgreSQL 18.6 WASM: Foundation candidate #13 + 39/39 active migrations + recovery-only Admin candidate #14, with 41/41 public tables RLS-enabled, 96 policies, 45 SECURITY DEFINER functions with explicit search_path, and 8/8 synthetic security checks. PGlite is not a full Supabase Auth/PostgREST/Storage/Realtime runtime; do not upgrade this evidence into hosted or full-platform acceptance.
- A prior disposable local Supabase/Auth/PostgREST run recorded against the historical 38-migration chain remains historical evidence only. It does not prove the current 39-migration chain, latest multilingual-chat migration, or current hosted project state.
- NEXORA-TEST remains a read-only empty baseline in the latest recorded check; no active migration or recovery candidate is approved for hosted application. The Foundation/replay gate remains closed pending a genuine isolated Supabase runtime and the remaining server-side moderation contracts/browser journeys.
- The current Marketplace rule is dual listing categories per Product (`wholesale` / `retail` / `legacy_unclassified`), not wholesale-only. Any older wholesale-only notes in this checklist are superseded by the current Work Tracker and Marketplace specification.


## 2026-11-20 — Buyer payment-status clarity regression guard

- Re-checked the existing Buyer order card and Dashboard copy: an order request is explicitly not payment and does not imply a delivery booking; the wallet/payment area is explicitly labelled unavailable.
- Added source regression assertions in `tests/payment-finance-foundation.test.js` for both disclosures so future UI edits cannot silently imply that Buyer funds are held or that delivery is booked.
- Updated B-04 payment-clarity and B-06 wallet-placeholder checklist items to reflect the staged UI implementation. This does not mark checkout, wallet, payment collection, delivery booking or browser acceptance as implemented.
- Development CI [#44671440419](https://github.com/shaifrony/nexora-platform1/actions/runs/44671440419) completed successfully on exact commit `e3e80877142e82ffa96df69c377fe2193a70730b`: **158/158 dependency-free tests PASS**, all **10 focused PostgreSQL suites PASS**, migration filename/order validation PASS, and the recoverable source snapshot job PASS. This verifies the new source assertions, not hosted payment collection or browser acceptance.
- No SQL/migration, payment provider, payout, hosted database, `main`, Production or deployment changed.


## 2026-11-21 — Buyer Order historical identity contract audit (source-only)

- Re-inspected the latest Development HEAD `dcbe48bc8d311a29ac4b3db6fc8e0cbecb3c0072` and CI [#44863379210](https://github.com/shaifrony/nexora-platform1/actions/runs/44863379210): completed successfully on that exact commit. The branch remains `nexora-development`.
- Audited the active Commerce Order schema in `20261114140000_commerce_orders_and_review_completion.sql`, its effective product-order replacement in `20261114150000_product_inventory_moq_quantity_pricing.sql`, the Buyer Demand conversion in `20261115100000_buyer_demand_quotation_negotiation_and_order_conversion.sql`, and `marketplace.js` Buyer Order History query.
- Confirmed the current order row stores `listing_type`, `listing_id`, Buyer/Seller profile IDs, quantity, unit price, currency, fulfillment location, notes, status and timestamps. Product price-tier resolution is reflected in the order's unit price; Buyer Demand orders additionally retain source Demand/Offer IDs and agreed subtotal/delivery charge.
- Confirmed the Buyer Order History client query selects order and financial/status fields but does not retrieve a historical product/service name or Seller Business Display Name. The current schema does not define immutable order-time name/display-name snapshot columns. `listing_id` is a live foreign identifier, not a historical snapshot.
- **Safe implementation boundary:** do not add guessed snapshot columns or a trigger yet. Product and Service use different listing tables; Buyer Demand orders may not refer to one specific Product; the approved public Business projection and exact source columns must be respected. A future forward migration must define nullable, immutable order-time display snapshots for Product, Service and Buyer Demand paths, with a safe fallback for legacy rows, and must capture the approved Business Display Name without exposing full Seller profiles.
- Next design gate: verify the exact Product, Service and Business public-display source columns and current order-creation RPCs, then specify snapshot population for each order path and add SQL/source regression cases. This audit changed documentation only; no schema, SQL, frontend, hosted database, `main`, Production or deployment was changed.


## 2026-12-01 — B-04 Buyer Order History snapshot source audit

- [x] Re-inspect Buyer Order History query and document the missing immutable listing/business display names.
- Confirmed source mapping: Product → `products.product_name`; Service → `service_listings.service_name`; Buyer Demand → `buyer_demands.product_name`. Product/Service Business Display Name comes from the approved `public_businesses` row by `business_id`; Demand Business Display Name is resolved by the approved public Seller projection using `seller_id`.
- Buyer Demand orders do not have a Product/Business ID; do not invent one or join to an unrelated listing.
- [ ] Add nullable, immutable order-time listing-name and approved Business Display Name snapshots to all three order writers after Foundation/migration-history reconciliation and isolated Supabase Native Runtime replay.
- [ ] Add regression coverage for all three writers, rename-after-order immutability, missing/unapproved/mismatched Business projection, legacy null snapshots and denial of Seller personal/contact data.
- [ ] Update Buyer Order History to render snapshots, with a neutral fallback for legacy rows; complete authenticated Buyer RLS/PostgREST and browser/mobile E2E.
- Separate acceptance-time guard noted: Product price-negotiation order conversion must revalidate the approved Business projection, not rely only on the earlier negotiation-start check.
- Evidence boundary: CI [#46564095935](https://github.com/shaifrony/nexora-platform1/actions/runs/46564095935) passed on exact HEAD `34c678176fdc9b1813e701a3e5bf827a16db3537` (172/172 dependency-free tests, 10 focused disposable PostgreSQL suites, 52 active migration filename/order checks and source snapshot). These tests do not validate hosted Auth/JWT/PostgREST/RLS or Buyer browser/mobile journeys.
- Documentation/source audit only; no schema or database change, and no hosted migration applied.
