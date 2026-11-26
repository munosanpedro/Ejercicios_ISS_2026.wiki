# Diagramas de flujo - Control de Aduanas Intergalácticas
Autor: Muñoz San Pedro Jean Jobsaid
Diagramas en Mermaid; GitHub los renderiza automáticamente.

## Índice
- 01 main
- 02 menuRegistro
- 03 menuConsultas
- 04 menuModificar
- 05 menuEliminar
- 06 menuReportes
- 07 crearAduana
- 08 liberarAduana
- 09 crecerArreglo
- 10 crearViajero
- 11 liberarViajero
- 12 agregarObjetoEquipaje
- 13 quitarObjetoEquipaje
- 14 leerCadena
- 15 leerEntero
- 16 validarNombre
- 17 existeId
- 18 validarIdUnico
- 19 confirmarAccion
- 20 actualizarReferenciasViajeros
- 21 registrarEspecie / registrarPlaneta
- 22 registrarObjeto
- 23 registrarRegla
- 24 registrarViajero
- 25 buscarEspecie / buscarPlaneta / buscarObjeto / buscarViajero
- 26 listarEspecies / listarPlanetas / listarObjetos / listarViajeros
- 27 modificarEspecie
- 28 modificarObjeto
- 29 modificarViajero
- 30 eliminarEspecie
- 31 eliminarObjeto
- 32 eliminarViajero
- 33 registrarIncidenteInterno / generarIncidente
- 34 listarIncidentes
- 35 reporteViajero
- 36 reporteGeneral
- 37 exportarReporte
- 38 objetoPermitido
- 39 detectarObjetosProhibidos
- 40 detectarConflictos
- 41 calcularRiesgo
- 42 clasificarViajero
- 43 evaluarViajero
- 44 guardar (Especies / Planetas / Objetos / Reglas / Viajeros / Incidentes)
- 45 cargar (Especies / Planetas / Objetos / Reglas)
- 46 cargarViajeros
- 47 cargarIncidentes
- 48 guardarTodo / cargarTodo
- 49 mostrarMenu

## 01 main
```mermaid
flowchart TD
    A(["Inicio"]) --> B["crearAduana con capacidad 2"]
    B --> C{"¿Se creó la aduana?"}
    C -->|No| D["Imprimir error de inicialización"]
    D --> E(["return 1"])
    C -->|Sí| F["cargarTodo"]
    F --> G["Mostrar bienvenida y conteo de datos cargados"]
    G --> H["mostrarMenu"]
    H --> I["leerEntero opción 0 a 7"]
    I --> J{"opción"}
    J -->|1| K1["menuRegistro"]
    J -->|2| K2["menuConsultas"]
    J -->|3| K3["menuModificar"]
    J -->|4| K4["menuEliminar"]
    J -->|5| K5["evaluarViajero"]
    J -->|6| K6["menuReportes"]
    J -->|7| K7["guardarTodo"]
    J -->|0| K0["guardarTodo y mostrar Saliendo del sistema"]
    K1 --> L
    K2 --> L
    K3 --> L
    K4 --> L
    K5 --> L
    K6 --> L
    K7 --> L
    K0 --> L
    L{"¿opción distinta de 0?"}
    L -->|Sí| H
    L -->|No| M["liberarAduana"]
    M --> N(["return 0"])
```

## 02 menuRegistro
```mermaid
flowchart TD
    A(["Inicio menuRegistro"]) --> B{"¿a es NULL?"}
    B -->|Sí| Z(["Fin"])
    B -->|No| C["op = -1"]
    C --> D["Mostrar menú de registro"]
    D --> E["op = leerEntero 0 a 5"]
    E --> F{"op"}
    F -->|1| G1["registrarEspecie"]
    F -->|2| G2["registrarPlaneta"]
    F -->|3| G3["registrarObjeto"]
    F -->|4| G4["registrarRegla"]
    F -->|5| G5["registrarViajero"]
    F -->|0| G0["Volver"]
    G1 --> H
    G2 --> H
    G3 --> H
    G4 --> H
    G5 --> H
    G0 --> H
    H{"¿op distinto de 0?"}
    H -->|Sí| D
    H -->|No| Z
```

## 03 menuConsultas
```mermaid
flowchart TD
    A(["Inicio menuConsultas"]) --> B{"¿a es NULL?"}
    B -->|Sí| Z(["Fin"])
    B -->|No| C["op = -1"]
    C --> D["Mostrar menú de consultas"]
    D --> E["op = leerEntero 0 a 5"]
    E --> F{"op"}
    F -->|1| G1["listarEspecies"]
    F -->|2| G2["listarPlanetas"]
    F -->|3| G3["listarObjetos"]
    F -->|4| G4["listarViajeros"]
    F -->|5| G5["id = leerEntero"]
    G5 --> G6["v = buscarViajero"]
    G6 --> G7{"¿v distinto de NULL?"}
    G7 -->|Sí| G8["Mostrar nombre, ID, riesgo y decisión"]
    G7 -->|No| G9["Viajero no encontrado"]
    F -->|0| G0["Volver"]
    G1 --> H
    G2 --> H
    G3 --> H
    G4 --> H
    G8 --> H
    G9 --> H
    G0 --> H
    H{"¿op distinto de 0?"}
    H -->|Sí| D
    H -->|No| Z
```

## 04 menuModificar
```mermaid
flowchart TD
    A(["Inicio menuModificar"]) --> B{"¿a es NULL?"}
    B -->|Sí| Z(["Fin"])
    B -->|No| C["op = -1"]
    C --> D["Mostrar menú de modificar"]
    D --> E["op = leerEntero 0 a 3"]
    E --> F{"op"}
    F -->|1| G1["modificarEspecie"]
    F -->|2| G2["modificarObjeto"]
    F -->|3| G3["modificarViajero"]
    F -->|0| G0["Volver"]
    G1 --> H
    G2 --> H
    G3 --> H
    G0 --> H
    H{"¿op distinto de 0?"}
    H -->|Sí| D
    H -->|No| Z
```

