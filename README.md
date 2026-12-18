# Cryptify --- Universal Text & File Encryption

Cryptify is a lightweight, browser-based tool for encrypting and
decrypting text and files. It uses the Web Crypto API, so processing
happens locally in the browser rather than uploading your content to a
server.

> **Important:** Cryptify can encrypt files of many formats as binary
> data. It can decrypt Cryptify packages created by this application; it
> is not a universal decoder for ciphertext produced by unrelated
> encryption software.

## Features

-   **Text encryption and decryption** --- protect messages, notes,
    snippets, and other text.
-   **File encryption and decryption** --- encrypt files such as PDFs,
    documents, images, audio, video, archives, source code, and other
    file types.
-   **Format preservation** --- file bytes are encrypted without
    interpreting or converting the file format. The original filename
    and MIME type are stored in the encrypted package and used when
    restoring the file.
-   **Strong authenticated encryption** --- AES-256-GCM.
-   **Password-based key derivation** --- PBKDF2 with SHA-256 and
    310,000 iterations.
-   **Fresh cryptographic values** --- a random salt and initialization
    vector are generated for each encryption operation.
-   **Local processing** --- no account or server upload is required.
-   **Convenient output** --- copy text output or download
    encrypted/decrypted results.

## Getting started

### Run the website

1.  Download or clone the project.
2.  Open the HTML file in a modern browser such as Chrome, Firefox, or
    Edge.
3.  If the browser blocks cryptographic features when opening the file
    directly, serve the folder over `localhost` or HTTPS.
4.  Choose **Text** or **Files**, then choose **Encrypt** or
    **Decrypt**.

The project is a standalone front-end page and does not require a
backend server, package installation, or build step.

### Encrypt text

1.  Select **Text** and **Encrypt**.
2.  Enter or paste your message.
3.  Create a passphrase of at least 12 characters.
4.  Select **Encrypt text**.
5.  Copy the encrypted JSON package or download it.

### Decrypt text

1.  Select **Text** and **Decrypt**.
2.  Paste the complete Cryptify JSON package.
3.  Enter the exact passphrase used during encryption.
4.  Select **Decrypt text**.
5.  Copy or save the restored text.

### Encrypt a file

1.  Select **Files** and **Encrypt**.
2.  Choose a file from your device.
3.  Create a passphrase of at least 12 characters.
4.  Select **Encrypt file**.
5.  Download the resulting `.cryptify` file.

The encrypted package contains the encrypted file bytes and the metadata
needed to restore the original filename and MIME type.

### Decrypt a file

1.  Select **Files** and **Decrypt**.
2.  Choose the `.cryptify` file created by Cryptify.
3.  Enter the original passphrase.
4.  Select **Decrypt file**.
5.  Download the restored file.

## Cryptography details

  -----------------------------------------------------------------------
  Component                           Configuration
  ----------------------------------- -----------------------------------
  Authenticated encryption            AES-256-GCM

  Key derivation                      PBKDF2

  Hash function                       SHA-256

  PBKDF2 iterations                   310,000

  Salt                                16 bytes, generated randomly per
                                      encryption

  Initialization vector (IV)          12 bytes, generated randomly per
                                      encryption

  Key length                          256 bits
  -----------------------------------------------------------------------

Cryptify derives an AES key from the user's passphrase and the random
salt. AES-GCM provides confidentiality and authentication: if the
encrypted content is modified or the wrong passphrase is supplied,
decryption fails.

### Output formats

-   **Encrypted text:** a JSON package containing the format/version
    identifiers, algorithm and KDF settings, salt, IV, and ciphertext,
    encoded for text storage.
-   **Encrypted file:** a binary `.cryptify` package containing a format
    marker, metadata length and metadata, salt, IV, and ciphertext.

Keep the complete output package unchanged. Do not remove fields,
truncate the file, or edit the encrypted data.

## Privacy and security notes

-   In the standalone application, the text, file contents, and
    passphrase are processed in the browser. The application does not
    need to upload them to a server.
-   Use a unique, strong passphrase. A long passphrase is preferable;
    consider using a reputable password manager to store it.
-   **There is no password reset or recovery mechanism.** If you lose
    the passphrase, the encrypted data cannot be recovered.
-   Keep a backup of important original files and encrypted packages.
-   Anyone who obtains both the encrypted package and its passphrase can
    decrypt the data.
-   Browser extensions, malware, compromised devices, or someone with
    access to an unlocked device may expose data. Local browser
    encryption does not protect against a compromised endpoint.
-   Encryption does not hide file size or all package metadata. The
    original filename and MIME type are stored in the encrypted file's
    metadata section in the current format.
-   This project has not been presented as independently audited or
    certified. Review and test it before relying on it for highly
    sensitive or business-critical data.

## Limitations

-   File processing currently reads the selected file into browser
    memory. Very large files may be slow or fail because of available
    memory.
-   Cryptify decrypts its own documented package format. It does not
    automatically identify or decrypt arbitrary encrypted files from
    other applications, algorithms, or password managers.
-   Text decryption expects a valid Cryptify JSON package.
-   The same passphrase used for encryption is required for decryption.
-   Use a modern browser with Web Crypto API support. Web Crypto
    generally requires a secure context, such as HTTPS or localhost.

## Technology

-   HTML
-   CSS
-   JavaScript
-   Web Crypto API

## Project structure

``` text
cryptify/
└── cryptify_universal.html   # Standalone application (rename to index.html if desired)
```

If you split the project into separate files later, keep the HTML, CSS,
and JavaScript together or update the references accordingly.

## Responsible use

Use Cryptify only to protect data you own or are authorized to handle.
Follow applicable laws, workplace policies, and data-handling
requirements.

## License

No license is specified in this project yet. Add a `LICENSE` file before
distributing or publishing it if you want to grant others explicit reuse
rights.
