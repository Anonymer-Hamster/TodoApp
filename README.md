# TodoApp - Einfache Todo-Verwaltung für meine Aufgabenliste

Eine einfache Aufgabenverwaltung für die Übung 4 aus Software Engineering.

Dieses Repository dient zum praktischen Kennenlernen von Git. Jedes Szenario der Angabe ist in der Commit-Historie an der Commit-Nachricht „Szenario X: …“ erkennbar (`git log --oneline --graph --all`).

---

## Szenario 1: Ein neues Projekt erstellen

**Was ist der Unterschied zwischen Working Directory, Staging Area und Repository?**
- **Working Directory:** der Projektordner mit den Dateien, die man gerade bearbeitet.
- **Staging Area (Index):** ein Zwischenbereich, in dem mit `git add` die Änderungen vorgemerkt werden, die in den nächsten Commit kommen sollen.
- **Repository:** der `.git`-Ordner, in dem Git alle Commits (Versionen) dauerhaft speichert.

**Warum müssen Dateien vor einem Commit mit `git add` vorgemerkt werden?**
Damit man genau auswählen kann, welche Änderungen in einen Commit kommen. So kann man z. B. nur einen Teil der geänderten Dateien committen und zusammengehörige Änderungen in einem sauberen, logischen Commit bündeln.

**Welche Informationen werden in einem Commit gespeichert?**
- ein Snapshot (Stand) aller versionierten Dateien
- ein eindeutiger Hash (Commit-ID)
- Autor/in (Name, E-Mail) und Zeitpunkt
- die Commit-Nachricht
- ein Verweis auf den bzw. die Vorgänger-Commits (Eltern)

---

## Szenario 2: Änderungen nachvollziehen

**Was zeigt `git diff` an?**
Die Unterschiede zwischen dem Working Directory und der Staging Area, also die Änderungen, die noch nicht mit `git add` vorgemerkt wurden. Hinzugefügte Zeilen werden mit `+`, entfernte Zeilen mit `-` markiert.

**Worin unterscheiden sich `git diff` und `git diff --staged`?**
- `git diff`: Working Directory ↔ Staging Area (noch nicht vorgemerkte Änderungen)
- `git diff --staged`: Staging Area ↔ letzter Commit (Änderungen, die in den nächsten Commit kommen)

**Warum sind aussagekräftige Commit-Nachrichten wichtig?**
Sie machen die Historie nachvollziehbar: Man (und das Team) sieht auch später noch, *was* und *warum* etwas geändert wurde. Das erleichtert die Fehlersuche, Code-Reviews und das gezielte Rückgängigmachen einzelner Änderungen.

---

## Szenario 3: Einen Fehler rückgängig machen

**Was ist der Unterschied zwischen `git restore` und `git restore --staged`?**
- `git restore <datei>` verwirft die Änderungen an der Datei im Working Directory und setzt sie auf den Stand der Staging Area bzw. des letzten Commits zurück.
- `git restore --staged <datei>` entfernt die Datei nur aus der Staging Area (macht `git add` rückgängig). Die Änderungen in der Datei selbst bleiben erhalten.

**Welche Änderungen gehen beim Wiederherstellen einer Datei verloren?**
Bei `git restore <datei>` gehen alle Änderungen verloren, die weder committet noch gestaged wurden. Diese können danach nicht wiederhergestellt werden. Bei `git restore --staged` geht nichts verloren.

---

## Szenario 4: Ein neues Feature entwickeln (Branching)

**Warum verwendet man Branches?**
Um parallel an verschiedenen Dingen (Features, Bugfixes, Experimenten) arbeiten zu können, ohne die stabile Hauptversion (`main`) zu verändern.

**Was passiert mit den Dateien beim Wechsel zwischen Branches?**
Git ersetzt die Dateien im Working Directory durch den Stand des letzten Commits auf dem Ziel-Branch. Änderungen, die nur auf dem anderen Branch committet wurden, „verschwinden“ daher aus dem Ordner, sind aber im Repository weiterhin gespeichert.

**Welche Vorteile bietet die Entwicklung neuer Funktionen in eigenen Branches?**
- `main` bleibt stabil und lauffähig.
- Mehrere Personen bzw. Features können unabhängig voneinander entwickelt werden.
- Unfertige oder fehlgeschlagene Experimente können einfach verworfen werden.
- Änderungen können vor dem Zusammenführen geprüft werden (z. B. per Pull Request).

---

## Szenario 5: Das neue Feature integrieren (Merge)

**Was passiert bei einem Merge?**
Git führt die Änderungen eines Branches in den aktuellen Branch zusammen. Haben sich beide Branches weiterentwickelt, erstellt Git einen Merge-Commit mit zwei Vorgängern, der beide Entwicklungslinien vereint.

**Was versteht man unter einem Fast-Forward-Merge?**
Wenn der Ziel-Branch (z. B. `main`) seit dem Abzweigen keine eigenen Commits bekommen hat, muss nichts zusammengeführt werden. Git verschiebt dann einfach den Branch-Zeiger nach vorne auf den letzten Commit des Feature-Branches. Es entsteht kein Merge-Commit. (In diesem Repository: Szenario 5, Tag `szenario-5-merge`.)

**Warum kann ein Branch nach einem erfolgreichen Merge gelöscht werden?**
Ein Branch ist nur ein Zeiger auf einen Commit. Nach dem Merge sind alle seine Commits auch in `main` enthalten, es geht also nichts verloren. `git branch -d` verweigert das Löschen sogar, solange ein Branch noch nicht gemergt ist.

---

## Szenario 6: Einen Merge-Konflikt lösen

