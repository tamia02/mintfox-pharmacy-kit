# Pharmacy stock checklist and sample CSV

Use this [example spreadsheet](stock-example.csv) to practice preparing an inventory update in [MintFox](https://mintfox.tech/). The single cotton row is fictional. Never put real inventory, pharmacy credentials or patient information in this public repository.

## Check the file before import

- [ ] Save a private backup of your draft. In MintFox, confirming an import replaces the draft.
- [ ] Keep the first line unchanged. Save the file as UTF-8 CSV, under 4 MB.
- [ ] Keep batch numbers as text to preserve leading zeroes. Use YYYY-MM for expiry.
- [ ] Use separate rows for different packs or batches. Count packs consistently. Five 50 g packs means quantity 5, not 250.
- [ ] Compare the total quantity for a sample item with a physical count. Replace the sample data before publishing.

| Column | Example | Check |
| --- | --- | --- |
| medicine | Cotton | Exact product name |
| pack | 50 g | Unit per pack |
| batch | A1 | Batch identifier |
| expiry | 2030-01 | Year and month |
| quantity | 5 | Number of packs |
| mrp | 40 | MRP per pack |
| ptr | 25 | Purchase price |
| ptc | 35 | Customer price |

## Check the public page

- [ ] Review the visible fields before publishing. Hospital mode also publishes purchase and customer prices.
- [ ] Scan the counter QR while signed out. Check one available item and one sold-out item.
- [ ] Repeat after a stock change. See the [QR and CSV walkthrough](https://mintfox.tech/medical-store-qr-code/) for a worked example.

## हिंदी में चेकलिस्ट

- [ ] पहले पुरानी लिस्ट की कॉपी अपने पास रखें। नई CSV डालने से ड्राफ्ट बदल जाएगा।
- [ ] पैक का साइज़ और पैकेट की संख्या अलग रखें। सैंपल हटाकर सही स्टॉक भरें।
- [ ] पब्लिश करने के बाद दूसरे फ़ोन से QR स्कैन करके मात्रा मिलाएँ।

[मेडिकल स्टोर की वेबसाइट बनाने की हिंदी गाइड](https://mintfox.tech/medical-store-website-kaise-banaye/)

## Counter test before opening

Use the fictional cotton example on paper. Do not create a fictitious sale in a live register.

| Check | Starting value | Expected after selling two packs |
| --- | --- | --- |
| Cotton 50 g | 5 packs | 3 packs |
| Sales at ₹40 per pack | ₹0 | ₹80 |
| Address printed on the counter QR | Your public store URL | Same URL |

1. Check the unit and batch against the [stock management example](https://mintfox.tech/pharmacy-software/). A pack of 50 g counts as one pack.
2. Use the [barcode billing walkthrough](https://mintfox.tech/pharmacy-billing-software/) to distinguish a product barcode from a counter QR. If the count differs, check the unit and transaction history before recording another sale.
3. Open the [sample store website](https://mintfox.tech/medical-store-website/) from a signed-out phone. On your own site, verify the public address, contact details and published stock after a real transaction.

For clinics, dentists and labs, use the [multilingual reception checklist and sample fee sheet](reception.md).
