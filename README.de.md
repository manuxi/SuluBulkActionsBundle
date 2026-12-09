# SuluBulkActionsBundle (Sulu 3.x)
![tests workflow](https://github.com/manuxi/SuluBulkActionsBundle/actions/workflows/tests.yml/badge.svg?branch=3.x)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://github.com/manuxi/SuluBulkActionsBundle/blob/3.x/LICENSE)
![GitHub Tag](https://img.shields.io/github/v/tag/manuxi/SuluBulkActionsBundle)
![Supports Sulu 3.0 or later](https://img.shields.io/badge/%20Sulu->=3.0-0088cc?color=00b2df)

[🇬🇧 English Version](README.md)

Sammelaktionen für Listen im Sulu-Admin: Zeilen markieren, dann in einem Rutsch veröffentlichen, die Veröffentlichung
zurückziehen, eine Sprache kopieren oder löschen.
Artikel (alle Gruppen), Schnipsel, [Testimonials](https://github.com/manuxi/SuluTestimonialsBundle) und [Events](https://github.com/manuxi/SuluEventBundle) funktionieren ohne weiteres mit allen vier Aktionen; andere Bundles bringen ihren eigenen Handler mit.

![Menü Sammelaktionen in einer Liste](docs/img/bulk-actions-in-list.de.png)

Dies ist der Branch `3.x` für Sulu 3.0. Der Branch `2.x` ist die Version für Sulu 2.6.

## Installation

```console
composer require manuxi/sulu-bulk-actions-bundle
```

1. Bundle in `config/bundles.php` registrieren:
   `Manuxi\SuluBulkActionsBundle\SuluBulkActionsBundle::class => ['all' => true]`
2. Routen in `config/routes_admin.yaml` einbinden:
   ```yaml
   SuluBulkActionsBundle:
       resource: '@SuluBulkActionsBundle/Resources/config/routes_admin.yaml'
   ```
3. Das JS in `assets/admin/package.json` (`"sulu-bulk-actions-bundle": "file:../../vendor/manuxi/sulu-bulk-actions-bundle/src/Resources/js"`)
   und `assets/admin/app.js` (`import 'sulu-bulk-actions-bundle';`) eintragen, dann `npm install --force && npm run build`.
4. Einer Rolle den Kontext „Bulk actions“ geben (siehe Berechtigungen).

## Berechtigungen

Zwei Stufen, damit niemand gesammelt tun kann, was er einzeln nicht darf:

1. **Schalter:** Der Sicherheitskontext `sulu.bulk_actions.actions` („BulkActions“ im Rollenformular) entscheidet, ob
   eine Rolle Sammelaktionen überhaupt nutzen darf. „Live“ erlaubt Veröffentlichen und Zurückziehen, „Bearbeiten“
   erlaubt Sprache kopieren, „Löschen“ erlaubt Löschen (außer `delete_enabled` ist ausgeschaltet, siehe unten). Standardmäßig
   hat ihn niemand; im Rollenformular vergeben.
2. **Einträge:** Jeder Eintrag wird gegen seinen eigenen Sicherheitskontext geprüft, mit derselben Berechtigung („Live“,
   „Bearbeiten“ oder „Löschen“). Bei Artikeln ist das der Kontext der Artikelgruppe (`sulu.article.articles_blog`, ...),
   bei Schnipseln `sulu.snippet.snippets`, bei Testimonials und Events deren eigene Kontexte. Sprache kopieren prüft „Bearbeiten“ in der Zielsprache. Einträge ohne
   Berechtigung werden übersprungen und gemeldet. Das Menü zeigt nur die Aktionen, die in dieser Liste erlaubt sind
   (z. B. nur im Blog-Tab, wenn die Rolle das Recht für Blog hat).

![Berechtigungen der Sammelaktionen im Rollenformular](docs/img/permissions.en.png)

Neue Artikelgruppen brauchen nichts: Ihre Kontexte stehen schon im Rollenformular.

## Ergebnis

Konnten nicht alle markierten Einträge bearbeitet werden, erklärt ein Dialog in der Sprache des Admins, warum: Einträge
ohne Fassung in der gewählten Sprache (vorab erkannt und übersprungen), Einträge ohne Berechtigung und andere Fehler mit
dem Titel des Eintrags. Details: [Ergebnis einer Sammelaktion](docs/results.de.md)

## Sprache kopieren

„Sprache kopieren“ übernimmt den Inhalt einer Sprache für alle markierten Artikel, Schnipsel, Testimonials oder Events in eine andere Sprache,
wie „Sprache kopieren“ im Formular. Ein Dialog fragt nach Quell- und Zielsprache. Das Ergebnis ist immer ein Entwurf;
nichts wird veröffentlicht. Einträge ohne Quellsprache und Einträge, die die Zielsprache schon haben, werden übersprungen
und mit Titel aufgelistet; der Schalter „Vorhandene Fassungen überschreiben“ (Standard: aus) ersetzt vorhandene Entwürfe.
Für Seiten gibt es einen Handler, aber noch keine Liste im Admin (der Seitenbaum kann nicht markieren).
Die Liste der Formulare des [SuluFormBundle](https://github.com/sulu/SuluFormBundle) bekommt nur diese Aktion (Formulare kennen weder Entwurf noch Veröffentlichung), und nur
mit einer Version des Bundles, deren `FormManager` `copyLocale()` kennt.
Details: [Sprache kopieren](docs/copy-locale.de.md)

## Löschen

„Löschen“ entfernt nach einer Rückfrage alle markierten Einträge. Die Aktion erscheint nur für Rollen, die das Recht
„Löschen“ im Kontext „Bulk actions“ und im Kontext der Liste haben; jeder Eintrag wird auf dem Server noch einmal geprüft.
Artikel und Schnipsel werden mit der Nachricht von Sulu entfernt; Testimonials und Events kommen in den Papierkorb und
verschwinden aus Suchindex und Aktivitätsprotokoll wie beim Löschen im Formular.
Details: [Löschen](docs/delete.de.md)

## Konfiguration

```yaml
sulu_bulk_actions:
    delete_enabled: true         # false nimmt Sammel-Löschen allen weg, egal was die Rollen sagen
    resources:                   # optional; Artikel, Schnipsel, Testimonials und Events kommen von selbst dazu
        articles:
            view_prefixes: ['sulu_article.article.list_']
            actions: [publish, unpublish, copy_locale, delete]
```

Eine unter `resources` konfigurierte Liste ersetzt die Vorgaben dieser Ressource: `delete` und `copy_locale` dort ebenfalls eintragen.

## Handler für andere Ressourcen

`Manuxi\SuluBulkActionsBundle\Handler\BulkActionHandlerInterface` umsetzen (wird automatisch getaggt) und die Ressource
mit den Namen ihrer Listenansichten unter `sulu_bulk_actions.resources` eintragen:

```php
public function supports(string $resourceKey, string $action): bool
{
    return 'testimonials' === $resourceKey && \in_array($action, ['publish', 'unpublish'], true);
}

public function handle(string $action, array $ids, string $locale): array
{
    // ... return ['done' => [...ids], 'failed' => [id => message]]
}
```

Zusätzlich `EntryInfoProviderInterface` umsetzen, damit Einträge ohne die Sprache mit klarer Meldung übersprungen werden
und Fehler den Titel statt der ID zeigen (siehe [Ergebnis einer Sammelaktion](docs/results.de.md#eigene-handler)).
`LocaleCopyHandlerInterface` ergänzt die Aktion `copy_locale` (siehe [Sprache kopieren](docs/copy-locale.de.md#eigene-handler)).

## Endpunkt

`POST /admin/api/bulk-actions/{resourceKey}/{action}?locale=de` mit `{"ids": ["..."]}`. Das Präfix ist bewusst nicht
`/admin/api/{resourceKey}/...`, das würde mit den Routen der Ressourcen selbst kollidieren. Die Antwort zählt
`done`, `missing`, `denied` und `failed` (siehe [Ergebnis einer Sammelaktion](docs/results.de.md#antwort-des-endpunkts)).
`copy_locale` nimmt zusätzlich `sourceLocale`, `targetLocale` und `overwrite` (siehe [Sprache kopieren](docs/copy-locale.de.md#endpunkt)).

## Tests

```console
composer install
vendor/bin/phpunit
```
