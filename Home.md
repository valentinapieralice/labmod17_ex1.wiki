Welcome to the labmod17_ex1 wiki!
# Modellazione di una posata da insalatiera
Per prima cosa, inserisco le immagini dell'oggetto, orientate secondo gli assi.
Creo il box, da cui ricaverò interamente la posata.
Divido il box in _loops_, nel numero che mi permette di creare i dislivelli della forchetta.
# 1. Modellazione del manico
Inizio a modellare il manico: selezionando il modificatore _edit mesh_, inizio a scalare e spostare i vertici; creo la cavità sotto al manico spostando i vertici con la _soft selection_ accesa, con un _falloff_ elevato ed un _bubble_ con valore 1 (creando in questo modo un arco).
Finisco di modellare il manico nella parte del "collo", scalando, alzando ed abbassando i vertici per ottenere il volume corretto di questo.
Modello la punta finale "ad arco" del manico, sporgente verso l' esterno, spostando ulteriormente e scalando i vertici (con _edit mesh_) con la _soft selection_ accesa, e un _falloff_ basso.
# Modellazione della testa della forchetta.
Comincio a formare la testa della posata creando la forma molto sinuosa che le appartiene: aggiungo un _loop_ orizzontale a metà della testa e due verticali a metà dell' altezza dei denti laterali per creare la loro forma angolata.
Sposto e scalo i vertici in modo da replicare la forma della forchetta, con _edit mesh_ e _soft selection_ attivi (_falloff_ basso).
Alzo i denti (spostando) rispetto alla concavità della parte anteriore e ne chiudo leggermente le punte verso l' interno per ricreare la forma voluta, con _edit mesh_ e _soft selection_ attivi (ancora _falloff_ basso).
Miglioro la sinuosità dell' incavo tra i denti e stringo il dente centrale (scalando). Su questa poi aggiungo il modificatore _turbosmooth_.
Creo un secondo _turbosmooth_ per esaltare la sinuosità complessiva della posata.

