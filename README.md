# NovaChat

Team-Chat mit Kanälen, Direktnachrichten und Antworten im Thread. Neue Nachrichten erscheinen sofort bei allen.

Ein Lernprojekt, es gibt keine öffentliche Demo.

- Kanäle anlegen und Mitglieder verwalten
- Erwähnungen, Reaktionen, Anhänge und Benachrichtigungen
- Suche über den ganzen Arbeitsbereich
- Anmeldung, Registrierung und Passwort zurücksetzen

## Mein Teil

Allein umgesetzt, der Code entstand mit Claude Code nach einem Plan, der hier mit im Repository liegt ([novachat-claude-code-plan.md](novachat-claude-code-plan.md)).

## Starten

Die App braucht ein eigenes Firebase-Projekt mit Anmeldung und Firestore. Die Zugangsdaten kommen in `.env.local`, die nötigen Namen stehen in `src/lib/firebase`.

```bash
npm install
npm run dev   # http://localhost:3002
```

## Aufbau

| Ort | Aufgabe |
| --- | --- |
| `src/lib/repositories` | Lesen und Schreiben in Firestore |
| `src/components/chat` | Nachrichten, Threads und Eingabe |
| `src/components/channels` | Kanäle und Mitglieder |
| `src/components/auth` | Anmeldung |

Technik: Next.js, TypeScript, Firebase, Zustand, Tailwind CSS.
