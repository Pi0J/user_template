---
name: tf-docs-check
description: Sprawdza w oficjalnej dokumentacji dostawcy AzureRM (przez Playwright MCP), czy dany zasób ma dany argument, w wersji dostawcy z .terraform.lock.hcl. Użyj, gdy użytkownik pyta, czy argument/atrybut zasobu azurerm_* istnieje, albo przed dodaniem argumentu, którego nie jesteś pewien.
---

## Wejście

- Typ zasobu AzureRM, np. `azurerm_storage_account`.
- Nazwa argumentu, np. `min_tls_version`.

Jeśli którejś wartości brakuje, zapytaj użytkownika.

## Procedura

1. **Wersja dostawcy.** Jeśli istnieje `.terraform.lock.hcl`, odczytaj z bloku
   `provider "registry.terraform.io/hashicorp/azurerm"` wartość `version` (np. `4.81.0`).
   Jeśli pliku lub bloku brak, zaznacz, że nie udało się ustalić wersji.
2. **Adres dokumentacji.** Nazwa strony to typ zasobu bez prefiksu `azurerm_`.
   - Wersja znana: `https://registry.terraform.io/providers/hashicorp/azurerm/<wersja>/docs/resources/<nazwa>`
   - Wersja nieznana: `https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/<nazwa>`
3. **Otwórz stronę przez Playwright MCP** (`browser_navigate`, potem `browser_snapshot`
   lub `browser_find`). Znajdź argument w sekcji Argument Reference. Odczytaj wersję widoczną na stronie.
   Dla zasobu, który nie istnieje, strona zwróci 404.
4. **Nie zgaduj.** Wynik musi wynikać z tego, co widać na stronie.

## Wynik

Zwróć dokładnie jeden z wyników:

- `ZNALEZIONO`: argument jest opisany na stronie.
- `NIE ZNALEZIONO W SPRAWDZONEJ WERSJI`: strona się załadowała, ale argumentu na niej nie ma (lub zasób nie istnieje w tej wersji).
- `NIE ZWERYFIKOWANO`: nie udało się otworzyć lub odczytać strony (błąd Playwright MCP, brak przeglądarki, błąd sieci).
  Nie odpowiadaj z pamięci.

Do wyniku dołącz:
- adres otwartej strony,
- sprawdzoną wersję, jeśli jest widoczna,
- krótkie uzasadnienie (jedno, dwa zdania).

Jeśli wersji z `.terraform.lock.hcl` nie ustalono, napisz o tym wprost i oznacz wynik jako
**sprawdzony w najnowszej dokumentacji (`latest`)**, bo może się różnić od używanej wersji.

## Zakończenie

Zakończ po sprawdzeniu dokumentacji. Nie edytuj plików `.tf` ani żadnych innych plików
i nie uruchamiaj `terraform plan`/`apply`. Decyzję o zmianie kodu podejmuje użytkownik.
