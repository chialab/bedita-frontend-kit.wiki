## Della Navigazione

**NON** costruire mai gli URL delle rotte a mano con concatenazione di stringhe ma usare sempre "URL.build(...)" rifacendosi a rotte definite in "routes.php", utilizzando il nome e passando i parametri richiesti. Le rotte vengono gestite con un sistema di priorità, e c'è sempre la rotta fallback a "/objects/<id-oggetto>" (che va appunto costruita con Url.build()). Se non esiste una rotta specifica per l'URL richiesto, ma l’oggetto richiesto è in una posizione nell’albero (grafo) BEdita, allora si viene rimandati sulla rotta /path/to/object, che è gestita dalla action fallback.
Esempio di rotta costruita con URL.build() che manda a un oggetto "child": `Url.build({ '_name': 'pages:objects', '_entity': child })`

## Delle objectTypesConfig

In questi campi si specificano i set MINIMI di relazioni che si vogliono avere sempre: significa che, in maniera lazy, verranno scaricate quelle relazioni per quei tipi di oggetti in ogni circostanza, in ogni pagina.
Anche se sono caricamenti lazy vanno quindi tenuti al minimo.

## Dello autoHydrateAssociations

L’ autoHydrateAssociations è una configurazione per cui si decide fino a quale profondità re-idratare i contenuti ottenuti attraversando una relazione che a destra (o sinistra, nel caso la si guardi come inversa), ha tipi eterogenei, per cui l’ORM di BEdita NON idrata gli oggetti in automatico, perché causerebbe un N+1 problem.
Se la relazione è omogenea, non serve. Se è eterogenea, mettendo la relazione "has_<nome>" tra le autoHydrateAssociations vuol dire che, sempre in maniera lazy, gli oggetti ottenuti da <oggetto>.has_<nome> vengono reidratati, quindi anziché trovarmi 3 ObjectEntity di tipo objects mi trovo 1 User, 1 ObjectEntity di tipo document, ecc.

Il fatto che sia "lazy" significa che il sistema si mette a scaricare le relazioni quando effettivamente vengono usate nei template (quando ci si accede ciclandoci, ad esempio).

In `autoHydrateAssociations' => [ 'see_also' => 1]`, la profondità delle autoHydrateAssociations è da intendersi nel senso: quando attraversi (ad esempio) la relazione see_also, idrata gli oggetti che trovi. Supponendo di partire da un documento, di cui vuoi prendere gli oggetti relazionati “pippo”, di cui vuoi prendere i see also, devi idratare la relazione see_also a profondità 2, se quei see_also ti servono ricchi, ma va soprattutto idratata la relazione pippo a profondità 1.



