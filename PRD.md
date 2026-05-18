# PRD: OCR-Assisted Warranty Registration — Customer Portal

**Version:** 1.0  
**Date:** 2026-05-18  
**Owner:** Abhishek (abhishek@dyrect.co)  
**Status:** Ready for engineering

---

## Overview

Add OCR-based auto-fill to the existing warranty registration flow. When a customer uploads a purchase receipt, the system extracts key fields (product, purchase date, dealer, serial number, customer info) and pre-populates the form — reducing manual entry and improving completion rates.

OCR is a **non-blocking enhancement layer**: if it fails or the user skips it, the standard form continues unchanged.

**Live prototype:** https://customer-portal-gules-eta.vercel.app

---

## User Flow

```
Upload receipt → OCR processing → Review extracted fields → Confirm
        ↓                                                       ↓
   (Skip link)                                        Form fields auto-filled
        ↓                                                       ↓
  Product + Serial → Customer Info → OTP Verification → Thank You
```

---

## Screens & Cases

### 1. Upload Screen (Step 0)

Customer lands on a dedicated receipt upload screen before the registration form. Large dropzone with visual cues for accepted formats.

![Upload Screen](screenshots/01-upload.png)

**Behavior:**
- Accepts PDF, PNG, JPG (max 10 MB)
- Drag-and-drop or click to browse
- "Skip" link below dropzone — proceeds directly to manual form
- On file selection → OCR modal opens at processing stage (no second upload screen)

---

### 2. OCR Processing

Modal opens immediately when file is selected. Animated document scan + 3-step checklist reassures the user while OCR runs.

![OCR Processing](screenshots/02-ocr-processing.png)

**Behavior:**
- Steps animate sequentially: "Reading document" → "Extracting fields" → "Matching product"
- Simulates ~2.5s processing time (replace with real API call)
- On success → Review stage
- On failure → Fail stage (see Case 6)

---

### 3. OCR Review — Full Match

All fields extracted with high confidence. Read-only key-value display for user confirmation.

![OCR Review — Full Match](screenshots/03-ocr-review-full.png)

**Behavior:**
- Fields shown: Product, Purchase Date, Dealer, Invoice No., Serial No., Customer Name, Email, Phone
- Read-only — no inline editing (user can edit in the form after confirm)
- "Use these details" → closes modal, flashes pre-filled fields blue, shows "Fields pre-filled" banner
- "Re-upload" → returns to Step 0

---

### 4. Step 1 — Product & Serial (Pre-filled)

After OCR confirm, the user lands on Step 1 with fields already populated. A green confirmation banner is shown.

![Step 1 — Pre-filled](screenshots/04-step1-prefilled.png)

**Behavior:**
- Green "Fields pre-filled from your receipt" banner with "Clear" option
- Context strip below progress bar shows: product name + SKU + warranty period
- "Change" in context strip resets product selection

---

### 5. Step 1 — Serial Number Entry

Serial field reveals after product is selected. Three input modes: plain text, barcode scan, label photo upload.

![Step 1 — Serial](screenshots/05-step1-serial.png)

**Behavior:**
- Plain: text input with verify button
  - Contains "DUP" → duplicate serial error
  - Contains "XXX" → not found error
  - Other → valid (green)
- Barcode: camera scan (simulated)
- Photo: opens SerialPhotoModal (see Case 9)

---

### 6. Step 2 — Customer Info

Standard personal details form. Pre-filled when OCR ran; amber highlight on low-confidence fields.

![Step 2 — Customer Info](screenshots/06-step2-info.png)

**Fields:** First name, Last name, Email, Phone (IN +91 prefix), Address, City, State, PIN

---

### 7. OTP Verification Modal

Email OTP sent to address entered in Step 2. 6-slot input with auto-advance.

![OTP Modal](screenshots/07-otp-modal.png)

**Behavior:**
- Email address masked (e.g., `a***@dyrect.co`)
- Resend available after 30s countdown
- Paste support for full 6-digit code
- Any 6-digit code except `000000` → success

