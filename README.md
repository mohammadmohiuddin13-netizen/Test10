# AC Maintenance Form - Almuftah Ezdan Project

This repository contains a client-side AC Maintenance Form for **Almuftah Trading and Contracting Co. W.L.L.**. It allows:

- Filling AC maintenance details
- Capturing customer signatures
- Generating a PDF report immediately
- Storing PDF in browser localStorage for future retrieval

## Setup & Deployment

1. Clone or download the repository:

```bash
git clone <repository-url>
```

2. Open `index.html` in any modern web browser (Chrome, Edge, Firefox).

3. Fill out the form, sign, and click **Submit & Download PDF**.

4. The PDF will automatically download and store in browser storage.

## Browser Storage

- The PDF is saved as a Base64 string in `localStorage`.
- You can retrieve stored PDFs using `localStorage.getItem('filename.pdf')`.

## Dependencies

- [Signature Pad](https://github.com/szimek/signature_pad)
- [jsPDF](https://github.com/parallax/jsPDF)
- [html2canvas](https://github.com/niklasvh/html2canvas)

## License

MIT License
