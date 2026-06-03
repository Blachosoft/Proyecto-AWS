# Kiro Fullstack

Proyecto combinado con:

- `backend/`: API de ventas Spring Boot/SAM.
- `frontend/`: frontend Spring Boot con HTML/CSS/JS estático.

## Puertos locales

- Backend ventas: `http://localhost:8080`
- Frontend: `http://localhost:3000`

En modo local, el backend usa `frontend/data/productos.json` como catálogo de productos. Así el POS puede buscar productos y registrar ventas sin desplegar DynamoDB.

## Ejecutar

Desde esta carpeta:

```bash
./run-local.sh
```

O por separado:

```bash
cd backend
mvn spring-boot:run
```

```bash
cd frontend
mvn spring-boot:run
```

Abre:

```text
http://localhost:3000/login.html
```

El POS llama al backend en:

```text
http://localhost:8080/api/products
http://localhost:8080/api/sales
```
