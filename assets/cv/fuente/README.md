# Fuente del CV

`cv-es.html` y `cv-en.html` son el origen de los PDF de `assets/cv/`. Para regenerarlos (desde esta carpeta):

```bash
"/c/Program Files/Google/Chrome/Application/chrome.exe" --headless=new --no-pdf-header-footer --print-to-pdf=../CV_Alejandro_Pastor_ES.pdf cv-es.html
"/c/Program Files/Google/Chrome/Application/chrome.exe" --headless=new --no-pdf-header-footer --print-to-pdf=../CV_Alejandro_Pastor_EN.pdf cv-en.html
```

Debe caber en una sola página A4.
