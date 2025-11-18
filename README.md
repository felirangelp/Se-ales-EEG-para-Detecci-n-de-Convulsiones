# Dashboard - Análisis de Señales EEG para Detección de Convulsiones

Dashboard interactivo para visualización y análisis de señales de electroencefalografía (EEG) para detección de convulsiones epilépticas.

## 🚀 Ver Dashboard

**[Ver Dashboard Interactivo](index.html)**

## 📋 Contenido del Dashboard

- **Visualización temporal**: Señales EEG interictal e ictal
- **Espectrogramas**: Análisis tiempo-frecuencia
- **Visualización multi-canal**: Transición interictal → ictal
- **Matriz de características**: Comparación de 7 características
- **Clasificación**: Resultados con SVM (matriz de confusión y métricas)

## 💻 Scripts Python

Este repositorio incluye todos los scripts Python utilizados para construir el dashboard:

- `explore_data.py` - Exploración de la estructura de datos
- `process_eeg.py` - Procesamiento de señales y extracción de características
- `visualize_signals.py` - Generación de visualizaciones
- `classify.py` - Clasificación con SVM
- `main.py` - Script principal que ejecuta todo el pipeline

## 📦 Dependencias

Ver `requirements.txt` para las dependencias necesarias.

## 📊 Datos

Los datos del dashboard están en `datos_dashboard.json` y fueron generados ejecutando `main.py` con el archivo `ArchivoSeizureDetect.mat`.

## 🔧 Uso Local

Para ejecutar los scripts localmente:

```bash
# Instalar dependencias
pip install -r requirements.txt

# Ejecutar pipeline completo
python main.py
```

## 📈 Características Extraídas

Para cada evento se calculan 7 características:
1. **Mean**: Media de la señal
2. **Variance**: Varianza de la señal
3. **PSD Delta**: Densidad espectral de potencia en banda delta (0.5-4 Hz)
4. **PSD Theta**: Densidad espectral de potencia en banda theta (4-8 Hz)
5. **PSD Alpha**: Densidad espectral de potencia en banda alpha (8-13 Hz)
6. **PSD Beta**: Densidad espectral de potencia en banda beta (13-30 Hz)
7. **PSD Gamma**: Densidad espectral de potencia en banda gamma (30-100 Hz)

## 🎯 Clasificación

- **Método**: Support Vector Machine (SVM) con kernel RBF
- **División de datos**: 80% entrenamiento, 20% prueba
- **Normalización**: StandardScaler aplicado a las características
- **Precisión**: 88.57%

---

**Pontificia Universidad Javeriana - Bogotá**  
**Procesamiento de Señales Biológicas**  
**Realizado por: Felipe Rangel**

