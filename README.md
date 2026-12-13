# gymtrack

# GymTracker

Aplicación de escritorio para registrar entrenamientos y analizar el progreso de varios usuarios.

## ¿Qué hace?
- **Usuarios:** registra personas con edad, peso, altura y nivel (principiante, promedio o avanzado).
- **Sesiones:** guarda entrenamientos con sus ejercicios, peso, series y repeticiones, y permite consultar el historial.
- **Análisis de progreso:** detecta estancamiento cuando llevas 3 sesiones sin subir el peso en un ejercicio.
- **Recomendación:** calcula un peso objetivo según tu peso corporal y tu nivel, y te dice cuánto te falta o si debes subir carga.
- **Equilibrio muscular:** muestra en un gráfico qué porcentaje del volumen total va a cada grupo muscular y avisa cuáles se están descuidando (menos del 10 %).

## Capturas
<img width="1025" height="727" alt="image" src="https://github.com/user-attachments/assets/09a42c82-2eb7-4144-8bb0-50513a62f056" />

<img width="1065" height="727" alt="image" src="https://github.com/user-attachments/assets/b0766dfb-5d51-4cdf-8c0e-6117e15d6b13" />


## Tecnologías
Python · customtkinter · matplotlib · NumPy · JSON

## Estructura
```
gymtracker/
├── main.py              # punto de entrada
├── gui/app.py           # interfaz gráfica
├── logica/              # análisis de progreso, recomendación y equilibrio
├── modelos/             # usuario, sesión, ejercicio y catálogo de ejercicios
└── datos/               # usuarios.json y sesiones.json
```

## Cómo ejecutarlo
```bash
git clone https://github.com/papossa06/gymtrack.git
cd gymtrack/gymtrack
pip install customtkinter matplotlib numpy
python main.py
```
Ejecútalo desde esa carpeta, porque los datos se leen con rutas relativas.

## Conceptos aplicados
- Clase base abstracta (`AnalizadorBase`) de la que heredan los tres analizadores
- Herencia y polimorfismo: cada analizador implementa su propio `analizar()`
- Dataclasses para modelar usuarios, sesiones y ejercicios
- Persistencia en archivos JSON