## 05 menuEliminar
```mermaid
flowchart TD
    A(["Inicio menuEliminar"]) --> B{"¿a es NULL?"}
    B -->|Sí| Z(["Fin"])
    B -->|No| C["op = -1"]
    C --> D["Mostrar menú de eliminar"]
    D --> E["op = leerEntero 0 a 3"]
    E --> F{"op"}
    F -->|1| G1["eliminarEspecie"]
    F -->|2| G2["eliminarObjeto"]
    F -->|3| G3["eliminarViajero"]
    F -->|0| G0["Volver"]
    G1 --> H
    G2 --> H
    G3 --> H
    G0 --> H
    H{"¿op distinto de 0?"}
    H -->|Sí| D
    H -->|No| Z
```

## 06 menuReportes
```mermaid
flowchart TD
    A(["Inicio menuReportes"]) --> B{"¿a es NULL?"}
    B -->|Sí| Z(["Fin"])
    B -->|No| C["op = -1"]
    C --> D["Mostrar menú de reportes"]
    D --> E["op = leerEntero 0 a 4"]
    E --> F{"op"}
    F -->|1| G1["listarIncidentes"]
    F -->|2| G2["reporteViajero"]
    F -->|3| G3["reporteGeneral"]
    F -->|4| G4["exportarReporte"]
    F -->|0| G0["Volver"]
    G1 --> H
    G2 --> H
    G3 --> H
    G4 --> H
    G0 --> H
    H{"¿op distinto de 0?"}
    H -->|Sí| D
    H -->|No| Z
```

## 07 crearAduana
```mermaid
flowchart TD
    A(["Inicio crearAduana"]) --> B{"¿j es NULL o capInicial menor o igual a 0?"}
    B -->|Sí| R0(["return 0"])
    B -->|No| C["Inicializar cantidades en 0 y capacidades en capInicial"]
    C --> D["malloc de especies, planetas, objetos, reglas, viajeros e incidentes"]
    D --> E{"¿Algún malloc devolvió NULL?"}
    E -->|Sí| F["free de todos los arreglos"]
    F --> R0
    E -->|No| R1(["return 1"])
```

## 08 liberarAduana
```mermaid
flowchart TD
    A(["Inicio liberarAduana"]) --> B{"¿j es NULL?"}
    B -->|Sí| Z(["Fin"])
    B -->|No| C["free de especies, planetas, objetos y reglas"]
    C --> D["i = 0"]
    D --> E{"¿i menor que cantViajeros?"}
    E -->|Sí| F["free del equipaje del viajero i y poner NULL"]
    F --> G["i = i + 1"]
    G --> E
    E -->|No| H["free de viajeros e incidentes"]
    H --> I["Poner todos los punteros en NULL"]
    I --> Z
```

## 09 crecerArreglo
```mermaid
flowchart TD
    A(["Inicio crecerArreglo"]) --> B["nuevaCapacidad = capacidad por 2"]
    B --> C["temporal = realloc del arreglo"]
    C --> D{"¿temporal es NULL?"}
    D -->|Sí| R0(["return 0"])
    D -->|No| E["Actualizar arreglo y capacidad"]
    E --> R1(["return 1"])
```

## 10 crearViajero
```mermaid
flowchart TD
    A(["Inicio crearViajero"]) --> B{"¿capacidadInicial menor o igual a 0?"}
    B -->|Sí| N1(["return NULL"])
    B -->|No| C["nuevo = malloc de Viajero"]
    C --> D{"¿nuevo es NULL?"}
    D -->|Sí| N2(["return NULL"])
    D -->|No| E["nuevo.equipaje = malloc de capacidadInicial punteros"]
    E --> F{"¿equipaje es NULL?"}
    F -->|Sí| G["free de nuevo"]
    G --> N3(["return NULL"])
    F -->|No| H["numObjetos = 0, capacidad = capacidadInicial, puntajeRiesgo = 0, desicion = 0"]
    H --> I["especie = NULL, planeta = NULL"]
    I --> R(["return nuevo"])
```

## 11 liberarViajero
```mermaid
flowchart TD
    A(["Inicio liberarViajero"]) --> B{"¿v es NULL?"}
    B -->|Sí| Z(["Fin"])
    B -->|No| C["free de equipaje y poner NULL"]
    C --> D["free de v"]
    D --> Z
```

## 12 agregarObjetoEquipaje
```mermaid
flowchart TD
    A(["Inicio agregarObjetoEquipaje"]) --> B{"¿v o obj son NULL?"}
    B -->|Sí| R0(["return 0"])
    B -->|No| C{"¿numObjetos igual a capacidad?"}
    C -->|Sí| D["crecerArreglo del equipaje"]
    D --> E{"¿Falló?"}
    E -->|Sí| R0
    E -->|No| F
    C -->|No| F["equipaje en posición numObjetos = obj"]
    F --> G["numObjetos = numObjetos + 1"]
    G --> R1(["return 1"])
```

## 13 quitarObjetoEquipaje
```mermaid
flowchart TD
    A(["Inicio quitarObjetoEquipaje"]) --> B{"¿v o equipaje son NULL?"}
    B -->|Sí| R0(["return 0"])
    B -->|No| C["posicion = -1, i = 0"]
    C --> D{"¿i menor que numObjetos?"}
    D -->|Sí| E{"¿equipaje i tiene el idObjeto?"}
    E -->|Sí| F["posicion = i"]
    E -->|No| G["i = i + 1"]
    G --> D
    D -->|No| H
    F --> H{"¿posicion igual a -1?"}
    H -->|Sí| R0
    H -->|No| I["Recorrer elementos a la izquierda desde posicion"]
    I --> J["numObjetos = numObjetos - 1"]
    J --> K{"¿capacidad mayor a 2 y numObjetos menor o igual a capacidad entre 2?"}
    K -->|Sí| L["realloc con la mitad de capacidad"]
    L --> M{"¿temporal distinto de NULL?"}
    M -->|Sí| N["Actualizar equipaje y capacidad"]
    M -->|No| R1
    N --> R1(["return 1"])
    K -->|No| R1
```

## 14 leerCadena
```mermaid
flowchart TD
    A(["Inicio leerCadena"]) --> B{"¿destino es NULL o tam menor o igual a 0?"}
    B -->|Sí| Z(["Fin"])
    B -->|No| C["Mostrar mensaje"]
    C --> D["fgets en destino"]
    D --> E{"¿fgets devolvió NULL?"}
    E -->|Sí| F["destino[0] = fin de cadena"]
    F --> Z
    E -->|No| G["Quitar salto de línea"]
    G --> H{"¿longitud igual a 0?"}
    H -->|Sí| I["Mostrar: El texto no puede estar vacío"]
    I --> C
    H -->|No| Z
```

