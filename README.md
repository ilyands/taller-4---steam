# Taller práctico – Aprendizaje no supervisado: segmentación de usuarios de Steam

Segmentación de usuarios de Steam según cómo compran y juegan, usando clustering (K-Means, con validación mediante clustering jerárquico y DBSCAN).

**Dataset:** [Steam Video Games (Kaggle)](https://www.kaggle.com/datasets/tamber/steam-video-games), archivo `steam-200k.csv`.

## Estructura

```
taller_clustering_steam/
├── taller_clustering_steam.ipynb   # notebook con todo el análisis (ya ejecutado)
├── data/
│   └── steam-200k.csv
├── requirements.txt
└── README.md
```

## Contenido del notebook

1. **Exploración de los datos:** dimensiones, tipos, nulos, duplicados, estadísticos y gráficos.
2. **Preparación:** limpieza, resumen por usuario (5 variables), transformación logarítmica y estandarización, con la justificación de cada decisión.
3. **Modelado:** K-Means (K = 5) validado con estabilidad entre semillas, clustering jerárquico Ward, DBSCAN y un chequeo de sensibilidad.
4. **Interpretación:** perfil, nombre y descripción de cada segmento.
5. **Recomendaciones de negocio** para cada grupo.

## Segmentos encontrados

| Segmento | % de usuarios | % de las horas jugadas |
|---|---|---|
| Curiosos de paso | 37 % | 0,8 % |
| Jugadores dedicados | 22 % | 38,6 % |
| Acumuladores | 16 % | 1,0 % |
| Coleccionistas activos | 16 % | 59,6 % |
| Compradores que no juegan | 8 % | 0 % |
