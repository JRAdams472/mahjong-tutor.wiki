# Extras

Everything below is optional; the app runs fine without them.

| Feature | Service | URL |
|---|---|---|
| Seq (structured logs) | `seq` | http://localhost:5341 |
| Jaeger (traces) | `jaeger` | http://localhost:16686 |
| Ollama "Ask coach" | `ollama` (profile `ai`) | http://localhost:11434 |
| Piper spoken advice | `piper` (profile `ai`) | http://localhost:5001 |

```powershell
docker compose --profile ai up -d
docker exec -it mahjongtutor-ollama-1 ollama pull llama3.2
```

**Ask the coach** appears in the coach panel when `Ollama__Url` is set; the 🔊 button speaks the current suggestion when `Piper__Url` is set (voice `en_US-amy-medium`).

**Tile sets** — `/tiles` lists installed sets with previews and takes uploads: a folder of images keyed `d1-9, b1-9, c1-9, wn we ws ww, dr dg dw, f1-8, j, back` (SVG or PNG). Uploads persist in the `tilesets` volume.
