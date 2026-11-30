---
trigger: always_on
---

# Lokalna reguła weryfikacji zmian

Po każdorazowym wprowadzeniu zmiany w tym repozytorium (w postach, stronach, ilustracjach, stylach lub szablonach) sprawdź wyrenderowany efekt na lokalnym serwerze Jekyll pod adresem `http://localhost:8080`:

1. Zweryfikuj, że zmieniona strona lub post zwraca status HTTP `200`.
2. Sprawdź w wyrenderowanym HTML, czy wprowadzone zmiany są poprawnie obecne (np. treść, linki, tagi `<img>`, dołączone arkusze CSS/JS).
3. Dla nowo dodanych lub zmodyfikowanych zasobów statycznych (np. obrazki w `/img/`, pliki w `/static/` lub `/css/`) sprawdź bezpośrednio, że zwracają status HTTP `200`.
4. Do przeprowadzania testów i weryfikacji (np. przy uruchamianiu subagenta testującego) używaj lekkiego modelu (np. `flash`, `flash_lite` / Hydrogen).
