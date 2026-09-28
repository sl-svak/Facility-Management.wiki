
# Vítejte v nápovědě CMMS Cosmonde

## Role-based Rozcestník (Tři výrazné odkazy):

       ### 🛠️ [Průvodce Technika](https://www.google.com/search?q=Role-Technik&utm_source=gemini&authuser=4): Práce v terénu, skenování, vyplňování, opravy.

      ###  📊 [Průvodce Managera](https://www.google.com/search?q=Role-Manager&utm_source=gemini&authuser=4): Správa strojů, tvorba formulářů, plánování, reporty.

      ###  ⚙️ [Průvodce Administrátora](https://www.google.com/search?q=Role-Admin&utm_source=gemini&authuser=4): Uživatelské účty, nastavení bezpečnosti a systému.

    Často hledané: Odkaz na [FAQ a řešení problémů](https://www.google.com/search?q=FAQ&utm_source=gemini&authuser=4).


# ⚙️ Instalace a nasazení (Deployment)

Aplikace je navržena tak, aby její zprovoznění na běžném webhostingu bylo co nejjednodušší. Nevyžaduje složité instalace přes příkazovou řádku (žádný Composer ani Node.js).

## Požadavky serveru

* Webový server (Apache / Nginx)
* PHP verze 7.4 nebo novější (plně kompatibilní i s PHP 8.x)
* MySQL nebo MariaDB databáze
* **Doporučeno:** Aktivní SSL certifikát pro využití funkce vynuceného HTTPS

## 📁 Struktura projektu

Aplikace využívá zjednodušenou MVC (Model-View-Controller) architekturu pro snadnou orientaci a údržbu kódu.

```text
├── app/
│   ├── Controllers/   # Řídící logika (zpracování dat a uživatelských akcí)
│   ├── Core/          # Jádro systému (autentizace, ochrana proti Brute-force, databáze)
│   ├── Models/        # Komunikace s databází (SQL dotazy)
│   ├── Views/         # Šablony vzhledu (HTML/PHP rozhraní)
│   └── tcpdf/         # Knihovna třetí strany pro generování PDF protokolů
├── assets/
│   ├── css/           # Kaskádové styly (s automatickým cache-busting verzováním)
│   ├── js/            # Klientské skripty (komprese fotek, zamykání tlačítek, podpisy)
│   └── uploads/       # Zabezpečená složka pro ukládání fotodokumentace
├── config/            # Konfigurační soubory (údaje k databázi)
├── index.php          # Hlavní router s integrovaným HTTPS směrovačem a záchytem chyb
├── install.php        # Automatický instalační průvodce (po nasazení smazat)
└── update.php         # Migrační skript pro budoucí bezpečné aktualizace databáze
```

## 🚀 Postup instalace (krok za krokem)

### 1. Nahrání souborů

Stáhněte si tento repozitář a nahrajte všechny soubory přes FTP na svůj webový server.

> **⚠️ DŮLEŽITÉ:** Soubor `.htaccess` nahrajte do kořenového adresáře **až po úspěšném dokončení instalace**. U některých hostingů (např. wz.cz) může jeho předčasná přítomnost způsobit chybu 500.

### 2. Nastavení práv pro zápis (CHMOD)

Ujistěte se, že následující složky mají práva pro zápis (typicky CHMOD `755` nebo `775`):

* `config/` – pro automatické vytvoření souboru `config.php`
* `assets/uploads/` – pro ukládání fotodokumentace a podpisů

### 3. Spuštění automatického instalátoru

Otevřete v prohlížeči adresu, kam jste systém nahráli.

Systém zjistí, že není nakonfigurován, a přesměruje vás na instalační průvodce (`install.php`).

### 4. Připojení databáze

V instalačním průvodci zadejte přístupové údaje k vaší prázdné MySQL databázi.

Systém automaticky vytvoří všechny tabulky, a to včetně speciálních kapacitních sloupců (`MEDIUMTEXT`) potřebných pro bezpečné ukládání velkých grafických dat a podpisů.

### 5. První přihlášení a nastavení

Vytvořte si prvotní administrátorský účet.

Po přihlášení přejděte v levém menu do sekce **Nastavení** a doplňte:

* název společnosti,
* preferovaný začátek ranní směny.

> **⚠️ Bezpečnostní upozornění:** Po úspěšném dokončení instalace z bezpečnostních důvodů **okamžitě smažte soubory `install.php` a `update.php` ze serveru.**

---

# 📖 Stručný průvodce systémem (Uživatelský manuál)

Systém **CMMS Cosmonde** je postaven na logickém toku dat:

**Šablona → Zařízení → Revize → Závada**

Zde je přehled klíčových principů pro úspěšné nasazení do výroby.

## 1. Uživatelské role a organizační úseky

### Organizační úseky

Každý uživatel i každé zařízení mohou být přiřazeni do konkrétních úseků (např. Výroba, Sklad, Údržba budov).

Systém chytře filtruje data – technik vidí primárně stroje a úkoly, které se ho týkají.

Pokud technik omylem naskenuje QR kód stroje z cizího úseku, systém mu zobrazí **měkké varování**, ale v kritické situaci ho nenechá ve štychu a umožní mu kontrolu provést.

### Uživatelské role

* **Administrátor:** Plný přístup do systému, správa uživatelů, úseků a bezpečnostních logů.
* **Manažer / Dispečer:** Tvoří šablony, zakládá stroje, nastavuje pravidla pro plánování a generuje PDF reporty pro vedení.
* **Technik:** Pracuje především s mobilním telefonem nebo tabletem na Dashboardu a ve čtečce QR kódů v terénu. Využívá zjednodušené rozhraní.

## 2. Logika plánování údržby (Semafor)

Srdcem celého systému je **Dashboard**.

Na pozadí běží inteligentní algoritmus, který propočítává termíny podle toho, na jakou hodinu je nastavena ranní směna, a chytře přeskakuje víkendy.

* **🟢 Zelená:** Stroj má platnou revizi, vše je v pořádku.
* **🟠 Oranžová:** Blíží se termín kontroly (technik si může práci naplánovat nebo ji rovnou odbavit).
* **🔴 Červená (Kritické):** Termín kontroly propadl nebo stroj ještě nikdy nebyl kontrolován.
* **🧠 Automatické tikety:** Pokud technik **opomene** kontrolu a termín přejde do červené zóny, systém automaticky vygeneruje formální úkol (Tiket).

  Technik už nemůže pouze „dodělat revizi“, ale musí tento tiket uzavřít s textovým zdůvodněním, proč k opomenutí došlo.

## 3. Vytváření šablon a práce v terénu

* Manažer vytvoří dynamický formulář (Šablonu). Může jít o jednoduché zaškrtávací seznamy (OK/KO) i textová nebo číselná pole.
* Jakmile technik narazí při kontrole na hodnotu označující závadu (**KO / Ne**), systém po odeslání formuláře automaticky založí **Otevřený tiket** k vyřešení.

## 4. Vyřešení závady (Tikety)

Pokud vznikne tiket (z důvodu závady nebo opomenutí kontroly), opravář musí postupovat následovně:

1. Vyplnit přesný textový popis řešení a případně seznam vyměněných dílů.
2. *(Volitelně)* Vyfotit výsledek opravy. Fotky se komprimují přímo v telefonu, aby se šetřila firemní data a zrychlilo odesílání.
3. Přidat vlastní **elektronický podpis** přímo na dotykovém displeji (do jasně vyznačeného pole s modrým rámečkem).

   Až poté lze tiket uzavřít a archivovat.

## 5. Osobní předvolby a tmavý režim

Každý uživatel má možnost (po kliknutí na své jméno v levém dolním rohu) přizpůsobit si aplikaci:

* Přepínat **Tmavý / Světlý režim** nezávisle na nastavení telefonu (skvělé pro zhoršené světelné podmínky ve výrobních halách).
* **Zvětšit velikost písma** pro snazší trefování prstem do formulářů na průmyslových tabletech.
* Skrýt položku **„Čtečka QR“** z menu, pokud technik kód skenuje pouze externí systémovou čtečkou.
