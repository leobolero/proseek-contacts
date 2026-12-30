# Proseek Bio networking contact pages

Static GitHub Pages site for Leo Bolero and Michelle Hill.

## Publish
1. Upload the **contents** of this package (index.html, leo/, michelle/, contacts/, css/) to the root of your public GitHub repository.
2. In repository **Settings > Pages**, choose **Deploy from a branch**, **main**, **/(root)** and Save.
3. Visit `https://YOURUSERNAME.github.io/REPOSITORY/leo/` and `/michelle/`.
4. Test in a private/incognito browser and on both iPhone and Android before writing NFC tags.

## Finish before conference
- Replace the disabled LinkedIn and WhatsApp placeholders in each `index.html` with actual anchors once URLs are verified.
- Review both vCards; they intentionally omit phone numbers.
- Add a verified Proseek logo if desired; current masthead is text, not an official logo.
- Encode the final HTTPS page URLs into NTAG213 tags using NFC Tools.
- For QR fallback, generate QR codes from the final live URLs.

## Migration
Copy the files to the corporate GitHub repository later. The GitHub Pages URL will change, so keep this site active or rewrite NFC tags.

**Privacy:** All content in a public repository is public. Do not add private numbers or confidential material.

## Brand implementation
- Based on Proseek Bio Style Guide, Edition 01 2027, and December 2026 Copilot instructions.
- Uses official palette: #2B3990, #1B2466, #E8A091, #9B4232, #F4F5F8, #F5E3DC. No teal, gradients or shadows.
- Typography: Inter preferred, Arial fallback. For fully offline brand accuracy, add a licensed Inter WOFF2 asset locally and declare it with @font-face.
- The text label "Proseek Bio" is not a replacement for the official supplied logo. Insert an approved logo asset when available.
- The public pages contain contact information only; no research or clinical product claims.
- For review before publishing: claims to Jessica, Leo and Michelle; science to Michelle and Idris; anything for women to Michelle to flag.

## Logo update
The supplied official blue Proseek Bio logo is used on the white contact-card surface, as prescribed by the brand guide. The black and white alternatives are not needed.
