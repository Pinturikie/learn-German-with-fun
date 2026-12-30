# Learn German with fun · გერმანული თამაშით

უფასო, ღია კოდის აპი A1–C1 დონის გერმანულის სასწავლად ქართულენოვანთათვის.
A free, open-source app for Georgian speakers learning German from beginner to advanced (A1–C1).

**▶ თამაში / Play:** https://pinturikie.github.io/learn-German-with-fun/

## რა არის შიგნით

- დონის არჩევა: A1 (556 სიტყვა), A2 (670), B2–C1 (2009) ან ყველა ერთად
- 104 თემა, 3200-ზე მეტი სიტყვა და გამოთქმა: სურათი, ქართული თარგმანი, ხმოვანი გამოთქმა და გერმანული მაგალითები
- 7 თამაში: ბარათები, ქვიზი, მოსმენა, წყვილები, სიტყვის აწყობა, აკრეფა, სწრაფი რაუნდი
- ჭკვიანი გამეორება [FSRS](https://github.com/open-spaced-repetition/ts-fsrs) ალგორითმით (იგივე, რასაც Anki იყენებს)
- რაც უკვე იცი, კატეგორიაში „B1 · უკვე ვიცი“ გადადის და 2 კვირა აღარ გამოჩნდება, რომ მხოლოდ უცნობი სიტყვები ისწავლო
- საკუთარი სიტყვების დამატება, 7-დღიანი სერია, პარამეტრები
- მუშაობს ინტერნეტის გარეშეც და შეიძლება ტელეფონზე აპად დაყენება (PWA)

პროგრესი ინახება მხოლოდ შენს ბრაუზერში (localStorage). ხმას ბრაუზერის ჩაშენებული გერმანული ხმა კითხულობს.

## ტელეფონზე დაყენება

- **Android (Chrome):** გახსენი ბმული → მენიუ ⋮ → „Add to Home screen“ / „Install app“
- **iPhone (Safari):** გახსენი ბმული → Share → „Add to Home Screen“

## How it works (for developers)

A single static page, no build step: `index.html` holds the vocabulary (`TOPICS`), styles and game logic.
Add words by editing the `TOPICS` lines: `Deutsch | ქართული | emoji | German example or note`. Nouns carry their article. A topic's `lv` is its level (`A1` or `A2`; none means B2–C1). Pronunciation is audio only.
Do not rename an existing German headword: saved progress is keyed by it.

- `manifest.webmanifest`, `sw.js`, `icons/`: installable PWA with offline cache (bump `CACHE` in `sw.js` on every release)
- `vendor/ts-fsrs-6.0.1.umd.js`: [ts-fsrs](https://github.com/open-spaced-repetition/ts-fsrs) (MIT), bundled for offline use

Run locally: `python3 -m http.server` and open http://localhost:8000.

Sister app: [Learn Spanish with fun](https://github.com/Pinturikie/learn-Spanish-with-fun).

## License

MIT, see [LICENSE](LICENSE).
