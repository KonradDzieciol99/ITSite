# ITSite - statyczna strona pod Cloudflare Pages

Gotowy, statyczny landing page dla uslug IT.

## Struktura projektu

```text
.
|-- 404.html
|-- _headers
|-- _redirects
|-- index.html
|-- robots.txt
|-- sitemap.xml
`-- assets
    |-- css
    |   `-- styles.css
    `-- js
        `-- main.js
```

## Deploy na Cloudflare Pages

1. Wypchnij repozytorium na GitHub/GitLab.
2. W Cloudflare wybierz **Workers & Pages** -> **Create application** -> **Pages**.
3. Podlacz repozytorium.
4. Ustaw:
   - **Framework preset:** None
   - **Build command:** (puste)
   - **Build output directory:** /
5. Kliknij **Save and Deploy**.

## Co warto zmienic przed produkcja

1. Wpisz swoja domene zamiast `https://example.com` w plikach `robots.txt` i `sitemap.xml`.
2. Podmien adres e-mail w sekcji kontaktowej w `index.html`.
3. Dodaj favicon i grafiki do katalogu `assets`.