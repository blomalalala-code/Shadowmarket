# Project memory

## Product intent & audience

- **Shadowmarket** — a Vite + React marketplace web application, production-ready and fully featured.
- Core entities: products, orders, disputes, brand tokens, brand token settings, seller profiles.
- Multi-role: buyers, sellers, brands (brand catalog), admins, and a Superadmin with elevated powers (verification approvals).
- Marketplace operates in an India-context (GSTIN, Indian couriers: Delhivery, Blue Dart, DTDC, India Post, Shiprocket).

## Brand personality & voice

- "Shadowmarket" implies a sleek, edgy/underground marketplace aesthetic.
- No explicit brand voice defined beyond `.bolt/prompt`'s directive for beautiful, non-cookie-cutter designs.

## Visual design & UX direction

- JSX + Tailwind CSS; icons from `lucide-react` only.
- Graceful empty/error states (empty tables, missing DB columns show friendly errors rather than breaking).
- Established UX patterns: multi-step publish wizard; dashboard cards with status banners ("under review", "listings hidden until approved"); verification queue with type badges and external verify links ("Verify on GST Portal ↗", "Track Live ↗"); one-tap copy-AWB buttons; toggles between track types (D2C vs Authorized Store) in forms.
- Track button opens courier tracking page in a new tab.

## Decisions, constraints & rationale

- **Supabase backend** (PostgreSQL); client uses env vars `VITE_SUPABASE_URL` / `VITE_SUPABASE_ANON_KEY` with hardcoded fallbacks; URL must not include `/rest/v1/` suffix. `.env` at project root.
- Tables: `products`, `orders`, `disputes`, `brand_tokens`, `brand_token_settings`, plus `profiles`.
- **Missing DB columns (pending user approval to migrate):** `profiles` needs seller-verification fields (`seller_type`, `store_name`, `gstin`, `brand_website`, `social_handle`, `store_address`, `auth_proof_note`, `verification_status`, `is_verified_brand`); `orders` needs `tracking_url`. Code retries dispatch without `tracking_url` and degrades gracefully until added.
- **Courier tracking validation:** tracking IDs validated per courier; fake IDs (e.g. "1234") rejected at dispatch with clear errors in both UI and logic; tracking URL built per courier.
- **Seller verification (2-track):** D2C/Brand Owner (name, GSTIN, website, social handle) vs Authorized Local Store/Reseller (storefront name, GSTIN, address, authorization letter). Submit → "under review"; listings stay hidden until Superadmin approves via verification queue (Approve/Reject).
- **Store-scoped credits for resellers:** authorized stores record the item's actual brand (e.g., Nike) when publishing, but the 1.25x store credit is issued under the storefront name so boosts apply catalog-wide.
- No extra UI/theme/icon packages (per `.bolt/prompt`).
- Build compiles cleanly; migrations must not be run without explicit user request.
- DB may be empty; data flows in via the app (brand catalog / admin portal).

## Open questions & assumptions

- Brand token system full scope: `brand_tokens` vs `brand_token_settings` distinction still unclear.
- Roles beyond admin/brand/seller/Superadmin assumed; buyer auth model unconfirmed.
- No seed data or in-project migrations — schema assumed managed directly in Supabase; the missing-column migration is the key pending action (user was told to ask "add the seller verification columns").
- Live flows untested in browser: needs a real Delhivery AWB dispatch test and one verification submission once columns exist.
- Responsive breakpoints, palette, typography specifics still to be defined per design requests.