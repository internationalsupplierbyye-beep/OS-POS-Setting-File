POS Cloud – v3 (Cloud Settings + Roles + Reports)
=================================================

အသုံးပြုပုံ (Firebase Setup)
---------------------------------
1. Authentication → Enable Email/Password → Create Users (Admin / Staff).
2. Firestore → Add Collection 'roles' → Add Document per UID → Field role = "admin" or "staff".
3. Firestore → Add Collection 'settings' → Document 'global' →
   - deliveryCompanies (Array)
   - staffIds (Array)
4. Firestore Rules (Publish this):

rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {

    match /orders/{docId} {
      allow read, write: if isAdmin();
      allow create: if isStaff();
    }

    match /roles/{userId} {
      allow read: if request.auth != null && request.auth.uid == userId;
      allow write: if isAdmin();
    }

    match /settings/{docId} {
      allow read: if request.auth != null;
      allow write: if isAdmin();
    }
  }
}
function isAdmin() {
  return request.auth != null &&
    get(/databases/(default)/documents/roles/$(request.auth.uid)).data.role == "admin";
}
function isStaff() {
  return request.auth != null &&
    get(/databases/(default)/documents/roles/$(request.auth.uid)).data.role == "staff";
}

အသုံးချ
-----------
- Admin login → Open Settings → Save to Cloud → Firestore ထဲသိမ်းမယ်
- Staff login → Settings ကိုဖတ်ရုံ, Save မလုပ်နိုင်
- DeliveryCompanies / StaffIDs ကို App ဖွင့်တိုင်း Cloud ကနေ Load မယ်
