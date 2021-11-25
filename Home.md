# Aufgaben von Herrn Mester:

## Gruppenaufgabe git / github
Sie sollen nun in einer Gruppe eine typische Zusammenarbeit mit Unterstützung von git einüben. Dazu können Sie sich zwischen zwei Möglichkeiten entscheiden:
1. Es wird ein vorhandenes Projekt in einem anderen Modul für diesen Zweck genutzt. Gruppengröße zwischen 5 und 7 Personen. Dies macht natürlich nur Sinn, wenn noch einiges dort zu tun ist und sie noch ausreichend viele Änderungen und Beiträge von jeder/n Teilnehmer/in damit managen können.

2. Es gibt ein gesondertes „Spielprojekt“ als praktische Aufgabe. Dafür können Sie eine Gruppenzusammensetzung „recyclen“ oder eine neue Gruppe bilden. Gruppengröße zwischen 5 und 7 Personen.
Projektinhalt: Erstellen Sie eine kleine statische Website mit mehreren Seiten, in denen die wichtigsten git-Kommandos kurz erklärt werden. Nutzen Sie Abbildungen aus „Lean Git Branching“ (s. Indiv. Aufg.)
- Zuerst HTML-Seiten mit textuellen Inhalten anlegen (jeder ein Kommando) - Aufgaben parallel verteilen (sprechen Sie sich ab!):
- index-html erstellen
- Impressum erstellen
- div-Container für Formatierung festlegen
- css dazu erstellen und in index und Impressum einbinden
- (jeder) css in „seiner Datei“ einbinden
- Abbildungsverzeichnis anlegen
- (jeder) Abbildung in „seiner Datei“ einbinden
- einer: CSS in allen Dateien einbinden inkl. Umschreiben div-Container - fancy Logo einbinden / Header und Footer auf den Seiten
- Korrekturlesen auf inhaltliche Korrektheit
- Prüfung auf grafische Korrektheit
Was ist in beiden Fällen konkret zu tun?
a) Verwenden Sie in Ihrer Gruppe für die geordnete Versionierung und Zusammenarbeit git und github! Sie sollten alle Dateien / Artefakte Ihres Projekts damit managen, also nicht nur den Code. (Nebeneffekt: Sie haben damit auch ein professionelles Projektarchiv.)
NB: Sollten Sie keine Klarnamen verwenden / keine ihren Namen eindeutig verratende Accounts verwenden, muss dem Repo eine Tabelle beiliegen, die die Accounts/Kürzel Ihren Klarnamen zuordnet.
Nochmal etwas kleinschrittiger formuliert:
– Einer legt das Repo initial auf github an, jeder cloned sich dieses.
– Jeder muss im Rahmen der Bearbeitung mehrere (in einem lokal und remote synchronisierten Zweig untergebrachte) commits im Repo haben unter Berücksichtigung des Branching-Modells (und davor natürlich jeweils fetch vom remote realisiert haben)
– Jeder hat seinen fertiggestellten Teil/Zweig in den production-Zweig überführt.
– Es sollte täglich ein funktionierender / präsentabler Stand in remote/production gemerged werden

b) Für die Zusammenarbeit mit git verweist Chacon auf ein gemeinsames / geteiltes Repository (im einfachen Fall) oder einen fork/pull-Mechanismus, vgl. https://www.git-scm.com/book/de/v2/Verteiltes-Git- Verteilter-Arbeitsablauf , Abschnitt „zentralisierter Arbeitsablauf“ oder „Arbeiten mit Integrationsmanager. Praktische Vorgehensweisen zur Zusammenarbeit finden sich in Artikeln wie z.B. https://medium.com/anne- kerrs-blog/using-git-and-github-for-team-collaboration-e761e7c00281 oder https://medium.com/@jonathanmines/the-ultimate-github-collaboration-guide- df816e98fb67
       T3-WebIT, Prof. Dr. A. Mester - 2 - r1463
 Übungsblatt zum Thema Versionsverwaltung
Einigen Sie sich auf ein Zusammenarbeits- und Branching-Modell, sowie auf einzuhaltende git/github-Regeln. Dokumentieren Sie dies in einer Datei „UnsereRegeln“ im Repo.

c) Während der Projektdurchführung halten Sie sich bitte an das Branching-Modell und synchronisieren Sie bitte mindestens projektarbeitstäglich (u.a. fetch, push). Es werden Beiträge / commits von allen Beteiligten in das Repository erwartet.

d) Die Abgabe des Repository nach Abschluss des Projekts erfolgt
über https://www.dropbox.com/request/w0JAR7emwU7WMUjxqrYh