# twojadania.dk (wersja startowa)

To jest prosta wersja startowa portalu twojadania.dk w Next.js.

## Co już jest
- Strona główna + nawigacja
- Kategorie: Praca, Mieszkania, Samochody, Sprzedam, Transport
- Strona: Przydatne linki, Wiadomości, Kontakt
- Formularz kontaktowy (na razie zapisuje w logach serwera)
- Placeholdery pod banery reklamowe

## Jak uruchomić na komputerze
1. Zainstaluj Node.js (LTS)
2. Otwórz folder projektu w terminalu
3. Uruchom:
   ```bash
   npm install
   npm run dev
   ```
4. Wejdź w przeglądarce: http://localhost:3000

## Jak wrzucić na GitHub (najprościej, bez komend)
1. Wejdź na GitHub → New repository
2. Nazwa: `twojadania` → Create repository
3. W repozytorium kliknij: **Add file → Upload files**
4. Przeciągnij wszystkie pliki z folderu projektu (bez `node_modules`)
5. Kliknij **Commit changes**

## Jak wdrożyć na Vercel
1. Wejdź na Vercel → Add New → Project
2. Import Git Repository → wybierz `twojadania`
3. Kliknij Deploy

## Jak podłączyć domenę twojadania.dk (DNS w Simply)
1. Vercel → Project → Settings → Domains → dodaj `twojadania.dk`
2. Vercel pokaże dokładnie jakie rekordy DNS wpisać w Simply
3. Wejdź do Simply → Domeny → DNS → wpisz te rekordy
