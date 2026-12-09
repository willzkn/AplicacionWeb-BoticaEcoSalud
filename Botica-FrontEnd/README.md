# Botica EcoSalud · Frontend

Interfaz web de la Botica EcoSalud, hecha con React 18 (Create React App).

## Ejecutar

```bash
npm install
npm start      # http://localhost:3000
```

El frontend espera la API del backend en `http://localhost:8080/api` (ver [`../botica-backend`](../botica-backend)).

## Scripts

| Comando | Qué hace |
|---|---|
| `npm start` | Servidor de desarrollo |
| `npm test` | Pruebas con Jest y Testing Library |
| `npm run build` | Build de producción en `build/` |

## Estructura

```
src/controllers/   Lógica de cada pantalla (login, catálogo, carrito…)
src/services/      Llamadas a la API
src/views/         Páginas y componentes
```

Las instrucciones completas del proyecto están en el [README principal](../README.md).
