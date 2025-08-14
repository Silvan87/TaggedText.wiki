# Esempi della sintassi TaggedText e come usarla

Supponiamo di voler scrivere un articolo o una pagina HTML o un report o un libro o qualcosa di cui vogliamo concentrarci solo sul suo contenuto. A volte capita che quel contenuto debba essere in formato markdown per un post, in HTML per una newsletter, e magari lo vogliamo anche in diverse lingue. Potrebbe essere molto utile scrivere il contenuto una sola volta e avere diversi modelli (template) che possano produrre diverse pubblicazioni contemporaneamente. Soprattutto quando vorremo aggiornare lo scritto, potremo modificare la sola fonte del contenuto e propagare la modifica ovunque.

Questi esempi servono a suggerire dei casi d'uso, ma non mostreranno tutte le funzionalità di TaggedText, per le quali si rimanda alla _documentazione tecnica_ e al _manuale dell'utente_ nella cartella [docs](https://github.com/Silvan87/TaggedText/tree/master/docs/ita).

Un caso classico è la scrittura di un libro, con indice, capitoli, titoli, formattazione in linea, immagini. Vediamo il contenuto sorgente, saltando la parte dei modelli (template) perché è quella che va maggiormente studiata, ma anche, una volta pronta, è quella di cui ci si può "dimenticare":

[[https://raw.githubusercontent.com/Silvan87/TaggedText/refs/heads/master/docs/source/wiki/images/tagged-text-content-example-it.png|alt=Esempio di contenuto scritto in Tagged Text]]

Notare lo stile principale di TaggedText. Si usa un cancelletto per definire un tag che qualifica una porzione di testo che può rimanere in linea o andare a capo. È anche possibile tabulare il contenuto senza che abbia effetti sul contenuto. La colorazione della sintassi distingue tra tag di primo livello (con 1 solo cancelletto) e di secondo o successivo livello (con 2 o più cancelletti). Il secondo aspetto caratterizzante è la qualificazione di una porzione di testo dentro un testo taggato. Questo viene fatto con lo stile dei commenti **/\***in-linea**\*/** che si ritrovano in vari linguaggi di programmazione con l'aggiunta di un fine qualificatore **\*/**. È anche possibile specificare un tag in linea senza contenuto, per esempio **#**N**#** serve come segnaposto per inserire una nota che sarà automaticamente numerata. Anche il simbolo **#** è relativo ad un diffuso modo di definire commenti in vari linguaggi di programmazione. L'idea di fondo è avere il testo così com'è, inserendo dei tag che come dei commenti specificaranno come dovrà essere trattato il testo.

Vediamo ora una possibile pubblicazione basata sul contenuto appena visto:

[[https://raw.githubusercontent.com/Silvan87/TaggedText/refs/heads/master/docs/source/wiki/images/tagged-text-publication-example-it.png|alt=Esempio di pubblicazione prodotta con Tagged Text]]

I modelli che creano una pubblicazione sono ovviamente riutilizzabili per tanti dei nostri contenuti. Potremmo avere un modello base che genera e-book e poi dobbiamo solo personalizzare alcuni aspetti quando produrremo futuri e-book.

Un altro esempio ricorrente è la scrittura di un report, dove magari abbiamo degli oggetti da descrivere con varie proprietà, per esempio dei test. Così, possiamo definire il contenuto astratto dell'oggetto e poi usarlo in un modello per costruire una tabella o un paragrafo che riporti in modo più discorsivo o formattato lo stato di questo oggetto. Ecco un esempio di contenuto sorgente:

[[https://raw.githubusercontent.com/Silvan87/TaggedText/refs/heads/master/docs/source/wiki/images/tagged-text-content-example-2-it.png|alt=Esempio di contenuto scritto in Tagged Text]]

Ed ecco un esempio di cosa potrebbe generare un modello TaggedText:

[[https://raw.githubusercontent.com/Silvan87/TaggedText/refs/heads/master/docs/source/wiki/images/tagged-text-publication-example-2-it.png|alt=Esempio di pubblicazione prodotta con Tagged Text]]

Verrà ora illustrata qualche regola per i modelli (template) per farsi un'idea di come si passa dal contenuto sorgente alla pubblicazione, che in questi casi è sempre un file html, ma potrebbe essere qualsiasi file testuale. Questa mini guida per esempi è molto introduttiva e per una completa padronanza di TaggedText si rimanda alla _documentazione tecnica_ e al _manuale utente_.

L'autore è libero di inventare i tag che desidera: titolo, paragrafo, nome, colore, data-pubblicazione, enfatizza, ecc. Poi dovrà creare una regola sul file modello per gestire questi tag inventati. Qui sono raccolti sono alcuni esempi, le regole per i modelli (template) sono illustrate nella _documentazione tecnica_ (attualmente più completa) e nel _manuale dell'utente_ (ancora non pronto), entrambi nella cartella [docs](https://github.com/Silvan87/TaggedText/tree/master/docs/ita).