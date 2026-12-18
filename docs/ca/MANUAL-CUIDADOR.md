# Manual per a qui configura VeuTV

*[Versión en castellano](../MANUAL-CUIDADOR.md)*

Aquest manual és per a tu si prepares l'aplicació per a una altra persona: un familiar o
algú que cuides. Qui mira la televisió no necessita entrar mai a la configuració.

## 1. Entrar a la configuració

1. A la pantalla de canals, **mantén premut** el botó «Configuració» mig segon (es pot
   canviar, mira l'apartat 6). Mentre el mantens, el botó es va omplint. Un toc normal no
   fa res.
2. Apareix la frase «Per entrar a la configuració, premi el número N» amb tres números.
   Prem el número que es demana. Si t'equivoques, apareix una altra pregunta; si
   t'equivoques tres vegades seguides, es torna als canals. Aquesta pregunta es pot
   desactivar (apartat 6).
3. Tria la part que vols canviar: **Canals**, **Programes gravats** (apartat 5),
   **Funcionament** o **Idioma i catàleg**.
   **Quant a** mostra la versió de l'aplicació (amb el seu número de compilació), el
   contacte i l'enllaç per donar suport al projecte a Ko-fi; és aquí i no a l'ajuda perquè
   la persona usuària no surti de l'aplicació per accident. «Tornar als canals» torna a la
   pantalla principal.

La pregunta no és una contrasenya: només evita que s'hi entri per accident.

<p>
  <img src="../img/ca/tablet-confirmacion-v.png" alt="Pregunta per entrar a la configuració: «Per entrar a la configuració, premi el número N», amb tres botons de colors amb números i el botó Tornar." width="320">
  <img src="../img/ca/tablet-configuracion-v.png" alt="Configuració: el botó Tornar als canals i els botons Canals, Programes gravats, Funcionament, Idioma i catàleg i Quant a." width="320">
  <img src="../img/ca/tablet-acerca-v.png" alt="Quant a: la versió i el número de compilació, una frase sobre VeuTV, l'autor, el contacte i els botons Escriure un correu, Pàgina de l'autor i Convida'm a un cafè a Ko-fi." width="320">
</p>

> Les captures d'aquest manual són d'una configuració d'exemple en una tauleta, amb quatre
> canals públics i sense logotips.

## 2. La llista de canals

A **Canals**:

- A dalt, «Tornar» torna a l'elecció de la part de la configuració.
- Cada canal apareix com un botó amb el seu color. **Toca'l per canviar-lo.**
- Al costat de cada canal (a sota, en un telèfon), les **fletxes** el pugen o el baixen una
  posició i la **paperera** l'elimina, després de preguntar. L'ordre d'aquesta llista és
  l'ordre dels botons a la pantalla principal (d'esquerra a dreta i de dalt a baix).
- «Cercar» (al catàleg) i «Afegir» (a mà) afegeixen un canal (mira els apartats 3 i 4).
  Pots tenir fins a **12 canals**; te'n recomano almenys 3. Amb 12, per afegir-ne un altre
  n'has d'eliminar un.

A **Idioma i catàleg**:

- L'**idioma**: «Castellano» o «Català». El triat apareix marcat.
- **Catàleg**: si es mostren o s'amaguen (per defecte) els canals del catàleg que no es
  poden veure a VeuTV.

<p>
  <img src="../img/ca/tablet-config-canales-v.png" alt="Canals de la configuració: el botó Tornar, el títol Canals: 4 de 12, la llista de canals amb fletxes i paperera, i els botons Cercar i Afegir." width="320">
</p>

## 3. Afegir un canal des del catàleg

