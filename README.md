# StorageBites Security, Encryption & Sharing Technical Notes

Technical overview of client-side file encryption, server-managed key custody, read-only sharing, and upload-only drop links in [StorageBites](https://storagebites.com/).

## 1. Per-File Browser AES-GCM Encryption

Every uploaded file is encrypted in the browser using WebCrypto **AES-GCM** with a per-file symmetric key before ciphertext bytes are transmitted to object storage. Data travels over TLS in transit and remains encrypted at rest.

## 2. Key Custody & Account Recovery Model

StorageBites is **encrypted** cloud storage with server-managed key custody:

- File keys are wrapped and managed by the StorageBites service rather than derived solely from an unrecoverable client passphrase.
- **Why:** If an account owner resets a forgotten password or signs in from a new browser, their photo library or business archive remains recoverable without permanent lockout.
- Because the service holds wrapped key material needed for authenticated playback, recovery, and authorized sharing, StorageBites describes its architecture accurately as **browser-encrypted** storage. See the full consumer overview at [Encrypted Cloud Storage](https://storagebites.com/encrypted-cloud-storage).

## 3. Authenticated Read-Only Share Links

When an account owner shares a file or folder:

- Permissions are strictly **read-only** (recipients cannot modify, overwrite, or delete the owner's files, and optional link expiry can be set).
- Opening or downloading a shared item requires the recipient to sign in with a verified email address (`POST /s/:token/accept` is authenticated), preventing anonymous link scraping.

## 4. Public Upload-Only Drop Links (50 MB Cap)

For collecting documents from external clients without exposing folder contents (documented on [Small Business Document Archiving](https://storagebites.com/solutions/small-business-vault) and [Accounting Client File Exchange](https://storagebites.com/solutions/secure-accounting-portal)):

- **Upload-only isolation:** Anyone holding an active drop link can upload files into the target folder, and nothing else — the token cannot list, preview, or download any file in that folder, including files uploaded moments earlier.
- **No recipient signup required:** External senders submit files directly in the browser without creating an account.
- **50 MB per-file limit:** Each uploaded object is capped at **50 MB** (`52,428,800` bytes), enforced server-side on the stored object, and the folder owner can revoke the drop link at any time.
