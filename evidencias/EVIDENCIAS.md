# Evidencias del despliegue

Pega debajo de cada apartado la salida **real** de tu terminal (Git Bash).

## 1. Contenedores en marcha

```bash
docker compose ps
```

```
(pega aquí la salida)
```

## 2. Backend vivo

```bash
curl -s http://localhost:8000/health
```

```
(pega aquí la salida)
```

## 3. Predicción desde otra terminal, con la clave

```bash
curl -s -X POST http://localhost:8000/predict \
  -H "Content-Type: application/json" \
  -H "X-API-Key: <TU_CLAVE>" \
  -d '{"edad": 35, "meses_antiguedad": 12, "visitas_mes": 6, "plan": "estandar", "cuota_mensual": 42.0, "entrenador_personal": "no", "quejas_ultimo_anio": 0}'
```

```
(pega aquí la salida)
```

## 4. La misma petición sin clave

```bash
curl -s -i -X POST http://localhost:8000/predict -H "Content-Type: application/json" -d '{"edad": 35}'
```

```
(pega aquí la salida: debe ser 401)
```

## 5. Frontend conectado

Captura de `http://localhost:8501` con una predicción. Guárdala en esta carpeta
como `frontend.png`.

## 6. Nota orientativa

```bash
uv run --no-project python scripts/nota.py
```

```
(pega aquí la tabla final)
```
