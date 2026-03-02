# 🇵🇪 Elecciones Perú 2026 — Dataset de Planes de Gobierno

Recopilación y estructuración de los **Planes de Gobierno** de las organizaciones políticas inscritas para las Elecciones Generales 2026 en Perú.

El objetivo es transformar la data oficial (distribuida en PDFs frecuentemente no estructurados o escaneados) en formatos legibles por máquinas — **JSON y Markdown** — facilitando el análisis de datos, la auditoría ciudadana y la implementación de sistemas de Inteligencia Artificial (RAG / LLMs).

---

## 🚀 Valor del Dataset

A diferencia de las fuentes oficiales del JNE, este dataset ofrece:

| Característica | Descripción |
|---|---|
| **Markdown Limpio** | Texto extraído y normalizado, eliminando ruidos de conversión |
| **Tablas Estructuradas** | Cuadros y metas reconstruidos en formato GFM para análisis comparativo |
| **Metadata Centralizada** | Índice único en JSON con enlaces directos, IDs de organización y rutas de archivos |
| **Optimizado para AI** | Listo para indexar en bases vectoriales o procesar con LLMs sin pre-procesamiento adicional |

---

## 📂 Estructura del Repositorio

```
.
├── data/
│   ├── metadata/
│   │   └── source_index.json       # Metadata extraída del API del JNE
│   └── plans_markdown/
│       ├── PARTIDO_1.md
│       ├── PARTIDO_2.md
│       └── ...                     # 35 organizaciones políticas
├── LICENSE
└── README.md
```

---

## 🛠️ Especificaciones Técnicas

### `data/metadata/source_index.json`

Contiene la información técnica de cada partido extraída directamente del API del JNE, incluyendo:

- `idPlanGobierno` — ID del plan en el sistema del JNE
- `idOrganizacionPolitica` — ID de la organización política
- `txRutaCompleto` — URL del PDF oficial completo
- `txRutaResumen` — URL del PDF resumido por el JNE
- `txEstadoLista` — Estado de la lista (PRESENTADA, etc.)

### `data/plans_markdown/`

Archivos procesados bajo los siguientes criterios:

- **Encoding:** UTF-8
- **Tablas:** Convertidas a formato GFM (GitHub Flavored Markdown)
- **Jerarquía:** Estructura de encabezados (`#`, `##`, `###`) basada en el documento original
- **Naming:** `NOMBRE_PARTIDO.md` — predecible e iterable por scripts

---

## ⚖️ Metodología y Calidad

La data fue obtenida mediante scraping del sistema público del JNE y procesamiento de documentos PDF. Se aplicó una capa de limpieza para asegurar que tablas y secciones críticas (Dimensiones Sociales, Económicas e Institucionales) mantengan su coherencia semántica.

> [!NOTE]
> Este repositorio contiene únicamente el resultado del procesamiento. No se incluye el software utilizado para la extracción y conversión.

---

## 📜 Licencia

Distribuido bajo **Licencia MIT**. Puedes usarlo, copiarlo y modificarlo libremente, siempre que se mantenga la atribución correspondiente. Ver [`LICENSE`](./LICENSE).

---

## 🤝 Networking y Colaboración

Este proyecto es parte de una iniciativa de transparencia técnica para las elecciones 2026. Si eres desarrollador, analista de datos o periodista interesado en explorar esta data o colaborar en proyectos similares:

- 🌐 **Web de análisis:** [votoclaro.lat](https://votoclaro.lat/)
- 💼 **LinkedIn:** [Soren Rios](https://www.linkedin.com/in/soren-rios-bb191923a/)
- 𝕏 **X / Twitter:** [@sorenriosrm](https://x.com/sorenriosrm)