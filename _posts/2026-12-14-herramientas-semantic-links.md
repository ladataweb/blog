
---
layout: post
title: '[Fabric] Herramientas de semantic-link labs'
date: 2026-12-14 07:48:00 -0300
slug: herramientas-semantic-link-labs
tags:
- fabric semantic-links
- sempy
- sempy_labs
- fabric training 
- fabric tutorial 
- fabric tips 
- fabric argentina 
- fabric cordoba 
- microsoft fabric
- fabric jujuy 
- ladataweb 
- fabric
description: 'En este artículo exploramos las herramientas de Semantic Link Labs dentro del ecosistema de Microsoft Fabric. Mostraremos como usar la librería y algunas de las herramientas principales como el análisis de buenas prácticas y el uso de memoria del modelo semántico.'
legacy: true
tumblr_id: '835984407924998144'
faqs:
  - q: '¿Qué es semantic links?'
    a: 'Semantic Links es un concepto dentro del ecosistema de Microsoft Fabric que permite establecer relaciones semánticas entre diferentes ítems, facilitando la automatización y consulta de datos de manera más estructurada y eficiente.'
  - q: '¿Qué es sempy?'
    a: 'Sempy es la librería de Python que permite interactuar con Semantic Links dentro del ecosistema de Microsoft Fabric, facilitando la creación, consulta y gestión de relaciones semánticas entre diferentes ítems de manera programática.'
  - q: '¿Qué es semantic-link labs?'
    a: 'Semantic Link Labs es una biblioteca de Python desarrollada por la comunidad que amplía las capacidades de Semantic Link, ofreciendo funcionalidades adicionales para trabajar con ítems semánticos dentro del ecosistema de Microsoft Fabric.'
  - q: '¿Cuál es la diferencia entre Semantic Link y Semantic Link Labs?'
    a: 'Semantic Link es la librería oficial de Microsoft para trabajar con relaciones semánticas, mientras que Semantic Link Labs es una extensión desarrollada por la comunidad que añade funcionalidades adicionales y herramientas complementarias para trabajar con ítems semánticos dentro del ecosistema de Microsoft Fabric.'   
  - q: '¿Qué es sempy_labs?'
    a: 'Sempy_labs es una extensión de la librería sempy que integra funcionalidades de Semantic Link Labs, permitiendo trabajar con ítems semánticos y ejecutar análisis avanzados dentro del ecosistema de Microsoft Fabric.'
  - q: '¿Qué herramientas o prácticas puedo hacer con sempy_labs?'
    a: 'Con sempy_labs podemos realizar diversas tareas como ejecutar análisis de buenas prácticas sobre nuestro modelo semántico, analizar el uso de memoria del modelo, y gestionar relaciones semánticas de manera más eficiente dentro del ecosistema de Microsoft Fabric.'
---

Hemos hablando antes de semantic-link en el blog y puede haber confusión en muchos casos puesto que este no es otro artículo sobre la librería oficial de microsoft.

En este artículo veremos algunas funciones de semantic-link labs, similar al de microsoft pero por la comunidad con otras opciones para ejecutar contra nuestros ítems.

<!--more-->

Antes de comenzar necesitamos conocer la definición asique continuamos como nos gusta hacer aquí en LaDataWeb:

> *Semantic Link Labs es una biblioteca de Python diseñada para utilizarse en notebooks de Microsoft Fabric. Esta biblioteca amplía las capacidades de Semantic Link al ofrecer funcionalidades adicionales que permiten integrarse y trabajar con él de manera fluida.*<br>
> 
> *El objetivo de Semantic Link Labs es simplificar los procesos técnicos, permitiendo que las personas se concentren en actividades de mayor nivel y que las tareas más adecuadas para ser realizadas por máquinas se gestionen de manera eficiente y sin intervención humana.*

Podríamos decir que no es una u otra, sino una comunidad tomando la base y sumando en un proyecto colaborativo nuevas funciones. La comunidad añadió nuevas posibilidades.

## Pre requisitos

Esta librería no es de libre albedrío por asi decir, puesto que requiere una capacidad de Fabric, deben ser corrida en Fabric notebooks, instalación de librería semantic-link-labs.

