# 📐 Sistema Experimental MRUA en Plano Inclinado - Implementación con Arduino

## 🎯 Objetivo del Sistema
Implementar un sistema automatizado para medir experimentalmente el Movimiento Rectilíneo Uniformemente Acelerado (MRUA) en un plano inclinado, utilizando sensores infrarrojos y microcontrolador Arduino.

## 📋 Descripción General del Sistema

### Componentes Hardware
- **Arduino UNO/Mega** - Control central
- **4 Sensores infrarrojos** - Detección de posición
- **Plano inclinado ajustable** - Ángulo variable 0-90°
- **Carrito** - Masa deslizante
- **Interfaz Serial** - Comunicación con PC

### Especificaciones Técnicas
```
Posiciones de sensores:
  S0: Punto de inicio (0.00 m)
  S1: 0.20 m desde inicio
  S2: 0.50 m desde inicio  
  S3: 1.00 m desde inicio

Temporización: Microsegundos (µs) de precisión
Comunicación: Serial a 9600 baudios
```

## 🔧 Configuración de Pines

| Pin Arduino | Componente | Función |
|------------|------------|---------|
| 2 | Sensor S0 | Inicio del recorrido |
| 3 | Sensor S1 | 20 cm desde inicio |
| 4 | Sensor S2 | 50 cm desde inicio |
| 5 | Sensor S3 | 100 cm desde inicio |

**Nota:** Todos los sensores usan `INPUT_PULLUP` - Lógica invertida (LOW = detectado)

## 📊 Fundamentos Físicos Implementados

### 1. Modelo Teórico del MRUA

El sistema implementa las ecuaciones cinemáticas del movimiento acelerado:

