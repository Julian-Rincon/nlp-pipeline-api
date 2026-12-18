# NLP Text Processing API

![CI](https://github.com/Julian-Rincon/nlp-pipeline-api/actions/workflows/ci.yml/badge.svg)

Microservicio de procesamiento de lenguaje natural con **spaCy** y **FastAPI**, desplegado en dos arquitecturas de AWS Academy que exponen exactamente el mismo comportamiento funcional. Implementa el contrato definido en la guía **"Procesamiento de texto con spaCy y AWS"** (Laboratorio I - 2026 S02, PLN, Universidad Sergio Arboleda).

## Integrantes

- Andrés Castro
- Juan Hurtado
- Miguel Flechas
- Julián Rincón
- Paula Caballero

## En vivo

| Despliegue | URL | Docs interactivas |
|---|---|---|
| **EC2** | `http://100.30.122.233:8000` (IP elástica fija) | `http://100.30.122.233:8000/docs` |
| **Lambda Function URL** | `https://vq7cpgvqxwaaaj62mogoklhrxm0ocpkw.lambda-url.us-east-1.on.aws` | [/docs](https://vq7cpgvqxwaaaj62mogoklhrxm0ocpkw.lambda-url.us-east-1.on.aws/docs) |
| Lambda + API Gateway (equivalente, se conserva como respaldo) | `https://2gmdnpds69.execute-api.us-east-1.amazonaws.com` | [/docs](https://2gmdnpds69.execute-api.us-east-1.amazonaws.com/docs) |

> **Redesplegado en cuenta nueva de AWS Academy** (la anterior fue desactivada por Vocareum, código `SUSPENDED9`, límite de concurrencia de SageMaker — ver `Actividad 2/README.md`). Esta cuenta **no tiene Cloud9 habilitado**, así que la EC2 se lanzó directamente (no vía Cloud9) — el requisito de la guía es la instancia EC2 en sí, no el uso del editor Cloud9.
>
> **IP fija de EC2:** se asignó `100.30.122.233` el 2026-09-12. `ec2/report-ip.service` se conserva activo como red de seguridad.
>
> **Aun así, la instancia no queda encendida sola indefinidamente:** AWS Academy detiene la instancia EC2 automáticamente tras un período de inactividad (observado empíricamente: ~35 minutos, incluso con tráfico HTTP real llegando — no es un límite de sesión ni algo que iniciemos nosotros). La IP fija resuelve "cuál es la URL", no "si la instancia está prendida en este momento". Ver [STATUS.md](STATUS.md) para el estado más reciente. Por eso Lambda Function URL / API Gateway son la vía más confiable para calificación automatizada sin intervención manual previa.
>
> **Nota sobre Lambda Function URL:** la guía pide exponer Lambda mediante Function URL, tal cual. La política basada en recursos con `AuthType: NONE` necesita **dos** permisos públicos, no uno: `lambda:InvokeFunctionUrl` (el que documenta la consola por defecto al crear la URL) **y además** `lambda:InvokeFunction` sobre `principal: "*"` — sin el segundo, la invocación real devuelve `403 Forbidden` aunque `aws iam simulate-principal-policy` reporte `"allowed"`, porque el simulador solo evalúa la acción que se le pregunta, no la combinación real que exige el servicio de Function URLs. Se detectó al inspeccionar la consola de Lambda (pestaña **Permisos → URL de la función**), que sí muestra un aviso explícito al respecto, algo que la CLI no expone. Con ambos permisos agregados (`aws lambda add-permission --action lambda:InvokeFunction --principal "*"`, sumado al `lambda:InvokeFunctionUrl` ya existente) la URL responde `200` en todos los endpoints. Se conserva **API Gateway** como despliegue adicional (misma función Lambda, misma app) por redundancia.

## Interfaz web

Además de la API en sí, `GET /` sirve una interfaz visual para probar los 5 endpoints sin necesidad de curl/Postman: se escribe una frase y se ve en vivo el análisis palabra por palabra (categoría gramatical + entidades), el árbol de dependencias, y una ficha aparte para comparar vectorización TF-IDF entre documentos. Cada despliegue sirve una variante visual distinta (mismo `main.py`, detecta el entorno por `AWS_LAMBDA_FUNCTION_NAME`) para diferenciarlos a simple vista:

| EC2 | Lambda |
|---|---|
| ![UI en EC2](assets/ui_ec2.png) | ![UI en Lambda](assets/ui_lambda.png) |

Para quien prefiera la vista técnica, `/docs` sigue disponible con Swagger UI en ambos despliegues:

![Swagger UI de la API](assets/swagger_docs.png)

## Arquitectura

Un único módulo de pipeline (`nlp_pipeline.py`) y una única app FastAPI (`main.py`) contienen toda la lógica funcional, compartida entre los dos despliegues. Cada arquitectura tiene su propia carpeta con únicamente los archivos específicos de infraestructura:

```
aws_apis/
  nlp_pipeline.py   # lógica común: limpieza, POS, NER, dependencias, vectorización
  main.py           # app FastAPI compartida con las 5 rutas del contrato
  requirements.txt
  ec2/              # específico del despliegue EC2/Cloud9
    nlp-api.service       # unidad systemd que sirve main:app con uvicorn
    report-ip.service     # unidad systemd que auto-reporta la IP al arrancar
    report_ip.sh
  lambda/           # específico del despliegue Lambda
    Dockerfile             # build context = raíz del repo
    lambda_handler.py      # adapta la app FastAPI con Mangum
  tests/            # suite de regresión (pytest)
  qa_test.py, stress_test.py   # QA y capacidad/rendimiento contra una URL en vivo
```

| Despliegue | Cómo corre |
|---|---|
| **EC2 / AWS Cloud9** | Servicio systemd persistente (`ec2/nlp-api.service`), `uvicorn main:app` |
| **AWS Lambda** | Imagen de contenedor (`lambda/Dockerfile`) en ECR, invocada vía **Function URL** (`AuthType: NONE`) y también vía API Gateway como respaldo; `lambda/lambda_handler.py` adapta la misma app FastAPI con [Mangum](https://mangum.io/) |

## Endpoints (contrato de la guía, sección 8)

| Método | Ruta | Entrada | Salida |
|---|---|---|---|
| POST | `/api/v1/clean` | `{"text": string \| string[]}` | `{"cleaned_text": string[]}` |
| POST | `/api/v1/pos` | `{"text": string \| string[]}` | `{"results": [{"tokens": [{"text","pos","lemma"}]}]}` |
| POST | `/api/v1/ner` | `{"text": string \| string[]}` | `{"results": [{"entities": [{"text","label","start","end"}]}]}` |
| POST | `/api/v1/visualize/dep` | `{"text": string}` (un único documento, **no acepta lote**) | `text/html` con SVG de displaCy embebido |
| POST | `/api/v1/vectorize` | `{"documents": string[]}` (mínimo 2) | `{"vocabulary","one_hot","bag_of_words","tf_idf"}` |

`text`/`documents` aceptan un string único o una lista — la posición `i` del resultado corresponde siempre al documento `i` de entrada. Todos los endpoints JSON reciben `Content-Type: application/json`. `/health` es auxiliar (no evaluado).

### Reglas de vectorización

- `vocabulary`: términos tras la limpieza, en **orden lexicográfico ascendente**.
- `bag_of_words[i][j]`: frecuencia absoluta del término `j` en el documento `i`.
- `one_hot[i]`: **una matriz por documento** — una fila por cada ocurrencia retenida (no una fila por documento), cada fila con un único `1` en la posición del término.
- `tf_idf[i][j] = tf(t,d) × idf(t)`, con `idf(t) = ln((|D|+1)/(n_t+1)) + 1`, **sin normalizar**, redondeado a 4 decimales.

### Ejemplo real (contra la Lambda Function URL)

> **Nota para Windows:** en PowerShell, `curl` es un alias de `Invoke-WebRequest` — no es el curl real, y los ejemplos de `-d '...'` con comillas simples no funcionan igual. Usa `Invoke-RestMethod` como se muestra abajo (o `curl.exe` explícito, que sí es el real en Windows 10/11).

**Bash / Linux / macOS:**
```bash
$ curl -X POST https://vq7cpgvqxwaaaj62mogoklhrxm0ocpkw.lambda-url.us-east-1.on.aws/api/v1/vectorize \
    -H "Content-Type: application/json" \
    -d '{"documents":["Mi gato, su gato y nuestro gato comen pescado","Juan comió en Bogotá","El caballo come muy rápido"]}'

{"vocabulary":["bogotá","caballo","come","comen","comió","gato","juan","pescado","rápido"],
 "bag_of_words":[[0,0,0,1,0,3,0,1,0], ...],
 "tf_idf":[[0.0,0.0,0.0,1.6931,0.0,5.0794,0.0,1.6931,0.0], ...],
 "one_hot":[[[0,0,0,0,0,1,0,0,0], ...], ...]}
```
`TF-IDF(gato, d1) = 3 × (ln(4/2)+1) = 5.0794` — verificado a mano contra la fórmula exacta de la guía.

**Windows PowerShell:**
```powershell
$body = @{ documents = @("Mi gato, su gato y nuestro gato comen pescado","Juan comió en Bogotá","El caballo come muy rápido") } | ConvertTo-Json -Compress
Invoke-RestMethod -Uri "https://vq7cpgvqxwaaaj62mogoklhrxm0ocpkw.lambda-url.us-east-1.on.aws/api/v1/vectorize" -Method Post -Body $body -ContentType "application/json" | ConvertTo-Json -Depth 10
```

### `/api/v1/visualize/dep` y `/api/v1/ner` en vivo

`/visualize/dep` devuelve un documento HTML completo (no JSON) con el SVG de displaCy embebido. Dos formas de verlo:

- **Desde la [interfaz web](#interfaz-web)** (`/` en cualquiera de los despliegues): se renderiza automáticamente al analizar una frase, dentro de la tarjeta "Árbol de dependencias".
- **Por línea de comandos**, guardando la respuesta como archivo y abriéndolo en el navegador:

  Bash / Linux / macOS:
  ```bash
  curl -X POST http://100.30.122.233:8000/api/v1/visualize/dep \
      -H "Content-Type: application/json" \
      -d '{"text":"El gato negro come pescado rápido"}' \
      -o arbol.html
  # luego: abrir arbol.html en cualquier navegador
  ```

  Windows PowerShell:
  ```powershell
  $body = @{ text = "El gato negro come pescado rápido" } | ConvertTo-Json -Compress
  Invoke-RestMethod -Uri "http://100.30.122.233:8000/api/v1/visualize/dep" -Method Post -Body $body -ContentType "application/json" -OutFile arbol.html
  # luego: abrir arbol.html en cualquier navegador
  ```

Salida real (captura de esa misma respuesta):

![Árbol de dependencias](assets/dependency_tree.png)

`POST /api/v1/ner` devuelve JSON (no HTML); esta es una visualización de esas mismas entidades para referencia:

![Entidades nombradas](assets/ner_entities.png)

## Límites y decisiones de diseño

- Solo se sirve `es_core_news_sm`. Tres variantes del pipeline (`get_nlp_light`, `get_nlp_ner`, `get_nlp_dep`) excluyen `parser`/`ner` cuando no se necesitan, para no pagar ese costo en cada solicitud — ayuda directo al requisito de rendimiento (≤10s por solicitud).
- Repeticiones de más de 4 del mismo carácter se colapsan a 3 antes de tokenizar: sin esto, texto adversarial (miles de signos repetidos) vuelve casi cuadrático al tokenizador de spaCy.
- Máximo 100.000 caracteres por texto y 500 documentos por lote (la guía exige soportar al menos 25/10, dejamos margen amplio).
- El tokenizador de `es_core_news_sm` no separa toda la puntuación pegada sin espacio (`,` y `:` sí, pero `.`, `;`, `-`, `!`, `(`, `)` quedan fusionados al término vecino). Por eso `/clean` y `/vectorize` reemplazan cualquier carácter no alfanumérico por un espacio antes de tokenizar, garantizando que la puntuación siempre separe términos sin depender del comportamiento interno del tokenizador. Verificado para los 8 símbolos más comunes en `tests/test_api.py`.
- `/vectorize` está implementado en Python puro (sin scikit-learn): el one-hot por-ocurrencia y el TF-IDF sin normalizar que pide la guía no son lo que scikit-learn entrega por defecto, y evitar esa dependencia también simplificó el build de la imagen Lambda (menos problemas de wheels nativos).
- CORS abierto (`*`) — es una API pública de solo análisis de texto, sin autenticación ni datos sensibles.
- Validación estricta y "todo o nada": cualquier campo ausente, `null`, tipo incorrecto, string vacío/solo-espacios, o elemento inválido dentro de un lote rechaza la solicitud completa con 4xx — nunca hay resultados parciales.

## Uso de inteligencia artificial generativa

Conforme a la sección 6 de la guía: se usó **Claude Code** (Anthropic) durante todo el desarrollo — diseño de la arquitectura, implementación de la API y el pipeline de spaCy, escritura de pruebas, automatización del despliegue en AWS (EC2/Cloud9 y Lambda) y depuración de errores (incluyendo la investigación del bloqueo de Function URL documentada arriba).

**Cómo se verificó:** cada endpoint se probó contra el contrato exacto de la guía con la suite `tests/test_api.py` (pytest, 35 casos incluyendo cada regla de validación), `qa_test.py` (casos límite y adversariales) y `stress_test.py` (capacidad de 25/10 documentos y concurrencia), corridos tanto en local como contra las URLs desplegadas en vivo (EC2, Lambda Function URL y API Gateway) antes de cada entrega. Los valores de TF-IDF se verificaron a mano contra la fórmula de la guía, y también con un lote de solicitudes adversariales simulando la evaluación automática de caja negra de la sección 7-9 (60/60 verificaciones OK en EC2 y Lambda, incluida paridad byte-a-byte entre ambos despliegues). El equipo revisó el código generado antes de incorporarlo.

## Correr localmente

```bash
pip install -r requirements.txt
python -m spacy download es_core_news_sm
uvicorn main:app --reload
```

Docs interactivas en `http://127.0.0.1:8000/docs`.

## Tests

```bash
pip install pytest httpx
python -m pytest tests/ -v
```

Se ejecutan automáticamente en CI (GitHub Actions) en cada push, junto con la validación del build de la imagen Docker de Lambda (`lambda/Dockerfile`).

### QA y capacidad contra una URL en vivo

```bash
python3 qa_test.py https://vq7cpgvqxwaaaj62mogoklhrxm0ocpkw.lambda-url.us-east-1.on.aws
python3 stress_test.py https://vq7cpgvqxwaaaj62mogoklhrxm0ocpkw.lambda-url.us-east-1.on.aws
```
En Windows usualmente es `python` en vez de `python3` (el instalador de Python para Windows no siempre registra el alias `python3`).

`stress_test.py` cubre exactamente los requisitos de la sección 5 de la guía: 25 documentos de ~1000 caracteres a `/clean`, `/pos`, `/ner`; 10 documentos de ~1000 caracteres a `/vectorize`; y 30 solicitudes concurrentes (el mínimo exigido es 5). Resultado real de la última corrida contra la Lambda Function URL:

```
=== 1) Capacidad: 25 documentos de ~1000 caracteres ===
/api/v1/clean con 25 docs -> 200 en <10s -> t=0.72s
/api/v1/pos con 25 docs -> 200 en <10s -> t=0.87s
/api/v1/ner con 25 docs -> 200 en <10s -> t=0.95s

=== 2) Capacidad: 10 documentos de ~1000 caracteres a vectorize ===
/api/v1/vectorize con 10 docs -> 200 en <10s -> t=0.48s

=== 3) Concurrencia: 30 solicitudes simultáneas ===
Completadas: 30/30 en 4.58s | p50=340ms p95=2484ms max=4139ms
RESULTADO: TODO OK
```

## Despliegue en AWS

```bash
# Lambda — build context es la raíz del repo
docker build -f lambda/Dockerfile -t nlp-lambda-api .
docker tag nlp-lambda-api:latest <cuenta>.dkr.ecr.<region>.amazonaws.com/nlp-lambda-api:latest
docker push <cuenta>.dkr.ecr.<region>.amazonaws.com/nlp-lambda-api:latest

# Function URL pública: requiere AMBOS permisos de política basada en recursos
aws lambda add-permission --function-name nlp-pipeline-api \
  --statement-id FunctionURLAllowPublicAccess --action lambda:InvokeFunctionUrl \
  --principal "*" --function-url-auth-type NONE
aws lambda add-permission --function-name nlp-pipeline-api \
  --statement-id FunctionURLAllowPublicInvoke --action lambda:InvokeFunction \
  --principal "*"
```

EC2/Cloud9: `git pull`, `pip install -r requirements.txt`, copiar `ec2/*.service` a `/etc/systemd/system/`, `systemctl restart nlp-api`.

---

<!-- julian-rincon-footer -->
<p align="center"><sub>Hecho por <b>Julián Rincón</b> (proyecto en equipo) · <a href="https://julian-rincon.github.io/#p-nlp">Portafolio</a> · <a href="https://www.linkedin.com/in/julian-esteban-rinc%C3%B3n-rodr%C3%ADguez-1a05501b7/">LinkedIn</a> · <a href="https://github.com/Julian-Rincon">GitHub</a></sub></p>
