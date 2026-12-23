Supabase Edge Functions (Deno) + Meta Graph API dengan fitur CRUD Catalog dan Products.

Arsitektur yang digunakan:

Frontend / Public Client

Tanpa Supabase JWT

Supabase Edge Function

verify_jwt = false

Meta Graph API

Business ID · Catalog ID · Access Token

Ada satu hal penting: verify_jwt = false berarti Supabase tidak mewajibkan JWT. Itu bukan berarti endpoint CRUD aman dibuka tanpa autentikasi. Karena itu, implementasi di bawah menggunakan:

GET: public, tanpa API key.

POST, PUT, DELETE: wajib menggunakan x-admin-secret.

Meta Access Token: disimpan sebagai Supabase Secret, tidak pernah dikirim ke frontend.

1. Fitur endpoint
Method

Endpoint

Fungsi

GET

/catalogs

List catalog

GET

/catalogs/:id

Detail catalog

POST

/catalogs

Create catalog

DELETE

/catalogs/:id

Delete catalog

GET

/products?catalog_id=ID

List products

GET

/products/:id?catalog_id=ID

Detail product

POST

/products

Create product

PUT

/products/:id

Update product

DELETE

/products/:id?catalog_id=ID

Delete product

Catatan: Meta tidak menyediakan operasi update catalog pada endpoint Product Catalog yang didokumentasikan. CRUD catalog di sini berarti Create, Read, Delete, sedangkan CRUD Products mencakup seluruh operasi. 

Pengembang Facebook
+1

2. Struktur project
Buat folder seperti berikut:


text
supabase/
├── functions/
│   └── meta-catalog/
│       └── index.ts
└── config.toml
3. Supabase Edge Function
File: supabase/functions/meta-catalog/index.ts


typescript

import { serve } from "https://deno.land/std@0.224.0/http/server.ts";

const META_VERSION = Deno.env.get("META_API_VERSION") || "v27.0";
const META_TOKEN = Deno.env.get("META_ACCESS_TOKEN")!;
const BUSINESS_ID = Deno.env.get("META_BUSINESS_ID")!;
const ADMIN_SECRET = Deno.env.get("META_ADMIN_SECRET")!;

const BASE_URL = `https://graph.facebook.com/${META_VERSION}`;

const corsHeaders = {
  "Access-Control-Allow-Origin": "*",
  "Access-Control-Allow-Headers":
    "authorization, x-client-info, apikey, content-type, x-admin-secret",
  "Access-Control-Allow-Methods": "GET, POST, PUT, DELETE, OPTIONS",
  "Content-Type": "application/json",
};

function response(data: unknown, status = 200) {
  return new Response(JSON.stringify(data), {
    status,
    headers: corsHeaders,
  });
}

function error(message: string, status = 400) {
  return response({ success: false, error: message }, status);
}

// Meta Graph API request
async function metaRequest(
  path: string,
  method = "GET",
  params: Record<string, unknown> = {},
) {
  if (!META_TOKEN) {
    throw new Error("META_ACCESS_TOKEN is not configured");
  }

  const url = new URL(`${BASE_URL}/${path.replace(/^\/+/, "")}`);

  const form = new URLSearchParams();

  for (const [key, value] of Object.entries(params)) {
    if (value !== undefined && value !== null) {
      form.set(
        key,
        typeof value === "object" ? JSON.stringify(value) : String(value),
      );
    }
  }

  if (method === "GET") {
    url.searchParams.set("access_token", META_TOKEN);

    for (const [key, value] of Object.entries(params)) {
      if (value !== undefined && value !== null) {
        url.searchParams.set(
          key,
          typeof value === "object" ? JSON.stringify(value) : String(value),
        );
      }
    }
  } else {
    form.set("access_token", META_TOKEN);
  }

  const result = await fetch(url, {
    method,
    headers: method === "GET"
      ? undefined
      : { "Content-Type": "application/x-www-form-urlencoded" },
    body: method === "GET" ? undefined : form,
  });

  const data = await result.json();

  if (!result.ok || data.error) {
    throw new Error(
      data.error?.message || "Meta Graph API request failed",
    );
  }

  return data;
}

