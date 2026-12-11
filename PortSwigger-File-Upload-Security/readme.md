<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0e75b6,50:00c4cc,100:8A2BE2&height=240&section=header&text=File%20Upload%20Vulnerabilities&fontSize=48&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=PortSwigger%20Labs%20%7C%20Complete%20Solutions%20%26%20Practical%20Notes&descSize=18&descAlignY=60&descColor=ccf2ff"/>

<img src="https://readme-typing-svg.herokuapp.com?font=Audiowide&size=20&duration=3000&pause=1000&color=00C4CC&center=true&vCenter=true&width=900&lines=7+Labs+Completed+%E2%9C%85;Step-by-Step+Walkthroughs+%F0%9F%93%9D;Burp+Suite+%7C+Repeater+%7C+Turbo+Intruder;Understand+the+Root+Cause.+Explain+the+Fix.+%F0%9F%94%90"/>

# 🔐 PortSwigger File Upload Vulnerabilities
### Complete Lab Solutions & Practical Notes

**7 Labs Completed · Step-by-Step Walkthroughs · Burp Suite**

[![Labs](https://img.shields.io/badge/Labs-7%2F7%20Solved-success?style=for-the-badge)](#-lab-progress)
[![Platform](https://img.shields.io/badge/Platform-PortSwigger%20Academy-orange?style=for-the-badge)](https://portswigger.net/web-security/all-labs#file-upload-vulnerabilities)
[![Tool](https://img.shields.io/badge/Tool-Burp%20Suite-blue?style=for-the-badge)](https://portswigger.net/burp)
[![Topic](https://img.shields.io/badge/Topic-File%20Upload%20Security-purple?style=for-the-badge)](#-what-is-a-file-upload-vulnerability)

**Author: Prince Roy**

</div>

---

## 📖 About These Notes

This README contains my step-by-step notes for all **7 File Upload Vulnerability labs** in PortSwigger Web Security Academy.

Each lab follows the same format:

| # | Section | # | Section |
|:-:|---|:-:|---|
| 1️⃣ | Lab Name | 6️⃣ | Burp Suite Tools Used |
| 2️⃣ | Objective | 7️⃣ | Detection Method |
| 3️⃣ | Vulnerability | 8️⃣ | Step-by-Step Solution & Exploitation Logic |
| 4️⃣ | Root Cause | 9️⃣ | Real-World Checklist |
| 5️⃣ | Payload / Test Input | 🔟 | Prevention |

> [!NOTE]
> The walkthroughs below are for the intentionally vulnerable PortSwigger labs only. The PHP proof-of-concept is deliberately limited to reading the lab's designated secret file.

## 🎯 What Is a File Upload Vulnerability?

> A file upload vulnerability occurs when an application does not properly validate, store, or serve files submitted by users. Depending on the server configuration and the weakness, the impact may include arbitrary file upload, stored XSS, sensitive file exposure, or remote code execution.

## 🧪 Lab Environment

| 🔧 Item | 📋 Details |
|---|---|
| **Platform** | PortSwigger Web Security Academy |
| **Tool** | Burp Suite Community / Professional |
| **Browser** | Any browser configured to use Burp Proxy |
| **Lab account** (where specified) | `wiener:peter` |
| **Lab target** | The unique lab instance launched from your own Academy account |

> [!IMPORTANT]
> Launch each lab first and use its own generated hostname. Do not substitute a real website or another user's lab instance.

---

## 🏆 Lab Progress

| # | Lab | Difficulty | Status |
|---:|---|:---:|:---:|
| 01 | [Remote code execution via web shell upload](#lab-01--remote-code-execution-via-web-shell-upload) | ![Apprentice](https://img.shields.io/badge/Apprentice-2ecc71?style=flat-square) | ✅ Solved |
| 02 | [Web shell upload via Content-Type restriction bypass](#lab-02--web-shell-upload-via-content-type-restriction-bypass) | ![Apprentice](https://img.shields.io/badge/Apprentice-2ecc71?style=flat-square) | ✅ Solved |
| 03 | [Web shell upload via path traversal](#lab-03--web-shell-upload-via-path-traversal) | ![Practitioner](https://img.shields.io/badge/Practitioner-FF6633?style=flat-square) | ✅ Solved |
| 04 | [Web shell upload via extension blacklist bypass](#lab-04--web-shell-upload-via-extension-blacklist-bypass) | ![Practitioner](https://img.shields.io/badge/Practitioner-FF6633?style=flat-square) | ✅ Solved |
| 05 | [Web shell upload via obfuscated file extension](#lab-05--web-shell-upload-via-obfuscated-file-extension) | ![Practitioner](https://img.shields.io/badge/Practitioner-FF6633?style=flat-square) | ✅ Solved |
| 06 | [Remote code execution via polyglot web shell upload](#lab-06--remote-code-execution-via-polyglot-web-shell-upload) | ![Practitioner](https://img.shields.io/badge/Practitioner-FF6633?style=flat-square) | ✅ Solved |
| 07 | [Web shell upload via race condition](#lab-07--web-shell-upload-via-race-condition) | ![Practitioner](https://img.shields.io/badge/Practitioner-FF6633?style=flat-square) | ✅ Solved |

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0e75b6,50:00c4cc,100:8A2BE2&height=4&section=header"/>

# 🧪 LAB 01 — Remote Code Execution via Web Shell Upload

![Difficulty](https://img.shields.io/badge/Difficulty-Apprentice-2ecc71?style=for-the-badge) [![Official Lab](https://img.shields.io/badge/Official%20Lab-Open%20PortSwigger-FF6633?style=for-the-badge)](https://portswigger.net/web-security/file-upload/lab-file-upload-remote-code-execution-via-web-shell-upload)

### 1️⃣ Lab Name
Remote code execution via web shell upload.

### 2️⃣ Objective
Upload a PHP web shell through the avatar upload function, execute it, and retrieve the lab's designated secret file.

### 3️⃣ Vulnerability
Unrestricted File Upload leading to Remote Code Execution (RCE).

### 4️⃣ Root Cause
The application does not validate uploaded files before saving them. It stores a PHP file in a web-accessible location where the server executes PHP.

### 5️⃣ Payload / Test Input

Create a file named `exploit.php` containing this lab-specific proof of concept:

```php
<?php echo file_get_contents('/home/carlos/secret'); ?>
```

### 6️⃣ Burp Suite Tools Used
- 🔹 Proxy — intercept the upload and file retrieval requests.
- 🔹 HTTP history — locate the relevant requests.
- 🔹 Repeater — replay the file retrieval request and inspect the response.

### 7️⃣ Detection Method
Upload a normal avatar first. Observe the request that retrieves it. Then test whether the application accepts a PHP file and whether requesting that uploaded file returns its executed output rather than its source code.

### 8️⃣ Step-by-Step Solution

1. Launch the lab and log in using `wiener:peter`.
2. Open Burp Suite and make sure your browser traffic passes through Proxy.
3. Visit the account page and upload an ordinary image as your avatar.
4. Return to the account page so the uploaded avatar is displayed.
5. In Burp, open **Proxy → HTTP history** and find the `GET` request for `/files/avatars/<your-image>`.
6. Send that GET request to **Repeater**. Keep it for the final verification.
7. Create `exploit.php` with the PHP proof-of-concept shown above.
8. Upload `exploit.php` using the avatar upload form.
9. In Repeater, change the image filename in the GET request to `exploit.php`.
10. Send the request. The response should contain the contents of the lab secret file.
11. Copy the returned secret and submit it in the lab banner to mark the lab as solved.

### 9️⃣ Real-World Checklist
- [ ] Does the server validate file content and extension?
- [ ] Can server-side script files be uploaded?
- [ ] Where are uploaded files stored?
- [ ] Is the upload directory executable?
- [ ] Is access to uploaded files properly controlled?

### 🔟 Prevention
- 🛡️ Use a strict server-side extension allow-list.
- 🛡️ Validate the actual file format and content.
- 🛡️ Store uploads outside the web root.
- 🛡️ Disable script execution in upload directories.
- 🛡️ Generate random server-side filenames.

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0e75b6,50:00c4cc,100:8A2BE2&height=4&section=header"/>

# 🧪 LAB 02 — Web Shell Upload via Content-Type Restriction Bypass

![Difficulty](https://img.shields.io/badge/Difficulty-Apprentice-2ecc71?style=for-the-badge) [![Official Lab](https://img.shields.io/badge/Official%20Lab-Open%20PortSwigger-FF6633?style=for-the-badge)](https://portswigger.net/web-security/file-upload/lab-file-upload-web-shell-upload-via-content-type-restriction-bypass)

### 1️⃣ Lab Name
Web shell upload via Content-Type restriction bypass.

### 2️⃣ Objective
Understand whether the upload control trusts a client-controlled MIME type.

### 3️⃣ Vulnerability
Flawed File Type Validation / Content-Type Validation Bypass.

### 4️⃣ Root Cause
The application checks the `Content-Type` value supplied in the multipart upload request instead of independently validating the actual file content.

### 5️⃣ Payload / Test Input

Create `exploit.php`:

```php
<?php echo file_get_contents('/home/carlos/secret'); ?>
```

The relevant multipart file-part header in the lab is changed to:

```http
Content-Type: image/jpeg
```

### 6️⃣ Burp Suite Tools Used
- 🔹 Proxy
- 🔹 HTTP history
- 🔹 Repeater

### 7️⃣ Detection Method
Attempt to upload the PHP file normally. If the application rejects it based on its MIME type, inspect the multipart request and determine whether the file-part `Content-Type` is trusted.

### 8️⃣ Step-by-Step Solution

1. Launch the lab and log in using `wiener:peter`.
2. Upload a normal image as your avatar.
3. In Burp **Proxy → HTTP history**, find the GET request for `/files/avatars/<your-image>` and send it to Repeater.
4. Create `exploit.php` using the lab-specific PHP proof-of-concept.
5. Try uploading `exploit.php` through the avatar form. Observe the message that only `image/jpeg` or `image/png` MIME types are accepted.
6. In HTTP history, locate the `POST /my-account/avatar` request.
7. Send the POST request to Repeater.
8. In the multipart section for the uploaded file, change its part-level `Content-Type` to `image/jpeg`. Keep the file content and filename as they are.
9. Send the modified request. The application should now accept the upload.
10. Return to the GET request in the other Repeater tab and change the requested filename to `exploit.php`.
11. Send the GET request. The response should contain the lab secret.
12. Submit the secret in the lab banner.

### 9️⃣ Real-World Checklist
- [ ] Is MIME type supplied by the client trusted?
- [ ] Does the server inspect file signatures?
- [ ] Is the actual file format validated?
- [ ] Are upload checks enforced server-side?
- [ ] Are different upload endpoints using the same validation?

### 🔟 Prevention
- 🛡️ Never trust the client-supplied MIME type by itself.
- 🛡️ Validate file signatures and parse the actual file format.
- 🛡️ Use a strict allow-list.
- 🛡️ Store uploaded files in a non-executable location.

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0e75b6,50:00c4cc,100:8A2BE2&height=4&section=header"/>

# 🧪 LAB 03 — Web Shell Upload via Path Traversal

![Difficulty](https://img.shields.io/badge/Difficulty-Practitioner-FF6633?style=for-the-badge) [![Official Lab](https://img.shields.io/badge/Official%20Lab-Open%20PortSwigger-FF6633?style=for-the-badge)](https://portswigger.net/web-security/file-upload/lab-file-upload-web-shell-upload-via-path-traversal)

### 1️⃣ Lab Name
Web shell upload via path traversal.

### 2️⃣ Objective
Upload a PHP file into a location where server-side execution is possible, despite the normal upload directory being configured not to execute user files.

### 3️⃣ Vulnerability
Path Traversal in the uploaded filename, combined with inconsistent execution rules between directories.

### 4️⃣ Root Cause
The application sanitizes or handles the uploaded filename incorrectly. A traversal sequence can influence the file's destination, moving it outside the directory where execution is disabled.

### 5️⃣ Payload / Test Input

PHP proof-of-concept:

```php
<?php echo file_get_contents('/home/carlos/secret'); ?>
```

Filename tests used in this lab:

```http
filename="../exploit.php"
```

Then URL-encode the slash:

```http
filename="..%2fexploit.php"
```

### 6️⃣ Burp Suite Tools Used
- 🔹 Proxy
- 🔹 HTTP history
- 🔹 Repeater

### 7️⃣ Detection Method
Upload a PHP file and request it from its normal upload location. In this lab, the PHP source is returned as plain text. This indicates that the normal upload directory is not executing PHP. Then inspect how the server handles path components in the multipart filename.

### 8️⃣ Step-by-Step Solution

1. Launch the lab and log in using `wiener:peter`.
2. Upload an ordinary image as your avatar.
3. In HTTP history, locate the GET request for `/files/avatars/<your-image>` and send it to Repeater.
4. Create `exploit.php` with the lab-specific PHP proof-of-concept.
5. Upload the PHP file normally.
6. Request `/files/avatars/exploit.php` using the saved GET request. Observe that the PHP source is returned as plain text rather than executed.
7. In HTTP history, locate the `POST /my-account/avatar` upload request and send it to Repeater.
8. In the multipart `Content-Disposition` header, change the filename to `../exploit.php`.
9. Send the request. Observe that the application strips the traversal sequence and reports a normal avatar path.
10. Modify the filename to use the URL-encoded slash:

```http
filename="..%2fexploit.php"
```

11. Send the request again. The response should now show a path containing `avatars/../exploit.php`, indicating that the encoded traversal was decoded later in processing.
12. Return to the account page. In HTTP history, locate the request for `/files/avatars/..%2fexploit.php`.
13. Inspect the response. The lab secret should be returned because the file has been placed one directory higher, where PHP execution is enabled.
14. Submit the secret in the lab banner.

### 9️⃣ Real-World Checklist
- [ ] Are uploaded filenames normalized safely?
- [ ] Are path separators removed or rejected?
- [ ] Is URL decoding performed before or after validation?
- [ ] Can a user influence the final storage path?
- [ ] Are execution rules consistent across directories?

### 🔟 Prevention
- 🛡️ Generate storage filenames server-side.
- 🛡️ Never use user-supplied filenames as filesystem paths.
- 🛡️ Canonicalize and validate the final storage path.
- 🛡️ Store files outside the web root.
- 🛡️ Disable execution throughout all user-uploaded file locations.

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0e75b6,50:00c4cc,100:8A2BE2&height=4&section=header"/>

# 🧪 LAB 04 — Web Shell Upload via Extension Blacklist Bypass

![Difficulty](https://img.shields.io/badge/Difficulty-Practitioner-FF6633?style=for-the-badge) [![Official Lab](https://img.shields.io/badge/Official%20Lab-Open%20PortSwigger-FF6633?style=for-the-badge)](https://portswigger.net/web-security/file-upload/lab-file-upload-web-shell-upload-via-extension-blacklist-bypass)

### 1️⃣ Lab Name
Web shell upload via extension blacklist bypass.

### 2️⃣ Objective
Understand how a weak server configuration and an incomplete extension blacklist can allow an uploaded script to execute.

### 3️⃣ Vulnerability
Insufficient Blacklisting of Dangerous File Extensions / Server Configuration Override.

### 4️⃣ Root Cause
The server uses Apache and permits an uploaded `.htaccess` file to modify how file extensions are interpreted. The blacklist blocks `.php`, but the attacker can configure another extension to be handled as PHP.

### 5️⃣ Payload / Test Input

PHP proof-of-concept:

```php
<?php echo file_get_contents('/home/carlos/secret'); ?>
```

Apache configuration content used in the lab:

```apache
AddType application/x-httpd-php .l33t
```

The lab uses two uploads: a configuration file and then the PHP file with the mapped extension.

### 6️⃣ Burp Suite Tools Used
- 🔹 Proxy
- 🔹 HTTP history
- 🔹 Repeater

### 7️⃣ Detection Method
Try uploading a PHP file and observe the rejection. Inspect response headers for server information. In this lab, the Apache configuration allows `.htaccess` in the upload directory to alter extension handling.

### 8️⃣ Step-by-Step Solution

1. Launch the lab and log in using `wiener:peter`.
2. Upload an ordinary avatar image.
3. In HTTP history, locate the GET request for `/files/avatars/<your-image>` and send it to Repeater.
4. Create `exploit.php` containing the lab-specific PHP proof-of-concept.
5. Attempt to upload `exploit.php`. Observe that the application rejects the `.php` extension.
6. In HTTP history, locate the `POST /my-account/avatar` request and inspect its response headers. The lab indicates an Apache server.
7. Send the upload POST request to Repeater.
8. In the multipart request, change the uploaded filename to `.htaccess`.
9. Change the file-part Content-Type to `text/plain`.
10. Replace the file content with this Apache directive:

```apache
AddType application/x-httpd-php .l33t
```

11. Send the request. The `.htaccess` file should be accepted.
12. Return to the original upload request for `exploit.php`.
13. Change its filename to `exploit.l33t` and send the request again.
14. The file should now be accepted because the blacklist blocks `.php`, not `.l33t`.
15. In the GET request tab, request `/files/avatars/exploit.l33t`.
16. The server should execute the file as PHP and return the lab secret.
17. Submit the secret in the lab banner.

### 9️⃣ Real-World Checklist
- [ ] Is the application using an extension blacklist?
- [ ] Can users upload server configuration files?
- [ ] Is `.htaccess` permitted in upload directories?
- [ ] Can uploaded configuration change script handlers?
- [ ] Are server configuration files protected from user control?

### 🔟 Prevention
- 🛡️ Use an allow-list of permitted file types.
- 🛡️ Block server configuration files such as `.htaccess`.
- 🛡️ Disable configuration overrides in upload directories.
- 🛡️ Store uploads outside the web root.
- 🛡️ Prevent execution of all user-uploaded content.

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0e75b6,50:00c4cc,100:8A2BE2&height=4&section=header"/>

# 🧪 LAB 05 — Web Shell Upload via Obfuscated File Extension

![Difficulty](https://img.shields.io/badge/Difficulty-Practitioner-FF6633?style=for-the-badge) [![Official Lab](https://img.shields.io/badge/Official%20Lab-Open%20PortSwigger-FF6633?style=for-the-badge)](https://portswigger.net/web-security/file-upload/lab-file-upload-web-shell-upload-via-obfuscated-file-extension)

### 1️⃣ Lab Name
Web shell upload via obfuscated file extension.

### 2️⃣ Objective
Understand how inconsistent filename parsing and null-byte handling can bypass a file-extension check.

### 3️⃣ Vulnerability
File Extension Validation Bypass / Null Byte Filename Obfuscation.

### 4️⃣ Root Cause
The application and underlying file-handling components interpret the filename differently. The validation logic sees an allowed image extension, while a later component treats the filename as ending earlier.

### 5️⃣ Payload / Test Input

PHP proof-of-concept:

```php
<?php echo file_get_contents('/home/carlos/secret'); ?>
```

Lab filename value:

```http
filename="exploit.php%00.jpg"
```

### 6️⃣ Burp Suite Tools Used
- 🔹 Proxy
- 🔹 HTTP history
- 🔹 Repeater

### 7️⃣ Detection Method
Attempt to upload a PHP file and observe the extension rejection. Inspect how the server processes encoded characters in the multipart filename and compare the filename shown in the response with the filename supplied.

### 8️⃣ Step-by-Step Solution

1. Launch the lab and log in using `wiener:peter`.
2. Upload an ordinary image as your avatar.
3. In HTTP history, locate the GET request for `/files/avatars/<your-image>` and send it to Repeater.
4. Create `exploit.php` with the lab-specific PHP proof-of-concept.
5. Attempt to upload the PHP file. Observe that the application permits only JPG and PNG files.
6. In HTTP history, locate the `POST /my-account/avatar` request and send it to Repeater.
7. In the multipart `Content-Disposition` header, modify the filename to:

```http
filename="exploit.php%00.jpg"
```

8. Send the request.
9. Observe that the response refers to the file as `exploit.php`, indicating that the null byte and trailing image extension have been handled differently by the server components.
10. In the saved GET request, change the path to request `/files/avatars/exploit.php`.
11. Send the request. The lab secret should be returned.
12. Submit the secret in the lab banner.

### 9️⃣ Real-World Checklist
- [ ] Are filenames decoded consistently?
- [ ] Does validation occur after canonicalization?
- [ ] Are null bytes rejected?
- [ ] Do multiple components interpret filenames differently?
- [ ] Are extension checks based on the final stored filename?

### 🔟 Prevention
- 🛡️ Reject null bytes and invalid filename characters.
- 🛡️ Decode and normalize input once, before validation.
- 🛡️ Use server-generated filenames.
- 🛡️ Validate the final file type from its content.
- 🛡️ Avoid relying on filename extensions alone.

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0e75b6,50:00c4cc,100:8A2BE2&height=4&section=header"/>

# 🧪 LAB 06 — Remote Code Execution via Polyglot Web Shell Upload

![Difficulty](https://img.shields.io/badge/Difficulty-Practitioner-FF6633?style=for-the-badge) [![Official Lab](https://img.shields.io/badge/Official%20Lab-Open%20PortSwigger-FF6633?style=for-the-badge)](https://portswigger.net/web-security/file-upload/lab-file-upload-remote-code-execution-via-polyglot-web-shell-upload)

### 1️⃣ Lab Name
Remote code execution via polyglot web shell upload.

### 2️⃣ Objective
Upload a file that passes image-content validation while also containing PHP code that executes when the server processes it as PHP.

### 3️⃣ Vulnerability
Flawed File Content Validation / Polyglot File Upload.

### 4️⃣ Root Cause
The application verifies that the upload is a genuine image, but does not prevent server-side code from being embedded in image metadata. The uploaded file is then stored with a PHP extension in an executable location.

### 5️⃣ Payload / Test Input

PHP proof-of-concept:

```php
<?php echo 'START ' . file_get_contents('/home/carlos/secret') . ' END'; ?>
```

The lab uses ExifTool to add the PHP code to an image's metadata.

### 6️⃣ Burp Suite Tools Used
- 🔹 Proxy
- 🔹 HTTP history
- 🔹 Repeater
- 🔹 ExifTool

### 7️⃣ Detection Method
Try uploading a PHP file directly. The application rejects it because it is not a genuine image. Then assess whether image metadata is preserved and whether the server executes uploaded files based on their filename extension.

### 8️⃣ Step-by-Step Solution

1. Launch the lab and log in using `wiener:peter`.
2. Create `exploit.php` containing the PHP proof-of-concept shown above.
3. Attempt to upload it as your avatar. Observe that the server rejects files that are not images.
4. Obtain a normal JPG image for the lab.
5. Use ExifTool to add the PHP code to the image's Comment metadata and save the output with a `.php` extension:

```bash
exiftool -Comment="<?php echo 'START ' . file_get_contents('/home/carlos/secret') . ' END'; ?>" YOUR-IMAGE.jpg -o polyglot.php
```

6. Upload `polyglot.php` as your avatar.
7. Return to the account page so the uploaded avatar is requested by the browser.
8. In Burp HTTP history, locate the request for `/files/avatars/polyglot.php`.
9. Inspect the response in Burp. Use the response search feature to find the marker `START`.
10. Read the content between `START` and `END`. This should be the lab's secret.
11. Submit the secret in the lab banner.

### 9️⃣ Real-World Checklist
- [ ] Does the application validate the actual file format?
- [ ] Are metadata fields retained during upload processing?
- [ ] Is the file extension trusted after content validation?
- [ ] Can uploaded files be executed by the server?
- [ ] Are image-processing libraries and file parsers kept updated?

### 🔟 Prevention
- 🛡️ Re-encode images using a trusted image-processing library.
- 🛡️ Strip unnecessary metadata.
- 🛡️ Validate file structure and content, not just signatures.
- 🛡️ Generate server-side filenames and extensions.
- 🛡️ Store files outside executable web directories.
- 🛡️ Never execute user-uploaded files.

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0e75b6,50:00c4cc,100:8A2BE2&height=4&section=header"/>

# 🧪 LAB 07 — Web Shell Upload via Race Condition

![Difficulty](https://img.shields.io/badge/Difficulty-Practitioner-FF6633?style=for-the-badge) [![Official Lab](https://img.shields.io/badge/Official%20Lab-Open%20PortSwigger-FF6633?style=for-the-badge)](https://portswigger.net/web-security/file-upload/lab-file-upload-web-shell-upload-via-race-condition)

### 1️⃣ Lab Name
Web shell upload via race condition.

### 2️⃣ Objective
Exploit the short time window between uploading a file and the application's validation/deletion process.

### 3️⃣ Vulnerability
Race Condition in File Upload Processing.

### 4️⃣ Root Cause
The application first moves the uploaded file into a web-accessible directory. It validates the file afterward and deletes it if validation fails. During the interval before deletion, the file may be requested and executed.

### 5️⃣ Payload / Test Input

PHP proof-of-concept:

```php
<?php echo file_get_contents('/home/carlos/secret'); ?>
```

Two requests are needed:
- POST upload request containing `exploit.php`.
- GET request attempting to retrieve `exploit.php` immediately after upload.

### 6️⃣ Burp Suite Tools Used
- 🔹 Proxy
- 🔹 HTTP history
- 🔹 Repeater
- 🔹 Turbo Intruder (for the rapid request sequence)

### 7️⃣ Detection Method
Observe whether the application temporarily places an uploaded file in an accessible directory before validation completes. A file that is subsequently rejected or deleted may still be accessible during a brief interval.

### 8️⃣ Step-by-Step Solution

1. Launch the lab and log in using `wiener:peter`.
2. Upload an ordinary image as your avatar and return to the account page.
3. In Burp HTTP history, locate the GET request for `/files/avatars/<your-image>`. Keep this request as a reference for the retrieval path.
4. Create `exploit.php` containing the lab-specific PHP proof-of-concept.
5. Locate the `POST /my-account/avatar` request used for uploading the avatar. Send it to Repeater or copy it for the Turbo Intruder sequence.
6. Prepare the upload request so it contains `exploit.php`.
7. Prepare a GET request for `/files/avatars/exploit.php`.
8. In Turbo Intruder, create a request sequence that sends the upload POST and immediately follows it with several GET requests for the uploaded PHP file.
9. Use the request editor to insert the complete POST upload request and the GET retrieval request into the script's designated request placeholders. Use the official lab guidance for the Turbo Intruder template and ensure the GET request is properly terminated.
10. Run the attack against your own lab instance.
11. Review the results. Some GET requests should return HTTP 200 with the secret in the response because they arrived after the file was temporarily stored but before it was deleted.
12. Extract the secret from a successful response and submit it in the lab banner.

**Why the race works:** The vulnerable processing sequence is effectively:

```text
Receive uploaded file
        ↓
Move file to public avatar directory
        ↓
Run validation
        ↓
If validation fails, delete file
```

The GET request can win the timing race and access the file between the move and deletion operations.

### 9️⃣ Real-World Checklist
- [ ] Is the file stored publicly before validation finishes?
- [ ] Is validation performed before permanent storage?
- [ ] Can another request access a temporary file?
- [ ] Are temporary names predictable?
- [ ] Are upload processing and cleanup atomic?
- [ ] Can concurrent requests access the same upload?

### 🔟 Prevention
- 🛡️ Validate files before making them publicly accessible.
- 🛡️ Store uploads in a private temporary location.
- 🛡️ Use atomic promotion after successful validation.
- 🛡️ Ensure untrusted files cannot execute.
- 🛡️ Use safe, unpredictable temporary names.
- 🛡️ Design cleanup and validation so concurrent requests cannot access untrusted files.

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0e75b6,50:00c4cc,100:8A2BE2&height=4&section=header"/>

## 🧰 Common Burp Suite Workflow

1. Configure the browser to proxy traffic through Burp.
2. Open **Proxy → HTTP history**.
3. Perform one normal upload to establish a baseline.
4. Identify the upload POST request and file retrieval GET request.
5. Send the relevant requests to Repeater.
6. Change one variable at a time and compare the responses.
7. Record the exact behavior, response status, and evidence.
8. Verify the lab objective and document the root cause.

## 🧠 File Upload Master Checklist

### 📤 Upload validation
- [ ] Extension allow-list
- [ ] MIME type validation
- [ ] File signature / magic-byte validation
- [ ] Actual file-format parsing
- [ ] Filename normalization
- [ ] Null-byte handling
- [ ] Path traversal protection
- [ ] File size and quota restrictions

### 🗄️ Storage and execution
- [ ] Upload directory outside web root
- [ ] Server-side generated filenames
- [ ] No script execution in upload directories
- [ ] Access control on uploaded files
- [ ] Safe download response headers
- [ ] Temporary files inaccessible to other requests
- [ ] Atomic validation and storage workflow

### ⚙️ Processing
- [ ] Image/document parser security
- [ ] Metadata handling
- [ ] Race-condition resistance
- [ ] Safe file conversion
- [ ] Logging and monitoring

## 🎤 Interview Quick Revision

| ❓ Question | ✅ Short answer |
|---|---|
| What is a file upload vulnerability? | A flaw in how an application validates, stores, or serves user-uploaded files. |
| What is a web shell? | A server-side script that can be accessed through HTTP to perform actions on the server. |
| Why is MIME validation alone weak? | The client controls the multipart Content-Type value, so it cannot prove the actual file format. |
| What is a magic byte? | A characteristic byte sequence used to identify a file format. |
| What is a polyglot file? | A file crafted to be interpreted as more than one format by different parsers. |
| What is a file upload race condition? | A timing flaw where a file is accessible before validation or cleanup has completed. |
| Does every file upload flaw lead to RCE? | No. Impact depends on storage location, execution configuration, file processing, and access controls. |
| How do you prevent upload vulnerabilities? | Layered server-side validation, generated filenames, private non-executable storage, access control, and safe processing. |

## 🔐 Key Takeaways

> [!TIP]
> - Never trust a filename or MIME type supplied by the client.
> - Validate the actual file content on the server.
> - A secure upload process must consider both validation and storage.
> - A file that is stored safely may still create risk when served to browsers or processed by parsers.
> - A successful upload does not automatically mean RCE; execution depends on server configuration.
> - Race conditions can undermine validation when files become accessible too early.

## 📚 Official References

- 🔗 [PortSwigger — File Upload Vulnerabilities](https://portswigger.net/web-security/file-upload)
- 🔗 [PortSwigger — All File Upload Labs](https://portswigger.net/web-security/all-labs#file-upload-vulnerabilities)
- 🔗 [PortSwigger — File Upload Learning Path](https://portswigger.net/web-security/learning-paths/file-upload-vulnerabilities)
- 🔗 [Burp Suite Documentation](https://portswigger.net/burp/documentation)
- 🔗 [ExifTool Documentation](https://exiftool.org/)

## ⚖️ Responsible Testing

> [!WARNING]
> These walkthroughs are written for PortSwigger's deliberately vulnerable lab environments. Use the techniques only in those labs, systems you own, or environments where you have explicit authorization. Do not upload web shells or attempt to access files on real systems without written permission.

## 👨‍💻 Author

**Prince Gautam**  
Cybersecurity Learner | Web Application Security | Vulnerability Assessment & Penetration Testing

[![GitHub](https://img.shields.io/badge/GitHub-CyberPrince--hub-8A2BE2?style=for-the-badge&logo=github&logoColor=white)](https://github.com/CyberPrince-hub/)

---

<div align="center">

**Understand the root cause. Reproduce the issue safely. Explain the fix.**

### 7 / 7 File Upload Labs — Completed ✅

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:8A2BE2,50:00c4cc,100:0e75b6&height=130&section=footer"/>

</div>
