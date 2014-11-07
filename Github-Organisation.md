# Git Organisation

![gitforkmodel](http://oi57.tinypic.com/moqau.jpg)

## Kurzfassung:
* Entwickler arbeiten auf dem Team-Fork im `dev` und den `feature`-branches.
* Scrum-Master managen Pull-Requests und Team-branch-merges

## Remote ändern 
falls von hpi-swt2 statt dem fork geklont wurde:
```
git remote remove origin
git remote add origin git@github.com:TEAMFORK/event-und-raumplanung.git

# damit meldungen wie "your master-branch is 1 commit behind origin/master" angezeigt werden:
git branch --set-upstream master origin/master
```