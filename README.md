# EtakOCR Live Google Drive Receipt Portal (Zero-Data Public GitHub Pages)

A **zero-data** public GitHub Pages web app for viewing Hong Kong carpark COD receipts with thumbnail previews, click-for-full-image lightbox, and claimable-amount bounding boxes—powered in real time by **Google Drive API v3 + Google Identity Services (OAuth 2.0)**.

## Security Model
- **Zero receipt data is stored in this repository.** No JSON, CSV, or receipt images are committed to GitHub.
- Public visitors to `https://ywhenry88.github.io/etak-ocr-viewer/` only see the Google Sign-In screen.
- Real receipt metadata (`etak_ocr_summary_with_bboxes.json` or `etak_ocr_summary.json`) and private receipt images are fetched directly in-browser from `My Drive\Gemini\EtakOCR` using the signed-in user's Google OAuth token (`drive.readonly`). Unauthorized Google accounts receive a Drive 403/404 error.

## 2-Minute Setup
1. **Create a Google Cloud OAuth 2.0 Web Client ID**:
   - Open [Google Cloud Console → Credentials](https://console.cloud.google.com/apis/credentials), enable **Google Drive API**, and create an **OAuth client ID** (Application type: **Web application**).
   - Add `https://ywhenry88.github.io` under **Authorized JavaScript origins**.
2. **Sign In**:
   - Open `https://ywhenry88.github.io/etak-ocr-viewer/`, paste your OAuth Client ID (saved locally in your browser), and click **Sign in with Google Drive**.
3. **(Optional) Pre-compute Claimable Amount Bounding Boxes for All 5,778+ Receipts**:
   - Open [EtakOCR_GDrive_BBox_Indexer.ipynb in Google Colab](https://colab.research.google.com/drive/1n2MfljDdicMy6bCEs7xqQcCLgKVzX4dr?ouid=118124952078173145414) and run all cells to generate `etak_ocr_summary_with_bboxes.json` directly in `My Drive\Gemini\EtakOCR`.
