# Changelog

All notable changes to King QR are recorded here.
This file keeps only the latest released version; the full history lives in the app's own Changelog popup (About → Changelog).

## [1.1.1] — 3 December 2026

**versionCode 3 · versionName 1.1.1**

### Added
- **Scan from gallery.** A Gallery button on the Scan screen opens Android's photo picker (no storage permission) and reads the code in the chosen picture, using ML Kit first and ZXing as backup, on the full image and a smaller copy. It also works when camera permission is denied, and shows "No QR code or barcode found in that picture" when nothing is readable.

### Fixed
- **Wrong code read from product labels.** When a QR code and one or more 1D barcodes were in the same frame, the scanner reported whichever ML Kit returned first, often the barcode number. It now prefers a 2D code (QR, Aztec, Data Matrix, PDF417) and, among equals, the one nearest the centre of the frame. If ML Kit sees only the barcode (the QR code is small, tilted or dense), ZXing now searches the same frame for a 2D code first, and the barcode is accepted only after about half a second without one. Example: an AGV helmet certificate now gives the `http://genuine.agv.com/?=CH603783RVX` link instead of a number.

- **Harder-to-read codes.** The camera now analyses 1920x1080 frames (was 640x480), ML Kit is set to every supported format, and when ML Kit finds nothing a ZXing decoder (TRY_HARDER, inverted and rotated codes) tries the frame. Detection runs off the main thread.

- **More code types recognised.** App links (whatsapp://, market://, tg:// and similar, opened with "Open in app"), crypto payment links (bitcoin:, ethereum: and others, "Open in wallet"), authenticator setup codes (otpauth://, shown as text and never opened), calendar events (VCALENDAR), MMS, bare email addresses and international phone numbers. Email codes in the MATMSG format now open a proper draft with recipient, subject and body (before, the raw text was used as the address). Unsafe schemes (javascript:, data:, file:, content:, intent:) are shown as text and never opened. Text containing spaces or line breaks is no longer treated as a link.

### Changed
- **Support / Contact** opens an email with the subject `King QR Support/Request - dd/MM/yyyy, h:mm:ss am/pm` and a body holding a greeting, a blank Description line and device details (app name, version and code, device, Android and API level, sent time). Subject and body are placed in the `mailto:` link and in the intent extras so Gmail fills them in.
- FAQ entry on reporting a bug describes the pre-filled email.
