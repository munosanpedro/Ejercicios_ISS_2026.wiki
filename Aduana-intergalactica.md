# Diagramas de flujo - Control de Aduanas Intergalácticas
Kanban
[Kanban_Aduanas_Intergalacticas.pdf](https://github.com/user-attachments/files/35443611/Kanban_Aduanas_Intergalacticas.pdf)
PSP 3 integrantes
[PSP0_Aduanas_Intergalacticas.pdf](https://github.com/user-attachments/files/35443866/PSP0_Aduanas_Intergalacticas.pdf)
Codigo: https://github.com/munosanpedro/Ejercicios_ISS_2026/tree/f1067025105bfec7a3b889b7acc9222cb859cf14/proyectos/audanas-intergalacticas
**Autor:** Muñoz San Pedro Jean Jobsaid
           Miguel Angel Arenas Calvillo
           Lira Espinoza Oswaldo Aldahir

## Índice

- [[01 main](https://github.com/munosanpedro/Ejercicios_ISS_2026/wiki/Aduana-intergalactica/_edit#01-main)](#01-main)
- [[02 menuRegistro](https://github.com/munosanpedro/Ejercicios_ISS_2026/wiki/Aduana-intergalactica/_edit#02-menuregistro)](#02-menuregistro)
- [[03 menuConsultas](https://github.com/munosanpedro/Ejercicios_ISS_2026/wiki/Aduana-intergalactica/_edit#03-menuconsultas)](#03-menuconsultas)
- [[04 menuModificar](https://github.com/munosanpedro/Ejercicios_ISS_2026/wiki/Aduana-intergalactica/_edit#04-menumodificar)](#04-menumodificar)
- [[05 menuEliminar](https://github.com/munosanpedro/Ejercicios_ISS_2026/wiki/Aduana-intergalactica/_edit#05-menueliminar)](#05-menueliminar)
- [[06 menuReportes](https://github.com/munosanpedro/Ejercicios_ISS_2026/wiki/Aduana-intergalactica/_edit#06-menureportes)](#06-menureportes)
- [[07 crearAduana](https://github.com/munosanpedro/Ejercicios_ISS_2026/wiki/Aduana-intergalactica/_edit#07-crearaduana)](#07-crearaduana)
- [[08 liberarAduana](https://github.com/munosanpedro/Ejercicios_ISS_2026/wiki/Aduana-intergalactica/_edit#08-liberaraduana)](#08-liberaraduana)
- [[09 crecerArreglo](https://github.com/munosanpedro/Ejercicios_ISS_2026/wiki/Aduana-intergalactica/_edit#09-crecerarreglo)](#09-crecerarreglo)
- [[10 crearViajero](https://github.com/munosanpedro/Ejercicios_ISS_2026/wiki/Aduana-intergalactica/_edit#10-crearviajero)](#10-crearviajero)
- [[11 liberarViajero](https://github.com/munosanpedro/Ejercicios_ISS_2026/wiki/Aduana-intergalactica/_edit#11-liberarviajero)](#11-liberarviajero)
- [[12 agregarObjetoEquipaje](https://github.com/munosanpedro/Ejercicios_ISS_2026/wiki/Aduana-intergalactica/_edit#12-agregarobjetoequipaje)](#12-agregarobjetoequipaje)
- [[13 quitarObjetoEquipaje](https://github.com/munosanpedro/Ejercicios_ISS_2026/wiki/Aduana-intergalactica/_edit#13-quitarobjetoequipaje)](#13-quitarobjetoequipaje)
- [[14 leerCadena](https://github.com/munosanpedro/Ejercicios_ISS_2026/wiki/Aduana-intergalactica/_edit#14-leercadena)](#14-leercadena)
- [[15 leerEntero](https://github.com/munosanpedro/Ejercicios_ISS_2026/wiki/Aduana-intergalactica/_edit#15-leerentero)](#15-leerentero)
- [[16 validarNombre](https://github.com/munosanpedro/Ejercicios_ISS_2026/wiki/Aduana-intergalactica/_edit#16-validarnombre)](#16-validarnombre)
- [[17 existeId](https://github.com/munosanpedro/Ejercicios_ISS_2026/wiki/Aduana-intergalactica/_edit#17-existeid)](#17-existeid)
- [[18 validarIdUnico](https://github.com/munosanpedro/Ejercicios_ISS_2026/wiki/Aduana-intergalactica/_edit#18-validaridunico)](#18-validaridunico)
- [[19 confirmarAccion](https://github.com/munosanpedro/Ejercicios_ISS_2026/wiki/Aduana-intergalactica/_edit#19-confirmaraccion)](#19-confirmaraccion)
- [[20 actualizarReferenciasViajeros](https://github.com/munosanpedro/Ejercicios_ISS_2026/wiki/Aduana-intergalactica/_edit#20-actualizarreferenciasviajeros)](#20-actualizarreferenciasviajeros)
- [[21 registrarEspecie / registrarPlaneta](https://github.com/munosanpedro/Ejercicios_ISS_2026/wiki/Aduana-intergalactica/_edit#21-registrarespecie--registrarplaneta)](#21-registrarespecie--registrarplaneta)
- [[22 registrarObjeto](https://github.com/munosanpedro/Ejercicios_ISS_2026/wiki/Aduana-intergalactica/_edit#22-registrarobjeto)](#22-registrarobjeto)
- [[23 registrarRegla](https://github.com/munosanpedro/Ejercicios_ISS_2026/wiki/Aduana-intergalactica/_edit#23-registrarregla)](#23-registrarregla)
- [[24 registrarViajero](https://github.com/munosanpedro/Ejercicios_ISS_2026/wiki/Aduana-intergalactica/_edit#24-registrarviajero)](#24-registrarviajero)
- [[25 buscarEspecie / buscarPlaneta / buscarObjeto / buscarViajero](https://github.com/munosanpedro/Ejercicios_ISS_2026/wiki/Aduana-intergalactica/_edit#25-buscarespecie--buscarplaneta--buscarobjeto--buscarviajero)](#25-buscarespecie--buscarplaneta--buscarobjeto--buscarviajero)
- [[26 listarEspecies / listarPlanetas / listarObjetos / listarViajeros](https://github.com/munosanpedro/Ejercicios_ISS_2026/wiki/Aduana-intergalactica/_edit#26-listarespecies--listarplanetas--listarobjetos--listarviajeros)](#26-listarespecies--listarplanetas--listarobjetos--listarviajeros)
- [[27 modificarEspecie](https://github.com/munosanpedro/Ejercicios_ISS_2026/wiki/Aduana-intergalactica/_edit#27-modificarespecie)](#27-modificarespecie)
- [[28 modificarObjeto](https://github.com/munosanpedro/Ejercicios_ISS_2026/wiki/Aduana-intergalactica/_edit#28-modificarobjeto)](#28-modificarobjeto)
- [[29 modificarViajero](https://github.com/munosanpedro/Ejercicios_ISS_2026/wiki/Aduana-intergalactica/_edit#29-modificarviajero)](#29-modificarviajero)
- [[30 eliminarEspecie](https://github.com/munosanpedro/Ejercicios_ISS_2026/wiki/Aduana-intergalactica/_edit#30-eliminarespecie)](#30-eliminarespecie)
- [[31 eliminarObjeto](https://github.com/munosanpedro/Ejercicios_ISS_2026/wiki/Aduana-intergalactica/_edit#31-eliminarobjeto)](#31-eliminarobjeto)
- [[32 eliminarViajero](https://github.com/munosanpedro/Ejercicios_ISS_2026/wiki/Aduana-intergalactica/_edit#32-eliminarviajero)](#32-eliminarviajero)
- [[33 registrarIncidenteInterno / generarIncidente](https://github.com/munosanpedro/Ejercicios_ISS_2026/wiki/Aduana-intergalactica/_edit#33-registrarincidenteinterno--generarincidente)](#33-registrarincidenteinterno--generarincidente)
- [[34 listarIncidentes](https://github.com/munosanpedro/Ejercicios_ISS_2026/wiki/Aduana-intergalactica/_edit#34-listarincidentes)](#34-listarincidentes)
- [[35 reporteViajero](https://github.com/munosanpedro/Ejercicios_ISS_2026/wiki/Aduana-intergalactica/_edit#35-reporteviajero)](#35-reporteviajero)
- [[36 reporteGeneral](https://github.com/munosanpedro/Ejercicios_ISS_2026/wiki/Aduana-intergalactica/_edit#36-reportegeneral)](#36-reportegeneral)
- [[37 exportarReporte](https://github.com/munosanpedro/Ejercicios_ISS_2026/wiki/Aduana-intergalactica/_edit#37-exportarreporte)](#37-exportarreporte)
- [[38 objetoPermitido](https://github.com/munosanpedro/Ejercicios_ISS_2026/wiki/Aduana-intergalactica/_edit#38-objetopermitido)](#38-objetopermitido)
- [[39 detectarObjetosProhibidos](https://github.com/munosanpedro/Ejercicios_ISS_2026/wiki/Aduana-intergalactica/_edit#39-detectarobjetosprohibidos)](#39-detectarobjetosprohibidos)
- [[40 detectarConflictos](https://github.com/munosanpedro/Ejercicios_ISS_2026/wiki/Aduana-intergalactica/_edit#40-detectarconflictos)](#40-detectarconflictos)
- [[41 calcularRiesgo](https://github.com/munosanpedro/Ejercicios_ISS_2026/wiki/Aduana-intergalactica/_edit#41-calcularriesgo)](#41-calcularriesgo)
- [[42 clasificarViajero](https://github.com/munosanpedro/Ejercicios_ISS_2026/wiki/Aduana-intergalactica/_edit#42-clasificarviajero)](#42-clasificarviajero)
- [[43 evaluarViajero](https://github.com/munosanpedro/Ejercicios_ISS_2026/wiki/Aduana-intergalactica/_edit#43-evaluarviajero)](#43-evaluarviajero)
- [[44 guardar (Especies / Planetas / Objetos / Reglas / Viajeros / Incidentes)](https://github.com/munosanpedro/Ejercicios_ISS_2026/wiki/Aduana-intergalactica/_edit#44-guardar-especies--planetas--objetos--reglas--viajeros--incidentes)](#44-guardar-especies--planetas--objetos--reglas--viajeros--incidentes)
- [[45 cargar (Especies / Planetas / Objetos / Reglas)](https://github.com/munosanpedro/Ejercicios_ISS_2026/wiki/Aduana-intergalactica/_edit#45-cargar-especies--planetas--objetos--reglas)](#45-cargar-especies--planetas--objetos--reglas)
- [[46 cargarViajeros](https://github.com/munosanpedro/Ejercicios_ISS_2026/wiki/Aduana-intergalactica/_edit#46-cargarviajeros)](#46-cargarviajeros)
- [[47 cargarIncidentes](https://github.com/munosanpedro/Ejercicios_ISS_2026/wiki/Aduana-intergalactica/_edit#47-cargarincidentes)](#47-cargarincidentes)
- [[48 guardarTodo / cargarTodo](https://github.com/munosanpedro/Ejercicios_ISS_2026/wiki/Aduana-intergalactica/_edit#48-guardartodo--cargartodo)](#48-guardartodo--cargartodo)
- [[49 mostrarMenu](https://github.com/munosanpedro/Ejercicios_ISS_2026/wiki/Aduana-intergalactica/_edit#49-mostrarmenu)](#49-mostrarmenu)

## 01 main

<img alt="Diagrama 01 main" src="https://github.com/user-attachments/assets/97e7fae2-3157-4537-8470-c14d0d9fbdd1" />

## 02 menuRegistro

<img alt="Diagrama 02 menuRegistro" src="https://github.com/user-attachments/assets/b5de9673-c2bc-44a2-891b-1379d61f7144" />

## 03 menuConsultas

<img alt="Diagrama 03 menuConsultas" src="https://github.com/user-attachments/assets/f49c88a7-ce6b-4084-aaad-6633293ade53" />

## 04 menuModificar

<img alt="Diagrama 04 menuModificar" src="https://github.com/user-attachments/assets/d9d46efc-f7a8-4017-a910-c53702af8bac" />

## 05 menuEliminar

<img alt="Diagrama 05 menuEliminar" src="https://github.com/user-attachments/assets/11c9865b-e410-4b0c-9ae3-9f9705be4993" />

## 06 menuReportes

<img alt="Diagrama 06 menuReportes" src="https://github.com/user-attachments/assets/d7b8fefa-4dd0-4caf-b528-91c16152bebc" />

## 07 crearAduana

<img alt="Diagrama 07 crearAduana" src="https://github.com/user-attachments/assets/c90b8ec9-1c9c-4812-af1a-852774fe2a4d" />

## 08 liberarAduana

<img alt="Diagrama 08 liberarAduana" src="https://github.com/user-attachments/assets/da536def-cdf9-493b-93f8-328d93f4ddbd" />

## 09 crecerArreglo

<img alt="Diagrama 09 crecerArreglo" src="https://github.com/user-attachments/assets/e50cfdce-6a8a-40d8-afbf-883e0f405fd7" />

## 10 crearViajero

<img alt="Diagrama 10 crearViajero" src="https://github.com/user-attachments/assets/fdabcd5b-155e-47ab-be3d-e74fb27fd9d2" />

## 11 liberarViajero

<img alt="Diagrama 11 liberarViajero" src="https://github.com/user-attachments/assets/57239d5b-fca4-4c5f-a91c-f90c6aae7687" />

## 12 agregarObjetoEquipaje

<img alt="Diagrama 12 agregarObjetoEquipaje" src="https://github.com/user-attachments/assets/51081e84-6ee7-409c-8722-78af689e62bc" />

## 13 quitarObjetoEquipaje

<img alt="Diagrama 13 quitarObjetoEquipaje" src="https://github.com/user-attachments/assets/b0bcbf5a-d877-4bcd-a743-dee996875521" />

## 14 leerCadena

<img alt="Diagrama 14 leerCadena" src="https://github.com/user-attachments/assets/adc6dcf3-8d67-4ea7-8a3a-d6fd88f33371" />

## 15 leerEntero

<img alt="Diagrama 15 leerEntero" src="https://github.com/user-attachments/assets/fa238801-9252-48a5-88c5-26d03003978d" />

## 16 validarNombre

<img alt="Diagrama 16 validarNombre" src="https://github.com/user-attachments/assets/8735c494-45e2-4f30-ac25-41da5c881072" />

## 17 existeId

<img alt="Diagrama 17 existeId" src="https://github.com/user-attachments/assets/30b61515-c5f6-478f-9d79-102e4defcfaa" />

## 18 validarIdUnico

<img alt="Diagrama 18 validarIdUnico" src="https://github.com/user-attachments/assets/686e2e00-b5ec-4025-9a53-5e7492015778" />

## 19 confirmarAccion

<img alt="Diagrama 19 confirmarAccion" src="https://github.com/user-attachments/assets/20f98e17-3a05-4748-9127-053fc343bac7" />

## 20 actualizarReferenciasViajeros

<img alt="Diagrama 20 actualizarReferenciasViajeros" src="https://github.com/user-attachments/assets/ade708e0-94e7-4124-8b2d-2c97e824d3b3" />

## 21 registrarEspecie / registrarPlaneta

> `registrarPlaneta` es igual; cambia: `planetas`, `MAX_NOMBRE_CORTO`, `"nvRiesgo"` y los textos.

<img alt="Diagrama 21 registrarEspecie / registrarPlaneta" src="https://github.com/user-attachments/assets/e78e7d3e-676c-438f-adee-a32a18f5331a" />

## 22 registrarObjeto

<img alt="Diagrama 22 registrarObjeto" src="https://github.com/user-attachments/assets/2a61c746-360c-4143-bd29-9c13a18b4cd3" />

## 23 registrarRegla

<img alt="Diagrama 23 registrarRegla" src="https://github.com/user-attachments/assets/417bf4f0-a488-4d0f-b87f-162116113869" />

## 24 registrarViajero

<img alt="Diagrama 24 registrarViajero" src="https://github.com/user-attachments/assets/3fd83d7e-9118-447f-bde1-403dc2937a70" />

## 25 buscarEspecie / buscarPlaneta / buscarObjeto / buscarViajero

> Los cuatro son iguales; solo cambia el tipo de arreglo y el campo nombre.

<img alt="Diagrama 25 buscarEspecie / buscarPlaneta / buscarObjeto / buscarViajero" src="https://github.com/user-attachments/assets/06eecd7a-3059-4bf1-a406-d8f363a7afb0" />

## 26 listarEspecies / listarPlanetas / listarObjetos / listarViajeros

> Los cuatro son iguales; cambia el encabezado y los campos que se imprimen.

<img alt="Diagrama 26 listarEspecies / listarPlanetas / listarObjetos / listarViajeros" src="https://github.com/user-attachments/assets/1d6492a8-a7ec-42d1-9892-1033eb43f2cf" />

## 27 modificarEspecie

<img alt="Diagrama 27 modificarEspecie" src="https://github.com/user-attachments/assets/57ee24ad-eaa0-4834-a24f-7cdb35e08f45" />

## 28 modificarObjeto

<img alt="Diagrama 28 modificarObjeto" src="https://github.com/user-attachments/assets/280eb01e-f9a1-463b-9107-08e5e32f2bf6" />

## 29 modificarViajero

<img alt="Diagrama 29 modificarViajero" src="https://github.com/user-attachments/assets/8ba137a9-409e-428c-a9ce-4e1cc8d6d3cf" />

## 30 eliminarEspecie

<img alt="Diagrama 30 eliminarEspecie" src="https://github.com/user-attachments/assets/577b9be6-48e2-44a7-8c98-259794076a1a" />

## 31 eliminarObjeto

<img alt="Diagrama 31 eliminarObjeto" src="https://github.com/user-attachments/assets/efa19e80-0534-42a6-b021-c4d1b64f6bdc" />

## 32 eliminarViajero

<img alt="Diagrama 32 eliminarViajero" src="https://github.com/user-attachments/assets/c7f58e1b-7dfa-4e92-a270-4ed10ad9b1a9" />

## 33 registrarIncidenteInterno / generarIncidente

> `generarIncidente` solo llama a `registrarIncidenteInterno`.

<img alt="Diagrama 33 registrarIncidenteInterno / generarIncidente" src="https://github.com/user-attachments/assets/4fce963a-5b1c-49e6-b3d9-de465bd13c07" />

## 34 listarIncidentes

<img alt="Diagrama 34 listarIncidentes" src="https://github.com/user-attachments/assets/881c6d13-b15b-4b1d-9ed5-f29d05944deb" />

## 35 reporteViajero

<img alt="Diagrama 35 reporteViajero" src="https://github.com/user-attachments/assets/b3086caa-db6c-4d12-9a16-76764dbdafb7" />

## 36 reporteGeneral

<img alt="Diagrama 36 reporteGeneral" src="https://github.com/user-attachments/assets/1efa9436-870d-4237-8818-96ab1daa6ee7" />

## 37 exportarReporte

<img alt="Diagrama 37 exportarReporte" src="https://github.com/user-attachments/assets/840dc5b1-0bee-4782-8f87-58e3b7732b26" />

## 38 objetoPermitido

<img alt="Diagrama 38 objetoPermitido" src="https://github.com/user-attachments/assets/d93ea0e9-91f8-4974-a6b8-d560ee04da39" />

## 39 detectarObjetosProhibidos

<img alt="Diagrama 39 detectarObjetosProhibidos" src="https://github.com/user-attachments/assets/1c659a88-2812-4ea6-89c6-b216ee5f006c" />

## 40 detectarConflictos

<img alt="Diagrama 40 detectarConflictos" src="https://github.com/user-attachments/assets/8af964e7-cf90-4236-a7a2-447f6305e232" />

## 41 calcularRiesgo

<img alt="Diagrama 41 calcularRiesgo" src="https://github.com/user-attachments/assets/3e0c2938-bde6-4ea4-aa33-6b9a21ce10fa" />

## 42 clasificarViajero

<img alt="Diagrama 42 clasificarViajero" src="https://github.com/user-attachments/assets/cda49527-5ebd-4674-99f1-931528ff7f5d" />

## 43 evaluarViajero

<img alt="Diagrama 43 evaluarViajero" src="https://github.com/user-attachments/assets/00b56441-1dd1-42e5-b4c1-1e2ead20cce3" />

## 44 guardar (Especies / Planetas / Objetos / Reglas / Viajeros / Incidentes)

> Las seis funciones `guardar` siguen este mismo flujo; cambia el archivo y el formato de `fprintf`. En `guardarViajeros`, por cada viajero se escriben además los IDs de sus objetos al final de la línea.

<img alt="Diagrama 44 guardar (Especies / Planetas / Objetos / Reglas / Viajeros / Incidentes)" src="https://github.com/user-attachments/assets/d8cab088-7d90-417d-8673-961cad0fe889" />

## 45 cargar (Especies / Planetas / Objetos / Reglas)

> Las cuatro funciones `cargar` siguen este mismo flujo; cambia el archivo y el formato de `sscanf`.

<img alt="Diagrama 45 cargar (Especies / Planetas / Objetos / Reglas)" src="https://github.com/user-attachments/assets/344069fc-bf20-42aa-a03d-15020cca1e67" />

## 46 cargarViajeros

<img alt="Diagrama 46 cargarViajeros" src="https://github.com/user-attachments/assets/3113b0d2-9859-4055-bd3d-1fcf99e94737" />

## 47 cargarIncidentes

<img alt="Diagrama 47 cargarIncidentes" src="https://github.com/user-attachments/assets/ce953478-6a1b-494f-953e-c681b0b73425" />

## 48 guardarTodo / cargarTodo

<img alt="Diagrama 48 guardarTodo / cargarTodo" src="https://github.com/user-attachments/assets/db91d25f-1b0c-456b-abb8-c1a43e929322" />

## 49 mostrarMenu

<img alt="Diagrama 49 mostrarMenu" src="https://github.com/user-attachments/assets/79c0e089-c70a-4075-b821-8f2b3d9e9d32" />