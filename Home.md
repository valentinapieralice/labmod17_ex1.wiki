Welcome to the labmod17_ex1 wiki!
# Modellazione di una posata da insalatiera
Per prima cosa inserisco le immagini dell'oggetto (che cancellerò dopo aver dato una prima forma alla posata), orientate secondo gli assi. <br>
Creo il _box_, da cui ricaverò interamente la forchetta. <br>
Divido il _box_ in _loops_, nel numero che mi permette di creare i dislivelli dell'oggetto.
# 1. Modellazione del manico
Inizio a modellare il manico: selezionando il modificatore _edit mesh_, inizio a scalare e spostare i vertici; creo la cavità sotto al manico spostando i vertici con la _soft selection_ accesa, con un _falloff_ elevato ed un _bubble_ con valore 1 (creando in questo modo un arco). <br>
Finisco di modellare il manico nella parte del "collo", scalando, alzando ed abbassando i vertici per ottenere il volume corretto di questo. <br>
Modello la punta finale "ad arco" del manico, sporgente verso l' esterno, spostando e scalando ulteriormente i vertici (con _edit mesh_, _soft selection_ accesa e un _falloff_ basso). <br>
# Modellazione della testa della forchetta.
Comincio a formare la testa della posata creando la forma molto sinuosa che le appartiene: aggiungo un _loop_ orizzontale a metà della testa e due verticali a metà dell' altezza dei denti laterali per creare la forma angolata che verrà smussata dal _turbosmooth_. <br>
Sposto e scalo i vertici per replicare la forma della forchetta, con _edit mesh_ e _soft selection_ attivi (_falloff_ basso). <br>
Elimino i _loops_ superflui orizzontali al centro dell' oggetto, su tutto il perimetro della posata: selezionando il modificatore _edit poly_, scelgo la modifica per _edge_; scelgo il parametro _loop_ e, tornando sul modello, faccio doppio clic sul loop da rimuovere (per selezionarlo nella sua interezza); poi scelgo il comando _remove_ e contemporaneamente premo _ctrl_ + _alt_ (in modo da rimuovere anche i vertici pertinenti). <br>
Alzo i denti (spostando) rispetto alla concavità della parte anteriore e ne chiudo leggermente le punte verso l' interno per ricreare la forma voluta, con _edit mesh_ e _soft selection_ attivi (ancora un _falloff_ basso). <br>
Miglioro la sinuosità dell' incavo tra i denti e stringo il dente centrale (scalando).
# Rifinitura dell' oggetto.
Con il _turbosmooth_ per esaltare la sinuosità complessiva della posata.

