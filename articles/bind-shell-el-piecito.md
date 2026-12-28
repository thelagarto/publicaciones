---
title: "Bind shell, el piecito"
slug: "bind-shell-el-piecito"
date: 2026-12-28
category: "hack"  # Elige una: hack, bitcoin, nostr, privacidad, linux, think
tags: [firewall, hack, listener, shell, journal, dailypublish]
banner: "Bind shell, el piecito"
summary: "Te explico que es un bind shell y porque deberias mirar ahora tu pc"
---

# Bind shell, el piecito

Imagina que tu PC, el PC de tu nodo Bitcoin o el server de tu empresa es "tu casa"

a nadie le gusta que miren a travEs de la ventana y espiEn lo que sucede dentro

imagina que el atacante ademAs de mirar puede abrir cajones y ver todo lo que contienen,

incluso leer documentos, revisar y hacer copias de todo

quE horror

## Te voy a explicar cOmo funciona el mEtodo "Bind Shell"

y cOmo evitar que el espIa use este mEtodo para "entrar como Pancho por su casa" y hacer lo que se le dE la gana

ahI va, IlustraciOn simplificada del mEtodo

el atacante accede con privilegios mInimos,

software desactualizado,

un archivo que alguien abriO,

una contraseña dEbil, etc

se arma un listener con herramientas mInimas que ya estAn en tu PC, y se abre un acceso,

cOmo una puerta que mantiene abierta con el piecito

El listener ya estA listo para responder a lo que el atacante pregunte desde afuera

el atacante desde afuera lanza otro comando para conectar con el listener

a travEs de esa rendija abierta

la conexiOn se establece,

la PC del atacante ahora puede ejecutar comandos cOmo si estuviese sentado delante del PC de la vIctima

## no te asustes, esto tiene soluciOn,

un firewall impedirA que el atacante pueda enviar comandos aunque le puerta estE abierta pero

Windows suele bloquear data a lo loco y sin sentido y muchas instalaciones de Linux vienen con ufw desactivado.

por eso es importante que el firewall estE funcionando bien configurado

deja fluir el trAfico de informaciOn desde tu PC hacia afuera de forma "relajada" pero controlada, (tambiEn para evitar el Reverse shell :P )

y cuando ve que entra informaciOn desde afuera hacia adentro, la examina y la bloquea si es necesario

porque es normal ver informaciOn que va de nuestra PC hacia afuera y es lOgico que el server al que nos conectamos responda,

es una conversaciOn entre PCs

pero lo que no es normal es que "el server de afuera haga las preguntas y dE Ordenes"

las peores cosas suceden no porque el hacker sea muy malo y estE muy entrenado,

sino porque nadie nos dijo que habIa que vigilar las puertas y verificar quE pasa por ahI.

Quieres tener la PC encendida sin preocupaciones? 

escribime "firewall" 

te paso el comando para revisar tu firewall, si tienes puertos abiertos escuchando 

y cOmo dejarlo bloqueado en Linux y Windows


---

Nunca te pedirE claves, nunca des tus claves.

Fer.-

Pd1 Prefiero el contacto por Nostr 
Pd2 No uso acentos desde el 1999

