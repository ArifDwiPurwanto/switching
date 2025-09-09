# Spesifikasi Teknis - witching Platform API

---

```
Client → Auth Token Request → MTS Platform → JWT Token
Client → API Request (with JWT) → MTS Platform → Provider → Response
```

---


**Endpoint:** `POST /api/v1/auth/token`
Endpoint untuk mengautentikasi klien dan mendapatkan access token yang digunakan untuk mengakses API lainnya dalam sistem Switching Platform.

API ini menggunakan **HTTP Basic Authentication**. Kredensial klien (Client ID dan Password) dikirim melalui header Authorization dengan format Base64 encoding.

**Format Basic Authentication:**
```
Authorization: Basic <base64(clientId:password)>
```

#### Request Headers

| Header | Required | Description | Example |
|--------|----------|-------------|---------|
| `Authorization` | ✅ | Basic auth dengan kredensial klien | `Basic Y2xpZW50MTIzOnBhc3N3b3JkMTIz` |
| `Content-Type` | ✅ | Format konten request | `application/json` |

#### Success Response

**HTTP Status Code:** `200 OK`

```json
{
  "status": "00",
  "message": "Success",
  "data": {
    "accessToken": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJjbGllbnRfaWQiOiJjbGllbnQxMjMiLCJleHAiOjE3MjU5NzU1OTksImlhdCI6MTcyNTk3MTk5OSwiaXNzIjoibXRzLXN3aXRjaGluZy1wbGF0Zm9ybSIsInN1YiI6ImF1dGgifQ.signature",
    "expiredAt": "2025-09-10T14:59:59+07:00"
  },
  "time": "2025-09-09T15:00:00+07:00"
}
```

**Response Fields:**
- `status` (string): Kode status response ("00" untuk sukses)
- `message` (string): Pesan response ("Success" untuk sukses)
- `data` (object): Data response berisi token informasi
  - `accessToken` (string): JWT token untuk authenticating API calls
  - `expiredAt` (string): Waktu kadaluarsa token dalam format ISO 8601
- `time` (string): Timestamp response dalam format ISO 8601

#### Error Responses

| HTTP Status | Status Code | Message | Description |
|-------------|-------------|---------|-------------|
| 401 | 30 | Authorization header required | Header Authorization tidak ditemukan |
| 401 | 30 | Invalid authorization header format | Format header Authorization tidak valid |
| 403 | 31 | IP Client tidak terdaftar | IP address client tidak terdaftar di sistem |
| 401 | 50 | Client tidak terdaftar/tidak aktif | Kredensial client tidak valid atau tidak aktif |
| 400 | 30 | clientId and password cannot be empty | ClientId atau password kosong |
| 429 | 97 | Too many requests, please try again later | Rate limit terlampaui |

---

## Transaction API

### Overview
Transaction API menyediakan endpoints untuk melakukan operasi transaksi PPOB yang meliputi inquiry, payment, purchase, check status, dan reversal.

### Authentication
Semua endpoint transaksi memerlukan header `Authorization` dengan Bearer token yang valid:
```
Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...
```

### Common Response Format

#### Success Response
```json
{
  "status": "00",
  "message": "Success", 
  "data": {
    // response data object
  },
  "time": "2025-09-09T10:30:00+07:00"
}
```

#### Error Response
```json
{
  "status": "12",
  "message": "Kesalahan Nominal Pembayaran",
  "data": null,
  "time": "2025-09-09T10:30:00+07:00"
}
```

---

## Transaction Endpoints

### Transaction Inquiry

**POST** `/api/v1/ppob/transactions/inquiry`

#### Description
Endpoint untuk melakukan inquiry transaksi sebelum payment/purchase. Inquiry digunakan untuk memvalidasi data pelanggan dan mendapatkan informasi tagihan.

#### Request Body
```json
{
  "customerId": "PLN20|577400000001",
  "productCode": "13102",
  "clientRef": "REF001",
  "extraInfo": "",
  "nominal": 20000
}
```

#### Request Fields
| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `customerId` | string | ✅ | ID pelanggan/nomor yang akan diinquiry |
| `productCode` | string | ✅ | Kode produk yang terdaftar di sistem |
| `clientRef` | string | ✅ | Reference unik dari client (max 10 karakter, alphanumeric) |
| `extraInfo` | string | ❌ | Informasi tambahan |
| `nominal` | integer | ❌ | Nominal |

#### Success Response
```json
{
  "status": "00",
  "message": "Success",
  "data": {
    "debitAmount": 20200,
    "nominal": 20000,
    "clientRef": "REF001",
    "dataBilling": "PLN20|577400000001|TXN20250909103000001|20000|1|MB1",
    "dataReceipt": "56603519499|CHOI YUNA|R2/5500",
    "transactionRef": "TXN20250909103000001",
    "footer": "",
    "receipt": "PEMBELIAN LISTRIK PRABAYAR||NO METER : 56603519499|NAMA : CHOI YUNA|TARIF/DAYA : R2/5500VA|",
    "productCode": "13102"
  },
  "time": "2025-09-09T10:30:00+07:00"
}
```