## 15 leerEntero
```mermaid
flowchart TD
    A(["Inicio leerEntero"]) --> B["valor = 0, ok = 0"]
    B --> C["Mostrar mensaje"]
    C --> D["scanf de un entero"]
    D --> E{"¿Se leyó 1 valor?"}
    E -->|No| F["Mostrar entrada inválida y limpiar buffer"]
    F --> K
    E -->|Sí| G["Limpiar buffer"]
    G --> H{"¿valor fuera de rango min a max?"}
    H -->|Sí| I["Mostrar rango válido"]
    I --> K
    H -->|No| J["ok = 1"]
    J --> K{"¿ok igual a 0?"}
    K -->|Sí| C
    K -->|No| R(["return valor"])
```

## 16 validarNombre
```mermaid
flowchart TD
    A(["Inicio validarNombre"]) --> B{"¿cadena es NULL?"}
    B -->|Sí| R0(["return 0"])
    B -->|No| C["len = strlen de cadena"]
    C --> D{"¿len menor que 2 o len mayor o igual a MAX_NOMBRE?"}
    D -->|Sí| R0
    D -->|No| R1(["return 1"])
```

## 17 existeId
```mermaid
flowchart TD
    A(["Inicio existeId"]) --> B{"¿a es NULL?"}
    B -->|Sí| R0(["return 0"])
    B -->|No| C{"tipo"}
    C -->|E| D1["Recorrer especies"]
    C -->|P| D2["Recorrer planetas"]
    C -->|O| D3["Recorrer objetos"]
    C -->|V| D4["Recorrer viajeros"]
    C -->|I| D5["Recorrer incidentes"]
    D1 --> E{"¿Algún id coincide?"}
    D2 --> E
    D3 --> E
    D4 --> E
    D5 --> E
    E -->|Sí| R1(["return 1"])
    E -->|No| R0
```

## 18 validarIdUnico
```mermaid
flowchart TD
    A(["Inicio validarIdUnico"]) --> B{"¿id menor o igual a 0?"}
    B -->|Sí| R0(["return 0"])
    B -->|No| C["existe = existeId a, tipo, id"]
    C --> R1(["return NOT existe"])
```

## 19 confirmarAccion
```mermaid
flowchart TD
    A(["Inicio confirmarAccion"]) --> B["Mostrar mensaje con (s/n)"]
    B --> C["scanf de resp y limpiar buffer"]
    C --> D{"¿resp[0] es s o S?"}
    D -->|Sí| R1(["return 1"])
    D -->|No| R0(["return 0"])
```

## 20 actualizarReferenciasViajeros
```mermaid
flowchart TD
    A(["Inicio actualizarReferenciasViajeros"]) --> B{"¿a o viajeros son NULL?"}
    B -->|Sí| Z(["Fin"])
    B -->|No| C["i = 0"]
    C --> D{"¿i menor que cantViajeros?"}
    D -->|No| Z
    D -->|Sí| E["v = viajero i"]
    E --> F{"¿Hay especie y baseEsp válidas?"}
    F -->|Sí| F1["idx = especie menos baseEsp; si idx es válido, reapuntar a especies idx"]
    F -->|No| G
    F1 --> G{"¿Hay planeta y basePla válidas?"}
    G -->|Sí| G1["idx = planeta menos basePla; si idx es válido, reapuntar a planetas idx"]
    G -->|No| H
    G1 --> H{"¿Hay equipaje y baseObj válidas?"}
    H -->|Sí| H1["Para cada objeto j del equipaje: calcular idx y reapuntar a objetos idx"]
    H -->|No| I
    H1 --> I["i = i + 1"]
    I --> D
```

## 21 registrarEspecie / registrarPlaneta
(registrarPlaneta es igual; cambia: planetas, MAX_NOMBRE_CORTO, "nvRiesgo" y los textos)
```mermaid
flowchart TD
    A(["Inicio registrarEspecie"]) --> B{"¿a es NULL?"}
    B -->|Sí| R0(["return 0"])
    B -->|No| C["anterior = a.especies"]
    C --> D{"¿cantEspecies igual a capEspecies?"}
    D -->|Sí| E["crecerArreglo de especies"]
    E --> F{"¿Falló?"}
    F -->|Sí| G["Mostrar error de memoria"]
    G --> R0
    F -->|No| H["actualizarReferenciasViajeros"]
    H --> I
    D -->|No| I["leerEntero ID de especie"]
    I --> J{"¿ID único y válido?"}
    J -->|No| K["Mostrar: ID ya existe o no es válido"]
    K --> I
    J -->|Sí| L["leerCadena nombre"]
    L --> M{"¿validarNombre?"}
    M -->|No| N["Mostrar: Nombre inválido"]
    N --> L
    M -->|Sí| O["leerEntero nivel de peligro 0 a 100"]
    O --> P["Guardar en a.especies y cantEspecies = cantEspecies + 1"]
    P --> Q["Mostrar mensaje OK"]
    Q --> R1(["return 1"])
```

## 22 registrarObjeto
```mermaid
flowchart TD
    A(["Inicio registrarObjeto"]) --> B{"¿a es NULL?"}
    B -->|Sí| R0(["return 0"])
    B -->|No| C["anterior = a.objetos"]
    C --> D{"¿cantObjetos igual a capObjetos?"}
    D -->|Sí| E["crecerArreglo de objetos"]
    E --> F{"¿Falló?"}
    F -->|Sí| G["Mostrar error de memoria"]
    G --> R0
    F -->|No| H["actualizarReferenciasViajeros"]
    H --> I
    D -->|No| I["leerEntero ID de objeto"]
    I --> J{"¿ID único y válido?"}
    J -->|No| K["Mostrar error de ID"]
    K --> I
    J -->|Sí| L["leerCadena nombre"]
    L --> M{"¿validarNombre?"}
    M -->|No| N["Mostrar: Nombre inválido"]
    N --> L
    M -->|Sí| O["leerEntero nivel de peligro 0 a 100"]
    O --> P["leerEntero es contrabando 0 o 1"]
    P --> Q["Guardar objeto y cantObjetos = cantObjetos + 1"]
    Q --> R["Mostrar mensaje OK, con aviso si es contrabando"]
    R --> R1(["return 1"])
```

