## ⚙️ Instalace a nasazení (Deployment)

Aplikace je navržena tak, aby její zprovoznění na běžném webhostingu bylo co nejjednodušší. Nevyžaduje složité instalace přes příkazovou řádku (žádný Composer ani Node.js).

### Požadavky serveru
*   Webový server (Apache / Nginx)
*   PHP verze 7.4 nebo novější
*   MySQL nebo MariaDB databáze

### 📁 Struktura projektu

Aplikace využívá zjednodušenou MVC (Model-View-Controller) architekturu pro snadnou orientaci a údržbu kódu.

```text
├── app/
│   ├── Controllers/   # Řídící logika (zpracování dat a uživatelských akcí)
│   ├── Core/          # Jádro systému (databáze, autentizace uživatelů)
│   ├── Models/        # Komunikace s databází (SQL dotazy)
│   ├── Views/         # Šablony vzhledu (HTML/PHP rozhraní)
│   └── tcpdf/         # Knihovna třetí strany pro generování PDF protokolů
├── assets/
│   ├── css/           # Kaskádové styly (style.css)
│   └── uploads/       # Zabezpečená složka pro ukládání fotodokumentace a podpisů
├── config/            # Konfigurační soubory (údaje k databázi)
├── index.php          # Hlavní router (vyhazovač), přes který prochází všechny požadavky
└── install.php        # Automatický instalační průvodce (po nasazení smazat)

```



```text
├── app/
│   ├── Controllers/   # Řídící logika (zpracování dat a uživatelských akcí)
│   ├── Core/          # Jádro systému (databáze, autentizace uživatelů)
│   ├── Models/        # Komunikace s databází (SQL dotazy)
│   ├── Views/         # Šablony vzhledu (HTML/PHP rozhraní)
│   └── tcpdf/         # Knihovna třetí strany pro generování PDF protokolů
├── assets/
│   ├── css/           # Kaskádové styly (style.css)
│   └── uploads/       # Zabezpečená složka pro ukládání fotodokumentace a podpisů
├── config/            # Konfigurační soubory (údaje k databázi)
├── index.php          # Hlavní router (vyhazovač), přes který prochází všechny požadavky
└── install.php        # Automatický instalační průvodce (po nasazení smazat)

````markdown


### Postup instalace (Krok za krokem)

1. **Nahrání souborů:**
   Stáhněte si tento repozitář (jako ZIP nebo pomocí `git clone`) a nahrajte všechny soubory přes FTP na svůj webový server do požadované složky (např. `public_html/cmms`).
   *   před instalaci je potřeba nepřesouvat soubor `.htaccess` v kořenovém adresáři, tento soubor se přidá až po dokončení instalace webu

2. **Nastavení práv pro zápis (CHMOD):**
   Aby systém mohl správně ukládat konfigurační soubor a vyfocené snímky závad, ujistěte se, že následující složky mají práva pro zápis (typicky CHMOD 755 nebo 775):
   *   `config/` (pro vytvoření souboru `config.php`)
   *   `assets/uploads/` (pro ukládání fotodokumentace a podpisů)

3. **Spuštění automatického instalátoru:**
   Otevřete v prohlížeči adresu, kam jste systém nahráli (např. `https://vasedomena.cz/cmms`). Systém zjistí, že není nakonfigurován, a automaticky vás přesměruje na instalační průvodce (`install.php`).

4. **Připojení databáze:**
   V instalačním průvodci zadejte přístupové údaje k vaší prázdné MySQL databázi (Název databáze, Uživatel, Heslo, Hostitel). Systém se automaticky připojí a vytvoří veškeré potřebné tabulky.

5. **První přihlášení:**
   Po úspěšném dokončení instalace si vytvořte prvotní administrátorský účet. Poté se přihlaste do systému a v levém menu v sekci "Nastavení" doplňte název vaší společnosti a preferovaný režim plánování údržby.

**⚠️ Bezpečnostní upozornění:** Po úspěšném dokončení instalace a prvním přihlášení doporučujeme z bezpečnostních důvodů smazat soubor `install.php` ze serveru.