#### Response Fields
| Field | Type | Description |
|-------|------|-------------|
| `debitAmount` | integer | Total amount yang akan didebit (tagihan + harga jual) |
| `nominal` | integer | Nominal tagihan asli |
| `clientRef` | string | Reference dari client |
| `dataBilling` | string | Data billing yang dipisahkan dengan pipe (|) |
| `dataReceipt` | string | Data receipt untuk ditampilkan ke user |
| `transactionRef` | string | Reference transaksi yang di-generate sistem |
| `footer` | string | Footer message |
| `receipt` | string | Receipt lengkap yang siap dicetak |
| `productCode` | string | Kode produk |

---

### Transaction Payment

**POST** `/api/v1/ppob/transactions/payment`

#### Description
Endpoint untuk melakukan pembayaran transaksi postpaid (tagihan). Harus didahului dengan inquiry terlebih dahulu.

#### Request Body
```json
{
  "customerId": "PLN20|577400000001|TXN20250909103000001|20000|1|MB1",
  "productCode": "13102",
  "clientRef": "REF001",
  "extraInfo": "",
  "nominal": 20000,
  "transactionRef": "TXN20250909103000001"
}
```

#### Request Fields
| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `customerId` | string | ✅ | Data pelanggan dari hasil inquiry |
| `productCode` | string | ✅ | Kode produk yang sama dengan inquiry |
| `clientRef` | string | ✅ | Reference unik untuk payment (max 10 karakter) |
| `extraInfo` | string | ❌ | Informasi tambahan |
| `nominal` | integer | ✅ | Nominal Amount |
| `transactionRef` | string | ✅ | Transaction reference dari hasil inquiry |

---

###  Purchase

**POST** `/api/v1/ppob/transactions/purchase`

#### Description
Endpoint untuk melakukan pembelian produk prepaid (voucher, pulsa, dll). Tidak memerlukan inquiry sebelumnya.

#### Request Body
```json
{
  "customerId": "PLN20|577200000001",
  "productCode": "16902",
  "clientRef": "PUR001",
  "extraInfo": "",
  "nominal": 20000
}
```

#### Request Fields
| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `customerId` | string | ✅ | Nomor HP/ID untuk pembelian |
| `productCode` | string | ✅ | Kode produk voucher/pulsa |
| `clientRef` | string | ✅ | Reference unik untuk purchase (max 10 karakter) |
| `extraInfo` | string | ❌ | Informasi tambahan |
| `nominal` | integer | ✅ | Nominal pembelian |

---

### Transaction Check Status

**POST** `/api/v1/ppob/transactions/check-status`

#### Description
Endpoint untuk mengecek status transaksi yang sedang pending atau untuk memastikan status akhir transaksi.

#### Request Body
```json
{
  "customerId": "PLN20|577400000001|TXN20250909103000001|20000|1|MB1",
  "productCode": "13102",
  "clientRef": "REF001",
  "extraInfo": "",
  "nominal": 20000,
  "transactionRef": "TXN20250909103000001"
}
```

---

### Transaction Reversal

**POST** `/api/v1/ppob/transactions/reversal`

#### Description
Endpoint untuk melakukan pembatalan/reversal transaksi yang telah berhasil. Hanya bisa dilakukan dalam waktu 24 jam setelah transaksi.

#### Request Body
```json
{
  "customerId": "PLN20|577400000001|TXN20250909103000001|20000|1|MB1",
  "productCode": "13102", 
  "clientRef": "REF001",
  "extraInfo": "",
  "nominal": 20000,
  "transactionRef": "TXN20250909103000001"
}
```

---

## Status Codes

### Success Codes
| Code | Description |
|------|-------------|
| `00` | Success |

### Error Codes
| Code | Description |
|------|-------------|
| `12` | Invalid transaction / Kesalahan Nominal Pembayaran |
| `14` | Nomor Identitas Pembayaran Tidak Ditemukan |
| `25` | Cek status ditolak karena request payment tidak ditemukan |
| `30` | Invalid format request |
| `31` | IP Client tidak terdaftar |
| `37` | Invalid Token |
| `50` | Client tidak terdaftar/tidak aktif |
| `51` | Saldo deposit tidak mencukupi |
| `52` | Denom / voucher stok habis |
| `68` | Time-out ketika menunggu response dari Billing Provider |
| `71` | Transaksi Tidak Dapat Dilakukan |
| `87` | Time-out ketika menunggu response dari Billing Provider |
| `89` | Connection Lost |
| `96` | Transaksi tidak ditemukan pada sistem sebelumnya |
| `97` | Too many requests |
| `99` | General Error |

---

## Business Rules

### Transaction Flow
1. **Postpaid (Tagihan)**: Inquiry → Payment → (Optional) Check Status
2. **Prepaid (Voucher)**: Purchase → (Optional) Check Status
3. **Reversal**: Hanya bisa dilakukan pada transaksi sukses dalam 24 jam

### Validation Rules
- `clientRef` harus unik per hari per client
- `clientRef`: Maksimal 10 karakter, hanya alphanumeric
- `transactionRef` di-generate otomatis oleh sistem pada inquiry/purchase
- Payment harus menggunakan `transactionRef` dari inquiry
- Reversal hanya bisa dilakukan sekali per transaksi
- Time window reversal adalah 24 jam setelah transaksi sukses

### Authentication Rules
- JWT Token memiliki waktu kadaluarsa
- IP Address client harus terdaftar dalam whitelist
- Rate limiting diterapkan untuk semua endpoint
- Basic Authentication menggunakan Client ID dan Password

---