// Main router
serve(async (req) => {
  if (req.method === "OPTIONS") {
    return new Response("ok", { headers: corsHeaders });
  }

  if (!META_TOKEN || !BUSINESS_ID) {
    return error("Meta environment variables are incomplete", 500);
  }

  const url = new URL(req.url);
  const parts = url.pathname
    .replace(/\/+$/, "")
    .split("/")
    .filter(Boolean);

  // Endpoint may be called as /meta-catalog/catalogs
  const route = parts.slice(1);
  const resource = route[0];
  const id = route[1];

  const method = req.method;

  // Public GET, protected mutations
  if (method !== "GET") {
    const suppliedSecret = req.headers.get("x-admin-secret");

    if (!ADMIN_SECRET || suppliedSecret !== ADMIN_SECRET) {
      return error("Unauthorized", 401);
    }
  }

  try {
    let body: Record<string, unknown> = {};

    if (["POST", "PUT", "PATCH"].includes(method)) {
      body = await req.json();
    }

    // =========================
    // CATALOGS
    // =========================

    if (resource === "catalogs") {

      // GET /catalogs
      if (method === "GET" && !id) {
        const data = await metaRequest(
          `${BUSINESS_ID}/owned_product_catalogs`,
          "GET",
          {
            fields: "id,name,vertical,product_count",
            limit: url.searchParams.get("limit") || "50",
            after: url.searchParams.get("after") || undefined,
          },
        );

        return response({ success: true, ...data });
      }

      // GET /catalogs/:id
      if (method === "GET" && id) {
        const data = await metaRequest(id, "GET", {
          fields: "id,name,vertical,product_count",
        });

        return response({ success: true, data });
      }

      // POST /catalogs
      if (method === "POST" && !id) {
        if (!body.name) {
          return error("Catalog name is required");
        }

        const data = await metaRequest(
          `${BUSINESS_ID}/product_catalogs`,
          "POST",
          {
            name: body.name,
            vertical: body.vertical || "commerce",
          },
        );

        return response({ success: true, data }, 201);
      }

      // DELETE /catalogs/:id
      if (method === "DELETE" && id) {
        const data = await metaRequest(id, "DELETE", {
          allow_delete_catalog_with_live_product_set:
            body.allow_delete_catalog_with_live_product_set ?? false,
        });

        return response({ success: true, data });
      }
    }

    // =========================
    // PRODUCTS
    // =========================

    if (resource === "products") {
      const catalogId = url.searchParams.get("catalog_id") ||
        String(body.catalog_id || "");

      // GET /products?catalog_id=xxx
      if (method === "GET" && !id) {
        if (!catalogId) {
          return error("catalog_id is required");
        }

        const data = await metaRequest(
          `${catalogId}/products`,
          "GET",
          {
            fields:
              "id,retailer_id,name,description,availability,condition,price,currency,image_url,url,brand",
            limit: url.searchParams.get("limit") || "50",
            after: url.searchParams.get("after") || undefined,
          },
        );

        return response({ success: true, ...data });
      }

      // GET /products/:id?catalog_id=xxx
      if (method === "GET" && id) {
        const data = await metaRequest(id, "GET", {
          fields:
            "id,retailer_id,name,description,availability,condition,price,currency,image_url,url,brand",
        });

        return response({ success: true, data });
      }

      // POST /products
      if (method === "POST" && !id) {
        if (!catalogId) {
          return error("catalog_id is required");
        }

        const required = [
          "retailer_id",
          "name",
          "availability",
          "condition",
          "price",
          "currency",
          "image_url",
          "url",
        ];

        const missing = required.filter(
          (key) => !body[key],
        );

        if (missing.length) {
          return error(`Missing fields: ${missing.join(", ")}`);
        }

        const { catalog_id, ...product } = body;

        const data = await metaRequest(
          `${catalogId}/products`,
          "POST",
          product,
        );

        return response({ success: true, data }, 201);
      }

      // PUT /products/:id
      if (method === "PUT" && id) {
        const { catalog_id, ...product } = body;

        delete product.id;

        const data = await metaRequest(
          id,
          "POST",
          product,
        );

        return response({ success: true, data });
      }

      // DELETE /products/:id?catalog_id=xxx
      if (method === "DELETE" && id) {
        if (!catalogId) {
          return error("catalog_id is required");
        }

        const data = await metaRequest(id, "DELETE");

        return response({ success: true, data });
      }
    }

    return error("Endpoint not found", 404);

  } catch (err) {
    console.error("Meta Catalog API:", err);

    return error(
      err instanceof Error ? err.message : "Internal server error",
      500,
    );
  }
});
Catatan implementasi: PUT menggunakan HTTP POST ke node product karena Graph API menggunakan POST untuk operasi update. Parameter catalog_id pada DELETE dipakai sebagai validasi input, sedangkan penghapusan dilakukan melalui ID product.

4. Konfigurasi no-JWT
File: supabase/config.toml


toml

[functions.meta-catalog]
verify_jwt = false
5. Environment variables
Simpan credential di Supabase Secrets, bukan di frontend.

