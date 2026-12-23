# Google Sheets plugin

Read and update Google Sheets from an agent through Google's hosted Sheets MCP server at `https://sheetsmcp.googleapis.com/mcp/v1`.

The server exposes nine tools: `get_values`, `get_spreadsheet`, `update_spreadsheet`, `update_values`, `update_formulas`, `insert_dimension`, `copy_sheet_to_another_spreadsheet`, `batch_clear_values` and `append_values`. Calls take a `spreadsheetId`, and the server does not list or create files, so the agent needs the sheet's ID or URL.

## Sign in

Install the plugin on Prajvis and connect Google when the integration asks. The manifest carries Prajvis's OAuth client id; the client secret is supplied by the console at install time, never from this repository.

Google accepts the Desktop client only on a loopback redirect, so the browser ends up at `http://localhost:8787/callback?code=...&state=...` where nothing is listening. Copy the full URL from the address bar and paste it into the integration's authorization panel. The gateway exchanges the code for that user's tokens and refreshes them as needed.

The plugin asks only for `https://www.googleapis.com/auth/spreadsheets`. That covers the spreadsheets the signed-in Google account can already open.

Google Sheets is a trademark of Google LLC.
