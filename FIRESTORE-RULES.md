# La3abni — Firestore security rules

## New rules (final security, with Apple Watch) — LIVE since 9 Dec 2026, tested: a guest save and an undo both said “Saved online”

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    function signedIn() { return request.auth != null; }
    function isOwner() {
      return signedIn()
        && request.auth.token.email == 'gohar.marwan@gmail.com'
        && request.auth.token.email_verified == true;
    }
    function validCode(c) { return c.size() >= 4 && c.size() <= 40; }

    // Everyday saving (guests included): the league stays a league, at most 3 matches
    // disappear in one save (undo), and the admin password can't be changed or removed.
    function safeLeagueUpdate() {
      let before = resource.data;
      let after = request.resource.data;
      return ('s' in after) && after.s is map
        && (!('s' in before) || !('hist' in before.s)
            || (('hist' in after.s) && after.s.hist.size() >= before.s.hist.size() - 3))
        && (!('s' in before) || !('adminHash' in before.s)
            || (('adminHash' in after.s) && after.s.adminHash == before.s.adminHash));
    }

    // ⌚ Apple Watch: changes only the matches being played right now
    function liveOnly() {
      return request.resource.data.diff(resource.data).affectedKeys().hasOnly(['s'])
        && request.resource.data.s.diff(resource.data.s).affectedKeys().hasOnly(['lives']);
    }

    match /rooms/{room} {
      allow get, create: if validCode(room);
      allow update: if validCode(room) && (
           isOwner()
        || room.matches('MF-.*')   // Mafia game rooms
        || liveOnly()              // ⌚ Apple Watch padel scoring
        || safeLeagueUpdate()      // everyday saving, guests included
        || signedIn()              // big changes (reset, import, new admin password, delete, move) need Google sign-in
      );
      allow delete: if isOwner();
    }
    match /users/{uid} {
      allow read, write: if signedIn() && request.auth.uid == uid;
      allow read: if isOwner();
    }
    match /approvals/{rid} {
      allow get: if rid.size() >= 6;
      allow list: if isOwner();
      allow create: if isOwner() || (!('ok' in request.resource.data) && !('no' in request.resource.data));
      allow update: if isOwner() || (signedIn() && resource.data.by == request.auth.uid
        && !request.resource.data.diff(resource.data).affectedKeys().hasAny(['ok','no','by']));
      allow delete: if isOwner();
    }
    match /leagues_index/{code} {
      allow read: if isOwner();
      allow create, update: if validCode(code);
      allow delete: if isOwner();
    }
  }
}
```

### What changes compared with before
- **Guests and the watch save as before.** Adding matches, live scores, players, nights, seasons and settings all still work.
- **Blocked unless signed in with Google:**
  - wiping a league's match history
  - deleting more than 3 matches in one go
  - changing or removing the admin password
  - turning a league into an empty or "deleted" document
- **Unchanged:** deleting a whole league from Firebase is owner only. Users, approvals and the league index are the same.
- **Honest limit:** anyone can create a Google account, so this stops casual or accidental damage, not a determined person. Backups (Owner tools → 💾 Backup) are still the safety net.

## Backup: rules in use before this change (9 Dec 2026)

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    function signedIn() { return request.auth != null; }
    function isOwner() {
      return signedIn()
        && request.auth.token.email == 'gohar.marwan@gmail.com'
        && request.auth.token.email_verified == true;
    }
    match /rooms/{room} {
      allow get, create, update: if room.size() >= 4 && room.size() <= 40;
      allow delete: if isOwner();
    }
    match /users/{uid} {
      allow read, write: if signedIn() && request.auth.uid == uid;
      allow read: if isOwner();
    }
    match /approvals/{rid} {
      allow get: if rid.size() >= 6;
      allow list: if isOwner();
      allow create: if isOwner() || (!('ok' in request.resource.data) && !('no' in request.resource.data));
      allow update: if isOwner() || (signedIn() && resource.data.by == request.auth.uid
        && !request.resource.data.diff(resource.data).affectedKeys().hasAny(['ok','no','by']));
      allow delete: if isOwner();
    }
    match /leagues_index/{code} {
      allow read: if isOwner();
      allow create, update: if code.size() >= 4 && code.size() <= 40;
      allow delete: if isOwner();
    }
  }
}
```

**To undo:** paste the backup above into Firebase → Firestore → Rules and tap Publish.
