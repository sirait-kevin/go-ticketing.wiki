

Reference schema for a multi-organizer occasion ticketing platform that sells tickets to
**offline** occasions (PDF ticket stored in S3/GCS) and **online** occasions (join link, e.g. a
Zoom invitation), records purchase transactions, and requires **no buyer account** —
checkout is fully guest-based.

- **Target:** PostgreSQL 14+ (notes included for 18's native `uuidv7()`)
- **Schema name:** `ticketing`
- **Currency:** IDR only — money is a plain `BIGINT` count of rupiah
- **Conventions:** UUID v7 primary keys, `timestamptz` everywhere

> Every `sql` block below was executed on PostgreSQL 16.13: the DDL creates cleanly in the order
> given, the seed data loads, and each stated invariant was checked by trying to violate it
> (wrong-type detail row, oversell, duplicate webhook, second successful payment, two live PDFs,
> double gate scan). The example queries were run against the seeded data.

---

## Table of contents

1. [Design decisions](#1-design-decisions)
2. [Entity relationship diagram](#2-entity-relationship-diagram)
3. [Conventions](#3-conventions)
4. [Bootstrap: extensions, schema, helpers](#4-bootstrap-extensions-schema-helpers)
5. [Enumerated types](#5-enumerated-types)
6. [Organizers and staff](#6-organizers-and-staff)
7. [Occasions and their offline/online details](#7-occasions-and-their-offlineonline-details)
8. [Ticket types (inventory)](#8-ticket-types-inventory)
9. [Buyers and orders](#9-buyers-and-orders)
10. [Payments](#10-payments)
11. [Issued tickets](#11-issued-tickets)
12. [Ticket PDF storage (S3 / GCS)](#12-ticket-pdf-storage-s3--gcs)
13. [Online access grants](#13-online-access-grants)
14. [Delivery log](#14-delivery-log)
15. [Triggers](#15-triggers)
16. [Helper views](#16-helper-views)
17. [Inventory and concurrency](#17-inventory-and-concurrency)
18. [Guest access without login](#18-guest-access-without-login)
19. [Typical flows and queries](#19-typical-flows-and-queries)
20. [Seed data](#20-seed-data)
21. [Index summary](#21-index-summary)
22. [Deliberate omissions and future work](#22-deliberate-omissions-and-future-work)

---

## 1. Design decisions

| # | Decision | Reasoning |
|---|---|---|
| 1 | **Guest checkout, no buyer accounts** | Buyers are stored in `buyer` keyed by e-mail, created on the fly at checkout. No password, no session. Orders are retrieved later via a hashed, unguessable `access_token` sent by e-mail. |
| 2 | **Class-table inheritance for occasions** | `occasion` holds everything common; `occasion_offline_detail` and `occasion_online_detail` hold the type-specific columns. A composite foreign key on `(occasion_id, occasion_type)` makes it structurally impossible to attach a venue address to an online occasion, or a Zoom link to an offline one. |
| 3 | **PDF metadata lives in one table** | `ticket_asset` is the single table describing the stored file: provider (`s3`/`gcs`), bucket, object key, region, size, checksum. The app builds a pre-signed URL on demand — no public URLs, no duplicated storage columns spread over several tables. |
| 4 | **One order = one occasion** | Cross-occasion carts complicate refunds, tax and PDF batching far more than they help. Buying for two occasions means two orders. |
| 5 | **An occasion may have no organizer** | `occasion.organizer_id` is nullable. `NULL` means the platform runs and sells the occasion on a client's behalf, with nobody on the client side holding an account. Everything downstream — ticket types, orders, tickets, PDFs — works identically. |
| 6 | **Slugs are optional for organizers, mandatory for occasions** | `organizer.slug` is `NULL` for organizers who want no profile page; `occasion.slug` is `NOT NULL` and globally unique, so every occasion has one canonical URL whether or not it has an organizer. |
| 7 | **Money as `BIGINT` rupiah** | `250000` is Rp 250.000. Rupiah has no circulating subunit, so no scaling factor is needed and no decimals exist to lose. `BIGINT` rather than `NUMERIC`/float: exact, fast, and what payment gateways accept. See [§3.1](#31-money). |
| 8 | **Price snapshots on `order_item`** | Ticket type names and prices change. An order must always be able to render exactly what the buyer agreed to pay. |
| 9 | **UUID v7 primary keys** | IDs appear in public URLs (`/order/{id}`), so sequential integers would leak volume and allow enumeration. v7 keeps the time-ordered prefix, so B-tree inserts stay at the right edge of the index — unlike v4. |
| 10 | **Payments are separate from orders** | An order can accumulate several payment attempts (expired virtual account, failed card, successful e-wallet). `payment` is the attempt log; `order.status` is the outcome. |
| 11 | **Webhooks are idempotent by construction** | `payment_webhook_event.external_event_id` is `UNIQUE`. A gateway that re-delivers a callback hits a unique-violation instead of double-issuing tickets. |
| 12 | **Tickets are rows, not PDF files** | One row in `ticket` per admitted person, each with its own `ticket_code`. The PDF is a rendering of the row, regenerable at any time. |

---

## 2. Entity relationship diagram

```mermaid
erDiagram
    ORGANIZER      ||--o{ ORGANIZER_USER : "employs"
    ORGANIZER      |o--o{ OCCASION : "hosts (optional)"

    OCCASION          ||--o| OCCASION_OFFLINE_DETAIL : "if offline"
    OCCASION          ||--o| OCCASION_ONLINE_DETAIL  : "if online"
    OCCASION          ||--o{ TICKET_TYPE : "offers"
    OCCASION          ||--o{ ORDER : "receives"

    BUYER          ||--o{ ORDER : "places (guest)"

    ORDER          ||--|{ ORDER_ITEM : "contains"
    ORDER          ||--o{ PAYMENT : "attempts"
    ORDER          ||--o{ TICKET : "issues"
    ORDER          ||--o{ TICKET_DELIVERY : "sends"

    TICKET_TYPE    ||--o{ ORDER_ITEM : "priced as"
    TICKET_TYPE    ||--o{ TICKET : "admits as"

    ORDER_ITEM     ||--o{ TICKET : "expands into"

    PAYMENT        ||--o{ PAYMENT_WEBHOOK_EVENT : "logs"

    TICKET         ||--o{ TICKET_ASSET : "rendered as PDF"
    TICKET         ||--o| TICKET_ONLINE_ACCESS : "if online"
    TICKET         ||--o{ TICKET_DELIVERY : "delivered by"
```

---

## 3. Conventions

| Aspect | Rule |
|---|---|
| Primary key | `id uuid` defaulting to `ticketing.uuid_generate_v7()` |
| Timestamps | `timestamptz`, always UTC in storage; `created_at`/`updated_at` on every mutable table |
| Local wall time | Occasions additionally store an IANA `timezone` so "19:00 Jakarta" survives DST/venue changes |
| Money | `BIGINT` rupiah, never negative — see §3.1 |
| Currency | IDR only. `currency char(3) DEFAULT 'IDR'` is kept on `occasion`/`orders`/`payment` as a placeholder |
| Booleans | Prefixed `is_` |
| Enums | Native `CREATE TYPE ... AS ENUM` (cheap comparisons; add values with `ALTER TYPE ... ADD VALUE`) |
| Soft delete | Not used. Cancellations are explicit statuses. |
| Naming | Singular table names, snake_case, FKs named `<referenced_table>_id` |
| JSONB | Only for opaque third-party payloads (`raw_payload`) and free-form `metadata` |

### 3.1 Money

Every money column is a `BIGINT` count of **rupiah**. `250000` means Rp 250.000 — there is no
scaling factor, because rupiah has no circulating subunit (sen were withdrawn decades ago and no
Indonesian gateway accepts fractional rupiah). What you store is what you display.

`BIGINT` rather than the alternatives:

- **Not `float8`.** Binary floating point cannot represent decimal fractions exactly, so sums
  drift (10,000 additions of `0.01` gives `100.00000000001425`) and equality lookups fail. Not a
  problem for whole rupiah today, but it becomes one the moment a percentage discount or tax is
  applied.
- **Not `NUMERIC`.** Exact, but slower, larger, and pointless when there are no decimal places to
  hold.

`BIGINT` tops out around 9.2 × 10^18 rupiah, so there is no practical ceiling.

### 3.2 If you add a second currency later

A `currency char(3) NOT NULL DEFAULT 'IDR'` column is kept on `occasion`, `orders` and `payment`.
It does nothing today, and that is deliberate — adding a currency column to a populated money
schema later means backfilling every row and revisiting every query and report, whereas carrying
one unused column costs 4 bytes.

When a second currency does arrive, the work is:

1. Decide the storage unit per currency. Rupiah at face value and USD in whole dollars cannot both
   be right — USD needs cents, which means either scaling all amounts by 100 (and renaming the
   columns back to `*_minor`) or switching to `NUMERIC(14,2)`.
2. Add a `currency` reference table holding each code's exponent, and foreign-key the `currency`
   columns to it.
3. Nothing more — `orders_currency_trg` (§15) already enforces that an order's currency matches
   its occasion's, so that invariant is in place before you need it.

Until then, every amount in this schema is rupiah, full stop.

---

## 4. Bootstrap: extensions, schema, helpers

```sql
CREATE SCHEMA IF NOT EXISTS ticketing;
SET search_path TO ticketing, public;

-- WITH SCHEMA public matters: without it these land in `ticketing` (the search_path above),
-- and every call to digest() then has to be schema-qualified or depend on the caller's path.
CREATE EXTENSION IF NOT EXISTS pgcrypto  WITH SCHEMA public;  -- digest()
CREATE EXTENSION IF NOT EXISTS citext    WITH SCHEMA public;  -- case-insensitive e-mail
CREATE EXTENSION IF NOT EXISTS btree_gist WITH SCHEMA public; -- exclusion constraints (optional, §17)
```

### UUID v7 generator

PostgreSQL **18+** ships `uuidv7()` natively — if you are on 18 or later, drop this function
and use `DEFAULT uuidv7()` in every table below. On 14–17, this portable implementation
overwrites the first 48 bits of a v4 UUID with a Unix-millisecond timestamp and rewrites the
version nibble to `7`:

```sql
CREATE OR REPLACE FUNCTION ticketing.uuid_generate_v7()
RETURNS uuid
LANGUAGE plpgsql
VOLATILE
AS $$
BEGIN
    RETURN encode(
        set_bit(
            set_bit(
                overlay(
                    uuid_send(gen_random_uuid())
                    PLACING substring(
                        int8send(floor(extract(epoch FROM clock_timestamp()) * 1000)::bigint)
                        FROM 3
                    )
                    FROM 1 FOR 6
                ),
                52, 1
            ),
            53, 1
        ),
        'hex'
    )::uuid;
END;
$$;
```

### `updated_at` maintenance

```sql
CREATE OR REPLACE FUNCTION ticketing.set_updated_at()
RETURNS trigger
LANGUAGE plpgsql
AS $$
BEGIN
    NEW.updated_at := now();
    RETURN NEW;
END;
$$;
```

---

## 5. Enumerated types

```sql
CREATE TYPE ticketing.occasion_type AS ENUM ('offline', 'online');

CREATE TYPE ticketing.occasion_status AS ENUM (
    'draft',        -- not visible publicly
    'published',    -- on sale / listed
    'sold_out',     -- listed, no inventory
    'cancelled',    -- called off by the organizer
    'completed'     -- finished
);

CREATE TYPE ticketing.order_status AS ENUM (
    'pending',      -- awaiting payment; holds inventory until expires_at
    'paid',         -- settled, tickets issued
    'failed',       -- payment definitively rejected
    'expired',      -- payment window elapsed, inventory released
    'cancelled',    -- cancelled by buyer or organizer
    'refunded'      -- money returned, tickets voided
);

CREATE TYPE ticketing.payment_status AS ENUM (
    'pending', 'authorized', 'succeeded', 'failed', 'expired', 'cancelled', 'refunded'
);

CREATE TYPE ticketing.payment_method AS ENUM (
    'card', 'bank_transfer', 'virtual_account', 'ewallet',
    'qris', 'paylater', 'retail_outlet', 'free', 'manual'
);

CREATE TYPE ticketing.ticket_status AS ENUM (
    'issued',       -- valid
    'used',         -- admitted / joined
    'void',         -- revoked (refund, fraud, organizer action)
    'expired'       -- occasion passed without use
);

CREATE TYPE ticketing.storage_provider AS ENUM ('s3', 'gcs');

CREATE TYPE ticketing.asset_status AS ENUM ('pending', 'ready', 'failed', 'stale');

CREATE TYPE ticketing.delivery_channel AS ENUM ('email', 'whatsapp', 'sms');

CREATE TYPE ticketing.delivery_status AS ENUM ('queued', 'sent', 'delivered', 'bounced', 'failed');

CREATE TYPE ticketing.organizer_role AS ENUM ('owner', 'admin', 'finance', 'staff');
```

---

## 6. Organizers and staff

Buyers never log in — but the people running occasions do. `organizer` is the tenant boundary for
everyone who has an account. An occasion may also have **no organizer at all** (§7): those are run
by the platform on a client's behalf, and nobody on the client side logs in.

`slug` is nullable, and that is the difference between an organizer who wants a public profile
page on the platform and one who doesn't. Give an organizer a slug and `/o/nusantara-events`
lists their occasions; leave it `NULL` and they simply have no profile page — their occasions are still
reachable at their own URLs. PostgreSQL treats `NULL`s as distinct in a `UNIQUE` index, so any
number of organizers can go without one.

```sql
CREATE TABLE ticketing.organizer (
    id              uuid PRIMARY KEY DEFAULT ticketing.uuid_generate_v7(),
    slug            citext UNIQUE,            -- NULL = no public profile page on the platform
    name            text   NOT NULL,
    legal_name      text,
    contact_email   citext NOT NULL,
    contact_phone   text,
    description     text,
    logo_url        text,
    website_url     text,
    default_currency char(3) NOT NULL DEFAULT 'IDR',
    is_active       boolean NOT NULL DEFAULT true,
    metadata        jsonb  NOT NULL DEFAULT '{}'::jsonb,
    created_at      timestamptz NOT NULL DEFAULT now(),
    updated_at      timestamptz NOT NULL DEFAULT now(),

    -- a NULL slug passes: `NULL ~ '...'` is NULL, and CHECK only rejects on FALSE
    CONSTRAINT organizer_slug_format_chk CHECK (slug ~ '^[a-z0-9][a-z0-9-]{1,62}[a-z0-9]$')
);

CREATE TABLE ticketing.organizer_user (
    id              uuid PRIMARY KEY DEFAULT ticketing.uuid_generate_v7(),
    organizer_id    uuid NOT NULL REFERENCES ticketing.organizer(id) ON DELETE CASCADE,
    email           citext NOT NULL,
    full_name       text   NOT NULL,
    password_hash   text,                     -- NULL when the user signs in via SSO only
    role            ticketing.organizer_role NOT NULL DEFAULT 'staff',
    is_active       boolean NOT NULL DEFAULT true,
    last_login_at   timestamptz,
    created_at      timestamptz NOT NULL DEFAULT now(),
    updated_at      timestamptz NOT NULL DEFAULT now(),

    CONSTRAINT organizer_user_email_uq UNIQUE (organizer_id, email)
);

CREATE INDEX organizer_user_email_idx ON ticketing.organizer_user (email);
```

> **Note** — one `owner` per organizer can be enforced with
> `CREATE UNIQUE INDEX organizer_single_owner_idx ON ticketing.organizer_user (organizer_id) WHERE role = 'owner';`

---

## 7. Occasions and their offline/online details

`occasion` carries the shared fields. The `UNIQUE (id, occasion_type)` constraint looks redundant —
`id` is already the primary key — but it is what lets the two detail tables reference
`(occasion_id, occasion_type)` and pin their own type with a `CHECK`. The result: a row in
`occasion_offline_detail` can only ever point at an occasion whose `occasion_type` is `'offline'`, and
changing an occasion's type after details exist is rejected by the database.

```sql
CREATE TABLE ticketing.occasion (
    id              uuid PRIMARY KEY DEFAULT ticketing.uuid_generate_v7(),
    -- NULL = platform-run: the client wants tickets sold for them and no account of their own
    organizer_id    uuid REFERENCES ticketing.organizer(id) ON DELETE RESTRICT,

    slug            citext NOT NULL,
    title           text   NOT NULL,
    subtitle        text,
    description     text,
    cover_image_url text,

    occasion_type      ticketing.occasion_type   NOT NULL,
    status          ticketing.occasion_status NOT NULL DEFAULT 'draft',

    timezone        text NOT NULL DEFAULT 'Asia/Jakarta',   -- IANA name
    starts_at       timestamptz NOT NULL,
    ends_at         timestamptz NOT NULL,
    sales_start_at  timestamptz NOT NULL,
    sales_end_at    timestamptz NOT NULL,

    currency        char(3) NOT NULL DEFAULT 'IDR',
    capacity        integer,                 -- NULL = limited only by ticket types
    terms           text,
    metadata        jsonb NOT NULL DEFAULT '{}'::jsonb,

    published_at    timestamptz,
    cancelled_at    timestamptz,
    created_at      timestamptz NOT NULL DEFAULT now(),
    updated_at      timestamptz NOT NULL DEFAULT now(),

    -- globally unique, NOT scoped per organizer — see the note below
    CONSTRAINT occasion_slug_uq          UNIQUE (slug),
    CONSTRAINT occasion_type_uq          UNIQUE (id, occasion_type),   -- enables the composite FKs below
    CONSTRAINT occasion_slug_format_chk  CHECK (slug ~ '^[a-z0-9][a-z0-9-]{1,62}[a-z0-9]$'),
    CONSTRAINT occasion_period_chk       CHECK (ends_at > starts_at),
    CONSTRAINT occasion_sales_period_chk CHECK (sales_end_at > sales_start_at),
    CONSTRAINT occasion_capacity_chk     CHECK (capacity IS NULL OR capacity > 0),
    CONSTRAINT occasion_timezone_chk     CHECK (timezone <> '')
);

CREATE INDEX occasion_organizer_idx ON ticketing.occasion (organizer_id, starts_at DESC);
CREATE INDEX occasion_browse_idx    ON ticketing.occasion (status, starts_at)
    WHERE status IN ('published', 'sold_out');
CREATE INDEX occasion_type_idx      ON ticketing.occasion (occasion_type, starts_at);
CREATE INDEX occasion_platform_idx  ON ticketing.occasion (starts_at DESC)
    WHERE organizer_id IS NULL;   -- the platform's own operations queue
```

### 7.0 Why `slug` is globally unique, not scoped per organizer

The original `UNIQUE (organizer_id, slug)` was correct only while every occasion had an organizer.
It silently stops working once `organizer_id` can be `NULL`, because **PostgreSQL treats `NULL`s
as distinct in a unique index** — two platform-run occasions could both take the slug
`jazz-night-2026` and no constraint would object, leaving `/e/jazz-night-2026` ambiguous.

`UNIQUE (slug)` is the fix, and it is the right shape anyway: with organizer-less occasions, the
organizer's slug cannot be part of every occasion URL, so occasion URLs stand alone:

```
/e/jakarta-jazz-night-2026        every occasion, organizer or not
/o/nusantara-events               only organizers who have a slug
```

The cost is that two different organizers cannot both use `year-end-party` — the second one gets
`year-end-party-2` from your slug generator. In exchange, every occasion has one canonical URL that
does not change if an occasion is later reassigned to an organizer.

`occasion_slug_format_chk` was missing before this revision; `organizer.slug` had a format check and
`occasion.slug` did not, so `'Jakarta Jazz!!'` would have been accepted.

### 7.1 Offline occasions — venue

```sql
CREATE TABLE ticketing.occasion_offline_detail (
    occasion_id        uuid PRIMARY KEY REFERENCES ticketing.occasion(id) ON DELETE CASCADE,
    occasion_type      ticketing.occasion_type NOT NULL DEFAULT 'offline',

    venue_name      text NOT NULL,
    address_line1   text NOT NULL,
    address_line2   text,
    city            text NOT NULL,
    province        text,
    postal_code     text,
    country_code    char(2) NOT NULL DEFAULT 'ID',
    latitude        numeric(9,6),
    longitude       numeric(9,6),
    google_maps_url text,

    doors_open_at   timestamptz,
    entry_notes     text,          -- "bring ID", parking, dress code
    is_wheelchair_accessible boolean NOT NULL DEFAULT false,

    created_at      timestamptz NOT NULL DEFAULT now(),
    updated_at      timestamptz NOT NULL DEFAULT now(),

    CONSTRAINT occasion_offline_type_chk CHECK (occasion_type = 'offline'),
    CONSTRAINT occasion_offline_type_fk
        FOREIGN KEY (occasion_id, occasion_type)
        REFERENCES ticketing.occasion (id, occasion_type) ON DELETE CASCADE,
    CONSTRAINT occasion_offline_country_chk CHECK (country_code ~ '^[A-Z]{2}$'),
    CONSTRAINT occasion_offline_lat_chk CHECK (latitude  IS NULL OR latitude  BETWEEN -90 AND 90),
    CONSTRAINT occasion_offline_lng_chk CHECK (longitude IS NULL OR longitude BETWEEN -180 AND 180)
);
```

### 7.2 Online occasions — join link

```sql
CREATE TABLE ticketing.occasion_online_detail (
    occasion_id            uuid PRIMARY KEY REFERENCES ticketing.occasion(id) ON DELETE CASCADE,
    occasion_type          ticketing.occasion_type NOT NULL DEFAULT 'online',

    platform            text NOT NULL,        -- 'zoom', 'google_meet', 'teams', 'youtube_live', 'custom'
    join_url            text NOT NULL,        -- the Zoom invitation link
    meeting_id          text,
    passcode            text,                 -- store encrypted at rest; see note below
    dial_in_info        text,
    host_url            text,                 -- organizer-only start link — never exposed to buyers
    recording_url       text,

    access_opens_at     timestamptz,          -- link becomes visible to attendees
    access_closes_at    timestamptz,
    is_link_per_attendee boolean NOT NULL DEFAULT false,  -- true => see ticket_online_access (§13)
    instructions        text,

    created_at          timestamptz NOT NULL DEFAULT now(),
    updated_at          timestamptz NOT NULL DEFAULT now(),

    CONSTRAINT occasion_online_type_chk CHECK (occasion_type = 'online'),
    CONSTRAINT occasion_online_type_fk
        FOREIGN KEY (occasion_id, occasion_type)
        REFERENCES ticketing.occasion (id, occasion_type) ON DELETE CASCADE,
    CONSTRAINT occasion_online_url_chk    CHECK (join_url ~* '^https?://'),
    CONSTRAINT occasion_online_window_chk CHECK (
        access_opens_at IS NULL OR access_closes_at IS NULL OR access_closes_at > access_opens_at
    )
);
```

> **Security** — `passcode` and `host_url` are secrets. Encrypt them in the application layer
> (or with `pgcrypto`'s `pgp_sym_encrypt`) and never include them in any query that feeds a
> public endpoint. The `host_url` in particular lets its holder start the meeting as host.

---

## 8. Ticket types (inventory)

A ticket type is a sellable bucket: *Early Bird*, *Regular*, *VIP*, *Free RSVP*. General
admission — inventory is a counter, not a seat map.

`quantity_sold` counts tickets held by `pending` orders **and** tickets already paid for; the
`CHECK` at the bottom is the real oversell guard, and it is enforced by PostgreSQL rather than
by application code.

```sql
CREATE TABLE ticketing.ticket_type (
    id              uuid PRIMARY KEY DEFAULT ticketing.uuid_generate_v7(),
    occasion_id        uuid NOT NULL REFERENCES ticketing.occasion(id) ON DELETE CASCADE,

    name            text NOT NULL,
    description     text,
    price     bigint NOT NULL,          -- 0 = free ticket
    quantity_total  integer NOT NULL,
    quantity_sold   integer NOT NULL DEFAULT 0,

    min_per_order   integer NOT NULL DEFAULT 1,
    max_per_order   integer NOT NULL DEFAULT 10,

    sales_start_at  timestamptz,              -- NULL => inherit the occasion window
    sales_end_at    timestamptz,

    is_active       boolean NOT NULL DEFAULT true,
    is_hidden       boolean NOT NULL DEFAULT false,  -- reachable only by direct link
    sort_order      integer NOT NULL DEFAULT 0,
    metadata        jsonb NOT NULL DEFAULT '{}'::jsonb,

    created_at      timestamptz NOT NULL DEFAULT now(),
    updated_at      timestamptz NOT NULL DEFAULT now(),

    CONSTRAINT ticket_type_name_uq     UNIQUE (occasion_id, name),
    CONSTRAINT ticket_type_price_chk   CHECK (price >= 0),
    CONSTRAINT ticket_type_qty_chk     CHECK (quantity_total > 0),
    CONSTRAINT ticket_type_sold_chk    CHECK (quantity_sold >= 0),
    CONSTRAINT ticket_type_oversell_chk CHECK (quantity_sold <= quantity_total),
    CONSTRAINT ticket_type_per_order_chk CHECK (min_per_order >= 1 AND max_per_order >= min_per_order),
    CONSTRAINT ticket_type_window_chk  CHECK (
        sales_start_at IS NULL OR sales_end_at IS NULL OR sales_end_at > sales_start_at
    )
);

CREATE INDEX ticket_type_occasion_idx ON ticketing.ticket_type (occasion_id, sort_order)
    WHERE is_active;
```

---

## 9. Buyers and orders

### 9.1 Buyer (no account, no password)

A `buyer` row is an *identity by e-mail*, upserted at checkout. It exists so a returning guest's
orders can be listed from one e-mail address — not to authenticate anyone. There is deliberately
no `password_hash` here.

```sql
CREATE TABLE ticketing.buyer (
    id              uuid PRIMARY KEY DEFAULT ticketing.uuid_generate_v7(),
    email           citext NOT NULL UNIQUE,
    full_name       text NOT NULL,
    phone           text,
    marketing_opt_in boolean NOT NULL DEFAULT false,
    first_seen_at   timestamptz NOT NULL DEFAULT now(),
    last_seen_at    timestamptz NOT NULL DEFAULT now(),
    created_at      timestamptz NOT NULL DEFAULT now(),
    updated_at      timestamptz NOT NULL DEFAULT now(),

    CONSTRAINT buyer_email_chk CHECK (email ~ '^[^@[:space:]]+@[^@[:space:]]+\.[^@[:space:]]+$')
);
```

### 9.2 Order

```sql
CREATE TABLE ticketing.orders (
    id                  uuid PRIMARY KEY DEFAULT ticketing.uuid_generate_v7(),
    order_number        text NOT NULL UNIQUE,      -- human readable, e.g. 'INV-20260825-0007'
    occasion_id            uuid NOT NULL REFERENCES ticketing.occasion(id) ON DELETE RESTRICT,
    buyer_id            uuid NOT NULL REFERENCES ticketing.buyer(id) ON DELETE RESTRICT,

    status              ticketing.order_status NOT NULL DEFAULT 'pending',

    -- contact snapshot: the buyer row may be edited later, the invoice must not change
    buyer_name          text   NOT NULL,
    buyer_email         citext NOT NULL,
    buyer_phone         text,

    currency            char(3) NOT NULL DEFAULT 'IDR',
    subtotal      bigint NOT NULL DEFAULT 0,
    discount      bigint NOT NULL DEFAULT 0,
    service_fee   bigint NOT NULL DEFAULT 0,
    tax           bigint NOT NULL DEFAULT 0,
    total         bigint GENERATED ALWAYS AS
        (subtotal - discount + service_fee + tax) STORED,

    -- guest retrieval: store only the hash of the token that goes in the e-mail link
    access_token_hash   bytea NOT NULL UNIQUE,

    expires_at          timestamptz,               -- pending orders release inventory after this
    paid_at             timestamptz,
    cancelled_at        timestamptz,
    refunded_at         timestamptz,

    client_ip           inet,
    user_agent          text,
    locale              text NOT NULL DEFAULT 'id-ID',
    notes               text,
    metadata            jsonb NOT NULL DEFAULT '{}'::jsonb,

    created_at          timestamptz NOT NULL DEFAULT now(),
    updated_at          timestamptz NOT NULL DEFAULT now(),

    CONSTRAINT orders_amounts_chk   CHECK (
        subtotal >= 0 AND discount >= 0
        AND service_fee >= 0 AND tax >= 0
        AND discount <= subtotal
    ),
    -- paid_at is set the moment money settles and is never cleared afterwards,
    -- so a refunded order keeps it. Statuses that never saw money must not have it.
    CONSTRAINT orders_paid_at_chk   CHECK (
        (status IN ('paid', 'refunded') AND paid_at IS NOT NULL)
        OR (status IN ('pending', 'failed', 'expired', 'cancelled') AND paid_at IS NULL)
    ),
    CONSTRAINT orders_refunded_chk  CHECK ((status = 'refunded') = (refunded_at IS NOT NULL)),
    CONSTRAINT orders_pending_expiry_chk CHECK (status <> 'pending' OR expires_at IS NOT NULL)
);

CREATE INDEX orders_occasion_idx       ON ticketing.orders (occasion_id, created_at DESC);
CREATE INDEX orders_buyer_idx       ON ticketing.orders (buyer_id, created_at DESC);
CREATE INDEX orders_email_idx       ON ticketing.orders (buyer_email, created_at DESC);
CREATE INDEX orders_status_idx      ON ticketing.orders (status, created_at DESC);
CREATE INDEX orders_expiry_idx      ON ticketing.orders (expires_at)
    WHERE status = 'pending';
```

> The table is named `orders` because `order` is a reserved word in SQL. Everything else in this
> schema is singular.

### 9.3 Order items

```sql
CREATE TABLE ticketing.order_item (
    id                  uuid PRIMARY KEY DEFAULT ticketing.uuid_generate_v7(),
    order_id            uuid NOT NULL REFERENCES ticketing.orders(id) ON DELETE CASCADE,
    ticket_type_id      uuid NOT NULL REFERENCES ticketing.ticket_type(id) ON DELETE RESTRICT,

    -- snapshot: prices and names change, the order must not
    ticket_type_name    text   NOT NULL,
    unit_price    bigint NOT NULL,
    quantity            integer NOT NULL,
    subtotal      bigint GENERATED ALWAYS AS (unit_price * quantity) STORED,

    created_at          timestamptz NOT NULL DEFAULT now(),

    CONSTRAINT order_item_uq         UNIQUE (order_id, ticket_type_id),
    CONSTRAINT order_item_qty_chk    CHECK (quantity > 0),
    CONSTRAINT order_item_price_chk  CHECK (unit_price >= 0)
);

CREATE INDEX order_item_order_idx ON ticketing.order_item (order_id);
CREATE INDEX order_item_type_idx  ON ticketing.order_item (ticket_type_id);
```

---

## 10. Payments

One order, many attempts. `payment` is the gateway-facing record; `payment_webhook_event` is the
raw callback log that makes re-delivery harmless.

```sql
CREATE TABLE ticketing.payment (
    id                    uuid PRIMARY KEY DEFAULT ticketing.uuid_generate_v7(),
    order_id              uuid NOT NULL REFERENCES ticketing.orders(id) ON DELETE RESTRICT,

    provider              text NOT NULL,          -- 'midtrans', 'xendit', 'stripe', 'manual'
    provider_payment_id   text,                   -- gateway transaction id
    provider_reference    text,                   -- VA number, QR string, checkout URL id
    method                ticketing.payment_method NOT NULL,
    status                ticketing.payment_status NOT NULL DEFAULT 'pending',

    amount          bigint NOT NULL,
    currency              char(3) NOT NULL DEFAULT 'IDR',
    fee             bigint NOT NULL DEFAULT 0,   -- gateway fee, for reconciliation
    net             bigint GENERATED ALWAYS AS (amount - fee) STORED,

    checkout_url          text,
    expires_at            timestamptz,
    authorized_at         timestamptz,
    paid_at               timestamptz,
    failed_at             timestamptz,
    failure_code          text,
    failure_message       text,

    raw_payload           jsonb NOT NULL DEFAULT '{}'::jsonb,
    created_at            timestamptz NOT NULL DEFAULT now(),
    updated_at            timestamptz NOT NULL DEFAULT now(),

    CONSTRAINT payment_provider_uq   UNIQUE (provider, provider_payment_id),
    CONSTRAINT payment_amount_chk    CHECK (amount >= 0 AND fee >= 0),
    CONSTRAINT payment_paid_at_chk   CHECK ((status IN ('succeeded', 'refunded')) = (paid_at IS NOT NULL))
);

CREATE INDEX payment_order_idx  ON ticketing.payment (order_id, created_at DESC);
CREATE INDEX payment_status_idx ON ticketing.payment (status, created_at DESC);

-- At most one successful payment per order.
CREATE UNIQUE INDEX payment_one_success_per_order_idx
    ON ticketing.payment (order_id)
    WHERE status = 'succeeded';

CREATE TABLE ticketing.payment_webhook_event (
    id                  uuid PRIMARY KEY DEFAULT ticketing.uuid_generate_v7(),
    payment_id          uuid REFERENCES ticketing.payment(id) ON DELETE SET NULL,
    provider            text NOT NULL,
    external_event_id   text NOT NULL,     -- gateway's own event id
    event_name          text NOT NULL,     -- 'payment.succeeded', 'invoice.expired', ...
    signature_valid     boolean NOT NULL DEFAULT false,
    payload             jsonb NOT NULL,
    processed_at        timestamptz,
    processing_error    text,
    received_at         timestamptz NOT NULL DEFAULT now(),

    CONSTRAINT payment_webhook_uq UNIQUE (provider, external_event_id)
);

CREATE INDEX payment_webhook_unprocessed_idx
    ON ticketing.payment_webhook_event (received_at)
    WHERE processed_at IS NULL;
```

**Idempotency in practice:** insert the webhook row *first*. If the `UNIQUE` violation fires, the
callback is a duplicate — return `200 OK` and stop. Only a successful insert proceeds to flip the
order to `paid` and issue tickets, all in the same transaction.

---

## 11. Issued tickets

One row per admitted person, created when the order becomes `paid`. `ticket_code` is what the QR
encodes for an offline gate; for online occasions it identifies the attendee's access grant.

```sql
CREATE TABLE ticketing.ticket (
    id                  uuid PRIMARY KEY DEFAULT ticketing.uuid_generate_v7(),
    order_id            uuid NOT NULL REFERENCES ticketing.orders(id) ON DELETE RESTRICT,
    order_item_id       uuid NOT NULL REFERENCES ticketing.order_item(id) ON DELETE RESTRICT,
    occasion_id            uuid NOT NULL REFERENCES ticketing.occasion(id) ON DELETE RESTRICT,
    ticket_type_id      uuid NOT NULL REFERENCES ticketing.ticket_type(id) ON DELETE RESTRICT,

    ticket_code         text NOT NULL UNIQUE,     -- printed + QR payload, e.g. 'TKT-7F3K-92QA-XM4D'
    serial_no           integer NOT NULL,         -- 1..n within the order, for "Ticket 2 of 4"

    attendee_name       text NOT NULL,            -- defaults to the buyer's name
    attendee_email      citext,
    attendee_phone      text,

    status              ticketing.ticket_status NOT NULL DEFAULT 'issued',
    issued_at           timestamptz NOT NULL DEFAULT now(),
    used_at             timestamptz,              -- scanned at the gate / joined online
    used_by             uuid REFERENCES ticketing.organizer_user(id) ON DELETE SET NULL,
    void_reason         text,
    voided_at           timestamptz,

    metadata            jsonb NOT NULL DEFAULT '{}'::jsonb,
    created_at          timestamptz NOT NULL DEFAULT now(),
    updated_at          timestamptz NOT NULL DEFAULT now(),

    CONSTRAINT ticket_serial_uq   UNIQUE (order_id, serial_no),
    CONSTRAINT ticket_code_chk    CHECK (char_length(ticket_code) BETWEEN 8 AND 64),
    -- one-directional: a ticket voided *after* check-in keeps its used_at
    CONSTRAINT ticket_used_chk    CHECK (status <> 'used' OR used_at IS NOT NULL),
    CONSTRAINT ticket_void_chk    CHECK ((status = 'void') = (voided_at IS NOT NULL))
);

CREATE INDEX ticket_occasion_idx  ON ticketing.ticket (occasion_id, status);
CREATE INDEX ticket_order_idx  ON ticketing.ticket (order_id, serial_no);
CREATE INDEX ticket_type_ix    ON ticketing.ticket (ticket_type_id);
CREATE INDEX ticket_attendee_idx ON ticketing.ticket (attendee_email)
    WHERE attendee_email IS NOT NULL;
```

The single-`UNIQUE` `ticket_code` plus the `used_at` check is what makes gate scanning safe: an
`UPDATE ... WHERE ticket_code = $1 AND status = 'issued'` that reports `0 rows` means the ticket
was already used, and no second admission happens.

---

## 12. Ticket PDF storage (S3 / GCS)

Everything about the stored file lives here and nowhere else. The application never stores a
public URL — it holds the coordinates (`provider` + `bucket` + `object_key` + `region`) and mints
a short-lived pre-signed URL when someone actually asks for the file.

Multiple rows per ticket are allowed so a regenerated PDF (name corrected, venue moved) keeps its
history; exactly one row per ticket may be `is_current`.

```sql
CREATE TABLE ticketing.ticket_asset (
    id                  uuid PRIMARY KEY DEFAULT ticketing.uuid_generate_v7(),
    ticket_id           uuid NOT NULL REFERENCES ticketing.ticket(id) ON DELETE CASCADE,

    provider            ticketing.storage_provider NOT NULL,   -- 's3' | 'gcs'
    bucket              text NOT NULL,
    object_key          text NOT NULL,       -- 'tickets/2026/08/<occasion_id>/<ticket_id>.pdf'
    region              text,                -- 'ap-southeast-3'; NULL for GCS multi-region
    storage_class       text,                -- 'STANDARD', 'NEARLINE', ...
    generation          text,                -- GCS object generation / S3 versionId

    content_type        text NOT NULL DEFAULT 'application/pdf',
    size_bytes          bigint,
    checksum_sha256     bytea,               -- integrity + dedupe
    page_count          integer,

    status              ticketing.asset_status NOT NULL DEFAULT 'pending',
    is_current          boolean NOT NULL DEFAULT true,
    version             integer NOT NULL DEFAULT 1,

    generated_at        timestamptz,
    last_downloaded_at  timestamptz,
    download_count      integer NOT NULL DEFAULT 0,
    generation_error    text,

    created_at          timestamptz NOT NULL DEFAULT now(),
    updated_at          timestamptz NOT NULL DEFAULT now(),

    CONSTRAINT ticket_asset_object_uq UNIQUE (provider, bucket, object_key),
    CONSTRAINT ticket_asset_size_chk  CHECK (size_bytes IS NULL OR size_bytes > 0),
    CONSTRAINT ticket_asset_ver_chk   CHECK (version >= 1),
    CONSTRAINT ticket_asset_key_chk   CHECK (object_key <> '' AND object_key NOT LIKE '/%'),
    CONSTRAINT ticket_asset_ready_chk CHECK (status <> 'ready' OR generated_at IS NOT NULL)
);

-- exactly one live PDF per ticket
CREATE UNIQUE INDEX ticket_asset_current_uq
    ON ticketing.ticket_asset (ticket_id)
    WHERE is_current;

CREATE INDEX ticket_asset_pending_idx
    ON ticketing.ticket_asset (created_at)
    WHERE status IN ('pending', 'failed');
```

**Building the URL** (application side, never stored):

| Provider | Signed URL |
|---|---|
| `s3` | `s3.<region>.amazonaws.com/<bucket>/<object_key>` + SigV4 query, TTL ≈ 15 min |
| `gcs` | `storage.googleapis.com/<bucket>/<object_key>` + V4 signature, TTL ≈ 15 min |

---

## 13. Online access grants

For most online occasions the single `occasion_online_detail.join_url` is enough — every attendee gets
the same Zoom link. When `is_link_per_attendee` is true (Zoom registration, per-seat licences,
paid webinars that must not be shared), each ticket gets its own row here.

```sql
CREATE TABLE ticketing.ticket_online_access (
    ticket_id           uuid PRIMARY KEY REFERENCES ticketing.ticket(id) ON DELETE CASCADE,

    join_url            text NOT NULL,       -- unique per-attendee registrant link
    access_code         text,
    external_registrant_id text,             -- Zoom registrant_id, Meet participant id, ...

    valid_from          timestamptz,
    valid_until         timestamptz,
    first_joined_at     timestamptz,
    last_joined_at      timestamptz,
    join_count          integer NOT NULL DEFAULT 0,
    max_concurrent_devices integer NOT NULL DEFAULT 1,

    created_at          timestamptz NOT NULL DEFAULT now(),
    updated_at          timestamptz NOT NULL DEFAULT now(),

    CONSTRAINT ticket_online_url_chk   CHECK (join_url ~* '^https?://'),
    CONSTRAINT ticket_online_valid_chk CHECK (
        valid_from IS NULL OR valid_until IS NULL OR valid_until > valid_from
    ),
    CONSTRAINT ticket_online_join_chk  CHECK (join_count >= 0)
);

CREATE UNIQUE INDEX ticket_online_registrant_uq
    ON ticketing.ticket_online_access (external_registrant_id)
    WHERE external_registrant_id IS NOT NULL;
```

---

## 14. Delivery log

Because there is no login, e-mail *is* the delivery channel. This table answers the support
question "did the ticket actually reach them?".

```sql
CREATE TABLE ticketing.ticket_delivery (
    id                  uuid PRIMARY KEY DEFAULT ticketing.uuid_generate_v7(),
    order_id            uuid NOT NULL REFERENCES ticketing.orders(id) ON DELETE CASCADE,
    ticket_id           uuid REFERENCES ticketing.ticket(id) ON DELETE CASCADE,  -- NULL = whole order

    channel             ticketing.delivery_channel NOT NULL DEFAULT 'email',
    recipient           text NOT NULL,
    subject             text,
    status              ticketing.delivery_status NOT NULL DEFAULT 'queued',
    provider            text,                -- 'ses', 'sendgrid', 'mailgun'
    provider_message_id text,
    attempt_count       integer NOT NULL DEFAULT 0,
    sent_at             timestamptz,
    delivered_at        timestamptz,
    error_message       text,
    created_at          timestamptz NOT NULL DEFAULT now(),
    updated_at          timestamptz NOT NULL DEFAULT now(),

    CONSTRAINT ticket_delivery_attempt_chk CHECK (attempt_count >= 0)
);

CREATE INDEX ticket_delivery_order_idx  ON ticketing.ticket_delivery (order_id, created_at DESC);
CREATE INDEX ticket_delivery_retry_idx  ON ticketing.ticket_delivery (created_at)
    WHERE status IN ('queued', 'failed');
```

---

## 15. Triggers

```sql
DO $$
DECLARE
    t text;
BEGIN
    FOREACH t IN ARRAY ARRAY[
        'organizer', 'organizer_user', 'occasion', 'occasion_offline_detail', 'occasion_online_detail',
        'ticket_type', 'buyer', 'orders', 'payment', 'ticket', 'ticket_asset',
        'ticket_online_access', 'ticket_delivery'
    ]
    LOOP
        EXECUTE format(
            'CREATE TRIGGER %I_set_updated_at
             BEFORE UPDATE ON ticketing.%I
             FOR EACH ROW EXECUTE FUNCTION ticketing.set_updated_at()',
            t, t
        );
    END LOOP;
END;
$$;
```

### Guard: an occasion must have the detail row its type demands

The composite FK stops the *wrong* detail row. This deferred constraint trigger stops a
**missing** one at publish time.

```sql
CREATE OR REPLACE FUNCTION ticketing.assert_occasion_detail_present()
RETURNS trigger
LANGUAGE plpgsql
AS $$
BEGIN
    IF NEW.status = 'draft' THEN
        RETURN NEW;
    END IF;

    IF NEW.occasion_type = 'offline'
       AND NOT EXISTS (SELECT 1 FROM ticketing.occasion_offline_detail d WHERE d.occasion_id = NEW.id) THEN
        RAISE EXCEPTION 'occasion % is offline and must have a venue before leaving draft', NEW.id
            USING ERRCODE = 'check_violation';
    END IF;

    IF NEW.occasion_type = 'online'
       AND NOT EXISTS (SELECT 1 FROM ticketing.occasion_online_detail d WHERE d.occasion_id = NEW.id) THEN
        RAISE EXCEPTION 'occasion % is online and must have a join link before leaving draft', NEW.id
            USING ERRCODE = 'check_violation';
    END IF;

    RETURN NEW;
END;
$$;

CREATE CONSTRAINT TRIGGER occasion_detail_present_trg
    AFTER INSERT OR UPDATE OF status, occasion_type ON ticketing.occasion
    DEFERRABLE INITIALLY DEFERRED
    FOR EACH ROW EXECUTE FUNCTION ticketing.assert_occasion_detail_present();
```

Deferred means the check runs at `COMMIT`, so a single transaction can insert the occasion and its
detail row in either order.

### Guard: an order's currency must match its occasion

```sql
CREATE OR REPLACE FUNCTION ticketing.assert_order_currency()
RETURNS trigger
LANGUAGE plpgsql
AS $$
DECLARE
    occasion_currency char(3);
BEGIN
    SELECT e.currency INTO occasion_currency
    FROM ticketing.occasion e WHERE e.id = NEW.occasion_id;

    IF occasion_currency IS DISTINCT FROM NEW.currency THEN
        RAISE EXCEPTION 'order currency % does not match occasion currency %',
            NEW.currency, occasion_currency
            USING ERRCODE = 'check_violation';
    END IF;

    RETURN NEW;
END;
$$;

CREATE TRIGGER orders_currency_trg
    BEFORE INSERT OR UPDATE OF currency, occasion_id ON ticketing.orders
    FOR EACH ROW EXECUTE FUNCTION ticketing.assert_order_currency();
```

---

## 16. Helper views

```sql
-- Live availability per ticket type
CREATE OR REPLACE VIEW ticketing.v_ticket_type_availability AS
SELECT
    tt.id                                   AS ticket_type_id,
    tt.occasion_id,
    tt.name,
    tt.price,
    e.currency,
    tt.quantity_total,
    tt.quantity_sold,
    tt.quantity_total - tt.quantity_sold    AS quantity_available,
    (tt.is_active
     AND tt.quantity_sold < tt.quantity_total
     AND now() >= COALESCE(tt.sales_start_at, e.sales_start_at)
     AND now() <  COALESCE(tt.sales_end_at,   e.sales_end_at)
     AND e.status = 'published')            AS is_on_sale
FROM ticketing.ticket_type tt
JOIN ticketing.occasion e ON e.id = tt.occasion_id;

-- One row per occasion with revenue and attendance.
-- The two aggregates are computed in separate LATERAL subqueries on purpose: joining
-- orders and tickets in one query multiplies each order's total by its ticket count.
CREATE OR REPLACE VIEW ticketing.v_occasion_sales_summary AS
SELECT
    e.id AS occasion_id,
    e.organizer_id,
    e.title,
    e.occasion_type,
    e.status,
    e.starts_at,
    e.currency,
    o.paid_orders,
    o.gross_revenue,
    t.valid_tickets,
    t.checked_in
FROM ticketing.occasion e
LEFT JOIN LATERAL (
    SELECT count(*)                                AS paid_orders,
           COALESCE(sum(o.total), 0)::bigint       AS gross_revenue
    FROM ticketing.orders o
    WHERE o.occasion_id = e.id AND o.status = 'paid'
) o ON true
LEFT JOIN LATERAL (
    SELECT count(*) FILTER (WHERE t.status IN ('issued', 'used')) AS valid_tickets,
           count(*) FILTER (WHERE t.status = 'used')              AS checked_in
    FROM ticketing.ticket t
    WHERE t.occasion_id = e.id
) t ON true;

-- Everything needed to render one ticket, offline or online
CREATE OR REPLACE VIEW ticketing.v_ticket_full AS
SELECT
    t.id AS ticket_id,
    t.ticket_code,
    t.status AS ticket_status,
    t.attendee_name,
    e.id AS occasion_id,
    e.title AS occasion_title,
    e.occasion_type,
    e.starts_at,
    e.timezone,
    tt.name AS ticket_type_name,
    o.order_number,
    o.buyer_email,
    -- offline
    od.venue_name,
    od.address_line1,
    od.city,
    -- online: per-attendee link wins, otherwise the shared occasion link
    COALESCE(toa.join_url, ond.join_url) AS join_url,
    COALESCE(toa.access_code, ond.passcode) AS access_code,
    -- pdf
    ta.provider AS asset_provider,
    ta.bucket   AS asset_bucket,
    ta.object_key AS asset_object_key,
    ta.status   AS asset_status
FROM ticketing.ticket t
JOIN ticketing.occasion e            ON e.id = t.occasion_id
JOIN ticketing.ticket_type tt     ON tt.id = t.ticket_type_id
JOIN ticketing.orders o           ON o.id = t.order_id
LEFT JOIN ticketing.occasion_offline_detail od ON od.occasion_id = e.id
LEFT JOIN ticketing.occasion_online_detail ond ON ond.occasion_id = e.id
LEFT JOIN ticketing.ticket_online_access toa ON toa.ticket_id = t.id
LEFT JOIN ticketing.ticket_asset ta ON ta.ticket_id = t.id AND ta.is_current;
```

---

## 17. Inventory and concurrency

General admission means inventory is a counter, and the only real question is what happens when
two buyers race for the last seat.

**Reserve on order creation, inside one transaction:**

```sql
BEGIN;

-- 1. Lock the ticket type row. Concurrent buyers queue here, they do not oversell.
SELECT quantity_total, quantity_sold, price
FROM ticketing.ticket_type
WHERE id = $1 AND is_active
FOR UPDATE;

-- 2. Claim the inventory. The CHECK constraint rejects the overselling transaction.
UPDATE ticketing.ticket_type
SET quantity_sold = quantity_sold + $2
WHERE id = $1;

-- 3. Create the order, held for 15 minutes.
INSERT INTO ticketing.orders (
    order_number, occasion_id, buyer_id, buyer_name, buyer_email,
    currency, subtotal, access_token_hash, expires_at
) VALUES (
    $3, $4, $5, $6, $7, $8, $9, digest($10, 'sha256'), now() + interval '15 minutes'
);

COMMIT;
```

Order the `SELECT ... FOR UPDATE` calls **by `ticket_type_id`** when an order touches several
ticket types — consistent lock ordering is what prevents deadlocks between two buyers picking the
same two types in opposite order.

**Release expired holds** (run every minute from a scheduler, or `pg_cron`):

```sql
WITH expired AS (
    UPDATE ticketing.orders
    SET status = 'expired', updated_at = now()
    WHERE status = 'pending' AND expires_at < now()
    RETURNING id
)
UPDATE ticketing.ticket_type tt
SET quantity_sold = tt.quantity_sold - agg.qty
FROM (
    SELECT oi.ticket_type_id, sum(oi.quantity) AS qty
    FROM ticketing.order_item oi
    JOIN expired x ON x.id = oi.order_id
    GROUP BY oi.ticket_type_id
) agg
WHERE tt.id = agg.ticket_type_id;
```

**Why not compute `quantity_sold` from `order_item`?** An aggregate over items would be correct
but would need a scan and a serializable isolation level on every add-to-cart. The counter plus
`CHECK (quantity_sold <= quantity_total)` gives the same guarantee at O(1). Reconcile it nightly:

```sql
SELECT tt.id, tt.quantity_sold, COALESCE(sum(oi.quantity), 0) AS actual
FROM ticketing.ticket_type tt
LEFT JOIN ticketing.order_item oi ON oi.ticket_type_id = tt.id
LEFT JOIN ticketing.orders o ON o.id = oi.order_id AND o.status IN ('pending', 'paid')
GROUP BY tt.id
HAVING tt.quantity_sold <> COALESCE(sum(oi.quantity) FILTER (WHERE o.id IS NOT NULL), 0);
```

---

## 18. Guest access without login

| Concern | Mechanism |
|---|---|
| Buyer returns to an order | E-mail contains `/orders/{order_id}?t={raw_token}`. The server hashes `t` and matches `orders.access_token_hash`. |
| Token storage | Only `digest(token,'sha256')` is stored — a database leak does not hand out order access. |
| Token strength | Generate ≥ 32 random bytes in the application (`gen_random_bytes(32)` if you generate in SQL). |
| Ticket downloads | The order page mints a 15-minute pre-signed S3/GCS URL from `ticket_asset`. Files are never public. |
| Lost e-mail | "Resend my tickets" takes an e-mail address, and always answers *"if that address has orders we've sent them"* — it never confirms whether the address exists. |
| Abuse | Rate-limit resend by `buyer_email` and `client_ip`; both are on the order row. |
| Retention | Orders keep personal data. Add a scheduled job to null out `buyer_phone` / `client_ip` on orders older than your retention window. |

```sql
-- Look up an order from a magic link
SELECT o.*
FROM ticketing.orders o
WHERE o.id = $1
  AND o.access_token_hash = digest($2, 'sha256');
```

---

## 19. Typical flows and queries

### 19.1 Purchase → payment → tickets

```
create/upsert buyer
        ↓
create order (status=pending, expires_at=now()+15m)  ── reserves inventory
        ↓
create payment (status=pending, checkout_url)
        ↓
gateway webhook  ──▶ insert payment_webhook_event  (UNIQUE = idempotent)
        ↓
payment.status = succeeded  ∧  orders.status = paid, paid_at = now()
        ↓
insert one ticket per unit in each order_item
        ↓
offline: render PDF → upload to S3/GCS → insert ticket_asset (status=ready)
online : insert ticket_online_access (only if is_link_per_attendee)
        ↓
insert ticket_delivery → send e-mail
```

### 19.2 Public occasion listing with availability

```sql
SELECT e.id, e.title, e.occasion_type, e.starts_at, e.currency,
       min(a.price) FILTER (WHERE a.is_on_sale) AS from_price,
       sum(a.quantity_available)                      AS seats_left
FROM ticketing.occasion e
JOIN ticketing.v_ticket_type_availability a ON a.occasion_id = e.id
WHERE e.status = 'published'
  AND e.starts_at > now()
GROUP BY e.id
ORDER BY e.starts_at
LIMIT 20;
```

### 19.3 Gate scan (offline) — safe against double admission

```sql
UPDATE ticketing.ticket
SET status = 'used', used_at = now(), used_by = $2
WHERE ticket_code = $1
  AND status = 'issued'
  AND occasion_id = $3
RETURNING id, attendee_name, ticket_type_id;
-- 0 rows returned  =>  already used, void, or wrong occasion. Do not admit.
```

### 19.4 Online occasion — who gets which link

```sql
SELECT t.ticket_code,
       t.attendee_name,
       t.attendee_email,
       COALESCE(toa.join_url, ond.join_url) AS join_url,
       ond.access_opens_at
FROM ticketing.ticket t
JOIN ticketing.occasion e  ON e.id = t.occasion_id AND e.occasion_type = 'online'
JOIN ticketing.occasion_online_detail ond ON ond.occasion_id = e.id
LEFT JOIN ticketing.ticket_online_access toa ON toa.ticket_id = t.id
WHERE t.occasion_id = $1
  AND t.status = 'issued';
```

### 19.5 Daily revenue for an organizer

```sql
SELECT date_trunc('day', o.paid_at AT TIME ZONE 'Asia/Jakarta') AS day,
       count(*)                  AS orders,
       sum(o.total)              AS gross,
       sum(p.fee)                AS gateway_fee,
       sum(o.total) - sum(p.fee) AS net
FROM ticketing.orders o
JOIN ticketing.occasion e   ON e.id = o.occasion_id
JOIN ticketing.payment p ON p.order_id = o.id AND p.status = 'succeeded'
WHERE e.organizer_id = $1
  AND o.status = 'paid'
  AND o.paid_at >= now() - interval '30 days'
GROUP BY 1
ORDER BY 1 DESC;
```

For the platform's own occasions, swap the predicate — `= NULL` matches nothing, so it must be
`IS NULL`:

```sql
WHERE e.organizer_id IS NULL
```

This is the one trap that nullable `organizer_id` introduces. Any report that filters by
organizer silently excludes platform-run occasions, which is usually correct for an organizer
dashboard and usually wrong for a finance total. Audit each report once, and decide deliberately
whether it means "this organizer's occasions" or "all occasions".

### 19.6 PDFs that failed to generate

```sql
SELECT t.ticket_code, o.order_number, o.buyer_email,
       ta.status, ta.generation_error, ta.created_at
FROM ticketing.ticket t
JOIN ticketing.orders o ON o.id = t.order_id
LEFT JOIN ticketing.ticket_asset ta ON ta.ticket_id = t.id AND ta.is_current
WHERE o.status = 'paid'
  AND (ta.id IS NULL OR ta.status <> 'ready')
ORDER BY t.issued_at;
```

---

## 20. Seed data

```sql
BEGIN;

INSERT INTO ticketing.organizer (id, slug, name, contact_email, default_currency)
VALUES ('00000000-0000-7000-8000-000000000001', 'nusantara-events',
        'Nusantara Events', 'hello@nusantara.example', 'IDR');

-- ---- offline occasion -------------------------------------------------------
INSERT INTO ticketing.occasion (
    id, organizer_id, slug, title, occasion_type, status, timezone,
    starts_at, ends_at, sales_start_at, sales_end_at, currency
) VALUES (
    '00000000-0000-7000-8000-000000000010',
    '00000000-0000-7000-8000-000000000001',
    'jakarta-jazz-night-2026', 'Jakarta Jazz Night 2026',
    'offline', 'published', 'Asia/Jakarta',
    '2026-11-14 12:00:00+00', '2026-11-14 16:00:00+00',
    '2026-08-01 00:00:00+00', '2026-11-14 10:00:00+00', 'IDR'
);

INSERT INTO ticketing.occasion_offline_detail (
    occasion_id, venue_name, address_line1, city, province, country_code, doors_open_at
) VALUES (
    '00000000-0000-7000-8000-000000000010',
    'Balai Sarbini', 'Jl. Jend. Sudirman Kav. 50', 'Jakarta Selatan', 'DKI Jakarta', 'ID',
    '2026-11-14 11:00:00+00'
);

INSERT INTO ticketing.ticket_type (occasion_id, name, price, quantity_total, sort_order)
VALUES
    ('00000000-0000-7000-8000-000000000010', 'Early Bird', 250000, 200, 1),   -- Rp 250.000
    ('00000000-0000-7000-8000-000000000010', 'Regular',    350000, 800, 2),   -- Rp 350.000
    ('00000000-0000-7000-8000-000000000010', 'VIP',        750000, 100, 3);   -- Rp 750.000

-- ---- online occasion --------------------------------------------------------
INSERT INTO ticketing.occasion (
    id, organizer_id, slug, title, occasion_type, status, timezone,
    starts_at, ends_at, sales_start_at, sales_end_at, currency
) VALUES (
    '00000000-0000-7000-8000-000000000020',
    '00000000-0000-7000-8000-000000000001',
    'postgres-performance-webinar', 'PostgreSQL Performance Webinar',
    'online', 'published', 'Asia/Jakarta',
    '2026-09-10 06:00:00+00', '2026-09-10 08:00:00+00',
    '2026-08-01 00:00:00+00', '2026-09-10 05:30:00+00', 'IDR'
);

INSERT INTO ticketing.occasion_online_detail (
    occasion_id, platform, join_url, meeting_id, passcode, access_opens_at, access_closes_at
) VALUES (
    '00000000-0000-7000-8000-000000000020',
    'zoom', 'https://zoom.us/j/91234567890', '912 3456 7890', 'pg2026',
    '2026-09-10 05:30:00+00', '2026-09-10 08:30:00+00'
);

INSERT INTO ticketing.ticket_type (occasion_id, name, price, quantity_total, max_per_order)
VALUES
    ('00000000-0000-7000-8000-000000000020', 'Free RSVP',      0, 500, 1),
    ('00000000-0000-7000-8000-000000000020', 'Supporter',  99000, 100, 5);   -- Rp 99.000

-- ---- platform-run occasion: no organizer account at all ---------------------
INSERT INTO ticketing.occasion (
    id, organizer_id, slug, title, occasion_type, status, timezone,
    starts_at, ends_at, sales_start_at, sales_end_at
) VALUES (
    '00000000-0000-7000-8000-000000000030',
    NULL,                                    -- client does not touch the platform
    'bandung-food-festival-2026', 'Bandung Food Festival 2026',
    'offline', 'published', 'Asia/Jakarta',
    '2026-10-03 03:00:00+00', '2026-10-03 13:00:00+00',
    '2026-08-15 00:00:00+00', '2026-10-03 02:00:00+00'
);

INSERT INTO ticketing.occasion_offline_detail (
    occasion_id, venue_name, address_line1, city, province, country_code
) VALUES (
    '00000000-0000-7000-8000-000000000030',
    'Lapangan Gasibu', 'Jl. Diponegoro', 'Bandung', 'Jawa Barat', 'ID'
);

INSERT INTO ticketing.ticket_type (occasion_id, name, price, quantity_total, sort_order)
VALUES ('00000000-0000-7000-8000-000000000030', 'Day Pass', 50000, 2000, 1);

COMMIT;
```

---

## 21. Index summary

| Table | Index | Serves |
|---|---|---|
| `occasion` | `occasion_browse_idx` (partial) | public listing of published occasions |
| `occasion` | `occasion_organizer_idx` | organizer dashboard |
| `ticket_type` | `ticket_type_occasion_idx` (partial) | occasion page pricing block |
| `orders` | `orders_expiry_idx` (partial) | the expiry sweeper — scans only pending rows |
| `orders` | `orders_email_idx` | "resend my tickets" |
| `payment` | `payment_one_success_per_order_idx` | invariant: at most one settled payment |
| `payment_webhook_event` | `payment_webhook_uq` | webhook idempotency |
| `ticket` | `ticket_code` (UNIQUE) | gate scanning — the hot path |
| `ticket` | `ticket_occasion_idx` | attendee list, check-in counts |
| `ticket_asset` | `ticket_asset_current_uq` (partial) | one live PDF per ticket |
| `ticket_asset` | `ticket_asset_pending_idx` (partial) | PDF generation retry queue |
| `ticket_delivery` | `ticket_delivery_retry_idx` (partial) | e-mail retry queue |

Partial indexes matter here: `orders_expiry_idx` covers only `pending` rows, so the sweeper's
index stays small forever even as the orders table grows to millions of settled rows.

---

## 22. Deliberate omissions and future work

Kept out of v1 to hold the schema at a size a small team can actually operate. Each is additive —
none requires reshaping what is above.

| Feature | How it would attach |
|---|---|
| **Promo / discount codes** | `promo_code` (organizer-scoped, percent or fixed, usage limits, validity window) + `order_promo` join; `orders.discount` already exists to receive the amount. |
| **Refunds** | `refund` table referencing `payment` (partial and full amounts, gateway refund id, reason). `orders.status = 'refunded'` and `refunded_at` are already reserved; refunding voids tickets and decrements `quantity_sold`. |
| **Check-in scan log** | `ticket_scan` (ticket_id, scanned_at, gate, device_id, result). `ticket.used_at`/`used_by` capture the first admission today; a log adds the full audit trail and re-entry support. |
| **Reserved seating** | `venue`, `section`, `seat` tables plus `ticket.seat_id`; the `quantity_sold` counter becomes a per-seat status with a hold table. |
| **Waiting list** | `waitlist_entry` (occasion_id, ticket_type_id, email, notified_at). |
| **A second currency** | The `currency` placeholder column is already on `occasion`, `orders` and `payment`, and `orders_currency_trg` already keeps them consistent. See [§3.2](#32-if-you-add-a-second-currency-later) for what changes — mainly picking a storage unit that works for currencies that do have cents. |
| **Attendee questions** | `occasion_question` + `ticket_answer` for custom checkout fields (t-shirt size, dietary needs). |
| **Row-level security** | With multi-tenancy in place, `ALTER TABLE ... ENABLE ROW LEVEL SECURITY` and a policy on `organizer_id = current_setting('app.organizer_id')::uuid` pushes tenant isolation into the database. Mind the `NULL`: that predicate is `NULL` — not `true` — for platform-run occasions, so they are invisible to every organizer, which is what you want. Platform staff need a separate policy (`organizer_id IS NULL` or a bypass role). |
| **Partitioning** | `ticket` and `orders` partitioned by `created_at` range once past ~50M rows. |
| **Audit trail** | A generic `audit_log` (table_name, row_id, actor, action, diff jsonb) written by a trigger. |

---

## Appendix — full DDL order

Run in this sequence (a single migration, or one file per section):

```
1.  schema + extensions + uuid_generate_v7() + set_updated_at()
2.  enum types
3.  organizer, organizer_user
4.  occasion, occasion_offline_detail, occasion_online_detail
5.  ticket_type
6.  buyer, orders, order_item
7.  payment, payment_webhook_event
8.  ticket
9.  ticket_asset
10. ticket_online_access
11. ticket_delivery
12. triggers
13. views
```