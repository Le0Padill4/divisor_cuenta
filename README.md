# Divisor de cuenta con Flutter y Dart

Calcula cuánto paga cada persona al compartir una cuenta. La aplicación funciona sin conexión en una sola pantalla y permite elegir entre dos formas de redondeo.

| Cuenta | Personas | Propina | Importe exacto por persona | Redondeado hacia arriba |
| ---: | ---: | ---: | ---: | ---: |
| 100,00 | 4 | 10 % | 27,50 | 28,00 |

La propina puede llegar al 100 %. Si se supera ese límite, la aplicación pide corregir el porcentaje antes de calcular el importe.

## Ejecutar y probar

Con Flutter instalado, ejecuta estos comandos desde la raíz del repositorio. Para el último paso necesitas un dispositivo o emulador.

```sh
flutter pub get
flutter analyze
flutter test
flutter run
```

La lógica de cálculo y las estrategias de redondeo usan Dart puro. [El punto de entrada](lib/main.dart) conecta estas reglas con la interfaz de Flutter. Los [casos de aceptación](specs/001-divisor-cuenta/spec.md) describen los importes esperados y los errores de entrada.

## Integración continua

El [flujo de GitHub Actions](.github/workflows/ci.yml) usa Flutter 3.47.8 y Java 17. Para cada solicitud de cambio y cada actualización de `main`, analiza el código, ejecuta las pruebas y compila un APK de depuración. Cuando pasa la verificación de un cambio en `main`, el segundo trabajo publica `app-debug.apk` en los [artefactos de la ejecución](https://github.com/Le0Padill4/divisor_cuenta/actions/workflows/ci.yml).

## Historial académico

### Deber 3 — rama deber3

Esta entrega incorporó el límite de propina y documentó 12 de 12 pruebas correctas y un análisis sin avisos. Historial con rojo, verde y refactor.

- [Cuatro respuestas cortas](respuestas.md)
- [Recorrido y evidencia del deber](entrega_deber3.md)
- [Siete capturas](evidencias/README_deber3.md)

### Antecedente — Semana 7 y Deber 2

Original del laboratorio, exportado de ClaseApps/sdd sin modificar su spec ni código.
[Procedencia e historial](PROCEDENCIA.md).

Verificación inicial: 10/10 pruebas (6 aceptación + 1 LSP + 3 pantalla),
[evidencia](evidencias/flutter-test.txt).

- [Bitácora Deber 2](bitacora.md)
- [Borrador de análisis para revisión personal](analisis_spec.md)
- [Spec original](specs/001-divisor-cuenta/spec.md)
- [React y seis respuestas](https://github.com/Le0Padill4/divisor_cuenta_web/tree/sdd)

Las Partes 2 y 7.2 requieren trabajo personal del estudiante. Codex preparó los
borradores; no se los presenta como escritos a mano por Leonardo.

El repositorio fuente ClaseApps y su rama sdd se conservan. No se modificó lib/,
test/ ni la Constitution Flutter para hacer la migración.