Jalankan:


bash
supabase secrets set META_ACCESS_TOKEN="YOUR_META_ACCESS_TOKEN"

supabase secrets set META_BUSINESS_ID="YOUR_BUSINESS_ID"

supabase secrets set META_ADMIN_SECRET="YOUR_LONG_RANDOM_SECRET"

supabase secrets set META_API_VERSION="v27.0"
Deploy:


bash
supabase functions deploy meta-catalog --no-verify-jwt
6. Contoh penggunaan API
Base URL:


text
https://YOUR_PROJECT.supabase.co/functions/v1/meta-catalog
A. GET semua catalog (public)

http
GET /catalogs
Contoh JavaScript:


javascript
const response = await fetch(
  `${SUPABASE_URL}/functions/v1/meta-catalog/catalogs`
);

const result = await response.json();

console.log(result.data);
B. Create catalog

javascript
const response = await fetch(
  `${SUPABASE_URL}/functions/v1/meta-catalog/catalogs`,
  {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "x-admin-secret": ADMIN_SECRET
    },
    body: JSON.stringify({
      name: "My Online Store",
      vertical: "commerce"
    })
  }
);

const result = await response.json();
C. GET semua products

javascript
const response = await fetch(
  `${SUPABASE_URL}/functions/v1/meta-catalog/products?catalog_id=YOUR_CATALOG_ID`
);

const result = await response.json();

console.log(result.data);
D. Create product

javascript
const response = await fetch(
  `${SUPABASE_URL}/functions/v1/meta-catalog/products`,
  {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "x-admin-secret": ADMIN_SECRET
    },
    body: JSON.stringify({
      catalog_id: "YOUR_CATALOG_ID",
      retailer_id: "SKU001",
      name: "Produk Contoh",
      description: "Deskripsi produk",
      availability: "in stock",
      condition: "new",
      price: "150000 IDR",
      currency: "IDR",
      image_url: "https://example.com/product.jpg",
      url: "https://example.com/product",
      brand: "My Brand"
    })
  }
);

const result = await response.json();
E. Update product

javascript
await fetch(
  `${SUPABASE_URL}/functions/v1/meta-catalog/products/PRODUCT_ID`,
  {
    method: "PUT",
    headers: {
      "Content-Type": "application/json",
      "x-admin-secret": ADMIN_SECRET
    },
    body: JSON.stringify({
      name: "Nama Produk Baru",
      price: "175000 IDR",
      availability: "in stock"
    })
  }
);
F. Delete product

javascript
await fetch(
  `${SUPABASE_URL}/functions/v1/meta-catalog/products/PRODUCT_ID?catalog_id=CATALOG_ID`,
  {
    method: "DELETE",
    headers: {
      "x-admin-secret": ADMIN_SECRET
    }
  }
);
G. Delete catalog

javascript
await fetch(
  `${SUPABASE_URL}/functions/v1/meta-catalog/catalogs/CATALOG_ID`,
  {
    method: "DELETE",
    headers: {
      "x-admin-secret": ADMIN_SECRET
    }
  }
);
7. Penting: pengamanan dan pagination
Ada dua hal yang perlu diperhatikan sebelum production.

A. Jangan expose ADMIN_SECRET ke browser.

Contoh CRUD di atas harus dijalankan dari backend/server yang terpercaya. Untuk frontend publik:

GET boleh langsung dipanggil dari browser.

CRUD harus melewati backend yang menyimpan META_ADMIN_SECRET.

Jangan menyimpan Meta Access Token maupun Admin Secret di JavaScript frontend.

B. Jangan expose Meta Access Token lewat pagination URL.

Di fungsi metaRequest, setelah:


typescript
const data = await result.json();
Tambahkan:


typescript
// Jangan expose access token dari URL pagination Meta
if (data.paging) {
  delete data.paging.next;
  delete data.paging.previous;
}
Cursor paging.cursors.after tetap tersedia sehingga frontend bisa meminta halaman berikutnya menggunakan parameter after.

8. Dokumentasi resmi Meta
Product Catalog API Reference

Business Owned Product Catalogs

Business Manager Catalog Guide

9. Hasil implementasi
Struktur API siap dikembangkan

Public GET Catalog

Public GET Products

Get Catalog Detail

Get Product Detail

Create Catalog

Delete Catalog

Create Product

Update Product

Delete Product

No JWT verification

Meta token tersimpan di server

Admin secret untuk mutasi
Satu catatan: Meta dapat menolak penghapusan catalog apabila masih memiliki Product Set aktif. Permission Business dan Catalog juga harus sesuai.
