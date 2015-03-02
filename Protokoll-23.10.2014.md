# Gewünschte Themen #
* Repository pattern um zB Ingame Accounts etc gut managen zu können?
* Layer zwischen Vain und Realms mit Rest API? eigenes Projekt? Aufwand?
* mit Laravel 5 Release Projekt noch mal aufsetzen? Upstream dann noch relevant?
* "Projekt" von Exo und Karn ernst zu nehmen?
* Moduleinbindung
* Design von Heinrich verwenden/verwendbar?

# Protokoll #
* "Projekt" von Exo und Karn ernst zu nehmen?
* * Karn bringt das Thema immer wieder auf
* * es soll eine Besprechung mit mehreren verantwortlichen/beteiligten Personen geben, um Optionen abzuwägen
* * von Karns Seite nicht ernst zu nehmen, da er 0 Erfahrung hat
* Design von Heinrich verwenden/verwendbar?
* * wenn wir Angular nehmen, ja - sonst nein
* Angular JS
* * Flo und Otto sehen es auch als sehr fancy an, aber sehen es als potentiellen Blocker
* * Felix versteht den Blocker-Gedanken, hält ihn aber für kontrollierbar und für den einzigen Blocker, den wir dann haben werden
* * wir einigen uns darauf uns mehr mit Angular zu befassen und die Eindrücke in der Anfangsphase des Projekts zu reflektieren und bei Bedarf umzuschwenken
* * alle schauen sich Material bis zum übernächsten Wochenende (Anfang November) dazu an:
* * * http://campus.codeschool.com/courses/shaping-up-with-angular-js/intro
* * * https://docs.angularjs.org/tutorial/step_00
* * * https://laracasts.com/lessons/laravel-and-angular
* Coding Abend am Samstag den 01.11.2014
* Layer zwischen Vain und Realms mit Rest API? eigenes Projekt? Aufwand?
* * REST Anbindung wäre overhead
* * auch SOAP wird nur für Dinge wie IG Mail etc verwendet, wo es unvermeidbar ist, sonst direkte DB Verbindung
* * Zugriffe auf Realm laufen abgekapselt über einen eigenen Provider
* Repository pattern um zB Ingame Accounts etc gut managen zu können?
* * allgemein als sinnvoll angesehen in Verbindung mit Providern für die API
* * nicht für Eloquent Models
* Account Mapping
* * HP Account ist Root Account und IG Accounts sind mit diesem verknüpft und haben auch die root id in der Realm-DB eingetragen
* * Accounts, die Chars auf beiden Realms haben können, sorgen dafür, dass man immer zwischen Realms unterscheiden muss
* * vorerst nach den Planungen von Daejv arbeiten und von Accounts für beide Realms ausgehen
* Moduleinbindung
* * wird später geklärt (Code WE)
* mit Laravel 5 Release Projekt noch mal aufsetzen? Upstream dann noch relevant?
* * Upstream Merges wöchentlich weiterhin