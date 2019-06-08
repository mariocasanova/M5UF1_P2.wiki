Welcome to the M5UF1_P2 wiki!


#  **1 CREAR APLICACIONS AMB JAR**

**1.** Crea un JAR amb una aplicació que ens mostri “Hola món!”, explica clarament com i
quines instruccions has fet anar per crear-lo.

**2.** Executa el JAR, i mostra el seu resultat.

Crearem un nou projecte amb una classe main, la qual mostrarà un missatge **Hola mon**

![](https://github.com/mariocasanova/M5UF1_P2/blob/master/1.png)

Llimpiarem i executarem el projecte a la seguent opció:

**Run - Clean And Build Project**

![](https://github.com/mariocasanova/M5UF1_P2/blob/master/2.png)

Podrem observar el resultat d'estat correcte

![](https://github.com/mariocasanova/M5UF1_P2/blob/master/3.png)

Buscarem la linea que ens dona l'arrel del jar crear automaticament

![](https://github.com/mariocasanova/M5UF1_P2/blob/master/5.png)

_C:\Users\Mario\Documents\NetBeansProjects\M5UF1_P2_mcasanova\target\M5UF1_P2_mcasanova-1.0-SNAPSHOT.jar_

![](https://github.com/mariocasanova/M5UF1_P2/blob/master/4.png)

#  **2 INCLOURE JAR'S A LA MEVA APLICACIÓ**

**1.** Descarrega't el JAR DAWUtils.jar, l'API d'aquest JAR i l'exemple ProvaUtils.java.

**2.** Crea el teu propi package i actualitza el fitxer ProvaUtils.java de forma que estigui
dins d'aquest.

Primer dde tot un cop descarregats els arxius, afegirem un JAR _DAWUtils.jar_ al nostre projecte.

![](https://github.com/mariocasanova/M5UF1_P2/blob/master/addjar.png)

![](https://github.com/mariocasanova/M5UF1_P2/blob/master/jaragregat.png)

Executarem la nostra aplicació

![](https://github.com/mariocasanova/M5UF1_P2/blob/master/log.png)

![](https://github.com/mariocasanova/M5UF1_P2/blob/master/executelog.png)

**3.** Intenta executar ProvaUtils. Cal fer-ho de tres formes diferents:

  - Fes ús de l'opció -classpath
  - Posa el JAR en el teu CLASSPATH
  - Inclou el JAR dins el teu MANIFEST.MF
  - Quina de les tres opcions anteriors trobes millor?
  - Detalla tot comentant el codi que fa en general el programa i en concret cada línia, el
       programa ProvaUtils.java1


En aquesta classe podem veure com es realitza una instancia de la classe _Log_ , amb un arxiu amb l'extensió _.log_ dins seu. Apart dels missatges de testing imprimits anteriorment.
Despres crea diferents logs amb diferents estats on treu un missatge diferent per cada estat.
I tot aixo embolcallat en un _try cath_ per si algún proces d'escritura dels logs falla.

 - **Info**

![](https://github.com/mariocasanova/M5UF1_P2/blob/master/info.png)

 - **Warning**

![](https://github.com/mariocasanova/M5UF1_P2/blob/master/warning.png)

 - **Error**

![](https://github.com/mariocasanova/M5UF1_P2/blob/master/error.png)
