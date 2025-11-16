# Firestore Database Indexes Required

Ito ang lahat ng indexes na kailangan mo i-create sa Firebase Console:

## Paano i-create ang Indexes:

1. Pumunta sa Firebase Console: https://console.firebase.google.com
2. Piliin ang project: `my-ecommerce-app-123-10bf0`
3. Pumunta sa **Firestore Database** → **Indexes** tab
4. Click **"Create Index"**
5. I-copy ang details sa baba para sa bawat index

---

## Index 1: Products Collection
**Collection ID:** `products`
**Fields to index:**
- Field: `createdAt`
- Order: **Descending**

**Query mode:** Collection

---

## Index 2: Chats Collection
**Collection ID:** `chats`
**Fields to index:**
- Field: `lastMessageAt`
- Order: **Descending**

**Query mode:** Collection

---

## Index 3: Messages Subcollection
**Collection ID:** `chats/{chatId}/messages`
**Fields to index:**
- Field: `createdAt`
- Order: **Ascending**

**Query mode:** Collection group

---

## Index 4: Notifications Collection (Composite)
**Collection ID:** `notifications`
**Fields to index:**
- Field: `userId`
- Query scope: **Collection**
- Order: **Ascending**
- Field: `createdAt`
- Order: **Descending**

**Query mode:** Collection

---

## Index 5: Orders Collection (Composite)
**Collection ID:** `orders`
**Fields to index:**
- Field: `userId`
- Query scope: **Collection**
- Order: **Ascending**
- Field: `createdAt`
- Order: **Descending**

**Query mode:** Collection

---

## Index 6: Admin Orders (if needed)
**Collection ID:** `orders`
**Fields to index:**
- Field: `createdAt`
- Order: **Descending**

**Query mode:** Collection

---

## Quick Setup via Firebase Console:

Kapag may error na lumabas sa app na nagsasabing "index required", may link na lalabas na puwede mong i-click para auto-create ang index. Puwede mo ring i-manual create ang lahat sa itaas.

---

## Alternative: Create via firestore.indexes.json

Puwede mo ring i-create ang file na `firestore.indexes.json` sa root ng project:

```json
{
  "indexes": [
    {
      "collectionGroup": "products",
      "queryScope": "COLLECTION",
      "fields": [
        {
          "fieldPath": "createdAt",
          "order": "DESCENDING"
        }
      ]
    },
    {
      "collectionGroup": "chats",
      "queryScope": "COLLECTION",
      "fields": [
        {
          "fieldPath": "lastMessageAt",
          "order": "DESCENDING"
        }
      ]
    },
    {
      "collectionGroup": "messages",
      "queryScope": "COLLECTION_GROUP",
      "fields": [
        {
          "fieldPath": "createdAt",
          "order": "ASCENDING"
        }
      ]
    },
    {
      "collectionGroup": "notifications",
      "queryScope": "COLLECTION",
      "fields": [
        {
          "fieldPath": "userId",
          "order": "ASCENDING"
        },
        {
          "fieldPath": "createdAt",
          "order": "DESCENDING"
        }
      ]
    },
    {
      "collectionGroup": "orders",
      "queryScope": "COLLECTION",
      "fields": [
        {
          "fieldPath": "userId",
          "order": "ASCENDING"
        },
        {
          "fieldPath": "createdAt",
          "order": "DESCENDING"
        }
      ]
    },
    {
      "collectionGroup": "orders",
      "queryScope": "COLLECTION",
      "fields": [
        {
          "fieldPath": "createdAt",
          "order": "DESCENDING"
        }
      ]
    }
  ],
  "fieldOverrides": []
}
```

Tapos i-deploy via terminal:
```bash
firebase deploy --only firestore:indexes
```