## 23 registrarRegla
```mermaid
flowchart TD
    A(["Inicio registrarRegla"]) --> B{"¿a es NULL?"}
    B -->|Sí| R0(["return 0"])
    B -->|No| C{"¿cantObjetos es 0 o cantEspecies es 0?"}
    C -->|Sí| D["Mostrar: registre objeto y especie antes"]
    D --> R0
    C -->|No| E{"¿cantRegla igual a capRegla?"}
    E -->|Sí| F["crecerArreglo de reglas"]
    F --> G{"¿Falló?"}
    G -->|Sí| H["Mostrar error de memoria"]
    H --> R0
    G -->|No| I
    E -->|No| I["leerEntero ID de objeto"]
    I --> J{"¿existeId O?"}
    J -->|No| K["Mostrar: no existe el objeto"]
    K --> I
    J -->|Sí| L["leerEntero ID de especie"]
    L --> M{"¿existeId E?"}
    M -->|No| N["Mostrar: no existe la especie"]
    N --> L
    M -->|Sí| O["leerEntero permitido 0 o 1"]
    O --> P["Guardar regla y cantRegla = cantRegla + 1"]
    P --> Q["Mostrar mensaje OK"]
    Q --> R1(["return 1"])
```

## 24 registrarViajero
```mermaid
flowchart TD
    A(["Inicio registrarViajero"]) --> B{"¿a es NULL?"}
    B -->|Sí| R0(["return 0"])
    B -->|No| C{"¿cantEspecies es 0 o cantPlanetas es 0?"}
    C -->|Sí| D["Mostrar: registre especie y planeta antes"]
    D --> R0
    C -->|No| E["Guardar punteros anteriores de especies, planetas y objetos"]
    E --> F{"¿cantViajeros igual a capViajeros?"}
    F -->|Sí| G["crecerArreglo de viajeros"]
    G --> H{"¿Falló?"}
    H -->|Sí| I["Mostrar error de memoria"]
    I --> R0
    H -->|No| J["actualizarReferenciasViajeros"]
    J --> K
    F -->|No| K["temporal = crearViajero 2"]
    K --> L{"¿temporal es NULL?"}
    L -->|Sí| M["Mostrar error al reservar memoria"]
    M --> R0
    L -->|No| N["Leer ID único del viajero"]
    N --> O["Leer nombre válido"]
    O --> P["Leer ID de especie hasta que exista"]
    P --> Q["Asignar especie al viajero"]
    Q --> R["Leer ID de planeta hasta que exista"]
    R --> S["Asignar planeta al viajero"]
    S --> T{"¿cantObjetos del catálogo mayor a 0?"}
    T -->|No| U["Mostrar: equipaje vacío"]
    T -->|Sí| V["cantObj = leerEntero 0 a 100"]
    V --> W["i = 0"]
    W --> X{"¿i menor que cantObj?"}
    X -->|Sí| Y["Leer idObj y buscarlo en el catálogo"]
    Y --> Z1{"¿Se encontró?"}
    Z1 -->|No| Z2["Mostrar: objeto no encontrado, se omite"]
    Z1 -->|Sí| Z3{"¿agregarObjetoEquipaje tuvo éxito?"}
    Z3 -->|No| Z4["Mostrar: no se pudo agregar"]
    Z3 -->|Sí| Z5["Mostrar objeto agregado"]
    Z2 --> Z6["i = i + 1"]
    Z4 --> Z6
    Z5 --> Z6
    Z6 --> X
    X -->|No| AA
    U --> AA["sospechaBase = peligro especie + riesgo planeta + peligro objetos + 20 por contrabando"]
    AA --> AB["Copiar temporal a viajeros y cantViajeros = cantViajeros + 1"]
    AB --> AC["free de temporal"]
    AC --> AD["Mostrar viajero registrado con sospecha preliminar"]
    AD --> R1(["return 1"])
```

## 25 buscarEspecie / buscarPlaneta / buscarObjeto / buscarViajero
(los cuatro son iguales; solo cambia el tipo de arreglo y el campo nombre)
```mermaid
flowchart TD
    A(["Inicio buscar"]) --> B{"¿a o arreglo son NULL?"}
    B -->|Sí| N0(["return NULL"])
    B -->|No| C["fin = arreglo + cantidad; p = inicio"]
    C --> D{"¿p menor que fin?"}
    D -->|No| N0
    D -->|Sí| E{"¿id mayor a 0 y p.id igual a id?"}
    E -->|Sí| R(["return p"])
    E -->|No| F{"¿nombre válido y strcmp igual a 0?"}
    F -->|Sí| R
    F -->|No| G["p = p + 1"]
    G --> D
```

## 26 listarEspecies / listarPlanetas / listarObjetos / listarViajeros
(los cuatro son iguales; cambia el encabezado y los campos que se imprimen)
```mermaid
flowchart TD
    A(["Inicio listar"]) --> B{"¿a es NULL o cantidad es 0?"}
    B -->|Sí| C["Mostrar: no hay registros"]
    C --> Z(["Fin"])
    B -->|No| D["Mostrar encabezado"]
    D --> E["fin = arreglo + cantidad; p = inicio"]
    E --> F{"¿p menor que fin?"}
    F -->|Sí| G["Imprimir los datos del elemento"]
    G --> H["p = p + 1"]
    H --> F
    F -->|No| Z
```

## 27 modificarEspecie
```mermaid
flowchart TD
    A(["Inicio modificarEspecie"]) --> B{"¿a es NULL o cantEspecies es 0?"}
    B -->|Sí| C["Mostrar: no hay especies para modificar"]
    C --> R0(["return 0"])
    B -->|No| D["id = leerEntero"]
    D --> E["esp = buscarEspecie"]
    E --> F{"¿esp es NULL?"}
    F -->|Sí| G["Mostrar: especie no encontrada"]
    G --> R0
    F -->|No| H["leerCadena nuevo nombre"]
    H --> I{"¿validarNombre?"}
    I -->|No| J["Mostrar: nombre inválido"]
    J --> H
    I -->|Sí| K["leerEntero nuevo peligro 0 a 100"]
    K --> L["Copiar nombre y peligro en esp"]
    L --> M["Mostrar mensaje OK"]
    M --> R1(["return 1"])
```

