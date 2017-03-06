Pentru a rula codul mai intai urmati pasii de aici https://github.com/overtone/overtone/wiki/Installing-overtone (instalare Leiningen si Overtone). In loc de _tutorial_, denumiti proiectul _sequencer-project_.

In proiect, inlocuiti fisierul core.clj cu fisierul de aici.

Porniti un nou REPL folosind comanda `lein repl` in directorul proiectului.

Porniti server-ul SuperCollider utilizand comenzile `(use 'overtone.core)`, apoi `(boot-external-server)`.

Incarcati fisierul: `(load-file "src/sequencer_project/core.clj")`.

Incarcati namespace-ul proiectului: `(in-ns 'sequencer-project.core)`.

Acum puteti rula exemplele din cod. Functiile play primesc ca argument o structura muzicala (_music-block_, _track_ sau _song_) si un instrument. Momentan am creat un singur instrument pentru testarea lor. Inainte sa rulati, sa dati sonorul cat mai incet.

Un _music-block_ este o secventa de acorduri, _harmonic-block_, care are asociat un _rhythm-block_, o secventa de momente la care vor fi redate acordurile, un moment pentru fiecare acord. In urmatoarele versiuni _rhythm-block_ va retine si durata fiecarui acord.

Un _track_ este o secventa de music-block-uri, iar un _song_ contine mai multe track-uri, redate simultan.

Exemple:

- Play music-block: `(play mb-test bell)`

- Play track: `(play tr-test bell)`

- Play song: `(play sng-test bell)`

- Sterge music-block de pe pozitia 1 din track: `(remove-mblock tr-test 1)`, creand un nou track.  
Puteti sa redati track-ul creat `(play (remove-mblock tr-test 1) bell)`.  
Voi defini si functia de stergere care va adauga pauze in locul music-block-ului sters.

- Adauga un music-block pe pozitia 1 din track: `(add-mblock tr-test (:chord-vec mb-test) 1)`, creand un nou track.  
Il puteti reda `(play (add-mblock tr-test (:chord-vec mb-test) 1) bell)`.



