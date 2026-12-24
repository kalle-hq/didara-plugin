# didara für Claude

[didara](https://didara.kalle.tech) ist eine Unterrichtsplanung für Lehrkräfte in Deutschland: Lerngruppen, Unterrichtsreihen, Stunden, Arbeitsblätter, Tests und das Referendariat an einem Ort. Dieses Plugin bringt didara in Claude, damit du im Chat planst und alles Fertige direkt in deinem didara landet.

## Was das Plugin mitbringt

- **Skills:** Kurze Abläufe für Stunde, Reihe, Material, Test, Korrektur, Unterrichtsbesuch und mehr. Die Daten deiner Stunde, deine Regeln und die Kriterien für das Ergebnis liest Claude dabei aus deinem didara-Konto.
- **Deine Arbeitsweise als Skill:** `mit-didara-arbeiten` sagt Claude, wie du mit didara arbeitest, etwa Fertiges gleich eintragen und gründlich recherchieren. Den gleichen Text findest du in didara unter „Konto“ › „Verbindungen“ zum Kopieren.
- **Agenten:** Helfer, die eine Stunde aus Sicht des Prüfgremiums prüfen, ein Material so ansehen, wie es gedruckt wird, und nach einer Änderung die übrigen Stellen nachziehen.
- **Den Konnektor:** die Verbindung zu deinen Daten in didara. Claude liest dort deine Reihen und Stunden und trägt ein, was ihr zusammen erarbeitet. Jede Änderung kannst du in didara unter „Konto“ › „Verbindungen“ › „Änderungen“ zurücknehmen.

## Was du brauchst

Ein didara-Konto, das freigeschaltet ist. Trag dich auf [didara.kalle.tech](https://didara.kalle.tech) ein; sobald dein Konto freigeschaltet ist, meldest du dich beim Verbinden des Konnektors damit an.

## Zum Ausprobieren

- „Welche Reihen laufen gerade in didara, und was kommt als Nächstes?“
- „Bereite mit didara die nächste Stunde meiner Reihe in der 7b vor. Zeig mir zuerst Ideen.“
- „Erstelle in didara das Arbeitsblatt zu dieser Stunde, mit Aufgaben für jedes Niveau.“

## Installieren

- **Claude (Web, Desktop, Cowork):** Einstellungen › Plugins, didara suchen und hinzufügen. Danach im Plugin unter „Konnektoren“ didara verbinden und dich anmelden.
- **Claude Code:** dieses Repository als Marktplatz hinzufügen und das Plugin installieren:

  ```
  /plugin marketplace add <dieses Repository>
  /plugin install didara@didara
  ```

## Datenschutz und Kontakt

Wie didara mit deinen Daten umgeht, steht in der [Datenschutzerklärung](https://didara.kalle.tech/datenschutz). Anleitung und Kontakt stehen auf der [Hilfe zum Konnektor](https://didara.kalle.tech/hilfe); dort steht auch, wie du eine Sicherheitslücke meldest. Den Betreiber nennt das [Impressum](https://didara.kalle.tech/impressum).

## Lizenz

Siehe [LICENSE](LICENSE).
