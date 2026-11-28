<div align="center">

<img src="docs/branding/opentex.svg" width="92" alt="OpenTex logo">

# OpenTex

**Tu biblioteca. Tus dispositivos. Tu ritmo.**

Lector y entorno de estudio Android, nativo y offline-first.

![Android](https://img.shields.io/badge/Platform-Android-596579?style=flat-square&logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-Native-657c80?style=flat-square&logo=kotlin&logoColor=white)
![Material 3](https://img.shields.io/badge/Design-Material%203-657c80?style=flat-square)
![Offline](https://img.shields.io/badge/Offline-First-52766c?style=flat-square)

[Experiencia](#experiencia) · [Ejecutar](#ejecutar) · [Estado](#estado-actual) · [Ecosistema](#ecosistema)

</div>

---

## Experiencia

| Biblioteca | Lectura | Estudio |
| :--- | :--- | :--- |
| Portadas y recientes | PDF local | Progreso persistente |
| Álbumes lógicos | Zoom multitáctil | Continuidad de lectura |
| Archivos sin duplicar | Pestañas persistentes | Interfaz Material 3 |

OpenTex está construido con Kotlin, Jetpack Compose, Material 3 y Room. Su identidad visual prioriza el documento, los colores adaptables y una experiencia de lectura sin distracciones.

## Ejecutar

Requiere Android Studio o Android SDK, Java 17 y un dispositivo/emulador con Android 8.0 o superior.

```bash
./android/gradlew -p android :app:assembleDebug
```

La APK se genera en `android/app/build/outputs/apk/debug/app-debug.apk`.

## Estado actual

La Fase 1 incluye identidad OpenTex, biblioteca responsive con portadas cacheadas de PDF, selector SAF con permisos persistentes, lectura PDF local, zoom multitáctil y doble toque, progreso persistente, recientes, pestañas persistentes y álbumes lógicos sin duplicar archivos físicos.

EPUB, DOC y DOCX se contemplan para una fase posterior de visores y portadas específicos. No hay cuentas, red, analítica ni servicios cloud.


## Ecosistema

| Proyecto | Propósito |
| :--- | :--- |
| **OpenTex** | Aplicación Android y biblioteca local. |
| [OpenTex Connect](https://github.com/Kuritomay/OpenTex-Connect) | Aplicación Linux independiente, actualmente en desarrollo. |

La visión del ecosistema contempla vinculación por QR, sincronización cifrada de documentos y progreso, anotaciones y respaldos mediante Wi-Fi o hotspot. Estas capacidades forman parte del plan de integración entre plataformas; su disponibilidad depende de la versión correspondiente.

---

<div align="center"><sub>OpenTex · El conocimiento no pertenece a un dispositivo.</sub></div>
