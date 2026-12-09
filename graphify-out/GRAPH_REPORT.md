# Graph Report - 2627-SI-Grefa-Juan  (2026-12-08)

## Corpus Check
- Corpus is ~2,177 words - fits in a single context window. You may not need a graph.

## Summary
- 33 nodes · 42 edges · 8 communities (5 shown, 3 thin omitted)
- Extraction: 74% EXTRACTED · 26% INFERRED · 0% AMBIGUOUS · INFERRED: 11 edges (avg confidence: 0.95)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- Fundamentos y riesgos
- Seguridad web
- Seguridad en bases de datos
- Marco y organizaci?n
- Redes y propuesta final
- Marco y organizaci?n
- Redes y propuesta final
- Redes y propuesta final

## God Nodes (most connected - your core abstractions)
1. `Objetivo de la pr?ctica` - 11 edges
2. `Gu?a de pr?cticas de Seguridad Inform?tica` - 8 edges
3. `Arquitectura de aplicaci?n web` - 5 edges
4. `Activos de base de datos` - 5 edges
5. `Dise?o LAN y Wi-Fi` - 5 edges
6. `Caracterizaci?n organizacional` - 4 edges
7. `Seguridad web` - 3 edges
8. `Seguridad en bases de datos` - 3 edges
9. `Inventario y clasificaci?n CIA` - 2 edges
10. `Fundamentos y est?ndares` - 2 edges

## Surprising Connections (you probably didn't know these)
- `Seguridad LAN e inal?mbrica` --conceptually_related_to--> `Dise?o LAN y Wi-Fi`  [INFERRED]
  guia/guia_practica_UEA-L-UFPTI-015_1_Seguridad Informática.pdf → entregas/entrega-04-redes-propuesta-final/README.md
- `Inventario y clasificaci?n de activos` --conceptually_related_to--> `Inventario y clasificaci?n CIA`  [INFERRED]
  guia/guia_practica_UEA-L-UFPTI-015_1_Seguridad Informática.pdf → entregas/entrega-01-fundamentos-riesgos/README.md
- `Marcos ISO y NIST` --conceptually_related_to--> `Fundamentos y est?ndares`  [INFERRED]
  guia/guia_practica_UEA-L-UFPTI-015_1_Seguridad Informática.pdf → entregas/entrega-01-fundamentos-riesgos/README.md
- `Gesti?n del riesgo` --conceptually_related_to--> `Matriz y priorizaci?n de riesgos`  [INFERRED]
  guia/guia_practica_UEA-L-UFPTI-015_1_Seguridad Informática.pdf → entregas/entrega-01-fundamentos-riesgos/README.md
- `Seguridad web` --conceptually_related_to--> `Arquitectura de aplicaci?n web`  [INFERRED]
  guia/guia_practica_UEA-L-UFPTI-015_1_Seguridad Informática.pdf → entregas/entrega-02-seguridad-web/README.md

## Hyperedges (group relationships)
- **Dominios integrados en la propuesta final** — entregas_entrega_01_fundamentos_riesgos_readme_matriz_y_priorizaci_n_de_riesgos, entregas_entrega_02_seguridad_web_readme_desarrollo_seguro, entregas_entrega_03_bases_datos_readme_respaldo_y_resiliencia_de_datos, entregas_entrega_04_redes_propuesta_final_readme_dise_o_lan_y_wi_fi, entregas_entrega_04_redes_propuesta_final_readme_propuesta_integral_de_seguridad [EXTRACTED 1.00]

## Communities (8 total, 3 thin omitted)

### Community 0 - "Fundamentos y riesgos"
Cohesion: 0.29
Nodes (7): Caracterizaci?n organizacional, Fundamentos y est?ndares, Inventario y clasificaci?n CIA, Matriz y priorizaci?n de riesgos, Gesti?n del riesgo, Inventario y clasificaci?n de activos, Marcos ISO y NIST

### Community 1 - "Seguridad web"
Cohesion: 0.50
Nodes (5): Arquitectura de aplicaci?n web, Desarrollo seguro, Riesgos OWASP, Superficie de ataque web, Seguridad web

### Community 2 - "Seguridad en bases de datos"
Cohesion: 0.50
Nodes (4): Activos de base de datos, Prevenci?n de inyecci?n SQL, Respaldo y resiliencia de datos, Seguridad en bases de datos

### Community 3 - "Marco y organizaci?n"
Cohesion: 0.40
Nodes (4): Entregas incrementales, Estructura del informe UEA, Gu?a de pr?cticas de Seguridad Inform?tica, Organizaci?n de trabajo pendiente

### Community 4 - "Redes y propuesta final"
Cohesion: 0.50
Nodes (4): Dise?o LAN y Wi-Fi, Monitoreo de tr?fico, An?lisis de tr?fico, Seguridad LAN e inal?mbrica

## Knowledge Gaps
- **7 isolated node(s):** `Organizaci?n de trabajo pendiente`, `Entregas incrementales`, `Estructura del informe UEA`, `Superficie de ataque web`, `Desarrollo seguro` (+2 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 10 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **3 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Gu?a de pr?cticas de Seguridad Inform?tica` connect `Marco y organizaci?n` to `Fundamentos y riesgos`, `Seguridad web`, `Seguridad en bases de datos`, `Redes y propuesta final`?**
  _High betweenness centrality (0.431) - this node is a cross-community bridge._
- **What connects `Organizaci?n de trabajo pendiente`, `Entregas incrementales`, `Estructura del informe UEA` to the rest of the system?**
  _7 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Why does `Objetivo de la pr?ctica` connect `Marco y organizaci?n` to `Fundamentos y riesgos`, `Seguridad web`, `Seguridad en bases de datos`, `Redes y propuesta final`, `Redes y propuesta final`, `Redes y propuesta final`?**
  _High betweenness centrality (0.426) - this node is a cross-community bridge._
- **Why does `Arquitectura de aplicaci?n web` connect `Seguridad web` to `Marco y organizaci?n`?**
  _High betweenness centrality (0.176) - this node is a cross-community bridge._