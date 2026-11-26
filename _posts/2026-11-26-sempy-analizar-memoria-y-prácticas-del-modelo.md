---
layout: post
title: '[Fabric] Semantic links - Analizar memoria y prácticas de modelo semántico'
date: 2026-11-26 07:48:00 -0300
slug: sempy-analizar-memoria-y-practicas-del-modelo
tags:
- fabric semantic-links
- sempy
- fabric training 
- fabric tutorial 
- fabric tips 
- fabric argentina 
- fabric cordoba 
- microsoft fabric
- fabric jujuy 
- ladataweb 
- fabric
description: 'En este artículo vamos a analizar la memoria y las prácticas de un modelo semántico utilizando la librería sempy en Microsoft Fabric.'
legacy: true
tumblr_id: '834374854570557440'
faqs:
  - q: '¿Qué es semantic links?'
    a: 'Semantic Links es un concepto dentro del ecosistema de Microsoft Fabric que permite establecer relaciones semánticas entre diferentes ítems, facilitando la automatización y consulta de datos de manera más estructurada y eficiente.'
  - q: '¿Qué es sempy?'
    a: 'Sempy es la librería de Python que permite interactuar con Semantic Links dentro del ecosistema de Microsoft Fabric, facilitando la creación, consulta y gestión de relaciones semánticas entre diferentes ítems de manera programática.'
  - q: '¿Puedo analizar buenas prácticas de mi modelo semántico automáticamente al publicar?'
    a: 'Sí, utilizando la librería sempy en Python podemos ejecutar reglas de buenas prácticas sobre nuestro modelo semántico automáticamente al publicar, permitiendo detectar posibles problemas y mejorar la calidad del modelo antes de su despliegue.'
  - q: '¿Puedo hacer un análisis de como esta usada la memoria de mi modelo semántico?'
    a: 'Sí, utilizando la librería sempy en Python podemos analizar cómo está siendo utilizada la memoria de nuestro modelo semántico, permitiendo identificar posibles optimizaciones y mejorar el rendimiento del modelo.'
---

Python para Fabric sucede gracias a la librería de semantic links. La librería oficial de microsoft esta constantemente evolucionando para darnos operaciones que ayuden a las realidades de las empresas.

Si bien ya conocemos que podíamos crear, borrar o listar items; en este artículo vamos a ver como ejecutar reglas de prácticas de un modelo semántic y análisis de memoria del modelo al estilo de vertipaq.

<!--more-->

Antes de comenzar te sugiero pasar por este [post introductorio](<https://blog.ladataweb.com.ar/leer-powerbi-data-con-notebooks-semantic-link/>) en caso de que sea la primera vez que lees algo de semantic links. Caso contrario, repasemos algunos conceptos.

## ¿Qué es Best Practice Analyzer? (BPA)

> *El BPA es una herramienta creada por Tabular Editor. Analizará tu modelo para comprobar si está cumpliendo algunas reglas globales de buenas prácticas, para que puedas mejorarlo. Estas reglas pueden detectar errores comunes, como usar Auto Date/Time (que puede aumentar mucho el tamaño de tu modelo) o no establecer cadenas de formato para tus medidas DAX. También puedes configurar reglas más complejas que te avisen de antipatrones en DAX o M*

Básicamente es un json con buenas prácticas definidas que va a analizar un modelado, DAX o M. La respuesta a estas pruebas podrían ser críticas para nuestros estándares corporativos. Por ejemplo, podríamos analizar modelos antes de llevarlos a producción. Estos podrían considerarse pruebas de integración previas a un deploy.

Las prácticas de microsoft las puedes ver en [este repositorio público ](<https://github.com/microsoft/Analysis-Services/tree/master/BestPracticeRules>)por idioma.

Seguramente esto les suena familiar puesto que lo vimos hace tiempo en [tabular editor en este artículo](<https://blog.ladataweb.com.ar/analizador-de-buenas-practicas-de-modelado/>). La diferencia es que esta vez lo haremos por código. Podemos ejecutarlo con Fabric notebooks o logueando con service principal y python en otro ambiente.

En este ejemplo usamos service principal, pero si están en fabric notebooks no necesitan la autenticación ni credenciales, simplemente pueden importar fabric de sempy y usarlo de forma mucho más simple.

<div class="npf_row"><figure class="tmblr-full" data-orig-height="268" data-orig-width="426"><img src="https://64.media.tumblr.com/fca888cffd395614f882726fb5e6c2d8/aa578b2268dd95d2-ae/s500x750/5337937c2dafac4f716b47de582ecb4b6d88928d.pnj" data-orig-height="268" data-orig-width="426" srcset="https://64.media.tumblr.com/fca888cffd395614f882726fb5e6c2d8/aa578b2268dd95d2-ae/s500x750/5337937c2dafac4f716b47de582ecb4b6d88928d.pnj 426w" sizes="(max-width: 426px) 100vw, 426px"></figure></div>

El llamado es tan simple como:

<div class="npf_row"><figure class="tmblr-full" data-orig-height="332" data-orig-width="835"><img src="https://64.media.tumblr.com/b46b8e73b9b48e32104ad773c72ebd43/aa578b2268dd95d2-7b/s1280x1920/2fbdda8fc7c056fc3ff59dd5292ac89b7fa40e8e.pnj" data-orig-height="332" data-orig-width="835" srcset="https://64.media.tumblr.com/b46b8e73b9b48e32104ad773c72ebd43/aa578b2268dd95d2-7b/s1280x1920/2fbdda8fc7c056fc3ff59dd5292ac89b7fa40e8e.pnj 835w" sizes="(max-width: 835px) 100vw, 835px"></figure></div>

A partir de esos resultados podemos analizar nuestro modelo o validar reglas por código para detener pasos a producción. En este caso tengo informativos y advertencias. No hay errores graves.

Otra buena herramienta es la analizadora de memoria. Nos ayuda a reconocer la memoria usada, ejemplo:

<div class="npf_row"><figure class="tmblr-full" data-orig-height="329" data-orig-width="850"><img src="https://64.media.tumblr.com/6be028ef481ee3fa5232de067bff1e75/aa578b2268dd95d2-43/s1280x1920/08403d1f1683f46a581f94a6acf7c7506394cde3.pnj" data-orig-height="329" data-orig-width="850" srcset="https://64.media.tumblr.com/6be028ef481ee3fa5232de067bff1e75/aa578b2268dd95d2-43/s1280x1920/08403d1f1683f46a581f94a6acf7c7506394cde3.pnj 850w" sizes="(max-width: 850px) 100vw, 850px"></figure></div>

Podemos ver como pesan tablas, columnas, relaciones o el modelo en sí mismo. El peso del modelo semántico es importante para conocer el procesamiento que conlleva, más aún en tiempos de modelos como proyectos (PBIP).

Ojala estas herramientas los ayuden a pensar nuevos flujos en sus organizaciones o inclusive a comenzar a analizar modelos semánticos.

