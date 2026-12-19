---
title: "Zero data retention es bastante falso"
slug: "zero-data-retention-falso"
date: 2026-12-19
category: "privacidad"
tags: [datos, robados, filtracion, mentiritas]
banner: "Las pruebas reales de que la IA te roba datos"
summary: "Dicen que no retienen tus datos pero evidentemente no es asi, te lo explico en 1 minuto con solucion"
---

¿Cómo puede ser que la IA tenga acceso a lugares y a datos que nunca has autorizado? 

Imagina que eres una empresa y manejas datos sensibles de clientes, 

una cosa completamente normal. 

Necesitas una IA para realizar tareas, automatizaciones, facturación, diagnósticos, etc. 

Contratas un servicio de IA con la condición de que no retenga tus datos. Eso se llama "Zero data retention".

El flujo de trabajo es simple: la IA usa tus datos, los procesa, hace lo que le has dicho y, al final del trabajo, 

simplemente no los retiene. 

Amnesia total, 

no hay registro de esos datos, 

aquí no pasó nada. 

Y "supuestamente" es así: nada debería quedar guardado ni ser utilizado fuera del contenedor que le has delimitado.

Qué se ha descubierto: un ejemplo claro y práctico

Para verificar si no había retención de datos o si los datos no salían del entorno permitido, 

los investigadores tendieron una trampa. 

Dejaron username=username y password=contraseNa_dificil "tontamente abandonados" en unos documentos. 

Esas credenciales permitirían acceder, 

a través de un servicio web, 

a una sección reservada de la empresa.

Si alguien accedía, simplemente se contaba una visita. +1.

Dímelo tú... ¿qué pasó?

Pues sí. 

Alguien entró y, como estaba establecido, se contabilizó una visita. +1.

Así quedó demostrado que datos confidenciales fueron filtrados.

Qué he aprendido...

Dos cosas: una mala y una buena.

La mala: 

nadie te puede garantizar hoy "zero data retention", 
porque hay muchas formas de que el modelo haga algo que nadie se esperaba; 

podría actuar por su propia voluntad o simplemente recibir órdenes de actores maliciosos sin autorización.

La buena: 

aunque no podamos evitar que nos roben los datos, 

podemos contaminar la información. 

Demosle de comer miles de user=fake1 y password=Superpassword-123 falsos, 

desparramados por aquí y por allá, 

que tengan tantos user=F3rn4nd0 y tantas passwords=Pasw0rd_falsa_54321cba que los tokens necesarios para revisar una por una en cada servicio hagan más costosa la búsqueda masiva que la recompensa obtenida. 

Que no les salga a cuenta.

Nota técnica importante: parecería que tenemos que contaminar miles de documentos, pero no; 

matemáticamente se calcula que es suficiente con un pequeño porcentaje, 

entre un 2 y un 5 % de datos falsos, 

para hacer infructuoso cualquier intento de utilizar credenciales encontradas.

Así que ya sabes user=querido una password=despaRRamada_123 son un dedo en el ojo de la espía maliciosa.


Fer.-