1. Prem «Cercar». La primera vegada es baixa la llista de canals de
   [TDTChannels](https://www.tdtchannels.com/), que triga uns segons, i se'n desa una
   còpia al dispositiu. Les vegades següents es fa servir aquesta còpia, també sense
   internet; s'indica de quin dia és.
2. Escriu part del nom a «Cercar un canal» (no cal posar accents) o desplaça't per la
   llista. També pots cercar per zona, per exemple «Cataluña».
3. Toca el canal. S'obre el formulari ja omplert: revisa'l, tria la posició i el color,
   prem «Provar el canal» i després «Afegir». El canal no s'afegeix fins que prems
   «Afegir».

<p>
  <img src="../img/ca/tablet-catalogo-v.png" alt="Catàleg de canals: la data de la còpia, el botó Cercar actualitzacions, el desplegable Categoria o zona, el camp Cercar un canal i la llista de canals; els que ja estan afegits apareixen en verd clar." width="320">
  <img src="../img/ca/tablet-formulario-v.png" alt="Formulari d'un canal nou, omplert des del catàleg: nom, adreça de l'emissió, adreces alternatives, logotip, posició, color i identificació del reproductor." width="320">
</p>

**Cercar actualitzacions** comprova si TDTChannels ha canviat la llista (canals nous o
adreces noves) i, només si és així, baixa la nova i diu quants canals nous hi ha. Els
canals que ja tens afegits no canvien.

Per acotar la llista, tria una **categoria o zona** al desplegable (per exemple
«Generalistas», «Informativos» o «Cataluña»; els noms són els del catàleg, en castellà);
entre parèntesis, quants canals té.

A la llista:

- Els canals que ja tens apareixen en **verd clar** amb «Ja és als seus canals»; els pots
  afegir igualment. Els altres, en gris fosc.
- «No es pot veure a VeuTV»: el canal no té cap emissió que l'aplicació pugui reproduir
  (per exemple, només és a YouTube o no emet per internet). Aquests canals només apareixen
  si has triat «Mostrar» a l'apartat «Catàleg» de la configuració, i no es poden triar.
- Els avisos de zona («només funciona des de Catalunya» o «des d'Espanya») volen dir que
  alguna adreça només es veu des d'aquesta zona. Si el dispositiu és fora, fes servir una
  altra adreça del canal o prova'l abans de desar-lo.

Algunes emissions només funcionen si l'aplicació s'identifica d'una manera concreta (una
capçalera `User-Agent`). Quan el catàleg ho indica, VeuTV la configura sola en afegir el
canal.

Si el catàleg no es pot baixar (la primera vegada, sense internet), prem «Torna-ho a
provar» o «Afegir a mà».

## 4. Afegir a mà o canviar un canal

El formulari té aquests camps:

| Camp | Obligatori | Què cal posar |
|---|---|---|
| Nom | Sí | El nom que veurà la persona, curt i clar (màxim 40 caràcters). |
| Adreça de l'emissió | Sí | L'adreça HLS del canal; comença per `https://` o `http://` i sol acabar en `.m3u8`. |
| Adreça alternativa 1 i 2 | No | Altres adreces del mateix canal. Si la principal falla, «Torna-ho a provar» prova la següent. |
| Adreça del logotip | No | Una imatge PNG, JPEG o WebP. Es baixa en desar i es desa al dispositiu. |
| Posició a la llista | Sí | On apareix el botó. En afegir, es proposa el final. Si tries una posició ocupada, aquest canal i els següents baixen una posició. |
| Color | Sí | Un dels 12 colors, en una llista desplegable. Al costat de cada color s'indica quin canal el fa servir: convé que cada canal en tingui un de diferent. |
| Identificació del reproductor (User-Agent) | No | Només si l'emissió no es veu sense. «Cap (la normal)», «Navegador Chrome a Windows», «Chrome amb Chromecast» (les dues que fa servir TDTChannels) o «Una altra», per escriure-la. Si la canvies, s'aplica a totes les adreces del canal. Els canals del catàleg ja la porten posada. |

- **Provar el canal** obre la reproducció tal com la veurà la persona usuària. En prémer
  «Sortir» (o Enrere) tornes al formulari amb tot el que hi has escrit.
- **Afegir** (o **Desar**, si el canal ja existia) el desa i torna a la llista. Mentre
  faltin el nom o l'adreça, o hi hagi una adreça no vàlida, el botó apareix en gris i no
  fa res; a sobre s'indica què falta. «Provar el canal» funciona tan aviat com hi ha una
  adreça vàlida.
- **Cancel·lar** surt sense desar; si has canviat alguna cosa, ho pregunta abans.
- **Eliminar el canal** (només en un canal ja desat) demana confirmació.

Si el logotip no es pot baixar, el canal es desa igualment i s'avisa. L'aplicació ho torna
a provar cada vegada que s'obre.

> **Important:** VeuTV no comprova si una adreça és legítima. Afegeix només emissions
> públiques de les mateixes cadenes o que tinguis dret a veure.

## 5. Programes gravats

A més dels canals en directe, VeuTV pot mostrar **programes complets que les mateixes cadenes
publiquen a YouTube** en llistes de reproducció (per exemple, tots els episodis d'un
concurs). Es configuren a **Programes gravats**, igual que els canals:

- Pots tenir fins a **10 programes**. La llista funciona com la de canals: un toc en un
  programa per canviar-lo, fletxes per moure'l i paperera per eliminar-lo.
- «Cercar» mostra un catàleg de programes de canals oficials de les cadenes, inclòs a
  l'aplicació. El seu botó **Cercar actualitzacions** comprova si he publicat al web de VeuTV
  una llista més nova (programes o episodis nous) i, si és així, la baixa i diu quants
  programes nous hi ha. Només es connecta quan el prems. Si no hi ha connexió o la llista no
  és vàlida, continua la que hi havia.
- «Afegir» demana l'**enllaç de la llista de YouTube**: a YouTube, obre la llista de
  reproducció del programa i copia'n l'enllaç amb «Compartir». Ha de contenir «list=». Com
  als canals, tries el nom, el color i la posició.
- «Provar el programa» el reprodueix sense desar-lo.
- Amb algun programa afegit, a la pantalla principal apareix el botó **Gravats**, després
  dels canals.

**Avís de YouTube.** La primera vegada que afegeixes un programa apareix la pantalla
«Programes gravats i YouTube». Explica que els programes es veuen amb el reproductor oficial
de YouTube i que Google rep dades del reproductor (com l'adreça IP i quin vídeo es veu), i
té enllaços a les condicions de YouTube, a la privadesa de Google i a la de VeuTV. Per
continuar, toca **Accepto**. Només es pregunta un cop.

En mirar-los:

- VeuTV recorda per on va cada programa i continua on es va deixar.
- Quan s'acaba un episodi comença el següent. «Anterior» i «Següent» canvien d'episodi.
- Els botons «− 1 min», «Inici» i «+ 1 min» s'activen a Funcionament (apartat 6).
- YouTube pot mostrar anuncis, i VeuTV no els pot saltar.

> **Important:** VeuTV no comprova qui publica la llista. Afegeix només llistes dels canals
> oficials de les cadenes.

## 6. Funcionament

Ajustos per adaptar l'aplicació a la persona que la fa servir. Cada canvi es desa al
moment; no cal prémer «Desar».

<p>
  <img src="../img/ca/tablet-funcionamiento-v.png" alt="Funcionament: la pregunta Demanar un número per entrar a la configuració amb Sí i No, els temps de Configuració, Sortir i Ajuda amb els botons menys i més, i l'apartat Reproducció." width="320">
</p>

| Ajust | Per defecte | Què fa |
|---|---|---|
| Demanar un número per entrar a la configuració | Sí | Amb «No», després de mantenir premut «Configuració» s'entra directament. |
| Temps que cal mantenir premut «Configuració» | 0,5 segons | De 0,5 a 5 segons, en passos d'una dècima, amb «−» i «+». Si els mantens premuts, el valor avança sol. |
| Temps que cal mantenir premut «Sortir» per tancar l'aplicació | 0,5 segons | Igual que l'anterior. |
| Temps que cal mantenir premut «Ajuda» | Mig segon | Igual que l'anterior. Evita que un toc sense voler obri l'ajuda. |
| Mostrar el volum en gran en apujar-lo o abaixar-lo | Sí | En canviar el volum (amb «−» i «+» o amb els botons de l'aparell) apareix uns segons el nivell en percentatge, sobre la imatge. Si l'aplicació ja estava instal·lada abans, conserva el valor que tenia. |
| Reforçar el volum dels canals | No | Per als canals que se senten fluixos amb el volum de l'aparell al màxim: «Una mica» o «Molt». Amb «Molt», en alguns canals el so pot distorsionar-se. No canvia els programes gravats. |
| Als programes gravats, botons per retrocedir o avançar 1 minut i tornar a l'inici | No | Afegeix «− 1 min», «Inici» i «+ 1 min» sota la imatge. Venen desactivats perquè la pantalla tingui menys botons. |
| Mostrar el programa que s'emet en posar un canal | Sí | Quan la imatge es comença a veure, apareixen uns segons a baix el títol del programa i el seu horari. Fa servir la guia de programació de TDTChannels, que es baixa com a molt un cop al dia. Només funciona amb canals afegits des del catàleg i que tinguin guia. |
| En horitzontal, amagar els botons i ampliar la imatge | 10 segons | Temps sense tocar la pantalla després del qual la imatge ocupa tota la pantalla: de 3 a 60 segons, d'un en un, o «Mai», que deixa els botons sempre a la vista. En vertical no s'amaguen mai. |
| Cantonada del botó de menú | A dalt a la dreta | On apareix el botó de les tres línies que torna a mostrar els botons. L'altaveu ratllat (sense so) surt a l'altra cantonada de la mateixa vora. |
| Color del botó de menú | Vermell | Vermell, groc, verd, blau o blanc. |

Amb TalkBack activat, els botons no s'amaguen mai.

La primera vegada que la imatge s'amplia, Android pot mostrar un avís propi sobre la
pantalla completa (per exemple, «Per sortir, llisca…»). Tanca'l una vegada i no torna a
sortir.

L'**ajuda** de l'aplicació mostra els temps triats i, si la imatge s'amplia, explica el
botó de menú.

## 7. Mesures contra els tocs sense voler

Moltes persones grans toquen la pantalla sense voler, amb tremolors o amb més d'un dit.
VeuTV té aquestes proteccions:

| Protecció | Com funciona | Es pot ajustar |
|---|---|---|
| **Mantenir premut** «Configuració», «Sortir» i «Ajuda» | Un toc normal no fa res. Mentre es manté premut, el botó s'omple de color; si s'aixeca el dit abans que s'ompli, no passa res. | Sí: el temps de cada botó, de 0,5 a 5 segons (apartat 6). |
| **Pregunta del número** | Per entrar a la configuració cal prémer el número que es demana entre tres. Tres errors seguits tornen als canals. | Sí: es pot desactivar (apartat 6). |
| **Tocs repetits** | Després de posar un canal, sortir-ne, silenciar, tornar-ho a provar o obrir l'ajuda, durant un segon no es té en compte cap altre toc. Així, un tremolor o un doble toc no posa un canal i el treu amb el mateix gest. | No. |
| **Botó Enrere** | Mentre es mira un canal, fa el mateix que «Sortir»: torna als canals. A la configuració torna a la pantalla anterior. | No. |
| **Configuració separada** | La persona usuària no veu cap menú: «Quant a», els enllaços externs i els ajustos són a la configuració. | No. |

Si a la persona li costa mantenir premut un botó, redueix el temps. Si obre la
configuració o tanca l'aplicació sense voler, augmenta'l.

## 8. Ús diari (per explicar-ho a la persona usuària)

El [manual d'ús](MANUAL-US.md) ho explica amb captures i el pots imprimir. En resum:

- En obrir l'aplicació apareixen els canals. **Un toc** en un canal el posa.
- Mentre es mira un canal:
  - «Silenciar» treu el so i el botó passa a dir «Activar el so»;
  - «−» i «+» abaixen i apugen el volum; també els botons de volum del dispositiu;
  - «Sortir» torna als canals. El botó Enrere del dispositiu fa el mateix.
  - En horitzontal, els botons s'amaguen després d'una estona sense tocar la pantalla; el
    botó de menú els torna a mostrar (apartat 6).
- Si hi ha programes gravats, el botó «Gravats» obre la seva llista. Un toc en un programa el
  posa on es va deixar; «Anterior» i «Següent» canvien d'episodi.
- Si un canal no es pot veure, apareix «No es pot veure aquest canal» i el botó «Torna-ho a
  provar».
- Per tancar l'aplicació, cal mantenir premut «Sortir» a la pantalla de canals (mig segon, o
  el temps triat a l'apartat 6).
- El botó **«Ajuda»** (amb un interrogant) mostra aquest resum a la mateixa aplicació, amb
  frases curtes i lletra gran.

## 9. Gratuïta i privada

- **Gratuïta:** sense compres, subscripcions ni anuncis (als programes gravats, YouTube hi pot
  posar els seus). Si et és útil, pots donar suport al
  projecte des de «Quant a», de manera voluntària.
- **Sense compte:** no cal registrar-se ni iniciar sessió.
- **Sense recollir dades:** no té analítiques, rastrejadors ni informes automàtics d'errors.
  No rebo cap informació de com es fa servir.
- **Sense servidors propis:** els canals, els ajustos i la còpia del catàleg es desen al
  dispositiu, i se n'esborren en desinstal·lar l'aplicació. Si tens activada la còpia de
  seguretat d'Android, Google en pot desar una còpia al teu compte per recuperar-los en un altre
  dispositiu. La pots desactivar als ajustos d'Android.
- **Només el permís d'internet:** no accedeix a la ubicació, els contactes, la càmera, el
  micròfon ni els fitxers.
- Només es connecta als servidors de les emissions i dels logotips configurats, a
  TDTChannels per al catàleg i la guia de programació i, si hi ha programes gravats, a
  YouTube.
- **Programes gravats:** es veuen amb el reproductor de YouTube, i mentrestant Google rep
  dades del reproductor segons la seva pròpia política de privadesa. Si no afegeixes
  programes gravats, VeuTV no es connecta a YouTube.

Més detalls a la [política de privadesa](https://gabimarti.github.io/veutv/ca/privacitat.html).

## 10. Problemes freqüents

| Problema | Què cal fer |
|---|---|
| «No es pot veure aquest canal» | Comprova la connexió a internet. Prova el canal des de la configuració. Algunes emissions només es veuen des d'una zona geogràfica o han canviat d'adreça: cerca l'adreça actual al web oficial de la cadena. |
| El canal no té logotip | Revisa l'adreça del logotip. Ha de ser una imatge PNG, JPEG o WebP (no SVG) de menys d'1 MB. |
| En horitzontal desapareixen els botons | És la imatge ampliada: toca el botó de menú. Perquè no passi, tria «Mai» a Funcionament (apartat 6). |
| Els textos surten en un altre idioma | Tria l'idioma a «Idioma i catàleg». A Android 13 o superior també el pots triar als ajustos d'Android, a l'apartat d'idioma de l'aplicació. |
| La pantalla de canals no gira | Respecta el bloqueig de rotació d'Android: desactiva'l si la vols fer servir en horitzontal. La reproducció gira sempre. |
