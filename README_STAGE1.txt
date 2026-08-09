Mahjong Cloud Server Stage 1

Copy these files into the root of the mahjong-cloud Git repository.
KEEP your existing templates/index.html.

Purpose of this stage:
- Run the real FastAPI V99 server on Cloud Run.
- Serve templates/index.html.
- Keep output in Cloud Run temporary storage (/tmp/server_output).
- Test /health and /score.
- YOLO/Ultralytics is intentionally NOT installed yet.
- Recognition models will be added in the next stage.
