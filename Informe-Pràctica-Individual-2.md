Per aquesta pràctica havíem de crear un issue per cada una de les coses a fer, crear un “personal access token” i guardar-lo dins de BAS o al nostre dispositiu mòbil, crear una carpeta que es deia pi_2 i pujar al repositori el codi de teoria “Codi de la teoria 02 Primera Pantalla”, modificar el index.html principal perquè sigui un menú general de les pràctiques individuals, en el qual havíem de crear un botó que ens redirigeixes a l’index.html de la pàgina feta a teoria i crear un títol i doneu-li un estil a la pàgina., modificar el CSS perquè el menú del joc quedes centrar utilitzant GRID de CCS, aplicar un estil que lligués amb el de la pàgina principal i fer que el botó sortir anés al menú principal, aplicar aquest mateix estil a la pantalla de joc fent que les cartes sortissin centrades i que tingués un estil coherent amb la resta de pàgines i com a última tasca, crear aquesta pàgina de la Wiki per explicar tot allò que havíem fet com a informe de la pràctica.

En referència a una de les primeres tasques que vam haver de realitzar, la de crear un Token d'accés, a continuació detallo com ho vaig fer.

Els tokens d'accés personal (PAT) són una alternativa al us de contrasenyes per a l'autentificació a GitHub quan fas servir l'API de GitHub o les línies de comanda.

Per crear-lo, primer de tot s'ha de verificar l'adreça de correu electrònic. Si ja vas dur a terme aquesta acció en el seu moment, a la part superior dreta de qualsevol pàgina de GitHub, cliquem sobre la nostra foto de perfil i seleccionem l'apartat de Configuració.

Un cop dintre, a la barra lateral esquerra hi trobarem l'apartat "Ajustaments de desenvolupador". Entrem dintre i trobarem, també a la barra lateral esquerra, l'apartat "Tokens d'Access Personal". Cliquem i ens sortirà un botó amb l'opció de "Generar un nou token".

Un cop cliquem aquest botó, haurem d'assignar un nom descriptiu al nostre token, haurem d'assignar un temps de venciment (on tenim des de set dies, fins il·limitat) i seleccionarem els permisos que desitgem atorgar-li a aquest token, en el meu cas, tots.

Un cop fet tot això, fem click sobre "Generar Token".

Per acabar, per poder utilitzar aquest token, haurem d'autoritzar-lo. Per a realitzar aquesta acció, haurem de clicar a la part superior dreta de qualsevol pàgina de GitHub, on la nostra foto de perfil i seleccionem l'apartat de Configuració.

Seguirem els mateixos passos duts a terme anteriorment, anirem a "Ajustaments de desenvolupador" i "Tokens d'Access Personal" i un cop dintre, al costat del token que acabem de crear, clicarem sobre "Configurar el SSO". A la dreta de l'organització per a la qual ens agradaria autoritzar el token, fem click a autoritzar.

Per altra banda, en referència als problemes trobats, haig de dir que només he tingut un. A la pantalla de joc, les cartes no he sigut capaç de centrar-les en el GRID de CSS que anteriorment havia utilitzat per a centrar el menú principal. Per al qual, la manera que he fet servir per centrar-les ha sigut posat el text-align: center al container en el qual es trobaven.