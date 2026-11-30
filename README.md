# warehouse

Sistema multiagente para la gestión de un almacén.

## Tecnologías

| Lenguaje | Uso |
|---|---|
| **Java** | Entorno de simulación, acciones internas y artefactos de los agentes |
| **Jason (AgentSpeak)** | Razonamiento de los agentes con el modelo BDI (creencias, deseos e intenciones), con una sintaxis de estilo Prolog |

[Jason](https://jason-lang.github.io/) es un intérprete de AgentSpeak(L) escrito en Java. Los
agentes se programan en archivos `.asl` con planes de la forma:

```prolog
+!evento : contexto <- cuerpo.
```

> GitHub no reconoce Jason/AgentSpeak, así que los archivos `.asl`, `.mas2j` y `.jcm` se
> muestran como **Prolog** (el lenguaje más parecido) mediante [`.gitattributes`](.gitattributes).

## Estructura prevista

```
warehouse.mas2j        configuración del sistema multiagente
src/agt/*.asl          agentes en AgentSpeak (Jason)
src/env/*.java         entorno del almacén en Java
```
