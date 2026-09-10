## ⚙️ Instalace a nasazení (Deployment)

Aplikace je navržena tak, aby její zprovoznění na běžném webhostingu bylo co nejjednodušší. Nevyžaduje složité instalace přes příkazovou řádku (žádný Composer ani Node.js).

### Požadavky serveru
*   Webový server (Apache / Nginx)
*   PHP verze 7.4 nebo novější
*   MySQL nebo MariaDB databáze
*   *(Doporučeno)* Aktivní SSL certifikát pro využití funkce vynuceného HTTPS

### 📁 Struktura projektu

Aplikace využívá zjednodušenou MVC (Model-View-Controller) architekturu pro snadnou orientaci a údržbu kódu.

```text
├── app/
│   ├── Controllers/   # Řídící logika (zpracování dat a uživatelských akcí)
│   ├── Core/          # Jádro systému (autentizace, ochrana proti Brute-force, databáze)
│   ├── Models/        # Komunikace s databází (SQL dotazy)
│   ├── Views/         # Šablony vzhledu (HTML/PHP rozhraní)
│   └── tcpdf/         # Knihovna třetí strany pro generování PDF protokolů
├── assets/
│   ├── css/           # Kaskádové styly (style.css)
│   └── uploads/       # Zabezpečená složka pro ukládání fotodokumentace a podpisů
├── config/            # Konfigurační soubory (údaje k databázi)
├── index.php          # Hlavní router s integrovaným HTTPS směrovačem a záchytem chyb
└── install.php        # Automatický instalační průvodce (po nasazení smazat)