![x = 1/2 at²](https://latex.codecogs.com/svg.latex?x=\frac{1}{2}at^2)

Donde para cada posición:
- **x** = distancia recorrida (0.20 m, 0.50 m, 1.00 m)
- **a** = aceleración del carrito
- **t** = tiempo medido por los sensores

### 2. Cálculo de Aceleración Experimental

Para cada tramo, la aceleración se calcula como:

![a_i = 2x_i/t_i²](https://latex.codecogs.com/svg.latex?a_i=\frac{2x_i}{t_i^2})

**Aceleraciones individuales:**
```
a₂₀ = 2 × 0.20 / T20²
a₅₀ = 2 × 0.50 / T50²  
a₁₀₀ = 2 × 1.00 / T100²
```

### 3. Promediado para Mayor Precisión

La aceleración experimental final es el promedio de tres mediciones:

![a_exp = (a₂₀ + a₅₀ + a₁₀₀)/3](https://latex.codecogs.com/svg.latex?a_{\text{exp}}=\frac{a_{20}+a_{50}+a_{100}}{3})

### 4. Aceleración Teórica Ideal

El código calcula la aceleración teórica esperada sin considerar fricción:

![a_teorica = g × sin(θ)](https://latex.codecogs.com/svg.latex?a_{\text{teórica}}=g\times\sin(\theta))

Donde:
- **g** = 9.81 m/s² (gravedad terrestre)
- **θ** = ángulo del plano en radianes
- **sin(θ)** = componente paralela de la gravedad

**Conversión angular:**
```
θ_radianes = θ_grados × π / 180
```

### 5. Velocidades Instantáneas

El sistema también calcula velocidades en cada punto:
```
v₂₀ = a_prom × T20
v₅₀ = a_prom × T50
v₁₀₀ = a_prom × T100
```

### 6. Cálculo del Error Experimental

![Error = |(a_exp - a_teorica)/a_teorica| × 100%](https://latex.codecogs.com/svg.latex?\text{Error}=\left|\frac{a_{\text{exp}}-a_{\text{teórica}}}{a_{\text{teórica}}}\right|\times100\%)

## ⚙️ Lógica de Medición

### Diagrama de Flujo del Sistema
```
[Espera ángulo] → [Prepara sistema] → [Espera S0 libre]
       ↓                    ↓                  ↓
  Usuario ingresa    Verifica todos     Carrito en S0
     ángulo        sensores libres    (LOW = detectado)
       ↓                    ↓                  ↓
[Calcula teórica] → [Sistema listo] → [Espera liberación]
                             ↓
                      [Inicia medición]
                             ↓
        S0 detectado → t₀ = micros()
                             ↓
        S1 detectado → t₁ = micros() → T20 = t₁ - t₀
                             ↓  
        S2 detectado → t₂ = micros() → T50 = t₂ - t₀
                             ↓
        S3 detectado → t₃ = micros() → T100 = t₃ - t₀
                             ↓
                   [Calcula resultados]
                             ↓
                    [Muestra en serial]
                             ↓
                    [Reinicia sistema]
```

### Características de la Lógica Implementada

1. **Detección por flanco ascendente**:
   ```cpp
   // Solo detecta cuando cambia de LOW a HIGH
   if (prevEstado == LOW && estadoActual == HIGH)
   ```

2. **Tiempo mínimo entre eventos** (5 ms):
   ```cpp
   const unsigned long TIEMPO_MIN = 5000; // µs
   if (ahora - tiempoAnterior > TIEMPO_MIN)
   ```
   *Evita falsas detecciones por rebotes*

3. **Secuencia obligatoria**:
   ```
   S0 → S1 → S2 → S3
   ```
   *No se salta sensores*

4. **Verificación inicial**:
   ```cpp
   // Todos los sensores deben estar libres (HIGH)
   if (digitalRead(S0) == HIGH &&
       digitalRead(S1) == HIGH &&
       digitalRead(S2) == HIGH &&
       digitalRead(S3) == HIGH)
   ```

## 📈 Protocolo de Comunicación Serial

### Comandos y Respuestas

**Inicio de prueba:**
```
SISTEMA PLANO INCLINADO MRUA
Ingrese angulo para prueba #1 (grados): 19.5
```

**Confirmación y cálculo teórico:**
```
Angulo: 19.5°  |  Acel. teorica: 3.269 m/s²
Coloque carrito ANTES de S0 y espere...
```

**Preparación:**
```
Sistema listo. Suelte el carrito.
```

**Eventos durante el recorrido:**
```
Inicio (S0)
Paso S1 (20 cm)
Paso S2 (50 cm)
Paso S3 (100 cm)
```

**Resultados completos:**
```
========== RESULTADOS ==========
Prueba #1
T20: 0.342412 | T50: 0.606372 | T100: 0.888428
a20: 3.413 | a50: 2.719 | a100: 2.534
Acel. promedio: 2.6683 m/s²
v20: 0.913 | v50: 1.618 | v100: 2.371
Acel. teorica: 3.269 m/s²
Error: 18.38 %
================================
```

## 🔍 Variables Críticas del Sistema

### Constantes Físicas
```cpp
const float d1 = 0.20;    // Distancia S1 (m)
const float d2 = 0.50;    // Distancia S2 (m)  
const float d3 = 1.00;    // Distancia S3 (m)
const float g = 9.81;     // Gravedad (m/s²)
```

### Variables de Tiempo
```cpp
unsigned long t0, t1, t2, t3;  // Microsegundos
float T20, T50, T100;          // Segundos
```

### Variables de Estado
```cpp
bool m0, m1, m2, m3;           // Marcadores de sensor
bool sistemaListo;             // Control de flujo
int pruebaNum;                 // Contador de pruebas
```

## 🧮 Ejemplo de Cálculo Completado

**Datos de entrada:**
- Ángulo: 19.5°
- T20: 0.342412 s
- T50: 0.606372 s  
- T100: 0.888428 s

**Cálculos intermedios:**
1. θ_rad = 19.5 × π / 180 = 0.3403 rad
2. sin(0.3403) = 0.3338
3. a_teórica = 9.81 × 0.3338 = **3.269 m/s²**

**Aceleraciones experimentales:**
```
a20 = 2 × 0.20 / (0.342412)² = 3.413 m/s²
a50 = 2 × 0.50 / (0.606372)² = 2.719 m/s²  
a100 = 2 × 1.00 / (0.888428)² = 2.534 m/s²
```

**Resultado final:**
```
a_promedio = (3.413 + 2.719 + 2.534) / 3 = 2.6683 m/s²
Error = |(2.6683 - 3.269)/3.269| × 100 = 18.38%
```

## ⚠️ Consideraciones Importantes

### Limitaciones del Modelo
1. **Sin corrección por fricción** - El modelo teórico es ideal
2. **Gravedad constante** - No varía con la ubicación
3. **Plano rígido** - No considera deformaciones
4. **Resistencia del aire despreciable**

### Fuentes de Error
1. **Precisión temporal**: ±1 µs (0.001 ms)
2. **Precisión posicional**: ±1 mm en sensores
3. **Ángulo manual**: ±0.5° de error
4. **Sincronización**: Retardo en detección (~1 ms)

### Mejoras Posibles
1. Incorporar coeficiente de fricción en cálculo teórico
2. Promediar múltiples corridas por ángulo
3. Calibración automática de sensores
4. Almacenamiento en SD de datos brutos

## 📁 Estructura del Proyecto

```
plano-inclinado-mrua/
├── 📄 plano_inclinado.ino    # Código Arduino principal
├── 📊 datos_experimentales/  # Resultados de pruebas
├── 📐 calibracion/          # Scripts de calibración
└── 📈 analisis/             # Análisis de datos en Python
```

## 🚀 Instrucciones de Uso

1. **Cargar código** en Arduino
2. **Conectar sensores** a pines 2-5
3. **Abrir monitor serial** (9600 baudios)
4. **Ingresar ángulo** cuando se solicite
5. **Posicionar carrito** antes de S0
6. **Soltar carrito** cuando el sistema indique
7. **Registrar resultados** del monitor serial

---

**🔬 Sistema desarrollado para:** Laboratorio de Física Experimental  
**🧪 Autor:** Yorky Gustavo  
**📅 Versión:** 1.0 - Implementación básica MRUA  
**📌 Repositorio:** [documentacion-prueba-con-friccion](https://github.com/yorkygustavo0729-ux/documentacion-prueba-con-friccion)

*Nota: Esta implementación considera un modelo ideal sin fricción. Para análisis más precisos, incluir coeficiente de fricción en los cálculos teóricos.*