**Wann entsteht ein Merge-Konflikt?**
Wenn zwei Branches dieselbe Stelle (z. B. dieselbe Zeile) einer Datei unterschiedlich geändert haben und Git deshalb nicht automatisch entscheiden kann, welche Version übernommen werden soll.

**Wie kennzeichnet Git widersprüchliche Änderungen?**
Mit Konfliktmarkierungen direkt in der Datei:
```
<<<<<<< HEAD
Version des aktuellen Branches
=======
Version des Branches, der gemergt wird
>>>>>>> feature-layout
```
Zusätzlich zeigt `git status` die Datei als „both modified“ unter „Unmerged paths“ an.

**Wie kann ein Merge-Konflikt aufgelöst werden?**
1. Die betroffene Datei im Editor öffnen.
2. Entscheiden, welche Version (oder eine Kombination) gelten soll, und die Konfliktmarkierungen entfernen.
3. Die Datei mit `git add` als gelöst markieren.
4. Den Merge mit `git commit` abschließen.

Alternativ kann der Merge mit `git merge --abort` abgebrochen werden.

---

## Szenario 7: Einen Fehler in der Versionsgeschichte korrigieren

**Wie funktioniert `git revert`?**
`git revert <commit>` erstellt einen neuen Commit, der genau die gegenteiligen Änderungen des angegebenen Commits enthält (hinzugefügte Zeilen werden entfernt und umgekehrt).

**Warum wird beim Revert ein neuer Commit erzeugt?**
Damit die bestehende Historie nicht verändert wird. Der fehlerhafte Commit bleibt nachvollziehbar erhalten, und die Korrektur ist als eigener Schritt dokumentiert. Das ist besonders wichtig, wenn andere die Commits bereits (z. B. über ein Remote-Repository) haben.

**Was ist der Unterschied zwischen `git revert` und `git reset`?**
- `git revert` macht eine Änderung durch einen *neuen* Commit rückgängig. Die Historie bleibt erhalten, daher ist es sicher für bereits geteilte Commits.
- `git reset` setzt den Branch-Zeiger auf einen früheren Commit zurück. Die späteren Commits verschwinden aus der Historie des Branches (die Historie wird umgeschrieben). Das sollte man nur bei lokalen, noch nicht gepushten Commits verwenden.

---

## Szenario 8: Änderungen vorübergehend sichern (Stashing)

**Wozu dient `git stash`?**
Es speichert noch nicht committete Änderungen in einem Zwischenspeicher und setzt das Working Directory auf den Stand des letzten Commits zurück. Später können die Änderungen wiederhergestellt werden.

**Wann ist Stashing sinnvoll?**
Wenn man mitten in einer unfertigen Arbeit kurz etwas anderes erledigen muss (z. B. einen dringenden Bugfix auf einem anderen Branch, oder `git pull`), die halbfertigen Änderungen aber noch nicht committen möchte.

**Was ist der Unterschied zwischen `git stash apply` und `git stash pop`?**
- `git stash apply` stellt die Änderungen wieder her, der Eintrag bleibt aber in der Stash-Liste.
- `git stash pop` stellt die Änderungen wieder her und entfernt den Eintrag anschließend aus der Stash-Liste.

---

## Szenario 9: Mit einem Remote-Repository arbeiten

**Was ist der Unterschied zwischen einem lokalen und einem Remote-Repository?**
Das lokale Repository liegt auf dem eigenen Rechner. Dort arbeitet und committet man, auch offline. Ein Remote-Repository liegt auf einem Server (z. B. GitHub) und dient zum Sichern und Teilen des Projekts mit anderen. Die beiden werden mit `push`, `fetch` und `pull` synchronisiert.

**Worin unterscheiden sich `git fetch` und `git pull`?**
- `git fetch` lädt nur die neuen Commits vom Remote herunter und aktualisiert `origin/main`. Der eigene Branch und das Working Directory bleiben unverändert.
- `git pull` = `git fetch` + `git merge`: lädt die Änderungen herunter und führt sie sofort in den aktuellen Branch zusammen.

**Was passiert bei `git push`?**
Die lokalen Commits, die auf dem Remote noch fehlen, werden hochgeladen und der entsprechende Branch auf dem Server wird aktualisiert. Ist das Remote inzwischen weiter (hat Commits, die lokal fehlen), lehnt Git den Push ab. Dann muss man zuerst `git pull` machen.

---

## Szenario 10: Zusammenarbeit im Team (Pull- bzw. Merge-Requests)

**Wie können mehrere Entwickler gleichzeitig an einem Projekt arbeiten?**
Alle arbeiten mit einem gemeinsamen Remote-Repository, das jede Person klont. Jede/r entwickelt auf einem eigenen Branch, pusht diesen auf das Remote, und die Branches werden anschließend (z. B. über Pull Requests) in `main` zusammengeführt. Mit `git pull` holt sich jede/r regelmäßig den aktuellen Stand.

**Welche Aufgabe haben Pull Requests bzw. Merge Requests?**
Ein Pull Request ist eine Anfrage, die Änderungen eines Branches in einen anderen (meist `main`) zu übernehmen. Er ermöglicht Code-Reviews, Diskussionen und Kommentare zu den Änderungen sowie automatische Tests, bevor gemergt wird.

**Warum sollte der Hauptbranch möglichst stabil bleiben?**
Weil alle Teammitglieder von `main` aus neue Branches erstellen und darauf aufbauen und weil `main` oft die ausgelieferte bzw. lauffähige Version darstellt. Fehler in `main` betreffen sofort alle. Deshalb werden Änderungen zuerst in eigenen Branches entwickelt und geprüft.