## 28 modificarObjeto
```mermaid
flowchart TD
    A(["Inicio modificarObjeto"]) --> B{"¿a es NULL o cantObjetos es 0?"}
    B -->|Sí| C["Mostrar: no hay objetos para modificar"]
    C --> R0(["return 0"])
    B -->|No| D["id = leerEntero"]
    D --> E["obj = buscarObjeto"]
    E --> F{"¿obj es NULL?"}
    F -->|Sí| G["Mostrar: objeto no encontrado"]
    G --> R0
    F -->|No| H["leerCadena nuevo nombre"]
    H --> I{"¿validarNombre?"}
    I -->|No| J["Mostrar: nombre inválido"]
    J --> H
    I -->|Sí| K["leerEntero nuevo peligro 0 a 100"]
    K --> L["leerEntero contrabando 0 o 1"]
    L --> M["Copiar nombre, peligro y contrabando en obj"]
    M --> N["Mostrar mensaje OK"]
    N --> R1(["return 1"])
```

## 29 modificarViajero
```mermaid
flowchart TD
    A(["Inicio modificarViajero"]) --> B{"¿a es NULL o cantViajeros es 0?"}
    B -->|Sí| C["Mostrar: no hay viajeros para modificar"]
    C --> R0(["return 0"])
    B -->|No| D["id = leerEntero"]
    D --> E["v = buscarViajero"]
    E --> F{"¿v es NULL?"}
    F -->|Sí| G["Mostrar: viajero no encontrado"]
    G --> R0
    F -->|No| H["leerCadena nuevo nombre"]
    H --> I{"¿validarNombre?"}
    I -->|No| J["Mostrar: nombre inválido"]
    J --> H
    I -->|Sí| K["Copiar nombre a v"]
    K --> L{"confirmarAccion: ¿cambiar especie y planeta?"}
    L -->|Sí| M["Leer ID de especie y buscarla"]
    M --> N{"¿Existe?"}
    N -->|Sí| N1["v.especie = esp"]
    N -->|No| N2["Mostrar: se mantiene la anterior"]
    N1 --> O["Leer ID de planeta y buscarlo"]
    N2 --> O
    O --> P{"¿Existe?"}
    P -->|Sí| P1["v.planeta = pla"]
    P -->|No| P2["Mostrar: se mantiene el anterior"]
    P1 --> Q
    P2 --> Q
    L -->|No| Q{"confirmarAccion: ¿editar equipaje?"}
    Q -->|No| Z
    Q -->|Sí| R["op = leerEntero 0 a 2"]
    R --> S{"op"}
    S -->|1| T["Leer idObj y buscarObjeto"]
    T --> U{"¿Existe y agregarObjetoEquipaje tuvo éxito?"}
    U -->|Sí| U1["Mostrar objeto agregado"]
    U -->|No| U2["Mostrar: no se pudo agregar"]
    S -->|2| V["Leer idObj y buscarObjeto"]
    V --> W{"¿quitarObjetoEquipaje tuvo éxito?"}
    W -->|Sí| W1["Mostrar objeto retirado"]
    W -->|No| W2["Mostrar: el objeto no estaba en el equipaje"]
    S -->|0| Z
    U1 --> Z
    U2 --> Z
    W1 --> Z
    W2 --> Z
    Z["Mostrar: viajero actualizado, volver a evaluar"] --> R1(["return 1"])
```

## 30 eliminarEspecie
```mermaid
flowchart TD
    A(["Inicio eliminarEspecie"]) --> B{"¿a es NULL o cantEspecies es 0?"}
    B -->|Sí| C["Mostrar: no hay especies para eliminar"]
    C --> R0(["return 0"])
    B -->|No| D["id = leerEntero"]
    D --> E["Buscar posición pos de la especie"]
    E --> F{"¿pos igual a -1?"}
    F -->|Sí| G["Mostrar: especie no encontrada"]
    G --> R0
    F -->|No| H{"¿Algún viajero usa la especie?"}
    H -->|Sí| I["Mostrar: no se puede eliminar, hay viajeros asignados"]
    I --> R0
    H -->|No| J{"¿Alguna regla usa la especie?"}
    J -->|Sí| K["Mostrar: no se puede eliminar, hay reglas asociadas"]
    K --> R0
    J -->|No| L{"confirmarAccion: ¿eliminar?"}
    L -->|No| M["Mostrar: operación cancelada"]
    M --> R0
    L -->|Sí| N["Recorrer especies a la izquierda desde pos"]
    N --> O["cantEspecies = cantEspecies - 1"]
    O --> P["actualizarReferenciasViajeros"]
    P --> Q["Mostrar: especie eliminada"]
    Q --> R1(["return 1"])
```

## 31 eliminarObjeto
```mermaid
flowchart TD
    A(["Inicio eliminarObjeto"]) --> B{"¿a es NULL o cantObjetos es 0?"}
    B -->|Sí| C["Mostrar: no hay objetos para eliminar"]
    C --> R0(["return 0"])
    B -->|No| D["id = leerEntero"]
    D --> E["Buscar posición pos del objeto"]
    E --> F{"¿pos igual a -1?"}
    F -->|Sí| G["Mostrar: objeto no encontrado"]
    G --> R0
    F -->|No| H{"¿Alguna regla usa el objeto?"}
    H -->|Sí| I["Mostrar: no se puede eliminar, hay reglas asociadas"]
    I --> R0
    H -->|No| J{"¿Algún viajero lo lleva en su equipaje?"}
    J -->|Sí| K["Mostrar: no se puede eliminar, un viajero lo lleva"]
    K --> R0
    J -->|No| L{"confirmarAccion: ¿eliminar?"}
    L -->|No| M["Mostrar: operación cancelada"]
    M --> R0
    L -->|Sí| N["Recorrer objetos a la izquierda desde pos"]
    N --> O["cantObjetos = cantObjetos - 1"]
    O --> P["actualizarReferenciasViajeros"]
    P --> Q["Mostrar: objeto eliminado"]
    Q --> R1(["return 1"])
```

