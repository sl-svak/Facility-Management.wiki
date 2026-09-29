Tato část dokumentace je určena uživatelům s rolí **Manager**. Jako manager máte na starosti evidenci strojů, tvorbu kontrolních postupů (šablon), plánování pravidelné údržby a generování reportů z provedených prací.

* Přihlašovací jméno pro Managera: `dispečer`
* Heslo pro přihlášení Managera: `dispečer`

## Obsah
* [1. Organizační úseky](#1-organizační-úseky)
* [2. Zařízení a stroje (Včetně QR kódů)](#2-zařízení-a-stroje)
* [3. Šablony formulářů (Tvorba kontrol)](#3-šablony-formulářů)
* [4. Plánování údržby](#4-plánování-údržby)
* [5. Analytika a PDF Reporty](#5-analytika-a-pdf-reporty)

---

## 1. Organizační úseky

Organizační úseky slouží k logickému rozdělení firmy (např. *Výrobní hala 1*, *Kotelna*, *Sklad*). Ke každému úseku se následně přiřazují konkrétní stroje a také přístupová práva uživatelů.

### Jak přidat nový úsek:
1. V levém menu klikněte na **Organizační úseky**.
2. Do pole **Název úseku** zadejte jméno (např. *Výroba - linka 1*).
3. Klikněte na tlačítko **Vytvořit úsek**.

![Screenshot: Tvorba úseku](URL_VÁŠ_SCREENSHOT_TVORBA_USEKU.jpg)

> **Upozornění:** Pokud úsek smažete, stroje a uživatelé, kteří do něj patřili, nebudou smazáni. Automaticky přejdou do stavu *Celo-firemní (Bez úseku)*.

---

## 2. Zařízení a stroje

Zde evidujete veškerý majetek, který podléhá kontrole nebo údržbě. 

### Přidání nového zařízení:
1. V menu vyberte **Zařízení a stroje**.
2. V horním formuláři vyplňte **Název zařízení**, vyberte **Organizační úsek** a případně doplňte **Popis / Umístění**.
3. Klikněte na **Uložit**. Systém zařízení automaticky vygeneruje unikátní QR kód.

### Správa zařízení a Tisk QR štítků
V tabulce u každého zařízení najdete akční tlačítka:
* 🖨️ **Zobrazit QR kód:** Otevře nové okno se štítkem zařízení a QR kódem. Kliknutím na **Vytisknout štítek** jej můžete poslat přímo do tiskárny a nalepit na fyzický stroj.
* 📈 **Grafy:** Otevře stránku se statistikami a vývojem naměřených hodnot (viz kapitola Analytika).
* 📝 **Vyplnit:** Otevře formulář revize pro ruční vyplnění z počítače (např. pokud se QR kód na stroji poškodí).

![Screenshot: Tabulka zařízení a tlačítko tisku QR](URL_VÁŠ_SCREENSHOT_SEZNAM_STROJU.jpg)
<img width="1100" height="206" alt="image" src="https://github.com/user-attachments/assets/80e7cf9a-ee58-4e40-b478-f90a392ac724" />


---

## 3. Šablony formulářů

Šablony definují, na co se má technik při kontrole stroje zaměřit. Systém obsahuje interaktivní nástroj, pomocí kterého si checklist poskládáte jako stavebnici.

### Vytvoření nové šablony:
1. V menu zvolte **Šablony formulářů**.
2. Zadejte **Název šablony** (např. *Denní kontrola lisu*) a **Odhadovaný čas** (slouží pro informaci technikovi).
3. Pomocí barevných tlačítek postupně přidávejte otázky do formuláře:
   * **+ Provozní stav:** Technik zvolí, zda je stroj v provozu nebo odstaven.
   * **+ Fotografie:** Vynutí pořízení fotky z mobilu nebo galerie.
   * **+ Tlačítka OK/KO:** Rychlá kontrola stavu.
   * **+ Číselné měření:** Slouží pro měření hodnot v definovaném rozmezí.
   * **+ Podpisové pole:** Vloží plátno pro podpis technika prstem na displeji.
4. Klikněte na **Uložit šablonu formuláře**.

![Screenshot: Editor formulářů a přidávání polí](URL_VÁŠ_SCREENSHOT_EDITOR_SABLON.jpg)
<img width="1598" height="650" alt="image" src="https://github.com/user-attachments/assets/ac932923-8297-4970-a9c0-a4541d55eb7f" />


> **Důležité – Automatické závady u číselných limitů:**
> Při přidávání položky **Číselné měření** se vás systém zeptá na *Minimální* a *Maximální* hodnotu. Pokud technik při kontrole zadá hodnotu, která je **mimo tyto limity**, systém automaticky vyhlásí stav "KO" a **založí chybový tiket** pro oddělení údržby.

---

## 4. Plánování údržby

V této sekci spojujete **Zařízení** s **Šablonou formuláře** a určujete, jak často se má kontrola provádět.

### Vytvoření plánu:
1. V menu klikněte na **Plánování údržby**.
2. Vyberte **Zařízení** a **Šablonu formuláře**.
3. Nastavte **Lhůtu** (např. `7` pro týdenní kontrolu).
4. Nastavte **Varování** (např. `2` – systém upozorní oranžovou barvou 2 dny před vypršením lhůty).
5. Uložte kliknutím na **Uložit plán**.

![Screenshot: Přidání plánu údržby](URL_VÁŠ_SCREENSHOT_TVORBA_PLANU.jpg)

> **Tip - Víkendy:** Pokud Administrátor v nastavení systému zvolil "5denní pracovní provoz", systém automaticky přeskočí víkendy. Kontrola, která by vycházela na sobotu, se automaticky naplánuje až na pondělí.

### Změna lhůty a Auditní deník
Pokud zjistíte, že stroj je poruchový a potřebujete jej kontrolovat častěji, můžete lhůtu u aktivního plánu **Upravit**. 
Při každé změně lhůty systém vyžaduje zadání **Důvodu změny**. Tyto důvody se logují a historii si můžete kdykoliv prohlédnout kliknutím na tlačítko **Historie změn lhůt** (slouží jako důkazní materiál pro externí auditory).

---

## 5. Analytika a PDF Reporty

CMMS Cosmonde ukládá všechna data, která lze zpětně analyzovat nebo exportovat pro úřední a evidenční účely.

### Grafy a spotřeby
1. V menu přejděte na **Zařízení a stroje** a u konkrétního stroje klikněte na tlačítko **Grafy**.
2. Zobrazí se vizualizace všech číselných měření v čase.
3. Pokud šablona obsahovala položku typu *Odečet měřidla*, systém automaticky počítá mezidenní nárůsty (např. spotřebu vody/motohodin) a zobrazí je ve sloupcovém grafu.

### Generování Knihy stroje (PDF)
Pro doložení revizí slouží plnohodnotné PDF reporty.
1. V levém menu klikněte na **PDF Reporty**.
2. Vyberte **Zařízení** a **Kalendářní rok**.
3. Klikněte na **Vygenerovat PDF protokol**.

Systém vytvoří elektronickou Knihu stroje, která obsahuje:
* Všechny provedené kontroly v daném roce.
* Přesné časy a jména techniků.
* Veškeré zaznamenané hodnoty.
* Způsoby řešení závad, včetně **vložených fotografií z oprav** a **elektronických podpisů** techniků.

![Screenshot: Generování PDF](URL_VÁŠ_SCREENSHOT_PDF_REPORTY.jpg)

---
*Nevíte si rady s řešením samotných závad? Podívejte se do sekce [Průvodce Technika](Manager-Pruvodce-Odkaz-Na-Technika).*