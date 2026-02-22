---
name: putput-upload
description: Add file uploads, image hosting, and CDN URLs to any project using PutPut. No signup required, $0 egress, 10 GB free.
---

# PutPut File Uploads

Use the `putput` npm package to add file uploads and CDN hosting to any project. Files never touch your server — they upload directly to Cloudflare R2 via presigned URLs.

## When to use this skill

- User needs file uploads, image uploads, or file hosting
- User needs CDN URLs for static assets
- User asks to "use putput" or "integrate putput" or "add file uploads"
- User needs a simple alternative to S3, Cloudinary, or UploadThing

## Install

```bash
npm install putput
```

## Environment variable

The API token. Store in `.env`:

```
PUTPUT_TOKEN=pp_your_token_here
```

If the user doesn't have a token yet, create a guest token programmatically (no signup needed):

```typescript
const pp = new PutPutClient()
const { token } = await pp.createGuestToken()
// token is valid for 30 days, 1 GB storage, 100 MB max file
```

## Quick start — upload a file and get a URL

```typescript
import { PutPutClient } from 'putput'

const pp = new PutPutClient({ token: process.env.PUTPUT_TOKEN })

const file = await pp.upload(buffer, 'photo.jpg', 'image/jpeg')
console.log(file.url) // https://cdn.putput.io/abc123/photo.jpg
```

## Upload a local file (Node.js)

```typescript
import { readFileSync } from 'node:fs'
import { PutPutClient } from 'putput'

const pp = new PutPutClient({ token: process.env.PUTPUT_TOKEN })
const buffer = readFileSync('./photo.jpg')
const file = await pp.upload(buffer, 'photo.jpg', 'image/jpeg')
console.log(file.url)
```

## Upload from a URL (server-side fetch)

```typescript
const file = await pp.uploadFromUrl('https://example.com/image.png')
console.log(file.url)
```

## Upload with options

```typescript
const file = await pp.upload(blob, 'avatar.png', 'image/png', {
  visibility: 'public',    // or 'private' (Pro only)
  prefix: 'avatars',       // organize files by path prefix
  tags: ['user-upload'],   // up to 10 tags
  metadata: { user_id: '123' }, // up to 10 key-value pairs
  expires_at: '2026-12-31T00:00:00Z' // auto-delete after this date
})
```

## Browser upload (e.g. React, Svelte, Vue)

The SDK works in browsers. Pass a `File` object from an `<input type="file">`:

```typescript
const input = document.querySelector('input[type="file"]')
const file = input.files[0]

const pp = new PutPutClient({ token: userToken })
const result = await pp.upload(file, file.name, file.type)
console.log(result.url)
```

## List files

```typescript
const { files, has_more, cursor } = await pp.listFiles()

// With filters:
const { files } = await pp.listFiles({
  prefix: 'avatars',
  tag: 'user-upload',
  limit: 20
})

// Paginate:
const page2 = await pp.listFiles({ cursor })
```

## Delete a file

```typescript
await pp.deleteFile(file.id)
```

## Get a download URL

```typescript
const { download_url } = await pp.downloadFile(file.id)
// Public files: returns CDN URL
// Private files: returns a time-limited presigned URL
```

## Error handling

```typescript
import { PutPutClient, PutPutError } from 'putput'

try {
  await pp.upload(largeFile, 'big.zip', 'application/zip')
} catch (err) {
  if (err instanceof PutPutError) {
    console.error(err.code)    // "FILE_TOO_LARGE"
    console.error(err.message) // "Your plan allows up to 100 MB per file"
    console.error(err.hint)    // "Upgrade to Pro at https://putput.io/upgrade"
    console.error(err.status)  // 413
  }
}
```

## Common error codes

| Code | Status | Meaning |
|------|--------|---------|
| `FILE_TOO_LARGE` | 413 | File exceeds plan limit (100 MB free, 500 MB pro) |
| `STORAGE_LIMIT_EXCEEDED` | 413 | Account storage full |
| `UNAUTHORIZED` | 401 | Missing or invalid token |
| `TOKEN_EXPIRED` | 401 | Guest token expired (30-day limit) |
| `INVALID_CONTENT_TYPE` | 400 | Content type not allowed for guest tokens |

## Plans and limits

| Plan | Storage | Max File | Expiry | Price |
|------|---------|----------|--------|-------|
| Guest | 1 GB | 100 MB | 30 days | Free, no signup |
| Free | 10 GB | 100 MB | Never | Free, email required |
| Pro | 100 GB | 500 MB | Never | $9/mo |

$0 egress on all plans. Files are served from Cloudflare's global CDN.

## Key API methods

| Method | Description |
|--------|-------------|
| `pp.createGuestToken()` | Get a token instantly, no signup |
| `pp.upload(data, filename, contentType, options?)` | Upload and get a CDN URL |
| `pp.uploadFromUrl(url, options?)` | Upload a file from a URL |
| `pp.listFiles(options?)` | List files with pagination and filters |
| `pp.deleteFile(id)` | Delete a file |
| `pp.downloadFile(id)` | Get download URL (presigned for private files) |
| `pp.getFileStats(id)` | Get download count and file metadata |

## Important notes

- Files upload directly to Cloudflare R2 via presigned URLs — they never touch your server
- The SDK handles the 3-step flow internally (presign → PUT to R2 → confirm)
- Guest tokens are great for prototyping but expire in 30 days
- Token format: all tokens start with `pp_`
- Source code: https://github.com/putput-io/sdk