## 32 eliminarViajero
```mermaid
flowchart TD
    A(["Inicio eliminarViajero"]) --> B{"¿a es NULL o cantViajeros es 0?"}
    B -->|Sí| C["Mostrar: no hay viajeros para eliminar"]
    C --> R0(["return 0"])
    B -->|No| D["id = leerEntero"]
    D --> E["Buscar posición pos del viajero"]
    E --> F{"¿pos igual a -1?"}
    F -->|Sí| G["Mostrar: viajero no encontrado"]
    G --> R0
    F -->|No| H{"confirmarAccion: ¿eliminar?"}
    H -->|No| I["Mostrar: operación cancelada"]
    I --> R0
    H -->|Sí| J["free del equipaje del viajero pos"]
    J --> K["Recorrer viajeros a la izquierda desde pos"]
    K --> L["cantViajeros = cantViajeros - 1"]
    L --> M["Mostrar: viajero eliminado correctamente"]
    M --> R1(["return 1"])
```

## 33 registrarIncidenteInterno / generarIncidente
(generarIncidente solo llama a registrarIncidenteInterno)
```mermaid
flowchart TD
    A(["Inicio registrarIncidenteInterno"]) --> B{"¿a o v son NULL?"}
    B -->|Sí| R0(["return 0"])
    B -->|No| C{"¿cantIncidentes igual a capIncidentes?"}
    C -->|Sí| D["crecerArreglo de incidentes"]
    D --> E{"¿Falló?"}
    E -->|Sí| R0
    E -->|No| F
    C -->|No| F["inc.id = cantIncidentes + 1; asignar viajero, objeto y motivo"]
    F --> G["inc.fechaHora = time NULL"]
    G --> H["infoTiempo = localtime"]
    H --> I{"¿infoTiempo distinto de NULL?"}
    I -->|Sí| J["Calcular fecha AAAAMMDD y hora HHMM"]
    I -->|No| K["fecha = 0 y hora = 0"]
    J --> L{"dec"}
    K --> L
    L -->|AUTORIZADO| M1["desicion = AUTORIZADO"]
    L -->|RETENIDO| M2["desicion = RETENIDO"]
    L -->|RECHAZADO| M3["desicion = RECHAZADO"]
    M1 --> N["Guardar inc en a.incidentes"]
    M2 --> N
    M3 --> N
    N --> O["cantIncidentes = cantIncidentes + 1"]
    O --> R1(["return 1"])
```

## 34 listarIncidentes
```mermaid
flowchart TD
    A(["Inicio listarIncidentes"]) --> B{"¿a es NULL o cantIncidentes es 0?"}
    B -->|Sí| C["Mostrar: no hay incidentes"]
    C --> Z(["Fin"])
    B -->|No| D["filtroId = leerEntero 0 a 100000"]
    D --> E["mostrados = 0, i = 0"]
    E --> F{"¿i menor que cantIncidentes?"}
    F -->|Sí| G{"¿filtroId mayor a 0 y el viajero no coincide?"}
    G -->|Sí| H["i = i + 1"]
    G -->|No| I["Imprimir incidente; mostrados = mostrados + 1"]
    I --> H
    H --> F
    F -->|No| J{"¿mostrados igual a 0?"}
    J -->|Sí| K["Mostrar: no hay incidentes para ese viajero"]
    J -->|No| Z
    K --> Z
```

## 35 reporteViajero
```mermaid
flowchart TD
    A(["Inicio reporteViajero"]) --> B{"¿a es NULL o cantViajeros es 0?"}
    B -->|Sí| C["Mostrar: no hay viajeros"]
    C --> Z(["Fin"])
    B -->|No| D["id = leerEntero"]
    D --> E["v = buscarViajero"]
    E --> F{"¿v es NULL?"}
    F -->|Sí| G["Mostrar: viajero no encontrado"]
    G --> Z
    F -->|No| H["Imprimir datos, especie, planeta, riesgo y decisión"]
    H --> I["Imprimir cada objeto del equipaje"]
    I --> J["countInc = 0; recorrer incidentes"]
    J --> K["Imprimir incidentes del viajero y contar"]
    K --> L{"¿countInc igual a 0?"}
    L -->|Sí| M["Mostrar: sin incidentes registrados"]
    L -->|No| Z
    M --> Z
```

## 36 reporteGeneral
```mermaid
flowchart TD
    A(["Inicio reporteGeneral"]) --> B{"¿a es NULL?"}
    B -->|Sí| Z(["Fin"])
    B -->|No| C["Contar viajeros autorizados, retenidos y rechazados"]
    C --> D["Imprimir totales de viajeros e incidentes"]
    D --> E["Para cada especie: contar incidentes de viajeros de esa especie e imprimir"]
    E --> F["Para cada objeto: contar incidentes con ese objeto e imprimir"]
    F --> Z
```

## 37 exportarReporte
```mermaid
flowchart TD
    A(["Inicio exportarReporte"]) --> B{"¿a es NULL?"}
    B -->|Sí| R0(["return 0"])
    B -->|No| C["f = fopen reporte_aduana.txt en modo w"]
    C --> D{"¿f es NULL?"}
    D -->|Sí| E["Mostrar error al crear el archivo"]
    E --> R0
    D -->|No| F["Escribir encabezado y totales"]
    F --> G["Escribir lista de viajeros"]
    G --> H["Escribir lista de incidentes"]
    H --> I["fclose"]
    I --> J["Mostrar: reporte exportado"]
    J --> R1(["return 1"])
```

## 38 objetoPermitido
```mermaid
flowchart TD
    A(["Inicio objetoPermitido"]) --> B{"¿a o obj son NULL?"}
    B -->|Sí| R0(["return 0"])
    B -->|No| C{"¿esp es NULL o no hay reglas?"}
    C -->|Sí| D{"¿obj es contrabando?"}
    C -->|No| E["i = 0"]
    E --> F{"¿i menor que cantRegla?"}
    F -->|Sí| G{"¿La regla i coincide con objeto y especie?"}
    G -->|Sí| H["return permitido de la regla (1 o 0)"]
    G -->|No| I["i = i + 1"]
    I --> F
    F -->|No| D
    D -->|Sí| R0
    D -->|No| R1(["return 1"])
```

