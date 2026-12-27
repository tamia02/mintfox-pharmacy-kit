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