> *NOTA: Si no conocen añadir al ambiente una librería externa, pueden **[leer este artículo](<https://blog.ladataweb.com.ar/entornos-y-librerias-de-codigo-para-tus-notebooks/>)**.*

## Funciones de interés

Sin mucha más introducción. Aquí algunas de las funciones de interés que pueden correr:

Podemos hacer consultas por ítems al estilo de lo que nos ofrecen la Rest API.

<div class="npf_row"><figure class="tmblr-full" data-orig-height="626" data-orig-width="994"><img src="https://64.media.tumblr.com/8872ce66100f0d203e0c89da3427231e/afef75f2cb62c121-95/s1280x1920/e9fc1d0e7195d0d374227b34af250656d1f1bf76.pnj" data-orig-height="626" data-orig-width="994" srcset="https://64.media.tumblr.com/8872ce66100f0d203e0c89da3427231e/afef75f2cb62c121-95/s1280x1920/e9fc1d0e7195d0d374227b34af250656d1f1bf76.pnj 994w" sizes="(max-width: 994px) 100vw, 994px"></figure></div>

Hay algunas funciones que ya estaban en semantic links, pero añaden funcionalidades de gran interés. Por ejemplo, al correr el best practice analyzer, podemos hacerlo contra un json personalizado a gusto y prácticas de nuestra organización en lugar del estandar de microsoft. No son fáciles de adaptar pero nada que la IA no pueda ayudarte a armar (aquí estoy usando las estándar de tabular editor).

<div class="npf_row"><figure class="tmblr-full" data-orig-height="746" data-orig-width="803"><img src="https://64.media.tumblr.com/70973cb5339b3e4da1a56c5de9322af4/afef75f2cb62c121-42/s1280x1920/aae399f591dc2ccce6f6becd6814ad523ebb7ae8.pnj" data-orig-height="746" data-orig-width="803" srcset="https://64.media.tumblr.com/70973cb5339b3e4da1a56c5de9322af4/afef75f2cb62c121-42/s1280x1920/aae399f591dc2ccce6f6becd6814ad523ebb7ae8.pnj 803w" sizes="(max-width: 803px) 100vw, 803px"></figure></div>

La comunidad agregó un tinte de mejor experiencia de usuario. Las respuestas a algunas funciones llegan en html y es como si se abriera una nueva UI para explorar más comodamente

<div class="npf_row"><figure class="tmblr-full" data-orig-height="636" data-orig-width="1318"><img src="https://64.media.tumblr.com/b4b266db54f1b1d55668da31d75d1754/afef75f2cb62c121-05/s2048x3072/c0585dd31d23bfd41a99181e976bfe25829c861a.pnj" data-orig-height="636" data-orig-width="1318" srcset="https://64.media.tumblr.com/b4b266db54f1b1d55668da31d75d1754/afef75f2cb62c121-05/s2048x3072/c0585dd31d23bfd41a99181e976bfe25829c861a.pnj 1318w" sizes="(max-width: 1280px) 100vw, 1280px"></figure></div>

Otro ejemplo es la herramienta de linaje de un modelo semántico

<div class="npf_row"><figure class="tmblr-full" data-orig-height="562" data-orig-width="1306"><img src="https://64.media.tumblr.com/5350b3b0f8749b077bb76155418e4b55/afef75f2cb62c121-01/s2048x3072/15aeae285a4d38ad627bc3bef40bf1ff29643d85.pnj" data-orig-height="562" data-orig-width="1306" srcset="https://64.media.tumblr.com/5350b3b0f8749b077bb76155418e4b55/afef75f2cb62c121-01/s2048x3072/15aeae285a4d38ad627bc3bef40bf1ff29643d85.pnj 1306w" sizes="(max-width: 1280px) 100vw, 1280px"></figure></div>

O también la de perspectivas

<div class="npf_row"><figure class="tmblr-full" data-orig-height="490" data-orig-width="1313"><img src="https://64.media.tumblr.com/fd49fc982244f6023a2eeb929804f641/afef75f2cb62c121-e2/s2048x3072/e92ee924b8e853f409b2a8e6ed8af1560d223463.pnj" data-orig-height="490" data-orig-width="1313" srcset="https://64.media.tumblr.com/fd49fc982244f6023a2eeb929804f641/afef75f2cb62c121-e2/s2048x3072/e92ee924b8e853f409b2a8e6ed8af1560d223463.pnj 1313w" sizes="(max-width: 1280px) 100vw, 1280px"></figure></div>

Algunos destacados adicionales que podría decir por mi lado es poder consultar el modelo semántico:

<div class="npf_row"><figure class="tmblr-full" data-orig-height="441" data-orig-width="1309"><img src="https://64.media.tumblr.com/3a432ec8c24a400d0833d29a735c122d/afef75f2cb62c121-f2/s2048x3072/b5d40d984383504e38cdcb7216e5b740c9c40d90.pnj" data-orig-height="441" data-orig-width="1309" srcset="https://64.media.tumblr.com/3a432ec8c24a400d0833d29a735c122d/afef75f2cb62c121-f2/s2048x3072/b5d40d984383504e38cdcb7216e5b740c9c40d90.pnj 1309w" sizes="(max-width: 1280px) 100vw, 1280px"></figure></div>

Pero eso ya también lo vimos en posts anteriores con semantic-link.

Por eso mejor mencionar algunos que la comunidad suele destacar con gran énfasis.

- Migrar modelos semánticos importados a direct lake: [https://databear.com/migrate-power-bi-semantic-models-direct-lake/](<https://databear.com/migrate-power-bi-semantic-models-direct-lake/>)
- Encontrar objetos no usados: [https://blog.crossjoin.co.uk/2026/09/20/find-unused-objects-in-power-bi-semantic-models-with-semantic-link-labs/](<https://blog.crossjoin.co.uk/2026/09/20/find-unused-objects-in-power-bi-semantic-models-with-semantic-link-labs/>)

<!-- -->

No todo es Power Bi. Esto es herramienta para Fabric. Semantic links destaca funciones de administración, direct lake, lakehouse, reportes, monitoring, dataflow, capacities, temas. Entonces podemos hacer cosas como encontrar objetos rotos en nuestros reportes, actualizar dataflows de gen1 a gen 2 o ver tablas y columnas de un lakehouse.

Como esto hay mucho más. Pueden leer como quien conoce más opciones en este link que rejunta algunas más de interes: [https://github.com/microsoft/semantic-link-labs/wiki/Code-Examples](<https://github.com/microsoft/semantic-link-labs/wiki/Code-Examples#model-best-practice-analyzer>)

O también pueden ir directamente a la documentación: [https://semantic-link-labs.readthedocs.io/en/stable/](<https://semantic-link-labs.readthedocs.io/en/stable/>)

