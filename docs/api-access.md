# API Access

Every backend route (excluding framework endpoints like `/docs`, `/openapi.json`, `/redoc`, and the root health check), grouped by module, with its HTTP method and the roles allowed to call it.

Roles referenced: `super_admin`, `admin`, `seller`, `store_manager`, `staff`, `customer`. **Public** means no authentication is required. **Authenticated (any role)** means a valid access token is required but no specific role is checked.

## Address (`/address`)

| Route | Method | Access Roles |
|---|---|---|
| `/address/` | GET | Authenticated (any role) — returns caller's own addresses |
| `/address/` | POST | Authenticated (any role) |
| `/address/{id}` | PUT | Authenticated (any role) — owner only. Saves the edit as a **new** address (new id) and soft-deletes the old one, so past orders keep their original address |
| `/address/{id}` | DELETE | Authenticated (any role) — owner only. Soft delete |

## Admin (`/admin`)

| Route | Method | Access Roles |
|---|---|---|
| `/admin/admin` | POST | super_admin |
| `/admin/admins` | GET | Public *(no auth check present)* |
| `/admin/audit-logs` | GET | admin, super_admin |
| `/admin/region` | POST | super_admin |
| `/admin/region/{region_id}/update-indices` | PUT | super_admin |
| `/admin/regions` | GET | Public *(no auth check present)* |
| `/admin/regions/{admin_id}` | GET | Public *(no auth check present)* |
| `/admin/{region_id}` | PUT | super_admin |

## Agent (`/agent`)

| Route | Method | Access Roles |
|---|---|---|
| `/agent/chat` | POST | Public (optional auth — personalizes response if logged in) |

## Auth (`/auth`)

| Route | Method | Access Roles |
|---|---|---|
| `/auth/customer/profile` | GET | Authenticated (any role) |
| `/auth/customer/verify-otp` | POST | Public |
| `/auth/login` | POST | Public |
| `/auth/logout` | GET | Public |
| `/auth/me/language` | PUT | Authenticated (any role) |
| `/auth/profile` | GET | Authenticated (any role) |
| `/auth/refresh-token` | GET | Public (requires valid refresh token) |
| `/auth/seller/profile` | POST | admin |
| `/auth/send-email` | GET | Public *(no auth check present)* |
| `/auth/send-otp` | POST | Public |
| `/auth/staff/login` | POST | Public (restricted internally to seller/staff accounts) |
| `/auth/staff/pin_verify` | POST | seller, store_manager |
| `/auth/staff/set_pin` | POST | seller, store_manager |
| `/auth/staff/verify` | POST | seller, store_manager |
| `/auth/store-manager/login` | POST | Public (restricted internally to seller/store_manager accounts) |
| `/auth/store-manager/staff` | GET | seller, store_manager |
| `/auth/update` | PUT | Authenticated (any role) — self only |
| `/auth/verify-otp` | POST | Public |
| `/auth/{restaurant_id}/add-staff` | POST | seller, store_manager |
| `/auth/{restaurant_id}/remove-staff` | POST | seller, store_manager |
| `/auth/{restaurant_id}/staff` | GET | seller, store_manager, staff |

## Cart (`/cart`)

| Route | Method | Access Roles |
|---|---|---|
| `/cart/{cart_type}` | GET | Authenticated (any role) |
| `/cart/{cart_type}/add` | PUT | Authenticated (any role) |
| `/cart/{cart_type}/remove` | PUT | Authenticated (any role) |
| `/cart/{cart_type}/update` | PUT | Authenticated (any role) |

## Config (`/config`)

| Route | Method | Access Roles |
|---|---|---|
| `/config` | GET | Public (super_admin gets the full config; everyone else gets a public subset) |
| `/config` | PUT | super_admin |

## Coupons (`/coupons`)

| Route | Method | Access Roles |
|---|---|---|
| `/coupons/available` | POST | Authenticated (any role) — results vary by role |
| `/coupons/buy-gift-card` | POST | Authenticated (any role) |
| `/coupons/create` | POST | super_admin (any coupon), seller (own restaurants only) |
| `/coupons/delete/{coupon_id}` | DELETE | super_admin (any coupon), seller (own coupons only) |
| `/coupons/gift-cards` | GET | Authenticated (any role) |
| `/coupons/nearby-region` | POST | Authenticated (any role) |
| `/coupons/redeem-gift-card` | POST | Authenticated (any role) |
| `/coupons/update/{coupon_id}` | PUT | super_admin (any coupon), seller (own coupons only) |
| `/coupons/wallet` | GET | Authenticated (any role) |

## Embeddings (`/embeddings`)

| Route | Method | Access Roles |
|---|---|---|
| `/embeddings/create` | GET | Public *(no auth check present)* |
| `/embeddings/delete` | GET | Public *(no auth check present — destructive)* |
| `/embeddings/search/menu-items` | GET | Public |
| `/embeddings/search/restaurants` | GET | Public |

## Files (`/files`)

| Route | Method | Access Roles |
|---|---|---|
| `/files/delete/{filename}` | DELETE | Public *(no auth check present)* |
| `/files/upload` | POST | Public *(no auth check present)* |
| `/files/url/{filename}` | GET | Public |

## Food — Menu (`/food/menu`)

