# ParkMe – Prototipo

Primera versión de **ParkMe**, la app Android para encontrar y reservar parqueaderos. Aquí se probaron las pantallas iniciales, los filtros de búsqueda, el mapa con rutas y la navegación entre vistas.

La versión final del proyecto está en **[ICM2610G1/ParkMe](https://github.com/ICM2610G1/ParkMe)**.

```mermaid
flowchart LR
    L[LogIn / SignUp] --> H[Home]
    H --> M[SearchMap]
    M --> F[SearchFilters]
    M --> D[ParkingLotDetail]
    D --> R[RateParkingLot]
    H --> A[MyActivity]
    H --> P[Profile]
    H --> C[Chat]
```

| Rama | Contenido |
|------|-----------|
| `main` | Pantallas, filtros y rutas |
| `maps-routes-parking` | Pruebas de mapa, giroscopio y rutas |

Tecnologías: Kotlin, Jetpack Compose, Google Maps.

---

Proyecto universitario, Pontificia Universidad Javeriana.
