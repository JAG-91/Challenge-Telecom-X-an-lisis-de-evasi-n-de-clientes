# ANÁLISIS EXPLORATORIO DE DATOS - TELECOM X

## 📖 DESCRIPCIÓN DEL PROYECTO

Este proyecto realiza un análisis exploratorio de datos completo para Telecom X, una empresa de telecomunicaciones que busca entender los patrones de comportamiento de sus clientes y factores que influyen en la evasión (churn).

## 🎯 OBJETIVOS

- Analizar el comportamiento de los clientes de Telecom X
- Identificar patrones y factores que contribuyen a la evasión de clientes
- Proporcionar insights accionables para la retención de clientes
- Preparar los datos para futuros modelos predictivos

## 📁 ESTRUCTURA DEL PROYECTO

```
├── TelecomX_LATAM.ipynb.ipynb  # Análisis principal
└── README.md                   # Documentación del proyecto
```

## 🛠️ DEPENDENCIAS Y REQUISITOS

### Librerías de Python requeridas:
- pandas >= 1.3.0
- numpy >= 1.21.0
- matplotlib >= 3.4.0
- seaborn >= 0.11.0
- requests >= 2.25.0
- scikit-learn >= 1.0.0 (para análisis estadístico avanzado)
- scipy >= 1.7.0 (para pruebas estadísticas)

### Instalación de dependencias:
```bash
pip install pandas numpy matplotlib seaborn requests scikit-learn scipy
```

## ▶️ CÓMO EJECUTAR EL PROYECTO

1. **Ejecutar el análisis:**
   - Abrir el notebook Jupyter en Google Colab: `TelecomX_LATAM.ipynb.ipynb`
   - Ejecutar todas las celdas en orden secuencial

2. **Archivos generados:**
   - `datos_tratados.csv`: Dataset limpio y procesado
   - Gráficos y visualizaciones generadas automáticamente

## 📊 COMPONENTES DEL ANÁLISIS

### 1. CARGA Y PREPARACIÓN DE DATOS
- Conexión con API para obtener datos
- Normalización de estructura JSON anidada
- Limpieza y estandarización de datos
- Creación de variables derivadas

### 2. ANÁLISIS EXPLORATORIO
- Estadísticas descriptivas generales
- Análisis de calidad de datos
- Distribución de variables numéricas y categóricas
- Matriz de correlación

### 3. ANÁLISIS ESPECIALIZADO DE CHURN
- Distribución general de evasión
- Análisis por variables categóricas (género, servicios, contrato, etc.)
- Análisis por variables numéricas (facturación, antigüedad)
- Visualizaciones comparativas

### 4. VISUALIZACIONES
- Histogramas y distribuciones
- Boxplots y violin plots
- Gráficos de barras y pastel
- Mapas de calor de correlación

## 📈 INSIGHTS PRINCIPALES

### Variables Analizadas:
- **Demográficas**: Género, edad, estado civil, dependientes
- **Servicios**: Teléfono, internet, tipo de servicio
- **Cuenta**: Tipo de contrato, método de pago, facturación
- **Económicas**: Cargos mensuales y totales

### Métricas Clave:
- Tasa de churn general
- Facturación promedio por segmento
- Antigüedad promedio de clientes
- Correlaciones entre variables

## 📤 ARCHIVOS DE SALIDA

- `datos_tratados.csv`: Dataset limpio con todas las transformaciones aplicadas

## ⚠️ POSIBLES PROBLEMAS Y SOLUCIONES

### Problema: Error de conexión a la API
**Solución:** Verificar conexión a internet y URL de la API

### Problema: Datos faltantes
**Solución:** El análisis incluye manejo de valores nulos

### Problema: Formato de datos incorrecto
**Solución:** El código incluye conversión automática de tipos de datos

## 📅 FECHA DE ÚLTIMA ACTUALIZACIÓN

18  - AGO - 2025

## 📞 CONTACTO

Para más información sobre este proyecto, contactar a:
- **Email:** julian.alejandro@live.com.ar
- **GitHub:** [@JAG-91 (https://github.com/JAG-91)

