# Specjalista od Allegro MCP

**EN:** Remote MCP server that connects ChatGPT, Claude, Grok and other AI assistants to your Allegro seller account and Allegro Ads.
**PL:** Zdalny serwer MCP, który podłącza ChatGPT, Claude, Grok i innych asystentów AI do Twojego konta Allegro i Allegro Ads.

- Free read-only endpoint: `https://toolbox.vsprint.pl/mcp/czytelnik`
- General endpoint: `https://toolbox.vsprint.pl/mcp`
- Documentation page: [toolbox.vsprint.pl/mcp](https://toolbox.vsprint.pl/mcp)
- Transport: MCP over HTTP (Streamable HTTP) with OAuth 2.1 and sign-in at Allegro
- Market: Allegro.pl (Poland)
- Publisher: vSprint (Commerion Group)

---

## English

### What it does

Specjalista od Allegro MCP gives your AI assistant read access to the data of your own Allegro account. The assistant answers with numbers from your account instead of general advice, and helps you decide what to improve.

Main capabilities:

- **Ad results** (`wyniki`): cost, sales and clicks from Allegro Ads for the whole account, each day and each ad group.
- **Campaigns and ad groups** (`reklamy`): budgets, bids and the offers that are advertised.
- **Offers and stock** (`oferty`): price, stock, units sold, status and visits for each offer.
- **Account data** (`sprawdz`): read-only access to account data such as orders and returns, with directly identifying buyer fields excluded from those results.
- **Safe changes, only in a profile with editing enabled and with your approval:** every change is shown first as a preview and runs only after you approve it. Every action is written to a log.

### How to connect

The server is a remote MCP server. You do not install anything.

In your AI assistant (for example ChatGPT, Claude or Grok), add a remote MCP server with the free read-only URL `https://toolbox.vsprint.pl/mcp/czytelnik`. When the assistant opens the login page, sign in at Allegro with OAuth. The exact menu names depend on the assistant and its version, so check its documentation for adding a remote MCP server (custom connector).

For clients that read a configuration file:

```json
{
  "mcpServers": {
    "specjalista-od-allegro": {
      "url": "https://toolbox.vsprint.pl/mcp/czytelnik"
    }
  }
}
```

### Privacy and security

Privacy, terms and data processing: [Privacy policy](https://toolbox.vsprint.pl/mcp/polityka-prywatnosci), [Terms](https://toolbox.vsprint.pl/mcp/regulamin), [Data processing agreement](https://toolbox.vsprint.pl/mcp/umowa-powierzenia). The free reader cannot make any changes. Allegro Analytics reports, including marketplace-wide rankings, are not available through this MCP.

- You sign in directly at Allegro. The server never sees your Allegro password.
- The assistant's order and return results exclude directly identifying buyer fields, such as names, addresses, email addresses and phone numbers. Order and shipment identifiers can remain, so the results are not fully anonymous.
- The dedicated buyer Messages module is currently disabled. Where disputes and complaints are available, the assistant sees selected structured details such as status, requested resolution, amounts and timestamps, not the free-text conversation.
- In a profile with editing enabled, every change needs a preview and your approval. Every action is written to a log.
- You can revoke access at any time in Allegro: My account, then Connected applications.

### FAQ

**Which assistants does it work with?**
Any assistant that supports remote MCP servers with OAuth sign-in, including ChatGPT, Claude and Grok.

**Do I need an API key?**
No. You sign in with your Allegro account. A separate access key is available only for clients that cannot use OAuth.

**Can the assistant change my account without asking?**
No. The free reader cannot make any changes. In a profile with editing enabled, every change is shown as a preview first and runs only after you approve it.

**Does the assistant see my buyers' data?**
Direct buyer identifiers such as names and contact details are excluded from order and return results. Order and shipment identifiers may still be visible to the assistant. The buyer Messages module is disabled; dispute and complaint reads can show selected structured details, but not free text.

### Contact

vSprint, an Allegro and marketplace agency, part of Commerion Group: [commeriongroup.com](https://commeriongroup.com)

---

## Polski

### Co robi

Specjalista od Allegro MCP daje asystentowi AI dostęp do odczytu danych Twojego konta Allegro. Asystent odpowiada liczbami z Twojego konta, a nie ogólnymi radami, i pomaga zdecydować, co poprawić.

Główne możliwości:

- **Wyniki reklam** (`wyniki`): koszt, sprzedaż i kliknięcia z Allegro Ads dla całego konta, każdego dnia i każdej grupy reklam.
- **Kampanie i grupy reklam** (`reklamy`): budżety, stawki i oferty, które są w reklamie.
- **Oferty i stany** (`oferty`): cena, stan magazynowy, liczba sprzedanych sztuk, status i odwiedziny każdej oferty.
- **Dane konta** (`sprawdz`): odczyt danych konta, na przykład zamówień i zwrotów, z pominięciem pól bezpośrednio identyfikujących kupującego w tych wynikach.
- **Bezpieczne zmiany tylko w trybie z edycją i za Twoją zgodą:** każdą zmianę asystent najpierw pokazuje w podglądzie i wprowadza dopiero po Twojej zgodzie. Dziennik zapisuje każde działanie.

### Jak podłączyć

To zdalny serwer MCP, więc niczego nie instalujesz.

W swoim asystencie AI (na przykład ChatGPT, Claude albo Grok) dodaj zdalny serwer MCP z darmowym adresem tylko do odczytu `https://toolbox.vsprint.pl/mcp/czytelnik`. Gdy asystent otworzy stronę logowania, zaloguj się w Allegro przez OAuth. Nazwy menu zależą od asystenta i jego wersji, więc sposób dodania zdalnego serwera MCP (własnego łącznika) sprawdź w jego dokumentacji.

Plik ustawień wygląda tak samo jak w części angielskiej powyżej.

### Prywatność i bezpieczeństwo

Dokumenty usługi: [Polityka prywatności](https://toolbox.vsprint.pl/mcp/polityka-prywatnosci), [Regulamin](https://toolbox.vsprint.pl/mcp/regulamin), [Umowa powierzenia](https://toolbox.vsprint.pl/mcp/umowa-powierzenia). Darmowy czytelnik nie może wprowadzać zmian. MCP nie udostępnia raportów Allegro Analytics, w tym rankingów całego rynku.

- Logujesz się bezpośrednio w Allegro, więc serwer nie widzi Twojego hasła.
- W wynikach zamówień i zwrotów asystent nie dostaje pól bezpośrednio identyfikujących kupującego, takich jak imię i nazwisko, adres, e-mail czy telefon. Numery zamówień i przesyłek mogą pozostać, więc wyniki nie są w pełni anonimowe.
- Osobny moduł Wiadomości od kupujących jest obecnie wyłączony. Jeśli dany dostęp obejmuje dyskusje i reklamacje, asystent widzi wybrane pola, np. status, oczekiwanie kupującego, kwotę lub datę, ale nie swobodną treść rozmowy.
- W trybie z edycją każda zmiana wymaga podglądu i Twojej zgody, a dziennik zapisuje każde działanie.
- Dostęp odbierzesz w każdej chwili w Allegro: wejdź w Moje konto, a potem w Powiązane aplikacje.

### Najczęstsze pytania

**Z jakimi asystentami działa łącznik?**
Z każdym asystentem, który obsługuje zdalne serwery MCP z logowaniem OAuth, między innymi z ChatGPT, Claude i Grok.

**Czy potrzebuję klucza API?**
Nie. Logujesz się kontem Allegro. Osobny klucz dostępu jest potrzebny tylko w aplikacjach, które nie obsługują OAuth.

**Czy asystent zmieni coś na koncie bez pytania?**
Nie. Darmowy czytelnik nie może wprowadzać zmian. W trybie z edycją każdą zmianę najpierw pokazuje w podglądzie i wprowadza dopiero po Twojej zgodzie.

**Czy asystent widzi dane moich kupujących?**
W wynikach zamówień i zwrotów ukrywamy imię i nazwisko kupującego oraz jego dane kontaktowe. Asystent może nadal widzieć numery zamówień i przesyłek. Moduł Wiadomości jest wyłączony, a odczyty dyskusji i reklamacji pokazują tylko wybrane pola, bez swobodnego tekstu.

### Kontakt

vSprint, agencja Allegro i marketplace z Commerion Group: [commeriongroup.com](https://commeriongroup.com)

---

This repository contains documentation and registry metadata only. The server source code is not published here.

<!-- mcp-name: io.github.miOS99/specjalista-od-allegro-mcp -->
