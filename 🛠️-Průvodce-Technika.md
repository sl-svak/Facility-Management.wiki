# 🛠️ Průvodce technika

Návod pro roli **Technik**. Popisuje, co účet smí, co nesmí a jak se s ním pracuje v terénu.

Role je určená pro obsluhu a údržbáře. Technik kontroluje stroje, zapisuje výsledek a uzavírá závady. Nespravuje číselníky, uživatele ani nastavení systému.

Přihlašovací údaje zakládá administrátor. V tomto návodu žádné sdílené heslo není.

## 📖 Obsah

* [1\. Než se technik přihlásí](#1-než-se-technik-přihlásí)  
* [2\. Co je v menu](#2-co-je-v-menu)  
* [3\. Co technik smí a nesmí](#3-co-technik-smí-a-nesmí)  
* [4\. První přihlášení a heslo](#4-první-přihlášení-a-heslo)  
* [5\. Dashboard](#5-dashboard)  
* [6\. Kontrola stroje přes QR](#6-kontrola-stroje-přes-qr)  
* [7\. Závady](#7-závady)  
* [8\. Záznamy, grafy a soubory](#8-záznamy-grafy-a-soubory)  
* [9\. Když se technik zasekne](#9-když-se-technik-zasekne)

---

## 1\. 🔐 Než se technik přihlásí

Účet musí splnit všechno z tohoto seznamu. Když něco chybí, technik buď nevejde, nebo uvidí prázdný systém.

| Nastavení | Kdo ho dělá | Co se stane, když chybí |
| :---- | :---- | :---- |
| 🛠️ Role `Technik` | Administrátor ve správě uživatelů | Účet není technik. Manager a administrátor mají širší menu. |
| ✅ Účet je aktivní | Administrátor | Přihlášení se odmítne. Už odhlášený účet systém při dalším požadavku odhlásí. |
| 🏭 Alespoň jeden organizační úsek | Administrátor na kartě uživatele | Technik nevidí žádné stroje, kontroly ani závady. |
| 🔑 Vlastní heslo po prvním vstupu | Technik | Dokud heslo nezmění, systém ho drží jen na stránce profilu. |

&nbsp;

Stroj bez přiřazeného úseku je společný. Vidí ho každý technik, který má aspoň jeden vlastní úsek. Stroj cizího úseku technik neotevře, ani když zná odkaz nebo QR kód.

> **Upozornění:** Technik bez úseku není „technik celé firmy“. Uvidí prázdný systém, dokud mu administrátor úsek nepřiřadí.

---

## 2\. 📋 Co je v menu

Po přihlášení má technik jen tyto položky:

| Menu | K čemu je |
| :---- | :---- |
| 📊 Dashboard | Semafor údržby, počty a poslední kontroly jeho úseků |
| 📷 Čtečka QR kódů | Na mobilu. V profilu jde skrýt nebo nechat pořád viditelnou |
| 📝 Záznamy a revize | Historie kontrol, jen stroje jeho úseků |
| ⚠️ Úkoly a závady | Otevřené a uzavřené závady jeho úseků |
| 👤 Jméno dole v menu | Profil, vzhled a změna hesla |

&nbsp;

Tyto položky technik **nemá** a přímý odkaz na ně skončí hláškou „Přístup odepřen“:

* 🚫 Organizační úseky  
* 🚫 Zařízení a stroje  
* 🚫 Šablony formulářů  
* 🚫 Plánování údržby  
* 🚫 PDF reporty  
* 🚫 Správa uživatelů  
* 🚫 Bezpečnostní deník  
* 🚫 Nastavení

Na kartě naskenovaného stroje je i odkaz „Zpět“ a u neznámého kódu „Přejít na seznam zařízení“. Oba vedou do správy zařízení, kterou technik otevřít nesmí. Zpět se vrací přes 📊 Dashboard nebo 📷 Čtečku QR.

---

## 3\. ✅ Co technik smí a nesmí

| Činnost | Technik |
| :---- | :---- |
| Vidět semafor, záznamy a závady svých úseků | ✅ Ano |
| Naskenovat QR a vyplnit kontrolu svého stroje | ✅ Ano |
| 📷 Vyfotit kontrolu nebo opravu a ✍️ podepsat ji | ✅ Ano |
| Uzavřít otevřenou závadu svého stroje | ✅ Ano |
| 📈 Otevřít grafy stroje, ke kterému má přístup | ✅ Ano |
| Stáhnout fotografii ze záznamu svého stroje | ✅ Ano, jen přes aplikaci |
| Založit stroj, šablonu, plán nebo úsek | ❌ Ne |
| Smazat nebo přejmenovat stroj | ❌ Ne |
| Vygenerovat PDF knihu stroje | ❌ Ne |
| Založit uživatele nebo měnit cizí roli | ❌ Ne |
| Číst bezpečnostní deník a systémové nastavení | ❌ Ne |
| Otevřít stroj, kontrolu nebo závadu cizího úseku | ❌ Ne |
| Přepsat už uzavřenou závadu | ❌ Ne |
| Otevřít soubor, který k jeho stroji nepatří | ❌ Ne |

&nbsp;

Fotografie ani podpisy nejsou veřejná adresa na disku. Otevřou se jen přihlášenému uživateli a jen tehdy, když patří ke stroji jeho úseku.

---

## 4\. 🔑 První přihlášení a heslo

1. Otevřete adresu systému a zadejte jméno a heslo od administrátora.  
2. Při prvním vstupu vás systém pustí jen na změnu hesla.  
3. Zadejte současné heslo, nové heslo a stejné heslo znovu. Nové heslo má mít alespoň 6 znaků.  
4. Po uložení pokračujte na 📊 Dashboard.

Vlastní heslo později změníte klepnutím na své jméno dole v menu. Vzhled (☀️ světlý, 🌙 tmavý, automaticky), větší písmo a zobrazení čtečky QR se ukládají na stejné stránce. Při vynucené změně hesla se vzhled nastavuje až po ní.

> **Tip:** Tři neplatné pokusy na stejné jméno z jedné adresy účet na 15 minut zablokují. Totéž nastane po patnácti neplatných pokusech z jedné adresy bez ohledu na jméno. Po uplynutí lhůty se dá přihlásit znovu, heslo se samo nemění.

---

## 5\. 📊 Dashboard

Dashboard ukazuje jen stroje technikových úseků a společné stroje bez úseku.

* Počty strojů v provozu, provedených kontrol a otevřených závad.  
* Poslední kontroly.  
* Semafor plánované údržby:  
  * 🔴 červená znamená, že kontrola chybí nebo už propadla,  
  * 🟠 oranžová znamená, že se blíží termín,  
  * 🟢 zelená znamená, že je kontrola v pořádku.

Semafor vynechá stroj, který je odstavený. Propadlá kontrola může sama založit otevřenou závadu „Opomenutá kontrola“. Technik ji pak vyřeší stejně jako závadu z formuláře. Periodu a varování nastavuje manager, technik je nemění.

Když je nástěnka prázdná a přitom víte, že stroje v systému jsou, účet nejspíš nemá úsek. To spraví jen administrátor.

---

## 6\. 📷 Kontrola stroje přes QR

1. V menu otevřete **Čtečku QR kódů** a namiřte na štítek stroje.  
2. Systém stroj pozná podle kódu, ne podle toho, co si uživatel vybere ze seznamu.  
3. Když kód neexistuje, kontrola se nezaloží. Stroj musí založit manager nebo administrátor.  
4. Když stroj patří cizímu úseku, zobrazí se „Přístup odepřen“.  
5. Na kartě stroje jsou otevřené závady a kontrolní formuláře.

Formuláře jsou rozdělené podle plánu:

| Skupina | Význam | Tlačítko |
| :---- | :---- | :---- |
| 🔴 K vyplnění | Kontrola ještě nebyla, nebo už je po termínu | 📝 Vyplnit kontrolu |
| 🟢 Již splněno pro aktuální směnu | Dnes už proběhla | ➕ Mimořádně vyplnit |
| 🟠 Naplánováno na později | Termín ještě nenastal | ➕ Mimořádně vyplnit |

&nbsp;

Když na stroji žádný plán není, technik formulář sám nepřiřadí. To dělá dispečer v plánování údržby.

Víkendový posun termínu a začátek směny bere systém z nastavení, které technik nevidí. Na kartě se má řídit tím, jestli je tlačítko „Vyplnit kontrolu“, ne vlastním počítáním dnů.

### 📝 Vyplnění formuláře

Vyplňte všechny povinné položky. Prázdné povinné pole server odmítne i tehdy, když ho prohlížeč pustí dál.

* ✅ **OK** znamená, že bod je v pořádku.  
* ❌ **KO** znamená závadu. Systém k kontrole založí otevřenou závadu s textem, který bod selhal.  
* 🛑 **Odstaveno** označí stroj jako odstavený.  
* ▶️ **V provozu** ho vrátí do provozu.  
* 📷 Fotografie se zmenší ještě v telefonu. K jednomu bodu se uloží nejvýše pět snímků.  
* ✍️ Podpis, pokud ho formulář má, se kreslí prstem nebo myší.

Na konci zvolte **Odeslat a uložit**. Hotová kontrola se objeví v 📝 Záznamy a revize. Samotný technik záznam nesmaže.

Když se místo uložení objeví „Platnost formuláře vypršela“, vraťte se o krok zpět a odešlete formulář znovu. Rozepsaná data v tom případě nemusí být uložená.

---

## 7\. ⚠️ Závady

Seznam je v menu **Úkoly a závady**. Jsou v něm závady z kontrol s výsledkem KO a závady z propadlé plánované kontroly.

1. Otevřete **Detail závady**.  
2. Přečtěte, co selhalo a z jaké kontroly závada vznikla.  
3. Závadu uzavřete až po opravě. Povinný je text „Způsob opravy“ a ✍️ podpis. 📷 Fotografie opravy je dobrovolná, nejvýše pět snímků.  
4. Uložte tlačítkem **Uložit opravu a uzavřít tiket**.

Uzavřená závada se už nepřepisuje. Nová oprava znamená novou kontrolu nebo novou závadu, ne úpravu starého podpisu.

> **Důležité:** Uzavření závady samo o sobě stroj nevrací do provozu. Stav „v provozu“ nebo „odstaveno“ se mění jen volbou v kontrolním formuláři.

---

## 8\. 📈 Záznamy, grafy a soubory

**📝 Záznamy a revize** jsou historie kontrol. Filtr stroje nabízí jen stroje, které technik smí vidět. U závady z kontroly je vidět i to, jestli už byla odstraněna, kým a s jakým podpisem.

**📈 Grafy a analytika** se otevřou z karty naskenovaného stroje. Ukazují číselné hodnoty z minulých kontrol tohoto stroje. Ke stroji cizího úseku se graf neotevře.

Fotografie v záznamu se otevírají jen z aplikace. Odkaz z cizího stroje, nebo odkaz na soubor, který k žádnému dostupnému stroji nepatří, se neotevře.

---

## 9\. 🆘 Když se technik zasekne

| Hláška | Co s tím |
| :---- | :---- |
| 🔒 Neplatné přihlašovací údaje nebo neaktivní účet | Ověřte jméno a heslo. Když účet správa vypnula, obnoví ho jen administrátor. |
| ⏳ IP adresa byla dočasně zablokována | Počkejte 15 minut. Heslo mezitím nehádějte znovu. |
| 🚫 Přístup odepřen | Stroj nebo stránka nejsou v oprávnění technika. Není to závada telefonu. |
| 📭 Prázdný Dashboard a prázdné závady | Účet nemá úsek, nebo v jeho úsecích nic není. |
| 📷 Naskenovaný kód neodpovídá žádnému zařízení | Štítek nepatří ke stroji v systému. Zakládá ho manager. |
| 📋 K zařízení není přiřazený formulář | Chybí plán údržby. Doplní ho manager. |
| ❗ Povinné pole nebylo vyplněno | Doplňte označený bod, fotografii nebo podpis a odešlete znovu. |
| 🔒 Tento tiket je již uzavřen | Oprava už v systému je. Dál se needituje. |
| ⌛ Platnost formuláře vypršela | Vraťte se na formulář a odešlete ho znovu. |

&nbsp;

📊 Manager zakládá stroje, šablony, plány a PDF reporty. ⚙️ Administrátor zakládá účty, úseky na účtu, vypíná uživatele a drží nastavení systému. Technik tyto kroky nenahrazuje.