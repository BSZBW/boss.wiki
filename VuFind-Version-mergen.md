Hier sind die Schritte, die man machen muss, um BOSS auf die aktuelle VuFind Version zu mergen, am Beispiel von Release 4.1. Diese Anleitung funktioniert nur dann, wenn es absolut keine Anpasungen von uns in den VuFind Modulen gibt. Alle anpassungen müssen in unseren eigenen Modulen sein. 

1. `git remote add vufind https://github.com/vufind-org/vufind.git`
2. `git checkout -b vufind-upgrade`
3. `git fetch vufind release-4.1`
4. Symlinks `local` und `config` löschen (die Daten bleiben im eigenen Repository erhalten)
5. `git merge vufind/release-4.1 -X theirs` das mergt den VuFind Code in unseren und "bevorzugt" den Code von VuFind. 
6. Jetzt sollte man die config.ini von VuFind mit unserer vergleichen und ggfs Einträge nachziehen
7. Nun muss man die Symlinks wiederherstellen und kann dann den Branch testen
8. Wenn es nicht klappt, kann man jederzeit wiederzurück zum `develop`-Branch. 




