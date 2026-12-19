# SIGES-LAB — Sistema de Gestión de Soporte Técnico y Préstamo de Equipos de Laboratorio

![CI/CD](https://github.com/<TU-USUARIO>/<TU-REPO>/actions/workflows/ci-cd.yml/badge.svg)

**Versión:** `v1.0.0`  
**Autor:** Cesar Osmar Higuera Esquivel  
**Asignatura:** Ingeniería de Software  

**SIGES-LAB** es una aplicación de escritorio en **Java 17 (Swing + Maven)** que automatiza el inventario de hardware, los préstamos y devoluciones de equipos, y la gestión de tickets de soporte técnico en laboratorios de cómputo.

---

## Índice de Entregables

| # | Entregable | Archivo principal | Estado |
|---|---|---|---|
| **1** | Documentación técnica y artefactos de IS | [`01_Documentacion_Tecnica/`](./01_Documentacion_Tecnica/) → [Documento Integrador](./01_Documentacion_Tecnica/01_Documento_Integrador.md) | Completo |
| **2** | Gestión CI/CD y control de versiones | [`02_Gestion_CI_CD/`](./02_Gestion_CI_CD/) · [`ci-cd.yml`](./.github/workflows/ci-cd.yml) | Completo |
| **3** | Producto de software funcional | [`03_Software/`](./03_Software/) | Completo |
| **4** | Manual de usuario | [PDF](./04_Manual_de_Usuario/Manual_de_Usuario.pdf) · [Fuente Markdown](./04_Manual_de_Usuario/Manual_de_Usuario.md) | Completo |
| **5** | Registro de pruebas, trazabilidad y calidad | [`Registro_de_Calidad.xlsx`](./05_Pruebas_y_Calidad/Registro_de_Calidad.xlsx) | Completo |
| **6** | Video demostrativo (3 min, 720p, MP4) | [`06_Video_Demostrativo/`](./06_Video_Demostrativo/) · [Guion](./06_Video_Demostrativo/GUION_VIDEO_3MIN.md) | **Pendiente:** grabar y pegar enlace |
| **7** | Informe individual de colaboración técnica | [`Informe_de_Colaboracion.md`](./07_Colaboracion_Tecnica/Informe_de_Colaboracion.md) | **Pendiente:** completar con enlaces reales |

> Release `v1.0.0` (ejecutable `.jar` + manual PDF): se publica automáticamente al subir la etiqueta `v1.0.0`. Ver [Releases](../../releases).

---

## Estructura del repositorio

```text
SIGES-LAB/
├── README.md                      ← estás aquí (índice general)
├── .github/workflows/ci-cd.yml    ← pipeline de integración y entrega continua
├── 01_Documentacion_Tecnica/      ← visión, requisitos, SRS, diseño, UML, patrones
├── 02_Gestion_CI_CD/              ← despliegue, rollback, changelog, registro de liberación
├── 03_Software/                   ← pom.xml, código Java, pruebas JUnit, scripts
├── 04_Manual_de_Usuario/          ← manual en PDF y en Markdown
├── 05_Pruebas_y_Calidad/          ← registro de calidad (xlsx)
├── 06_Video_Demostrativo/         ← guion y enlace al video
└── 07_Colaboracion_Tecnica/       ← informe de contribuciones a proyectos de compañeros
```

---

## Instalación, configuración y ejecución

### Requisitos
* **JDK 17** o superior.
* **Apache Maven 3.8+** (no hace falta si solo ejecutas el `.jar` descargado desde Releases).

### Desde el código fuente
```bash
cd 03_Software
mvn clean test        # compila y corre las 10 pruebas JUnit
mvn package           # genera target/SIGES-LAB-1.0.0.jar
java -jar target/SIGES-LAB-1.0.0.jar
```

### Con los scripts incluidos
* **Windows:** doble clic en `03_Software/scripts/ejecutar_sigeslab.bat`
* **Linux / macOS:** `bash 03_Software/scripts/ejecutar_sigeslab.sh`

> **Importante:** ejecuta el `.jar` desde la carpeta `03_Software`, porque la aplicación guarda sus datos en la ruta relativa `database/sigeslab_datos.csv`.

---

## CI/CD

El workflow [`ci-cd.yml`](./.github/workflows/ci-cd.yml) trabaja dentro de `03_Software/` (ahí están el `pom.xml` y el código) y hace: compilar y probar → revisar credenciales → empaquetar el `.jar` → publicar Release cuando se sube una etiqueta `v*`. Diagrama: [`Diagrama_CI_CD.md`](./02_Gestion_CI_CD/Diagrama_CI_CD.md).

---

## Licencia
Ver [`LICENSE`](./LICENSE).