## 39 detectarObjetosProhibidos
```mermaid
flowchart TD
    A(["Inicio detectarObjetosProhibidos"]) --> B{"¿prohibidos o cantProhibidos son NULL?"}
    B -->|Sí| R0(["return 0"])
    B -->|No| C["prohibidos = NULL, cantProhibidos = 0"]
    C --> D{"¿a o v NULL, sin equipaje o numObjetos menor o igual a 0?"}
    D -->|Sí| R0
    D -->|No| E["lista = malloc de numObjetos objetos"]
    E --> F{"¿lista es NULL?"}
    F -->|Sí| R0
    F -->|No| G["encontrados = 0; recorrer equipaje"]
    G --> H{"¿objeto no NULL y NOT objetoPermitido?"}
    H -->|Sí| I["Copiar objeto a lista; encontrados = encontrados + 1"]
    H -->|No| J{"¿Quedan objetos?"}
    I --> J
    J -->|Sí| H
    J -->|No| K{"¿encontrados igual a 0?"}
    K -->|Sí| L["free de lista"]
    L --> R0
    K -->|No| M["realloc de lista al tamaño encontrados"]
    M --> N["prohibidos = lista; cantProhibidos = encontrados"]
    N --> R1(["return encontrados"])
```

## 40 detectarConflictos
```mermaid
flowchart TD
    A(["Inicio detectarConflictos"]) --> B{"¿v NULL, sin equipaje o numObjetos menor que 2?"}
    B -->|Sí| R0(["return 0"])
    B -->|No| C["tieneAgujeroNegro = 0, tieneMascotaInvisible = 0"]
    C --> D["Recorrer equipaje"]
    D --> E{"¿Nombre es Agujero negro?"}
    E -->|Sí| E1["tieneAgujeroNegro = 1"]
    E -->|No| F
    E1 --> F{"¿Nombre es Mascota invisible?"}
    F -->|Sí| F1["tieneMascotaInvisible = 1"]
    F -->|No| G
    F1 --> G{"¿Quedan objetos?"}
    G -->|Sí| E
    G -->|No| H{"¿Tiene ambos?"}
    H -->|Sí| R1(["return 35"])
    H -->|No| R0
```

## 41 calcularRiesgo
```mermaid
flowchart TD
    A(["Inicio calcularRiesgo"]) --> B{"¿a o v son NULL?"}
    B -->|Sí| R0(["return 0"])
    B -->|No| C["puntaje = 0"]
    C --> D{"¿Hay especie?"}
    D -->|Sí| D1["puntaje = puntaje + peligro de la especie"]
    D -->|No| E
    D1 --> E{"¿Hay planeta?"}
    E -->|Sí| E1["puntaje = puntaje + riesgo del planeta"]
    E -->|No| F
    E1 --> F["Recorrer equipaje"]
    F --> G{"¿Quedan objetos?"}
    G -->|Sí| H["puntaje = puntaje + peligro del objeto"]
    H --> I{"¿Es contrabando?"}
    I -->|Sí| I1["puntaje = puntaje + 20"]
    I -->|No| J
    I1 --> J{"¿NOT objetoPermitido?"}
    J -->|Sí| J1["puntaje = puntaje + 25"]
    J -->|No| G
    J1 --> G
    G -->|No| K["puntaje = puntaje + detectarConflictos"]
    K --> L{"¿puntaje menor que 0?"}
    L -->|Sí| L1["puntaje = 0"]
    L -->|No| R(["return puntaje"])
    L1 --> R
```

## 42 clasificarViajero
```mermaid
flowchart TD
    A(["Inicio clasificarViajero"]) --> B["Recorrer equipaje del viajero"]
    B --> C{"¿Quedan objetos?"}
    C -->|Sí| D["prohibido = NOT objetoPermitido"]
    D --> E{"¿Peligro mayor o igual a 80, o es contrabando y prohibido?"}
    E -->|Sí| R2(["return RECHAZADO"])
    E -->|No| C
    C -->|No| F{"¿puntaje mayor o igual a UMBRAL_RECHAZADO (75)?"}
    F -->|Sí| R2
    F -->|No| G{"¿puntaje mayor o igual a UMBRAL_RETENIDO (40)?"}
    G -->|Sí| R1(["return RETENIDO"])
    G -->|No| R0(["return AUTORIZADO"])
```

## 43 evaluarViajero
```mermaid
flowchart TD
    A(["Inicio evaluarViajero"]) --> B{"¿a es NULL o cantViajeros es 0?"}
    B -->|Sí| C["Mostrar: no hay viajeros para evaluar"]
    C --> R0(["return 0"])
    B -->|No| D["id = leerEntero"]
    D --> E["v = buscarViajero"]
    E --> F{"¿v es NULL?"}
    F -->|Sí| G["Mostrar: viajero no encontrado"]
    G --> R0
    F -->|No| H["detectarObjetosProhibidos"]
    H --> I["puntaje = calcularRiesgo"]
    I --> J["dec = clasificarViajero"]
    J --> K["Guardar puntaje y decisión en v"]
    K --> L["Calcular baseEsp, basePla y bonusConf"]
    L --> M["Imprimir desglose: especie, planeta y cada objeto"]
    M --> N{"¿bonusConf mayor a 0?"}
    N -->|Sí| N1["Imprimir alerta de conflicto"]
    N -->|No| O
    N1 --> O{"¿Hay objetos prohibidos?"}
    O -->|Sí| P["Por cada uno: generarIncidente con motivo CONTRABANDO u OBJETO_PROHIBIDO"]
    P --> P1["Mostrar cantidad de incidentes y free de prohibidos"]
    P1 --> Q
    O -->|No| Q{"¿bonusConf mayor a 0?"}
    Q -->|Sí| Q1["generarIncidente con motivo CONFLICTO_EQUIPAJE"]
    Q -->|No| R
    Q1 --> R{"¿RECHAZADO sin prohibidos y sin conflicto?"}
    R -->|Sí| R1["generarIncidente con motivo RIESGO_ALTO"]
    R -->|No| S
    R1 --> S["Imprimir puntaje total y decisión final"]
    S --> T(["return 1"])
```

## 44 guardar (Especies / Planetas / Objetos / Reglas / Viajeros / Incidentes)
(las seis funciones guardar siguen este mismo flujo; cambia el archivo y el formato de fprintf.
 En guardarViajeros, por cada viajero se escriben además los IDs de sus objetos al final de la línea)
