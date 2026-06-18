# 📱 Aplicación de Control de Gastos

Una aplicación móvil desarrollada con **Flutter** para la gestión eficiente de finanzas personales, permitiendo el registro de ingresos y gastos, el seguimiento a través de un historial detallado y la visualización de datos mediante gráficos interactivos.

## 📋 Tabla de Contenidos
- [Tecnologías Utilizadas](#-tecnologías-utilizadas)
- [Características](#-características)
- [Requisitos](#-requisitos)
- [Instalación](#-instalación)
- [Configuración](#-configuración)
- [Cómo Ejecutar el Proyecto](#-cómo-ejecutar-el-proyecto)
- [Ejemplos de Uso](#-ejemplos-de-uso)
- [Estructura de Carpetas](#-estructura-de-carpetas)
- [Explicación de Módulos](#-explicación-de-módulos)
- [Solución de Problemas](#-solución-de-problemas)
- [Notas Adicionales](#-notas-adicionales)

## 🛠️ Tecnologías Utilizadas
- **Lenguaje:** [Dart](https://dart.dev/)
- **Framework:** [Flutter](https://flutter.dev/)
- **Gestión de Estado:** [Provider](https://pub.dev/packages/provider)
- **Base de Datos:** [sqflite](https://pub.dev/packages/sqflite) (SQLite)
- **Almacenamiento:** [path_provider](https://pub.dev/packages/path_provider)
- **Visualización:** [charts_flutter](https://pub.dev/packages/charts_flutter)
- **Utilidades:**
    - `intl`: Para el formateo de fechas y moneda.
    - `uuid`: Para la generación de identificadores únicos.

## ✨ Características
- **Registro de Transacciones:** Añadir ingresos y gastos con monto, categoría y fecha.
- **Visualización Gráfica:** Gráficos de barras que resumen los gastos mensuales por categoría.
- **Gestión de Historial:** Listado completo de transacciones con capacidad de edición y eliminación.
- **Filtrado Inteligente:** Filtros para segmentar la vista entre ingresos, gastos o todas las transacciones.
- **Persistencia Local:** Almacenamiento de datos permanente en el dispositivo mediante SQLite.
- **Diseño Personalizado:** Tema visual coherente y adaptable.

## 📋 Requisitos
- **Flutter SDK:** Versión `^3.5.3` o superior.
- **Dart SDK:** Incluido en el SDK de Flutter.
- **IDE:** Visual Studio Code, Android Studio o IntelliJ IDEA.
- **Emulador o Dispositivo Físico:** Android, iOS, Web o Desktop.

## 🚀 Instalación
1. **Clonar el repositorio:**
   ```bash
   git clone https://github.com/tenshi98/rastreador_de_gastos_app.git
   cd rastreador_de_gastos_app
   ```

2. **Instalar dependencias:**
   ```bash
   flutter pub get
   ```

## ⚙️ Configuración
La aplicación no requiere configuración de variables de entorno externas ya que utiliza una base de datos local SQLite. Asegúrese de que su entorno de Flutter esté correctamente configurado ejecutando:
```bash
flutter doctor
```

## 🏃 Cómo Ejecutar el Proyecto
Para iniciar la aplicación en el dispositivo o emulador conectado:
```bash
flutter run
```

## 💡 Ejemplos de Uso
1. **Añadir un Gasto:** Navegue a la pantalla de formulario, seleccione "Gasto", asigne una categoría (ej. Alimentación), ingrese el monto y guarde.
2. **Analizar Gastos:** En la pantalla de resumen, observe el gráfico de barras para identificar en qué categoría ha gastado más durante el mes.
3. **Gestionar Historial:** Acceda al historial, busque una transacción antigua y utilice la opción de editar para corregir el monto o eliminarla si fue un error.

## 📂 Estructura de Carpetas
```text
rastreador_de_gastos_app/
├── android/                # Configuración nativa para Android
├── ios/                    # Configuración nativa para iOS
├── linux/                  # Configuración nativa para Linux
├── macos/                  # Configuración nativa para macOS
├── web/                    # Configuración nativa para Web
├── windows/                # Configuración nativa para Windows
├── test/                   # Pruebas unitarias y de widgets
└── lib/                    # Código fuente de la aplicación
    ├── main.dart           # Punto de entrada de la aplicación
    ├── models/             # Definición de modelos de datos
    │   ├── expense_data.dart
    │   └── transaction.dart
    ├── providers/          # Gestión del estado global
    │   └── transaction_provider.dart
    ├── screens/            # Pantallas de la interfaz de usuario
    │   ├── summary_screen.dart
    │   ├── transaction_form_screen.dart
    │   └── transaction_history_screen.dart
    ├── services/           # Lógica de persistencia y datos
    │   └── database_helper.dart
    ├── theme/              # Definiciones de estilos y temas
    │   └── app_theme.dart
    └── widgets/            # Componentes de UI reutilizables
        └── expense_chart.dart
```

## 🧩 Explicación de Módulos
- **`models/`**: Define la estructura de los datos. `Transaction` representa una operación financiera y `ExpenseData` se utiliza para agrupar datos destinados al gráfico.
- **`providers/`**: Utiliza el patrón Provider para notificar a la UI cuando los datos de las transacciones cambian, evitando reconstrucciones innecesarias.
- **`screens/`**: Contiene las vistas principales. `SummaryScreen` muestra el balance y gráfico, mientras que `TransactionFormScreen` y `TransactionHistoryScreen` gestionan la entrada y edición de datos.
- **`services/`**: El `DatabaseHelper` encapsula toda la lógica de SQLite (Creación de tablas, INSERT, UPDATE, DELETE y SELECT).
- **`theme/`**: Centraliza los colores y tipografías para mantener la consistencia visual en toda la app.
- **`widgets/`**: Contiene el componente `ExpenseChart` que transforma la lista de transacciones en una representación visual.

## 🛠️ Solución de Problemas
- **Error de dependencias:** Si `flutter pub get` falla, intente ejecutar `flutter clean` y luego vuelva a intentar.
- **Base de Datos no inicia:** Asegúrese de tener permisos de escritura en el dispositivo y que el espacio de almacenamiento no esté lleno.
- **Gráfico no se muestra:** Verifique que haya registrado al menos un gasto en el mes actual para que el componente `charts_flutter` tenga datos que renderizar.

## 📝 Notas Adicionales
- El proyecto sigue los principios de arquitectura limpia separando la lógica de datos (services), la lógica de estado (providers) y la interfaz de usuario (screens/widgets).
- La aplicación es compatible con múltiples plataformas gracias a la naturaleza multiplataforma de Flutter.
