# 📦 Hosting App Releases on Your Own Domain with Cloudflare R2

![Cloudflare R2](https://img.shields.io/badge/Storage-Cloudflare%20R2-F38020?logo=cloudflare&logoColor=white)
![Node.js](https://img.shields.io/badge/Release%20script-Node.js-339933?logo=nodedotjs&logoColor=white)
![Ed25519](https://img.shields.io/badge/Updates-Ed25519%20signed-2ea44f)
![PowerShell](https://img.shields.io/badge/Keys-PowerShell%20DPAPI-5391FE?logo=powershell&logoColor=white)
[![Last updated](https://img.shields.io/github/last-commit/ImmuneMoon/Hosting-App-Releases-on-Your-Own-Domain?label=updated)](https://github.com/ImmuneMoon/Hosting-App-Releases-on-Your-Own-Domain/commits/main)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey)](LICENSE)

**📄 [Download the PDF](Hosting-App-Releases-on-Your-Own-Domain.pdf)**

## 📖 Overview
**Hosting App Releases on Your Own Domain with Cloudflare R2** moves a desktop app's downloads and updates off public GitHub Releases and onto a download address of your own, such as `downloads.example.com`. It follows a real move made by a one-person studio for a Windows and Linux desktop app, including what went wrong along the way.

It covers why to move, setting up an R2 bucket behind your own subdomain, the keys and how to keep them off your disk, a signed update list that installs can trust, and a release script with no dependencies that builds, signs, and uploads a release in a safe order. Then it covers how your website checks each release before offering it, doing a release, testing without the real bucket, and rolling back.

## ⚠️ Important Notes
* **Never paste a key into a chat, email, or screenshot.** Type keys straight into your own terminal.
* **Always keep three copies of the update-signing key,** made the same day, on three different devices (**Section 6**). If it's lost, installs can't accept another update; they need a fresh installer. This happened: the only known copy was on one flash drive, and the drive failed (**Sections 6.1 and 13**).
* **Once the repository goes private, installs that read GitHub Releases stop getting updates.** Ship the new update source in a release *before* you make the repository private (**Section 14**).
* **Items marked (unsure)** haven't been confirmed yet.

## 🚀 How to Use
Download the PDF above, or read on below. **Sections 1 to 6** set up the bucket, the keys and the signing key. **Section 7** builds the release script. **Sections 9 to 11** are about releasing, testing, and rolling back.

This guide works alongside these:
* [Packaging Windows Apps with PyInstaller and Inno Setup](https://github.com/ImmuneMoon/Packaging-Windows-Apps-PyInstaller-Inno-Setup) - Building the installer this guide uploads.
* [Publishing to GitHub with gh](https://github.com/ImmuneMoon/Publishing-to-GitHub-with-gh) - Keeping keys and secrets out of your repositories.
* [Private Cloud Storage for Firebase App Hosting](https://github.com/ImmuneMoon/Private-Cloud-Storage-for-Firebase-App-Hosting) - Another way to serve files from your own site.

---

<!-- guide:start -->

Throughout, replace the parts in square brackets, such as `[your domain]`, and the example names in the code, such as `my-app` and `downloads.example.com`, with your own.

## Contents

1. [Why Move Off GitHub Releases](#1-why-move-off-github-releases)
2. [How It Fits Together](#2-how-it-fits-together)
3. [Make the Bucket and Its Download Address](#3-make-the-bucket-and-its-download-address)
4. [Make the Keys](#4-make-the-keys)
5. [Keep the Keys Off Your Disk](#5-keep-the-keys-off-your-disk)
6. [Make the Update-Signing Key](#6-make-the-update-signing-key)
7. [Build the Release Script](#7-build-the-release-script)
8. [The Website's Side](#8-the-websites-side)
9. [Do a Release](#9-do-a-release)
10. [Test Without the Real Bucket](#10-test-without-the-real-bucket)
11. [Roll Back a Bad Release](#11-roll-back-a-bad-release)
12. [Remove Old Releases](#12-remove-old-releases)
13. [Lessons From Building It](#13-lessons-from-building-it)
14. [Old Installs](#14-old-installs)
15. [What It Costs](#15-what-it-costs)
16. [Troubleshooting](#16-troubleshooting)
17. [Sources](#17-sources)

---

## 1. Why Move Off GitHub Releases
GitHub Releases is an easy first home for an app's downloads. Three things can outgrow it:

- **A private source repository.** Installs that check a public repository's releases for updates stop working once the repository goes private.
- **Your own download page and update source.** Downloads and updates come from your own domain, so you can move the files later without changing what installs ask for.
- **One signed update list that your website checks first.** Your site checks every release before it offers it, rather than offering whatever lands on GitHub.

In the move this guide follows, cost wasn't the reason. The first was the private repository.

---

## 2. How It Fits Together
- **The bucket** holds the files. It's a Cloudflare R2 bucket, reached only through your own subdomain, such as `downloads.example.com`.
- **Each version gets its own folder,** `/[app]/[version]/`, and its files are never changed after they're uploaded.
- **A signed list** for each version names every file with its address, size, SHA-256 digest and own signature, plus the release notes. It's uploaded as `/[app]/[version]/manifest.json`, then, last of all, copied to `/[app]/latest.json`. So no install is offered a release that's only half uploaded.
- **The release script** builds the app, signs everything, checks the list reads back as an install would read it, uploads in that order, then tells your website a release is up.
- **Your website** reads `latest.json`, checks the signature and every file, and only then adds the release to its Download page and update address. Installed apps ask the website, never the bucket directly.

**The signed list** looks like this. `manifest` is the exact JSON text that was signed, kept as a string, and `sig` is an Ed25519 signature over a fixed prefix plus that text:

```json
{
  "manifest": "{\"version\":\"1.2.0\",\"minShellVersion\":\"1.0.0\",\"files\":[...]}",
  "sig": "base64 signature"
}
```

`minShellVersion` is the oldest installed core that can take this version as a quick update. Installs older than that are offered the full installer instead.

---

## 3. Make the Bucket and Its Download Address
These steps assume your domain's DNS is already on Cloudflare, as it was in this setup.

1. In the Cloudflare dashboard, go to **R2 object storage** and create a bucket. One bucket in the **Standard** storage class, with an automatic location, is enough.
2. Leave the **Public Development URL** (`r2.dev`) **off**. Cloudflare says it's for development only and rate-limited. Your own subdomain is the only way in.
3. Open the bucket's **Settings**, and under **Custom Domains** choose **Add**. Enter your subdomain, such as `downloads.[your domain]`, review the DNS record, and choose **Connect Domain**.
4. Wait for the status to show **Active**. Because the domain's DNS was on Cloudflare, Cloudflare added the DNS record and the certificate itself, and it went Active within minutes.

**Check it before uploading anything:** open `https://downloads.[your domain]/`. A **404** from R2 is a good sign. It proves the name resolves and reaches the bucket, which is still empty.

**If the subdomain doesn't resolve on your own PC right after connecting it,** your PC may still remember the earlier "doesn't exist" answer. A DNS-over-HTTPS lookup, such as Cloudflare's or Google's in a browser, shows whether it really resolves. In this setup it cleared on its own.

Cloudflare's docs say the domain must be a zone in the same Cloudflare account as the bucket. For a domain whose DNS is elsewhere, see Cloudflare's notes on a partial (CNAME) setup.

---

## 4. Make the Keys
A release needs two keys, plus the update-signing key in **Section 6**.

**An R2 API token for the release script:**
1. In the dashboard's sidebar, go to **Storage & databases** > **R2 Object Storage** > **Overview**. Scroll to the **Account Details** box on the right, and choose **Manage API Tokens** at its bottom.
2. Choose **Create Account API token**. An account token stays valid until it's revoked or expires. A user token stops working if that user leaves the account.
3. Give it **Object Read & Write**, limited to your one bucket. **It needs read as well as write:** the script looks at what's in the bucket before it writes anything.
4. Set an expiry, such as one year, and note the date.
5. Cloudflare shows the **Access Key ID** (32 characters) and **Secret Access Key** (64 characters) once. Save them straight away (**Section 5**). The script also needs the bucket's S3 endpoint, `https://[account id].r2.cloudflarestorage.com`. To get your account ID, click the person icon at the top right of the dashboard and choose **Copy account ID**. It's also in R2's **Account Details** box.

**A GitHub token that wakes your website** (optional, but releases show up sooner):
- A fine-grained personal access token on **the website's repository only**, with **Contents: read and write**. The script uses it to send a `repository_dispatch` event, which starts the website's release check.
- Without it, the website still finds the release on its next scheduled check (**Section 8**).

A third token, on the app's own repository, would let the script also make one last GitHub Release. It was skipped in this setup because the repository was going private.

---

## 5. Keep the Keys Off Your Disk
Keys are never written anywhere in plain text. On Windows, PowerShell's `Export-Clixml` encrypts each secure string with Windows DPAPI, so the file only decrypts for the same Windows account on the same PC.

**Keep that file on a removable drive,** beside the update-signing key. Without the drive plugged in, nothing can be published. If the drive is lost, this file is easy to replace: make new tokens and save them, and only then delete the old ones, so you always have one that works. The signing key is the one that can't be replaced without cost.

This script saves the keys, and refuses a key of the wrong length. In this setup the first key test failed with **401** because the secret had been pasted half-length, 32 of its 64 characters. `Read-Host -AsSecureString` shows one star per character, which is how the short paste was spotted.

```powershell
# Saves the release keys to a file only this Windows account on this PC can decrypt.
# Run it once, and again when a key is replaced:
#   .\save-release-keys.ps1 -KeyFile 'E:\release-keys.xml'
param([Parameter(Mandatory)][string]$KeyFile)

$ErrorActionPreference = 'Stop'
$ExpectedIdLength = 32       # what Cloudflare shows for an R2 Access Key ID
$ExpectedSecretLength = 64   # and for its Secret Access Key

function Get-PlainLength([securestring]$Secure) {
    $plain = [System.Net.NetworkCredential]::new('', $Secure).Password
    $plain.Length
}

# Read-Host -AsSecureString shows one star per character typed,
# so a half-pasted key is easy to spot.
$keys = [ordered]@{
    R2_ACCESS_KEY_ID     = Read-Host 'R2 Access Key ID' -AsSecureString
    R2_SECRET_ACCESS_KEY = Read-Host 'R2 Secret Access Key' -AsSecureString
    DISPATCH_TOKEN       = Read-Host 'GitHub token for the website' -AsSecureString
}

$typedIdLength = Get-PlainLength $keys.R2_ACCESS_KEY_ID
$typedSecretLength = Get-PlainLength $keys.R2_SECRET_ACCESS_KEY
if ($typedIdLength -ne $ExpectedIdLength) {
    throw "The Access Key ID is $typedIdLength characters, not $ExpectedIdLength." +
        ' Nothing was saved.'
}
if ($typedSecretLength -ne $ExpectedSecretLength) {
    throw "The secret is $typedSecretLength characters, not $ExpectedSecretLength." +
        ' It may have been pasted in part. Nothing was saved.'
}

# Export-Clixml encrypts each SecureString with Windows DPAPI for this account.
$keys | Export-Clixml -Path $KeyFile
Write-Host "Saved to $KeyFile."
```

**PowerShell variable names ignore case.** A first version of this script named both the expected length and the typed length `$SecretLength` and `$secretLength`. They were the same variable, so the check always passed. Give them clearly different names.

---

## 6. Make the Update-Signing Key
Installs only accept an update signed by the private half of this key. Their copy of the app carries the public half.

1. Run this once, with a path outside your repository, such as the same removable drive.
2. Put the public key it prints into the app, where its updater checks signatures.
3. **Make three copies of the private key the same day,** on three different devices:
   - one on the build PC, outside any repository or synced folder;
   - one on a removable drive or card;
   - one kept offline somewhere else.

   If the key is lost, installs can't accept another update; they need a fresh installer.
4. **Check each copy** with the check below.

```javascript
// Makes the update-signing key pair once. Run it with the private key's path,
// somewhere outside the repository, such as a removable drive:
//   node make-signing-key.mjs "E:\my-app-update-key.pem"
import { generateKeyPairSync } from "node:crypto";
import { existsSync, writeFileSync } from "node:fs";

const privateKeyPath = process.argv[2];
if (!privateKeyPath) {
  console.error("Give the path to write the private key to.");
  process.exit(1);
}
if (existsSync(privateKeyPath)) {
  // Replacing the key would stop every install from accepting updates.
  console.error(`${privateKeyPath} already exists. Nothing was written.`);
  process.exit(1);
}

const { privateKey, publicKey } = generateKeyPairSync("ed25519");
const privatePem = privateKey.export({ type: "pkcs8", format: "pem" });
// "wx" never overwrites an existing file.
writeFileSync(privateKeyPath, privatePem, { mode: 0o600, flag: "wx" });
console.log("Private key written. Make your three copies today; never commit it.");
console.log("Put this public key in the app, where its updater checks signatures:\n");
console.log(publicKey.export({ type: "spki", format: "pem" }));
```

```powershell
node make-signing-key.mjs "E:\my-app-update-key.pem"
```

**Check each copy.** Save the public key the first script printed in a file, such as `app-public-key.pem`, and run this once for each copy. It says whether the copy opens and whether it's the key the app trusts.

```javascript
// Checks that one copy of the update-signing key opens, and that it matches
// the public key the app carries. Run it once for each copy:
//   node check-signing-key.mjs "E:\my-app-update-key.pem" app-public-key.pem
import { createPrivateKey, createPublicKey } from "node:crypto";
import { readFileSync } from "node:fs";

const [copyPath, appPublicKeyPath] = process.argv.slice(2);
if (!copyPath || !appPublicKeyPath) {
  console.error("Give the key copy's path, then the app's public key file.");
  process.exit(1);
}

let privateKey;
try {
  privateKey = createPrivateKey(readFileSync(copyPath));
} catch (error) {
  console.error(`${copyPath} doesn't open as a private key: ${error.message}`);
  process.exit(1);
}

const pem = (key) => key.export({ type: "spki", format: "pem" });
const appPublicKey = createPublicKey(readFileSync(appPublicKeyPath));
if (pem(createPublicKey(privateKey)) !== pem(appPublicKey)) {
  console.error(`${copyPath} opens, but it isn't the key the app trusts.`);
  process.exit(1);
}
console.log(`${copyPath} opens and matches the app's public key.`);
```

```powershell
node check-signing-key.mjs "E:\my-app-update-key.pem" app-public-key.pem
```

- **Went well:** `... opens and matches the app's public key.` Check the next copy.
- **`doesn't open as a private key`:** that copy is damaged, or the path is wrong (`ENOENT` means no file there). Copy it again from one that works, and check again.
- **`opens, but it isn't the key the app trusts`:** that file is some other key. Don't keep it as a copy.
- **The window** can be closed once every copy has been checked.

**This isn't Windows code signing.** Code signing, with a certificate from a certificate authority, stops Windows warning about an unknown publisher. The update signature is your app's own check. In this setup the installer shipped without code signing, so Windows showed an unknown publisher, while the update signature was always checked.

### 6.1 If the key is lost
**Look for a copy first, by its name with any extension.** A backup can sit inside an archive, such as a `.zip` or `.rar`, where a search for `*.pem` won't find it. Search each drive in PowerShell, changing the path and the name to yours:

```powershell
$search = @{ Path = "D:\"; Filter = "*my-app-update-key*"; Recurse = $true; File = $true
    Force = $true; ErrorAction = "SilentlyContinue" }
(Get-ChildItem @search).FullName
```

- **Went well:** one full path per line. An archive shows as the archive itself; open it to check the key is inside, then check it (**Section 6**).
- **Nothing printed:** no file with that name on that drive. Search the other drives, and any other name you may have saved it under. Folders you can't read are skipped without a message.
- **The window** can be closed afterwards.

**If there's no copy, replace the key:**
1. **Record the old public key as retired.** Even with the private key gone, its public half is still in the app's code. Copy it into `tools/retired-update-keys.json`, a JSON list of PEM strings. Public halves aren't secret, so this file can be committed:
   ```json
   ["-----BEGIN PUBLIC KEY-----\n...\n-----END PUBLIC KEY-----\n"]
   ```
   The release script trusts these keys only to replace the bucket's `latest.json` (**Section 7.4**); installs never trust them. Without this, publishing stops: the bucket's `latest.json` was signed by the old key, and the release script won't replace a list it can't check.
2. **Make a new key pair** at a new path (the first script won't overwrite a key), and put the new public key in the app.
3. **Make the three copies the same day,** and check each one.
4. **Release a version carrying the new public key.** Installs of older versions can't accept an update signed by the new key, so their users download this version's installer once. Later updates work as before. Say so in the release notes and on the download page.
5. **If the release keys file was on the same drive,** make new tokens first, save them, and only then delete the old ones (**Section 5**).
6. **After any drive change, check the paths** the release script reads, such as `SIGNING_KEY_PATH` and the keys file. A new drive can get a different letter.

Replacing a key that wasn't lost works the same way, from step 1.

---

## 7. Build the Release Script
The script is plain Node.js 18 or newer, with **no packages**: Node's own `crypto` and `fetch` cover hashing, signing, and talking to the bucket. That keeps the release path free of other people's code.

It's in two files in your app's repository: `tools/release-lib.mjs`, with Blocks 1 to 5 below, and `tools/release.mjs`, Block 6.

### 7.1 Hashes and signatures (Block 1)
Each file's signature covers its **name, digest and version**, so a signed file can't be renamed, swapped, or offered as another version.

```javascript
// tools/release-lib.mjs: signing, the signed update list, and uploads to R2.
// Node 18 or newer, no packages: Node's own crypto and fetch.
import { createHash, createHmac, sign, verify } from "node:crypto";

// --- Block 1: hashes and signatures ------------------------------------------

// Every list signature starts with this text, so a signature made for one
// purpose can't be passed off as another. Use your own app's name.
export const LIST_SIGNATURE_PREFIX = "my-app-update-list\n";

export function sha256Hex(data) {
  return createHash("sha256").update(data).digest("hex");
}

// A file's signature covers its name, its digest and the version, so a
// signed file can't be renamed, swapped, or offered as another version.
function fileSignatureText(name, bytes, version) {
  return Buffer.from(`${name}\n${sha256Hex(bytes)}\n${version}`, "utf8");
}

export function signFile(name, bytes, version, privateKey) {
  const text = fileSignatureText(name, bytes, version);
  return sign(null, text, privateKey).toString("base64");
}

export function fileSignatureIsValid(name, bytes, version, signature, publicKey) {
  const text = fileSignatureText(name, bytes, version);
  return verify(null, text, publicKey, Buffer.from(signature, "base64"));
}
```

### 7.2 The signed list (Block 2)
The list keeps the exact text that was signed. An install checks the signature over that text first, and only then parses it.

```javascript
// --- Block 2: the signed list --------------------------------------------------

// files: [{ name, bytes }]
// downloadBase: e.g. "https://downloads.example.com/my-app"
export function buildManifest(release, privateKey) {
  const { version, files, downloadBase } = release;
  return {
    version,
    minShellVersion: release.minShellVersion,
    notes: release.notes,
    notesUrl: release.notesUrl,
    files: files.map(({ name, bytes }) => ({
      name,
      url: `${downloadBase}/${version}/${encodeURIComponent(name)}`,
      size: bytes.length,
      sha256: sha256Hex(bytes),
      signature: signFile(name, bytes, version, privateKey),
    })),
  };
}

// The list keeps the exact text that was signed. Readers check the
// signature over that text first, and only then parse it.
export function signEnvelope(manifest, privateKey) {
  const manifestText = JSON.stringify(manifest);
  const signed = Buffer.from(LIST_SIGNATURE_PREFIX + manifestText, "utf8");
  const sig = sign(null, signed, privateKey).toString("base64");
  return JSON.stringify({ manifest: manifestText, sig });
}

// Reads a list exactly as an install would.
// Throws a plain reason when an install wouldn't accept it.
export function readEnvelope(envelopeText, publicKey) {
  let envelope;
  try {
    envelope = JSON.parse(envelopeText);
  } catch {
    throw new Error("The update list isn't valid JSON.");
  }
  const { manifest, sig } = envelope;
  if (typeof manifest !== "string" || typeof sig !== "string") {
    throw new Error("The update list is missing its manifest or signature.");
  }
  const signed = Buffer.from(LIST_SIGNATURE_PREFIX + manifest, "utf8");
  if (!verify(null, signed, publicKey, Buffer.from(sig, "base64"))) {
    throw new Error("The update list's signature doesn't match the app's key.");
  }
  return JSON.parse(manifest);
}

// Reads a list signed by any of these keys: the current key first, then
// retired ones. Only the publish step uses this; installs trust one key.
export function readEnvelopeSignedByAny(envelopeText, publicKeys) {
  for (const publicKey of publicKeys) {
    try {
      return readEnvelope(envelopeText, publicKey);
    } catch (error) {
      if (!/signature doesn't match/.test(error.message)) throw error;
    }
  }
  throw new Error(
    "The update list isn't signed by this key or a retired one. " +
      "If the key was replaced, list the old public key as retired.",
  );
}

// Versions are plain numbers joined by dots: "1.10.0" is newer than "1.9.2".
export function compareVersions(a, b) {
  const partsA = a.split(".").map(Number);
  const partsB = b.split(".").map(Number);
  for (let i = 0; i < Math.max(partsA.length, partsB.length); i++) {
    const difference = (partsA[i] ?? 0) - (partsB[i] ?? 0);
    if (difference !== 0) return Math.sign(difference);
  }
  return 0;
}
```

### 7.3 Signing requests to the bucket (Block 3)
R2 speaks the S3 API, which needs every request signed with **AWS Signature Version 4**. For R2, the region is `auto`. This is the whole signer. It was checked against AWS's own Python library, `botocore`, including a file name with spaces and brackets.

```javascript
// --- Block 3: signing requests to the bucket (AWS Signature Version 4) ------

const SIGV4_ALGORITHM = "AWS4-HMAC-SHA256";
const R2_REGION = "auto"; // R2's region name for signing
const S3_SERVICE = "s3";

function hmac(key, text) {
  return createHmac("sha256", key).update(text, "utf8").digest();
}

// S3 wants each path segment encoded the strict RFC 3986 way, "/" kept.
function encodeSegment(segment) {
  return encodeURIComponent(segment).replace(
    /[!'()*]/g,
    (c) => "%" + c.charCodeAt(0).toString(16).toUpperCase(),
  );
}

function encodePath(path) {
  return path.split("/").map(encodeSegment).join("/");
}

// Returns the Authorization header for one request. headers must hold
// host, x-amz-date and x-amz-content-sha256. Every header given is signed.
export function sigV4Authorization(request) {
  const { method, path, accessKeyId, secretAccessKey } = request;
  const region = request.region ?? R2_REGION;
  const headers = Object.fromEntries(
    Object.entries(request.headers).map(([n, v]) => [n.toLowerCase(), v]),
  );
  const names = Object.keys(headers).sort();
  const canonicalHeaders = names
    .map((n) => `${n}:${String(headers[n]).trim().replace(/\s+/g, " ")}\n`)
    .join("");
  const signedHeaders = names.join(";");
  const canonicalRequest = [
    method,
    encodePath(path),
    "", // these requests have no query string
    canonicalHeaders,
    signedHeaders,
    headers["x-amz-content-sha256"],
  ].join("\n");

  const amzDate = headers["x-amz-date"]; // e.g. 20261205T120000Z
  const day = amzDate.slice(0, 8);
  const scope = `${day}/${region}/${S3_SERVICE}/aws4_request`;
  const stringToSign = [
    SIGV4_ALGORITHM, amzDate, scope, sha256Hex(canonicalRequest),
  ].join("\n");
  const dayKey = hmac("AWS4" + secretAccessKey, day);
  const signingKey = hmac(hmac(hmac(dayKey, region), S3_SERVICE), "aws4_request");
  const signature = createHmac("sha256", signingKey)
    .update(stringToSign, "utf8")
    .digest("hex");
  return `${SIGV4_ALGORITHM} Credential=${accessKeyId}/${scope}, ` +
    `SignedHeaders=${signedHeaders}, Signature=${signature}`;
}

function amzDateNow() {
  return new Date().toISOString().replace(/[-:]/g, "").replace(/\.\d{3}/, "");
}

// bucket: { endpoint, name, accessKeyId, secretAccessKey }
//   endpoint: "https://<account id>.r2.cloudflarestorage.com"
// Resolves { status, etag, body }; body is a Buffer for GET.
// A 404 or 412 isn't thrown: the caller decides what it means.
export async function bucketRequest(bucket, method, key, options = {}) {
  const body = options.body ?? Buffer.alloc(0);
  const url = new URL(bucket.endpoint);
  const path = `/${bucket.name}/${key}`;
  const headers = {
    ...options.headers,
    host: url.host,
    "x-amz-date": amzDateNow(),
    "x-amz-content-sha256": sha256Hex(body),
  };
  const authorization = sigV4Authorization({
    method,
    path,
    headers,
    accessKeyId: bucket.accessKeyId,
    secretAccessKey: bucket.secretAccessKey,
  });
  const { host, ...sendHeaders } = headers; // fetch sets Host itself
  const response = await fetch(new URL(encodePath(path), url), {
    method,
    headers: { ...sendHeaders, authorization },
    body: method === "PUT" ? body : undefined,
    redirect: "error",
  });
  if (response.status === 401 || response.status === 403) {
    await response.body?.cancel();
    throw new Error(
      `The bucket refused the key (${response.status}). ` +
        "Check the key ID and the whole 64-character secret.",
    );
  }
  let responseBody = null;
  if (method === "GET") responseBody = Buffer.from(await response.arrayBuffer());
  else await response.body?.cancel();
  const etag = response.headers.get("etag");
  return { status: response.status, etag, body: responseBody };
}
```

### 7.4 Publish in a safe order (Block 4)
This is the part that took the most fixing (**Section 13**). In order:

1. **Look before writing.** Every key of the version is read first. One that's already there must be this very file, or the whole upload stops.
2. **`latest.json` only moves forward,** and only from a list your key, or a key you retired, signs (**Section 6.1**).
3. **The files, then the version's list.** Each upload says `If-None-Match: *`, so the bucket itself refuses a second writer. R2 checks these conditions atomically.
4. **`latest.json` last,** and only if it's still what step 2 read (`If-Match` its ETag), so two runs can't put an older release back over a newer one.

Version files are cached for a year; `latest.json` is never cached. Because nothing is ever overwritten, running the same command again after any failure finishes the job.

```javascript
// --- Block 4: publishing in a safe order ---------------------------------------

const KEEP_FOREVER = "public, max-age=31536000, immutable"; // version files
const ALWAYS_RECHECK = "no-cache"; // latest.json changes with each release

// Reads one key. Resolves its bytes, or null when it isn't there.
async function readKey(bucket, key) {
  const result = await bucketRequest(bucket, "GET", key);
  if (result.status === 404) return null;
  if (result.status !== 200) {
    throw new Error(`Couldn't read ${key} (status ${result.status}).`);
  }
  return result;
}

async function putKey(bucket, key, bytes, headers) {
  const result = await bucketRequest(bucket, "PUT", key, { body: bytes, headers });
  if (result.status === 412) {
    throw new Error(`${key} changed while this ran. Check what's there, then run again.`);
  }
  if (result.status !== 200) {
    throw new Error(
      `Uploading ${key} failed (status ${result.status}). Run again to finish.`,
    );
  }
}

// release: { appFolder, version, files: [{ name, bytes, contentType }], envelopeText }
// Safe to run again after any failure: it puts only what's missing.
// trustedKeys: the current public key first, then any retired ones.
export async function publishRelease(bucket, release, trustedKeys, log = console.log) {
  const { appFolder, version, envelopeText } = release;
  const envelopeBytes = Buffer.from(envelopeText, "utf8");
  const uploads = [
    ...release.files,
    { name: "manifest.json", bytes: envelopeBytes, contentType: "application/json" },
  ].map((f) => ({ ...f, key: `${appFolder}/${version}/${f.name}` }));

  // 1. Look before writing: a key that's already there must be this very file.
  const missing = [];
  for (const upload of uploads) {
    const existing = await readKey(bucket, upload.key);
    if (!existing) missing.push(upload);
    else if (sha256Hex(existing.body) !== sha256Hex(upload.bytes)) {
      throw new Error(
        `${upload.key} is already in the bucket with different bytes. ` +
          "Release a new version number instead.",
      );
    }
  }

  // 2. latest.json only moves forward, and only from a list your key, or a
  //    key you retired, signs.
  const latestKey = `${appFolder}/latest.json`;
  const latest = await readKey(bucket, latestKey);
  let latestCondition = { "if-none-match": "*" }; // no latest.json yet
  if (latest) {
    const current = readEnvelopeSignedByAny(latest.body.toString("utf8"), trustedKeys);
    if (compareVersions(current.version, version) > 0) {
      throw new Error(
        `latest.json already names ${current.version}, newer than ${version}.`,
      );
    }
    latestCondition = { "if-match": latest.etag };
  }

  // 3. The files, then the version's list. If-None-Match: * has the bucket
  //    itself refuse a second writer.
  for (const upload of missing) {
    await putKey(bucket, upload.key, upload.bytes, {
      "content-type": upload.contentType,
      "cache-control": KEEP_FOREVER,
      "if-none-match": "*",
    });
    log(`put ${upload.key}`);
  }

  // 4. Last of all latest.json, and only if nobody changed it since step 2.
  if (latest && sha256Hex(latest.body) === sha256Hex(envelopeBytes)) {
    log(`Done already: ${latestKey} names ${version}.`);
    return;
  }
  await putKey(bucket, latestKey, envelopeBytes, {
    "content-type": "application/json",
    "cache-control": ALWAYS_RECHECK,
    ...latestCondition,
  });
  log(`put ${latestKey}: installs are offered ${version} now.`);
}
```

### 7.5 Wake the website, and keep secrets from other programs (Block 5)
GitHub answers a dispatch with **204**. And the installer compiler, the archiver and Docker get the environment *without* any key in it.

```javascript
// --- Block 5: waking the website, and keeping secrets from other programs ----

const GITHUB_API = "https://api.github.com";
const GITHUB_API_VERSION = "2022-11-28";

// Tells the website's repository a release is up. The token is a
// fine-grained one on that repository only, Contents: read and write.
export async function wakeWebsite(token, repository, apiBase = GITHUB_API) {
  const response = await fetch(`${apiBase}/repos/${repository}/dispatches`, {
    method: "POST",
    headers: {
      authorization: `Bearer ${token}`,
      accept: "application/vnd.github+json",
      "x-github-api-version": GITHUB_API_VERSION,
      "content-type": "application/json",
    },
    body: JSON.stringify({ event_type: "app-release" }),
  });
  if (response.status !== 204) {
    throw new Error(
      `GitHub didn't take the dispatch (status ${response.status}). ` +
        "The website still finds the release on its next scheduled check.",
    );
  }
}

const SECRET_VARIABLES = [
  "R2_ACCESS_KEY_ID", "R2_SECRET_ACCESS_KEY", "DISPATCH_TOKEN", "SIGNING_KEY_PATH",
];

// The environment to hand installer compilers, archivers and Docker.
export function environmentWithoutSecrets(environment = process.env) {
  const copy = { ...environment };
  for (const name of SECRET_VARIABLES) delete copy[name];
  return copy;
}
```

### 7.6 The release script (Block 6)
This ties it together. Your app's own build goes in `buildFiles`: here it's a `tools/build.mjs` of your own, which writes the files into `dist/[version]/`.

In order, it:
- refuses an unknown option, so a mistyped one never publishes something you didn't mean to;
- reads the version from `package.json`, and refuses unless `RELEASE_NOTES.md` starts with that version's section;
- with `--publish`, checks every setting it needs **before** it builds anything;
- **finishes a release instead of rebuilding it,** when an earlier run already uploaded part of this version: a rebuilt installer differs in its bytes, and the bucket would refuse it;
- builds, signs, and reads the list back exactly as an install would;
- uploads it (Block 4), then wakes the website.

```javascript
// tools/release.mjs: builds, signs and (with --publish) uploads one release.
//   node tools/release.mjs             build and sign into dist/<version>/
//   node tools/release.mjs --publish   also upload it and wake the website
import { createPrivateKey, createPublicKey } from "node:crypto";
import { execFileSync } from "node:child_process";
import { existsSync, readFileSync, writeFileSync } from "node:fs";
import {
  buildManifest, signEnvelope, readEnvelope, publishRelease, bucketRequest,
  wakeWebsite, environmentWithoutSecrets,
} from "./release-lib.mjs";

const KNOWN_OPTIONS = ["--publish"];
const APP_FOLDER = "my-app"; // the folder in the bucket
const DOWNLOAD_BASE = `https://downloads.example.com/${APP_FOLDER}`;
const NOTES_PAGE = "https://example.com/whats-new";
const WEBSITE_REPOSITORY = "your-name/your-website";
const MIN_SHELL_VERSION = "1.0.0"; // oldest installed core that can take this update
const RETIRED_KEYS_FILE = "tools/retired-update-keys.json"; // public halves only
const NEEDED_TO_PUBLISH = [
  "R2_ENDPOINT", "R2_BUCKET", "R2_ACCESS_KEY_ID", "R2_SECRET_ACCESS_KEY",
  "DISPATCH_TOKEN",
];

// Every refusal is one plain line, before anything is written.
function refuse(reason) {
  console.error(`Not released: ${reason}`);
  process.exit(1);
}

// The release notes file starts with this version's section: "## 1.2.0".
function notesForVersion(version) {
  const text = readFileSync("RELEASE_NOTES.md", "utf8").replace(/\r\n/g, "\n");
  const [first, ...rest] = text.split(/^## /m).filter((s) => s.trim());
  if (!first || !first.startsWith(version + "\n")) {
    refuse(`RELEASE_NOTES.md doesn't start with a "## ${version}" section.`);
  }
  return first.slice(version.length).trim();
}

// Your app's own build. It writes its files into dist/<version>/ and runs
// with no secrets in its environment. List the files it makes.
function buildFiles(version) {
  execFileSync(process.execPath, ["tools/build.mjs", version], {
    stdio: "inherit",
    env: environmentWithoutSecrets(),
  });
  return [
    { name: "My App Setup.exe", contentType: "application/octet-stream" },
    { name: `my-app-${version}.zip`, contentType: "application/zip" },
  ].map((f) => ({ ...f, bytes: readFileSync(`dist/${version}/${f.name}`) }));
}

// Public halves of keys this app signed with before, as a JSON list of PEM
// strings. Only the publish step trusts them, so it can replace a list the
// old key signed. Installs never do.
function retiredKeys() {
  if (!existsSync(RETIRED_KEYS_FILE)) return [];
  const pems = JSON.parse(readFileSync(RETIRED_KEYS_FILE, "utf8"));
  return pems.map((pem) => createPublicKey(pem));
}

// Has an earlier run already put any of this version in the bucket?
async function startedInBucket(bucket, version, files) {
  for (const { name } of files) {
    const head = await bucketRequest(bucket, "HEAD", `${APP_FOLDER}/${version}/${name}`);
    if (head.status === 200) return true;
  }
  return false;
}

async function main() {
  const unknown = process.argv.slice(2).filter((a) => !KNOWN_OPTIONS.includes(a));
  if (unknown.length) refuse(`${unknown[0]} isn't an option (${KNOWN_OPTIONS}).`);
  const publish = process.argv.includes("--publish");

  const { version } = JSON.parse(readFileSync("package.json", "utf8"));
  const notes = notesForVersion(version);
  if (!process.env.SIGNING_KEY_PATH) refuse("SIGNING_KEY_PATH isn't set.");
  const privateKey = createPrivateKey(readFileSync(process.env.SIGNING_KEY_PATH));
  const publicKey = createPublicKey(privateKey);
  const missing = NEEDED_TO_PUBLISH.filter((name) => !process.env[name]);
  if (publish && missing.length) refuse(`${missing.join(", ")} not set.`);

  const bucket = publish && {
    endpoint: process.env.R2_ENDPOINT,
    name: process.env.R2_BUCKET,
    accessKeyId: process.env.R2_ACCESS_KEY_ID,
    secretAccessKey: process.env.R2_SECRET_ACCESS_KEY,
  };
  const envelopePath = `dist/${version}/envelope.json`;

  // Finish, never rebuild: a rebuilt installer differs in its bytes, so a
  // version that's partly uploaded is finished from the files already built.
  let files, envelopeText;
  const earlier = existsSync(envelopePath) && readFileSync(envelopePath, "utf8");
  const earlierFiles = earlier && readEnvelope(earlier, publicKey).files;
  if (publish && earlierFiles && (await startedInBucket(bucket, version, earlierFiles))) {
    console.log(`${version} is partly uploaded: finishing it from dist/${version}/.`);
    envelopeText = earlier;
    files = earlierFiles.map(({ name }) => ({
      name,
      bytes: readFileSync(`dist/${version}/${name}`),
      contentType: name.endsWith(".zip") ? "application/zip" : "application/octet-stream",
    }));
  } else {
    files = buildFiles(version);
    const release = {
      version, files, notes, minShellVersion: MIN_SHELL_VERSION,
      notesUrl: `${NOTES_PAGE}#${version}`, downloadBase: DOWNLOAD_BASE,
    };
    envelopeText = signEnvelope(buildManifest(release, privateKey), privateKey);
    // Read it back exactly as an install would, before it goes anywhere.
    if (readEnvelope(envelopeText, publicKey).version !== version) {
      refuse("the signed list doesn't read back as this version.");
    }
    writeFileSync(envelopePath, envelopeText);
    console.log(`Built and signed ${version} in dist/${version}/.`);
  }
  if (!publish) return;

  await publishRelease(bucket, { appFolder: APP_FOLDER, version, files, envelopeText },
    [publicKey, ...retiredKeys()]);
  await wakeWebsite(process.env.DISPATCH_TOKEN, WEBSITE_REPOSITORY);
  console.log("The website was told; it checks the release before offering it.");
}

main().catch((error) => refuse(error.message));
```

**What the real build does inside `buildFiles`,** for an Electron app on Windows and Linux:
- **A clean stage copy.** It copies only what an install needs, by name, into `dist/[version]/stage`, and strips the comments from the app's code while keeping every line, so error reports still point at the right line.
- **A zip** of the stage, for quick updates.
- **The Windows installer,** compiled with Inno Setup from the stage copy, never from the working folder (**Section 13**).
- **A Linux AppImage,** built entirely in Docker so the Windows PC only needs Node and Docker. It's then started in a second container, as a normal user with a virtual display, and asked for the app's version. A file that doesn't start is never signed.

```powershell
node tools/release.mjs
node tools/release.mjs --publish
```

---

## 8. The Website's Side
Installed apps ask your website for updates, at an address such as `/api/updates/latest`. The website gets each release from the bucket, checks it, and serves it.

- **A switch in the website's settings** chooses where updates come from. Turned off, everything falls back to GitHub as before. That made the move easy to undo.
- **A release watcher** runs on a schedule and on the `repository_dispatch` from **Section 7.5**. It:
  - reads `latest.json` with no caching and no redirects;
  - checks the signature and its rules: a newer version, not on a never-serve list, a `minShellVersion` the site supports, notes of a sane size, and files only on the allowed download hosts;
  - downloads **every** file and checks its size, SHA-256 and signature;
  - commits the version into the site's list of releases, keeping the list's exact bytes. The next deploy then serves it.
- **A release that changes the app's core needs the site's support first.** Such a release needs a new installer, because a quick update can't replace the core. Its `minShellVersion` is then newer than before. The watcher refuses it until the website says it supports that version, and keeps serving the previous release meanwhile, so nothing breaks. So deploy the website's support for the new version first. The release goes through on the watcher's next check.
- **The Download page** offers the installer straight from the download address, with its size and a link to the notes, and no GitHub links. A **What's new** page shows each release's notes from its signed list.

A GitHub Actions workflow can start the watcher both ways. `repository_dispatch` only starts workflows whose file is on the default branch:

```yaml
on:
  schedule:
    - cron: "17 * * * *" # hourly, in case a dispatch is missed
  repository_dispatch:
    types: [app-release]
  workflow_dispatch:
```

---

## 9. Do a Release
A short PowerShell wrapper makes each release the same. It:
- checks the drive with the keys is plugged in;
- checks this is the `main` branch, with nothing uncommitted, and the same as what's pushed;
- shows the version, and waits for you to type it back;
- loads the keys into its own process only, runs the release script, and clears them afterwards, even when the release fails.

The real one also starts Docker Desktop if it isn't running, and waits up to 180 seconds for it.

```powershell
# Publishes a release from a clean, pushed main branch, with the keys loaded
# into this process only while the release script runs:
#   .\publish-release.ps1 -KeyFile 'E:\release-keys.xml' `
#       -SigningKey 'E:\my-app-update-key.pem'
param(
    [Parameter(Mandatory)][string]$KeyFile,
    [Parameter(Mandatory)][string]$SigningKey
)

$ErrorActionPreference = 'Stop'
$ReleaseBranch = 'main'

function Get-PlainText([securestring]$Secure) {
    [System.Net.NetworkCredential]::new('', $Secure).Password
}

function Assert-CleanPushedBranch {
    $branch = git rev-parse --abbrev-ref HEAD
    if ($branch -ne $ReleaseBranch) {
        throw "This is branch $branch, not $ReleaseBranch."
    }
    if (git status --porcelain) {
        throw 'There are uncommitted changes. Commit or put them away first.'
    }
    git fetch --quiet origin $ReleaseBranch
    if ($LASTEXITCODE -ne 0) {
        throw 'Could not reach the remote to check the branch is pushed.'
    }
    if ((git rev-parse HEAD) -ne (git rev-parse "origin/$ReleaseBranch")) {
        throw "This copy isn't the same as origin/$ReleaseBranch. Push or pull first."
    }
}

if (-not (Test-Path $KeyFile) -or -not (Test-Path $SigningKey)) {
    throw 'Plug in the drive that holds the keys.'
}
Assert-CleanPushedBranch

# Typing the version back catches releasing the wrong one.
$version = (Get-Content 'package.json' -Raw | ConvertFrom-Json).version
$typed = Read-Host "Type $version to publish it"
if ($typed -ne $version) {
    throw 'The version typed did not match. Nothing was published.'
}

$keys = Import-Clixml -Path $KeyFile
$names = @($keys.Keys) + 'SIGNING_KEY_PATH'
try {
    foreach ($name in $keys.Keys) {
        Set-Item -Path "Env:$name" -Value (Get-PlainText $keys[$name])
    }
    $env:SIGNING_KEY_PATH = $SigningKey
    node tools/release.mjs --publish
    if ($LASTEXITCODE -ne 0) {
        throw "The release script stopped (exit $LASTEXITCODE). Run this again."
    }
}
finally {
    # Clear the keys even when the release fails.
    foreach ($name in $names) {
        Remove-Item -Path "Env:$name" -ErrorAction SilentlyContinue
    }
}
```

**Start to finish:**
1. The code is ready and pushed, and the release notes are written.
2. Plug in the drive, and run the wrapper.
3. Check the files in the bucket with the website's own checking code. **Check that the bucket holds the build you tested.** From an empty bucket, `--publish` builds again (**Section 13**), so the uploaded bytes can differ from the build you tested. Compare the list's publish time with the release commit's time, and the file sizes with the ones you tested.
4. Deploy the website, so it serves the new version.

**If someone else runs the upload, name the exact build** in the steps you hand over, for example by the installer's size and the zip's SHA-256. Once, a build was replaced after the steps had gone out, and the replaced one was published by mistake.

**Running it again after it worked is safe.** In this setup, a second run printed that the version was "already on the site" and exited with an error, which read as a failure. The wrapper now checks the public `latest.json` first and says it's done already. Block 4 does the same.

---

## 10. Test Without the Real Bucket
- **The website's check script** tests the whole update path with keys made on the spot and a stand-in for the download host on the same machine.
- **The release script's test** runs the real script end to end against stand-ins on the same machine: a stand-in bucket, website and GitHub, and stand-in commands for the installer compiler, the archiver and Docker. Each stand-in command writes down what it was handed, so the test can prove no key reached it.
- **Only a test may point at a stand-in.** The real script accepts those addresses only when a test flag is set.
- **A read-only probe** checks the key can read the bucket, and lists which of a version's files are there, writing nothing.

The code in **Section 7** was tested the same way. A stand-in bucket on the same machine answered `If-None-Match` and `If-Match` as R2 does. The tests covered a fresh upload, a second run, a run stopped halfway and finished, a rebuilt file refused, `latest.json` never moving backward, and two runs racing.

---

## 11. Roll Back a Bad Release
This hasn't been rehearsed **(unsure)**.

Version files are never overwritten, so a bad release is handled by not serving it:
1. Add the version to the website's never-serve list, and redeploy. It drops off the Download page and the update address.
2. Point `latest.json` back at the previous version's list, or replace it with a fixed, newer release. No tool did this yet: it would be a hand upload, or a new option in the script.

Installs that already took the bad version keep it until a newer release ships.

---

## 12. Remove Old Releases

Every release adds a few hundred megabytes to the bucket (**Section 15**). Once older versions aren't needed, you can take them off the download host. Keep the live version, `latest.json`, and anything your website still offers.

**Archive first, then delete.** The setup this guide follows uses a prune script, run with the release keys from the removable drive (**Section 5**). In order, it:
1. checks the drive, the app's code, and the keys;
2. does a **dry run**: it lists each old version it would remove, such as `remove 1.2.0: 8 files, ~266 MB`, and marks the live version and `latest.json` as `keep`;
3. waits for you to type `yes`;
4. downloads each old version to a local archive folder, checks every file, and only then deletes it from the bucket.

- **Went well:** it ends with a line such as `Done: 8 of 8 older versions archived and deleted`.
- **The archive is now the only copy** of those versions. Back it up somewhere other than this PC. Eight versions came to about 2.1 GB.
- **The window:** keep it open until the script finishes; closing it partway leaves some versions archived but not yet deleted. Running it again picks up where it stopped.

### 12.1 Clear the cached copies

**Deleting files from R2 doesn't remove Cloudflare's cached copies.** Version files are served as cacheable for a year (**Section 7.4**). So any file someone downloaded before stays downloadable from Cloudflare's cache, while files nobody fetched answer **404**.

Purge just the old versions' folders:
1. In the Cloudflare dashboard, open your domain, then **Caching**, then **Configuration**.
2. Choose **Purge Cache**, then **Custom Purge**, then **Prefix**.
3. Enter one line for each old version's folder: the download host and path, with no `https://`, for example `downloads.example.com/my-app/1.2.0/`.
4. Purge.

**Purge Everything** works too, but it clears your whole site's cache, not just the old releases.

**Then spot-check one file from each old version,** in PowerShell:

```powershell
curl.exe -sI "https://downloads.example.com/my-app/1.2.0/my-app-1.2.0.zip"
```

- **Went well:** the first line is `HTTP/1.1 404 Not Found` (or `HTTP/2 404`), within seconds of the purge.
- **Still `200` or `206`, with `cf-cache-status: HIT`:** that copy is still cached. Check the prefix covers that file's folder exactly, and purge again.
- **Check the live version too:** one of its files should still answer `200`.
- **The window** can be closed afterwards.

---

## 13. Lessons From Building It
- **A late failure could force a new version number.** The first upload code could fail on the last file and leave a half-uploaded version. Files are never overwritten, and a rebuilt installer differs in its bytes, so the only way out was a new number. **Fix:** look at the bucket *before* building, and finish from the files already built.
- **But from an empty bucket, `--publish` builds again.** There's no "upload the folder I already checked" option, and the rebuilt installer differed by one byte from the checked one. So the checks were run again on what landed in the bucket.
- **Two runs at once could put an older `latest.json` back.** **Fix:** put it only if it's still what was read (`If-Match`), and only for a newer version.
- **The writer and the reader could drift apart.** **Fix:** the build reads its own list back with the same checks the installed app uses, and refuses a list an install wouldn't accept.
- **Early installers shipped private files.** They were compiled from the working folder, which held local notes and tool folders. **Fix:** compile from a clean copy staged by name. Also refuse links, missing files, and hidden files and folders: Inno Setup silently leaves hidden files out, and a copy of a hidden folder isn't hidden.
- **The site refused a release over a word.** The website scans every file of a release for terms it won't serve, and a word in a code comment tripped it. **Fix:** the app's own test holds every tracked file to the same list, and the website's matcher runs over the files before a build.
- **The notes' version broke on a reworded heading.** **Fix:** read the version from a fixed place in the heading.
- **Record the minimum shell version, don't type it.** It used to be a number someone had to remember to raise. Now the build records a hash of the core files and refuses to run while that record is stale.
- **On Windows, an update couldn't delete the old version.** The update failed with "EPERM, Permission denied" on a read-only JSON file, and the error named the old version's folder. The updater runs in the desktop app's main process, on Electron 44.5.1.
  - **The likely cause (unsure):** the updater copied a private folder into the new version, then removed the old copy with `fs.rmSync(..., { force: true })`, which stopped at the read-only file. Neither that exact call nor Electron's bundled Node version has been confirmed. Plain Node 24's `rmSync` does delete read-only files with `force`.
  - **What fixed it:** clearing the read-only attribute, after which the update went through. Have the updater do the same before it deletes. To unblock an install by hand, clear the flags in PowerShell:
    ```powershell
    Get-ChildItem -LiteralPath '<old version folder>' -Recurse -File -Force |
        ForEach-Object { $_.IsReadOnly = $false }
    ```
- **A failed flash drive lost the only known copy of the signing key.** A second backup had been planned but never made. The release keys file was on the same drive. Recovery took:
  - **a new key pair,** made with the key tool's replace option (the guide's `make-signing-key.mjs` refuses to overwrite a key, on purpose);
  - **a release carrying the new public key.** Installs of the older versions couldn't accept an update signed with the new key, so they had to download that release's installer once;
  - **new tokens** for the bucket and for waking the website, with the old ones deleted, saved into a new keys file;
  - **three copies** of the new signing key from then on, made the same day, each one checked.

  Then publishing stopped, safely: the bucket's `latest.json` was still signed by the old key, and the release script refused to replace a list it couldn't check. **Fix:** a list of retired public keys that only the publish step trusts (**Section 6.1**). A copy of the old key did turn up later, inside a password-protected archive that a search for `*.pem` had missed. **Search by name, with any extension.**
- **Small ones:**
  - Keep the notes the app shows and the notes the site shows in one file, copied byte for byte, and refuse to build when they differ.
  - Give every refusal one plain line, before anything is written.
  - Don't have tests depend on one Node version's exact URL encoding: Node 22 and 24 differ on characters such as `^` and `|`.

---

## 14. Old Installs
Installs of the old version still read GitHub Releases. Once the repository goes private, they stop getting updates.

- **Ship the new update source first.** Release a version whose updater reads your website, publish it on GitHub too, and only later make the repository private.
- **Tell everyone else to download the new installer** from your site. In this setup, that was accepted for installs too old to have been updated in time.

---

## 15. What It Costs
- **R2 doesn't charge for downloads** (egress), for any storage class.
- **The free tier** covers, each month: 10 GB-month of Standard storage, 1 million writes and lists (Class A), and 10 million reads (Class B).
- **Past that,** Standard storage is $0.015 per GB-month, plus $4.50 per million Class A and $0.36 per million Class B operations. Check Cloudflare's pricing page for current figures.

One release here was about 280 MB: a Windows installer of about 126 MB, a Linux AppImage of about 139 MB, and an update zip of about 13 MB. So keeping every version, the free 10 GB holds about 35 releases. The dashboard showed $0.00 billable after the first release.

---

## 16. Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| The bucket answers **401** to the first upload | The secret was pasted in part | Save the keys again; the secret is 64 characters (**Section 5**) |
| **403** from the bucket | The token can't read, or isn't on this bucket | Give it **Object Read & Write** on this bucket (**Section 4**) |
| The new subdomain doesn't resolve on your PC | Your PC remembers the earlier "doesn't exist" answer | Check with a DNS-over-HTTPS lookup; it clears on its own |
| `https://downloads.[your domain]/` shows **404** | The bucket is empty | Nothing to fix: the address works |
| A second `--publish` says the version is already there | The first run finished | Nothing to fix; Block 4 says "Done already" |
| "already in the bucket with different bytes" | A rebuild after part of the version was uploaded | Keep `dist/[version]/` from the first run, or release a new version number |
| "changed while this ran" | Another run moved `latest.json` meanwhile | Check what `latest.json` names, then run again |
| "isn't signed by this key or a retired one" | The signing key was replaced | List the old public key in `tools/retired-update-keys.json` (**Section 6.1**) |
| The website doesn't pick up a release | The dispatch failed, or the workflow isn't on the default branch | Wait for the scheduled check, or run the workflow by hand |
| Windows warns about an unknown publisher | The installer isn't code-signed | Expected until you have a code-signing certificate (**Section 6**) |
| Old installs aren't offered the update | They still read GitHub Releases | Point them at the new installer (**Section 14**) |

---

## 17. Sources

**Cloudflare R2**
- [R2 pricing](https://developers.cloudflare.com/r2/pricing/)
- [Public buckets and custom domains](https://developers.cloudflare.com/r2/buckets/public-buckets/)
- [S3 API compatibility, including conditional operations](https://developers.cloudflare.com/r2/api/s3/api/)
- [R2 API tokens](https://developers.cloudflare.com/r2/api/tokens/)

**GitHub**
- [Create a repository dispatch event](https://docs.github.com/en/rest/repos/repos#create-a-repository-dispatch-event)
- [Events that trigger workflows: repository_dispatch](https://docs.github.com/en/actions/writing-workflows/choosing-when-your-workflow-runs/events-that-trigger-workflows#repository_dispatch)

**Signing and keys**
- [AWS Signature Version 4 for S3 (header-based)](https://docs.aws.amazon.com/AmazonS3/latest/API/sig-v4-header-based-auth.html)
- [Node.js crypto: sign and verify](https://nodejs.org/api/crypto.html#cryptosignalgorithm-data-key-callback)
- [Export-Clixml](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/export-clixml)

**Building**
- [Inno Setup](https://jrsoftware.org/isinfo.php)
- [AppImage documentation](https://docs.appimage.org/)

<!-- guide:end -->

## ☕ Support the Project

If you find this project helpful and want to support further development by Fulllion Creative Works, consider leaving a tip!

* [Donate via PayPal](https://www.paypal.com/donate/?hosted_button_id=LCDZX75HR4CLC)
* [Support on Ko-fi](https://ko-fi.com/fulllion)

---
© 2026 Fulllion Creative Works. All rights reserved.