| Route | Method | Access Roles |
|---|---|---|
| `/food/menu/global-menu` | GET | seller, store_manager |
| `/food/menu/global-menu-names` | POST | store_manager |
| `/food/menu/global-menu/bulk-add` | POST | seller |
| `/food/menu/global-menu/new-item` | POST | seller |
| `/food/menu/global-menu/{global_menu_id}` | PUT | seller (owner only) |
| `/food/menu/global-menu/{global_menu_id}` | DELETE | seller (owner only) |
| `/food/menu/global-menu/{item_id}` | GET | store_manager |
| `/food/menu/menu/{item_id}` | GET | Public |
| `/food/menu/{item_id}` | PUT | store_manager |
| `/food/menu/{item_id}` | DELETE | store_manager |
| `/food/menu/{restaurant_id}` | POST | Public — customer-facing menu browse |
| `/food/menu/{restaurant_id}/add` | POST | store_manager |

## Food — Menu Categories (`/food/menu_categories`)

| Route | Method | Access Roles |
|---|---|---|
| `/food/menu_categories/` | GET | Public |
| `/food/menu_categories/add` | POST | super_admin |

## Food — Restaurant (`/food`)

| Route | Method | Access Roles |
|---|---|---|
| `/food/restaurant/register` | POST | admin |
| `/food/restaurant/{restaurant_id}` | GET | Public |
| `/food/restaurant/{restaurant_id}` | PUT | seller |
| `/food/restaurant/{restaurant_id}/commission` | PUT | admin |
| `/food/restaurant/{restaurant_id}/toggle-open` | POST | seller, store_manager |
| `/food/restaurants/{role}` | POST | Public for customer view; seller/admin views require the matching role |
| `/food/search/{query}` | POST | Public |
| `/food/seller` | POST | admin |
| `/food/{restaurant_id}/status` | PUT | admin |

## Food — Table Booking (`/food/table-booking`)

| Route | Method | Access Roles |
|---|---|---|
| `/food/table-booking/create` | POST | Authenticated (any role) |
| `/food/table-booking/{order_id}/update-status` | PUT | seller, store_manager, staff, admin |
| `/food/table-booking/{restaurant_id}` | GET | seller, store_manager |

## Global Catalog (`/global-catalog`)

| Route | Method | Access Roles |
|---|---|---|
| `/global-catalog` | POST | super_admin |
| `/global-catalog-names/{type}` | GET | Public |
| `/global-catalog/{item_id}` | PUT | super_admin |
| `/global-catalog/{item_id}` | DELETE | super_admin |
| `/global-catalog/{type}` | GET | Public |

## Orders (`/orders`)

| Route | Method | Access Roles |
|---|---|---|
| `/orders/create` | POST | Authenticated (any role) — customer checkout |
| `/orders/create-payment-order` | POST | Public *(no auth check present — appears to be a test endpoint)* |
| `/orders/customer` | GET | Authenticated (any role) — own orders |
| `/orders/customer/{order_id}` | GET | Authenticated (any role) — own orders |
| `/orders/{order_id}/status` | PUT | seller, store_manager, staff, admin |
| `/orders/restaurant/{restaurant_id}` | GET | Authenticated (any role) *(no restaurant-ownership check present)* |
| `/orders/verify-payment` | POST | Authenticated (any role) |

## Reviews (`/reviews`)

| Route | Method | Access Roles |
|---|---|---|
| `/reviews/create` | POST | Authenticated (any role) — own orders only |
| `/reviews/menu-item/{menu_item_id}` | GET | Public |
| `/reviews/order/{order_id}` | GET | Public |
| `/reviews/restaurant/{restaurant_id}` | GET | Public |

## Search (`/search`)

| Route | Method | Access Roles |
|---|---|---|
| `/search/menu-items` | GET | Public |
| `/search/restaurants` | GET | Public |

## Webhooks (`/webhooks`)

| Route | Method | Access Roles |
|---|---|---|
| `/webhooks/razorpay` | POST | Public — verified via Razorpay HMAC signature instead of a user role |
| `/webhooks/stripe` | POST | Public — verified via Stripe signing secret instead of a user role |
| `/webhooks/paypal` | POST | Public — verified via PayPal's verify-webhook-signature API instead of a user role |

---

## Notes on routes with no authentication

These routes currently have **no `getCurrentUserId` dependency (or an unused one) at all**, meaning anyone can call them without a token. Flagging here for visibility — not all of these are necessarily wrong (search/browse endpoints are meant to be public), but the ones marked *destructive* or *sensitive* below are worth a second look:

- `GET /admin/admins`, `GET /admin/regions`, `GET /admin/regions/{admin_id}` — expose admin/region data with no auth.
- `GET /auth/send-email` — triggers an arbitrary outbound email with no auth.
- `GET /embeddings/create`, `GET /embeddings/delete` — **destructive**: rebuilds/clears the entire vector search index with no auth.
- `POST /files/upload`, `DELETE /files/delete/{filename}` — **destructive**: generates upload URLs / deletes arbitrary files with no auth.
- `POST /orders/create-payment-order` — looks like a leftover test endpoint (hardcoded amount/currency), unauthenticated.
- `GET /orders/restaurant/{restaurant_id}` — any authenticated user (any role) can pull any restaurant's live order queue; no ownership/staff check.
- `GET /reviews/order/{order_id}`, `GET /reviews/menu-item/{menu_item_id}`, `GET /reviews/restaurant/{restaurant_id}` — declare a `getCurrentUserId` dependency but never check its result, so they're effectively public.