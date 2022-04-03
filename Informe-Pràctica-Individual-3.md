Per aquesta pràctica havíem de crear un issue per cada una de les coses a fer, commitejar el codi de la teoria inclòs en una carpeta anomenada pi_3, 
afegir un botó al index.html general que reencaminés amb l’index.html dins de la carpeta pi_3, modificar el funcionament del memori situat a pi_3 perquè tingués en compte el nombre de cartes configurat a les opcions, modificar el funcionament del memori situat a pi_3 perquè tingués en compte la dificultat i per últim, crear una pàgina a la wiki com informa de la pràctica.

Per fer que el memori tingués en compte el nombre de cartes configurat a opcions, hem fet el següent:
Afegim la variable options_data i la funció load al gamecontroller.js per a poder carregar els valors seleccionats a la pantalla d'opcions i posteriorment, executem aquesta funcio load perquè tingui efecte. A la variable game, modifiquem el valor num_cards perquè tingui en compte el valor num_cards de la variable options_data abans carregada.

Per una altra banda, per fer que el memori tingués en compte la dificultat, hem fet petites variacions. Primer, fent que el temps d'exposició de les cartes variï, fent que sigui més llarg a una dificultat més fàcil i més curta a una més difícil. I per acabar, hem fet que els erros restin més o menys segons la dificultat.

setTimeout(() => {
    this.current_card = [];
    for (var i = 0; i < this.items.length; i++) {
	    this.current_card.push({done: false, texture: back});
    }
},**4000**); 

**TEMPS D'EXPOSICIÓ DE LES CARTES**

switch(options_data.dificulty){
> case "easy":
> > **return 100 - this.bad_clicks;**
> > break;
> case "normal":
> > **return 100 - this.bad_clicks * 10;**
> > break;
> case "hard":
> > **return 100 - this.bad_clicks * 20;**
> > break;
> default:
> > return 100 - this.bad_clicks * 20;
};

**FER QUE ELS ERRORS RESTIN MÉS O MENYS**
