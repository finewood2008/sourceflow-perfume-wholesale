# SourceFlow Perfume Wholesale

SourceFlow is a B2B perfume wholesale catalog and one-piece dropship API. It serves a seller-facing procurement site, product detail pages, listing packs, inventory APIs, and sync endpoints for independent stores.

## Run Locally

```bash
npm install
npm start
```

Open:

```text
http://localhost:4100/
```

## Main Pages

```text
/              Perfume wholesale storefront
/catalog       Full product catalog
/dropship      One-piece dropshipping workflow
/api-center    Product, inventory, webhook, and sync APIs
/products/:sku Product detail page
/admin         Local inventory upload/import tools
```

## API Highlights

```text
GET  /api/sync/status
GET  /api/products?limit=all
GET  /api/products/:sku
GET  /api/catalog-pack?format=json
GET  /api/catalog-pack?format=csv
GET  /api/changes?since=:revision
POST /api/webhooks/subscriptions
POST /api/inventory/locks
POST /api/dropship/orders
```

Set `SOURCEFLOW_API_KEY` to require `x-sourceflow-api-key` or `Authorization: Bearer ...` on protected sync/order endpoints. Set `SOURCEFLOW_WEBHOOK_SECRET` to sign webhook test payloads with `x-sourceflow-signature`.

## Notes

The committed `data/` files are the current catalog snapshot. Local admin uploads write JSON state to disk. For production hosting on Vercel, move webhook subscriptions, inventory locks, uploads, and mutable inventory state to persistent storage such as Postgres, KV, Supabase, or Vercel Blob.
