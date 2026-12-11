# Victorian Electricity Plan Comparison

A mobile-friendly comparison page for 25 electricity offers in the Powercor network. Enter your own annual quotes and optional usage, solar, battery, and tariff assumptions to compare estimates.

## Privacy

The public page contains no personal bill, account details, address, NMI, or bill-derived defaults. A PDF you select is read in your browser using the locally hosted PDF.js library; the PDF and extracted text are not sent anywhere for comparison. The values it reads are placed into the page inputs for you to review and are not saved by the page.

Saving a bill is optional. If you expand **Save a copy in my private GitHub repository**, enter a fine-grained token scoped to the private `Energy-Plan` repository with **Contents: Read and write**, and press the save button, the original PDF is sent directly to GitHub. The token is held only in page memory and cleared after the upload attempt. Files in that repository are visible to people with repository access and remain in Git history; remove old history separately if you need to erase a bill completely. Never put a token in this public repository or in chat.

Quote entries remain in the browser's local storage on the device you use. The page does not upload those entries.

## Offer data

The offer list was captured from Victorian Energy Compare on 10 December 2026. Offers, prices, and terms can change; check current retailer details before switching. Annual quotes are blank so each visitor can enter their own.

## Publish with GitHub Pages

In the repository, open **Settings → Pages**, choose **Deploy from a branch**, select **main** and **/(root)**, then save. The page will be available at the repository's GitHub Pages URL.