---

### 8. OTP Error State

Incorrect OTP triggers shake animation and inline error message.

![OTP Error](screenshots/08-otp-error.png)

**Trigger:** Code `000000` (test hook) or future: API rejection  
**Recovery:** User clears and re-enters, or resends

---

### 9. Thank You Screen

Registration confirmed. Shows reference number and next-steps copy.

![Thank You](screenshots/09-thankyou.png)

---

### 10. OCR Fail

OCR couldn't parse the document (unreadable scan, wrong file type, API error).

![OCR Fail](screenshots/10-ocr-fail.png)

**Options:**
- "Try again" → returns to upload dropzone
- "Continue manually" → dismisses modal, user fills form manually

---

### 11. OCR Partial Match — Low Confidence

Some fields extracted but flagged as uncertain (e.g., blurry invoice).

![OCR Partial](screenshots/11-ocr-partial.png)

**Behavior:**
- "Low confidence" amber badge on uncertain fields
- All other behavior identical to full match
- User should visually verify flagged values before confirming

---

### 12. OCR Multi-Product

Invoice contains multiple line items; system can't auto-select a single product.

![OCR Multi-product](screenshots/12-ocr-multi.png)

**Behavior:**
- Radio list of matched products shown in modal
- User selects one → rest of review continues normally

---

### 13. Serial Label Photo Modal

Dedicated modal for uploading a physical label/sticker photo to extract serial number.

![Serial Photo Modal](screenshots/13-serial-photo-modal.png)

**Flow:** Upload label photo → Processing → Extracted serial shown → Confirm fills serial field

---

## API Contracts

### OCR Endpoint
```
POST /api/ocr/extract
Content-Type: multipart/form-data
Body: { file: <binary> }

Response 200:
{
  "status": "full" | "partial" | "multi" | "nomatch" | "fail",
  "confidence": { "<fieldKey>": 0.0–1.0 },
  "fields": {
    "productName": string,
    "productSku": string,
    "purchaseDate": "YYYY-MM-DD",
    "dealerName": string,
    "invoiceNo": string,
    "serialNo": string,
    "customerName": string,
    "email": string,
    "phone": string
  },
  "candidates": [{ "name": string, "sku": string, "warranty": string }]  // multi only
}
```

**Low confidence threshold:** `confidence[field] < 0.75` → show amber badge  
**Fail condition:** `status === "fail"` or HTTP 4xx/5xx

### Serial Verification Endpoint
```
POST /api/serial/verify
Body: { serial: string, productSku: string }

Response 200:
{ "status": "valid" | "duplicate" | "not_found" }
```

### OTP Endpoints
```
POST /api/otp/send    — Body: { email: string }
POST /api/otp/verify  — Body: { email: string, code: string }
```

---

## Edge Cases

| Case | Trigger | Behavior |
|------|---------|----------|
| File too large | > 10 MB | Inline error on dropzone, no upload |
| Wrong file type | Non PDF/PNG/JPG | Inline error on dropzone |
| OCR timeout | > 10s API response | Treated as `fail` — show fail state |
| Serial duplicate | API returns `duplicate` | Red error under serial field |
| Serial not found | API returns `not_found` | Red error with "Check the serial number" copy |
| OTP expired | API rejects after TTL | Same error state as wrong OTP |
| User skips OCR | "Skip" link | Jumps directly to Step 1, all fields blank |
| User clears pre-fill | "Clear" in banner | All OCR-filled fields reset, banner hidden |

---

## Out of Scope (v1)

- Real OCR API integration (prototype uses mock presets)
- Product catalog API (prototype uses static data)
- Actual email delivery (OTP is UI-only mock)
- Multi-language support

---

## Prototype Notes

The demo prototype uses a **Tweaks Panel** (bottom-right corner) to simulate all OCR outcomes, switch serial input modes, and swap brand colors. This is for demo/QA only — remove before production.

Test codes:
- OTP `000000` → error state
- Serial containing `DUP` → duplicate
- Serial containing `XXX` → not found
