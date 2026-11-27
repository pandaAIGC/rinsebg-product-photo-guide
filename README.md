# Free product-photo cutouts with RinseBg

Right-click a product photo. Remove the background on your computer. Use the web workspace when you need consistent batches.

[Install the free Chrome extension](https://chromewebstore.google.com/detail/free-background-remover-%E2%80%94/hcnecpjcleakgpihglomgmcomieeocka) · [Open RinseBg](https://rinsebg.com/)

This is a practical guide from RinseBg for independent sellers preparing product photos. It includes a reusable checklist and a SKU naming worksheet.

![Illustration of right-click background removal and batches of up to 10 images](cover.png)

*Promotional illustration; not an actual software screenshot or a cutout-quality benchmark.*

## Pick your workflow

| Your task | Start here | Where removal runs |
|---|---|---|
| Cut out one image from a web page or a local file | Free Chrome extension | Your computer |
| Give several photos consistent backgrounds, sizes and margins | Free web workspace | RinseBg server for removal; your browser for composition and export |
| Add background removal to your own backend workflow | Developer API, with an approved key | RinseBg server |

## One photo: right-click to cut out

1. Install the extension from its Chrome Web Store page.
2. Right-click an image you own or have permission to use and select **Remove background with RinseBg**. You can also open the extension's local workspace and choose a file.
3. Keep the local workspace open while processing completes, then review the transparent PNG.

The current store extension includes its model and processes one image at a time on your device. Local files can be processed offline after installation. No account, processing credits or watermark. Installation is larger than a typical extension because it includes the model; the first image takes extra initialization time.

If a website blocks image access, save an authorized copy and choose it in the local workspace. Fetching a web image can contact its original host; the extension does not upload it for background removal.

## A batch: make the photos consistent

1. Open [RinseBg](https://rinsebg.com/) and add up to 10 images.
2. Choose the background color, output dimensions and margins you need.
3. Start processing, inspect every result and download the files or ZIP.
4. For listing-pack exports, finish processing first, then use the pack controls to organize the derivatives by SKU.

The web tool is free, with no account or watermark. Website removal uploads images to RinseBg. Batches allow up to 100 image-processing attempts per hour per network/IP; single-image removal has no hourly quota. Both share a 10-request-per-minute anti-abuse limit. Limits can pause processing, so do not treat the web tool as an unlimited automation service.

## Useful files

- [Free illustrated starter kit: PDF, checklist and SKU worksheet](starter-kit/README.md)

- [Product-photo review checklist](product-photo-checklist.md)
- [Example SKU and photo naming worksheet](sku-photo-plan.csv)

The CSV is a planning example, not an import file for a marketplace or a RinseBg feature. Adjust it for your own catalog.

## Developer automation

The separate [RinseBg API](https://rinsebg.com/api/) accepts one image per request. Your backend can submit images sequentially to build a batch workflow within the documented limits. Keys require approval and successful processing uses credits. Online purchases are currently disabled; see the API page for access requests and current availability.

Keep API keys on your backend. This guide does not include or distribute the website backend, model weights or an npm SDK.

## Privacy and output checks

The extension processes locally. Website and API background removal use RinseBg servers. Server image bytes are processed in memory without retained image files; necessary security, account and usage records are separate. Read the [privacy policy](https://rinsebg.com/privacy/) for the details.

Review fine hair, transparent materials, shadows and low-contrast edges before publishing. Check each marketplace's current image rules. No tool can guarantee that every output meets a marketplace's requirements.

[Try the website](https://rinsebg.com/) · [Get the extension](https://chromewebstore.google.com/detail/free-background-remover-%E2%80%94/hcnecpjcleakgpihglomgmcomieeocka)

Product details checked November 27, 2026. Features and limits may change.