```mermaid
flowchart TD
    A(["Inicio guardar"]) --> B{"¿a es NULL?"}
    B -->|Sí| R0(["return 0"])
    B -->|No| C["f = fopen del archivo en modo w"]
    C --> D{"¿f es NULL?"}
    D -->|Sí| R0
    D -->|No| E["i = 0"]
    E --> F{"¿i menor que cantidad?"}
    F -->|Sí| G["fprintf del registro i con separador |"]
    G --> H["i = i + 1"]
    H --> F
    F -->|No| I["fclose"]
    I --> R1(["return 1"])
```

## 45 cargar (Especies / Planetas / Objetos / Reglas)
(las cuatro funciones cargar siguen este mismo flujo; cambia el archivo y el formato de sscanf)
```mermaid
flowchart TD
    A(["Inicio cargar"]) --> B{"¿a es NULL?"}
    B -->|Sí| R0(["return 0"])
    B -->|No| C["f = fopen del archivo en modo r"]
    C --> D{"¿f es NULL?"}
    D -->|Sí| R0
    D -->|No| E["fgets de una línea"]
    E --> F{"¿Hay línea?"}
    F -->|No| G["fclose"]
    G --> R1(["return 1"])
    F -->|Sí| H["Quitar salto de línea"]
    H --> I{"¿Línea vacía?"}
    I -->|Sí| E
    I -->|No| J["sscanf de la línea"]
    J --> K{"¿Se leyeron todos los campos?"}
    K -->|No| E
    K -->|Sí| L{"¿cantidad igual a capacidad?"}
    L -->|Sí| M["crecerArreglo"]
    M --> N{"¿Falló?"}
    N -->|Sí| G
    N -->|No| O
    L -->|No| O["Guardar registro en el arreglo y cantidad = cantidad + 1"]
    O --> E
```

## 46 cargarViajeros
```mermaid
flowchart TD
    A(["Inicio cargarViajeros"]) --> B{"¿a es NULL?"}
    B -->|Sí| R0(["return 0"])
    B -->|No| C["f = fopen viajeros.txt en modo r"]
    C --> D{"¿f es NULL?"}
    D -->|Sí| R0
    D -->|No| E["fgets de una línea"]
    E --> F{"¿Hay línea?"}
    F -->|No| G["fclose"]
    G --> R1(["return 1"])
    F -->|Sí| H{"¿Línea vacía?"}
    H -->|Sí| E
    H -->|No| I["strtok: id, nombre, idEsp, idPla, riesgo, decisión y cantObj"]
    I --> J{"¿Faltó algún campo?"}
    J -->|Sí| E
    J -->|No| K["vTemp = crearViajero"]
    K --> L{"¿vTemp es NULL?"}
    L -->|Sí| E
    L -->|No| M["Asignar id, nombre, riesgo y decisión; buscarEspecie y buscarPlaneta"]
    M --> N["Por cada objeto: leer idObj, buscarObjeto y agregarObjetoEquipaje"]
    N --> O{"¿cantViajeros igual a capViajeros?"}
    O -->|Sí| P["crecerArreglo de viajeros"]
    P --> Q{"¿Falló?"}
    Q -->|Sí| R["liberarViajero vTemp"]
    R --> G
    Q -->|No| S
    O -->|No| S["Copiar vTemp a viajeros; cantViajeros = cantViajeros + 1"]
    S --> T["free de vTemp"]
    T --> E
```

## 47 cargarIncidentes
```mermaid
flowchart TD
    A(["Inicio cargarIncidentes"]) --> B{"¿a es NULL?"}
    B -->|Sí| R0(["return 0"])
    B -->|No| C["f = fopen incidentes.txt en modo r"]
    C --> D{"¿f es NULL?"}
    D -->|Sí| R0
    D -->|No| E["fgets de una línea"]
    E --> F{"¿Hay línea?"}
    F -->|No| G["fclose"]
    G --> R1(["return 1"])
    F -->|Sí| H{"¿Línea vacía?"}
    H -->|Sí| E
    H -->|No| I["sscanf de 8 campos"]
    I --> J{"¿Se leyeron 8 campos?"}
    J -->|No| E
    J -->|Sí| K["Armar inc: buscarViajero, buscarObjeto, fecha, hora, motivo y decisión"]
    K --> L{"¿cantIncidentes igual a capIncidentes?"}
    L -->|Sí| M["crecerArreglo de incidentes"]
    M --> N{"¿Falló?"}
    N -->|Sí| G
    N -->|No| O
    L -->|No| O["Guardar inc y cantIncidentes = cantIncidentes + 1"]
    O --> E
```

## 48 guardarTodo / cargarTodo
```mermaid
flowchart TD
    subgraph GT["guardarTodo"]
        direction TB
        G1(["Inicio"]) --> G2{"¿a es NULL?"}
        G2 -->|Sí| G9(["Fin"])
        G2 -->|No| G3["guardarEspecies"]
        G3 --> G4["guardarPlanetas"]
        G4 --> G5["guardarObjetos"]
        G5 --> G6["guardarReglas"]
        G6 --> G7["guardarViajeros"]
        G7 --> G8["guardarIncidentes y mostrar OK"]
        G8 --> G9
    end
    subgraph CT["cargarTodo"]
        direction TB
        C1(["Inicio"]) --> C2{"¿a es NULL?"}
        C2 -->|Sí| C9(["Fin"])
        C2 -->|No| C3["cargarEspecies"]
        C3 --> C4["cargarPlanetas"]
        C4 --> C5["cargarObjetos"]
        C5 --> C6["cargarReglas"]
        C6 --> C7["cargarViajeros"]
        C7 --> C8["cargarIncidentes"]
        C8 --> C9
    end
```

## 49 mostrarMenu
```mermaid
flowchart TD
    A(["Inicio mostrarMenu"]) --> B["Imprimir título del sistema"]
    B --> C["Imprimir opciones 1 Registro, 2 Consultas, 3 Modificar, 4 Eliminar"]
    C --> D["Imprimir opciones 5 Evaluar viajero, 6 Reportes, 7 Guardar, 0 Guardar y salir"]
    D --> Z(["Fin"])
```
