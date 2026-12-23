# Contact Centre Portal Backend

Express API for a contact-centre portal. Token-protected endpoints serve links and knowledge-base data read from Google Sheets.

## Tech

- Node.js and Express
- Google Sheets API (read-only service account)
- Token authentication via request header or query parameter

## Configuration

Set these environment variables: `SHEET_ID`, `KB_READ_TOKEN`, `GOOGLE_SERVICE_JSON`, and optionally `PORT`.
