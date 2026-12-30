# Download a View-Only Google Drive File as PDF

This project contains a browser script that converts the pages currently visible in a Google Drive preview into a PDF. It uses the jsPDF library and works on the Google Drive preview page.

> **Use only for files you own or are allowed to download.** This project is for educational use and does not change Google Drive's access permissions.

## Before you begin

- Open the file in Google Drive and keep it in the preview window.
- Sign in if the file requires account access.
- Allow pop-ups and downloads for Google Drive.
- Keep the tab open while PDF generation is running.

## Quick start

### 1. Open the browser developer console

| Browser | Windows or Linux | macOS |
| --- | --- | --- |
| Google Chrome | <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>J</kbd> | <kbd>Command</kbd>+<kbd>Option</kbd>+<kbd>J</kbd> |
| Microsoft Edge | <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>J</kbd> | <kbd>Command</kbd>+<kbd>Option</kbd>+<kbd>J</kbd> |
| Mozilla Firefox | <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>K</kbd> | <kbd>Command</kbd>+<kbd>Option</kbd>+<kbd>K</kbd> |
| Apple Safari | <kbd>Command</kbd>+<kbd>Option</kbd>+<kbd>C</kbd> | <kbd>Command</kbd>+<kbd>Option</kbd>+<kbd>C</kbd> |

In Safari, enable **Develop → Show JavaScript Console** first.

### 2. Open the Console tab

In the developer tools panel, select **Console**.

### 3. Allow pasted code

Browsers may block pasting into the Console as a safety measure. If prompted, type the following exactly and press <kbd>Enter</kbd>:

```text
allow pasting
```

Do not include quotation marks.

### 4. Run the script

Open [`view-only-file-download-script.js`](view-only-file-download-script.js), copy its complete contents, and paste them into the Console. Press <kbd>Enter</kbd>.

The script downloads a file named `download.pdf`. Large files may take several minutes.

## Google Docs and Google Slides links

For a Google Docs or Google Slides preview URL, you may need to replace the document type in the `/preview` address with `file`.

For example:

```text
.../document/d/.../preview
.../presentation/d/.../preview
```

Change `document` or `presentation` to `file`, then open the modified URL:

```text
.../file/d/.../preview
```

If this modified address is not part of the normal preview URL, or the page does not load, use the original Google Drive preview URL and run the script again.

## Troubleshooting

| Problem | What to try |
| --- | --- |
| **No images found** | Wait for the preview to finish loading, then run the script again. |
| **Couldn't identify CSS class name of page placeholders** | Reload the preview and try again. Google Drive may have changed its page layout. |
| **Console says `allow pasting` is unknown** | Type `allow pasting` exactly as plain text, without quotes. |
| **Nothing downloads** | Check your browser's download or pop-up settings and approve the download. |
| **Only some pages appear** | Scroll through the document once, wait for each page to load, and rerun the script. |
| **Script does not start** | Confirm that you copied the full contents of `view-only-file-download-script.js` and that you are on the Google Drive preview tab. |

## How it works

The script finds rendered preview images, waits for them to load, converts each image to JPEG, and adds each page to a PDF with jsPDF.

## Disclaimer

This project is provided for educational purposes. Respect copyright, Google Drive terms of service, and the file owner's sharing and download permissions.
