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
```

### Postup instalace (Krok za krokem)

1. **Nahrání souborů:**
   Stáhněte si tento repozitář (jako ZIP nebo pomocí `git clone`) a nahrajte všechny soubory přes FTP na svůj webový server do požadované složky (např. `public_html/cmms`).
   * **DŮLEŽITÉ:** Soubor `.htaccess` nahrajte do kořenového adresáře **až po úspěšném dokončení instalace**. U některých webhostingů (např. unas.cz) může jeho předčasná přítomnost před vytvořením konfigurace způsobit interní chybu serveru (500 Internal Server Error).

2. **Nastavení práv pro zápis (CHMOD):**
   Aby systém mohl správně ukládat konfigurační soubor a vyfocené snímky závad, ujistěte se, že následující složky mají práva pro zápis (typicky CHMOD 755 nebo 775):
   * `config/` (pro vytvoření souboru `config.php`)
   * `assets/uploads/` (pro ukládání fotodokumentace a podpisů)

3. **Spuštění automatického instalátoru:**
   Otevřete v prohlížeči adresu, kam jste systém nahráli (např. `https://vasedomena.cz/cmms`). Systém zjistí, že není nakonfigurován, a automaticky vás přesměruje na instalační průvodce (`install.php`).

4. **Připojení databáze:**
   V instalačním průvodci zadejte přístupové údaje k vaší prázdné MySQL databázi (Název databáze, Uživatel, Heslo, Hostitel). Systém se automaticky připojí a vytvoří veškeré potřebné provozní tabulky i strukturu pro bezpečnostní deník (logování přístupů).

5. **První přihlášení a nastavení:**
   Po úspěšném dokončení instalace si vytvořte prvotní administrátorský účet. Poté se přihlaste do systému a v levém menu v sekci **Nastavení** doplňte:
   * Název vaší společnosti.
   * Preferovaný režim plánování údržby a začátek směny.
   * **Vynucení šifrovaného spojení (HTTPS):** Pokud máte aktivní SSL, zapněte tuto volbu pro automatické přesměrování uživatelů (chrání komunikaci i za reverzní proxy).

**🛡️ Aktivní bezpečnostní funkce po instalaci:**
Systém od prvního spuštění automaticky loguje všechny pokusy o přihlášení. V případě 5 neúspěšných pokusů z jedné IP adresy během 15 minut dojde k jejímu dočasnému zablokování, čímž je systém chráněn proti útokům hrubou silou (Brute-force). Administrátor má přehled o celé historii pokusů v sekci *Bezpečnostní deník*.

**⚠️ Bezpečnostní upozornění:** Po úspěšném dokončení instalace a prvním přihlášení z bezpečnostních důvodů **smažte soubor `install.php`** ze serveru.