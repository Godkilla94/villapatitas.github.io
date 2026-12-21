# Licencia y Atribución de Audios QR — «Villa Patitas: Colorea, Cuenta y Habla»

Todos los archivos MP3 de esta carpeta (`/audio/en/*.mp3` y `/audio/fr/*.mp3`) fueron generados localmente con **software y modelos open-source con permiso explícito de uso comercial**, sin usar `edge-tts` ni voces privadas/clonadas de terceros.

## Componentes y Licencias Verificadas

| Componente | Uso en Villa Patitas | Fuente oficial | Licencia comercial |
|:---|:---|:---|:---|
| **Kokoro-82M (`v1.0`)** | Pesos del modelo neuronal TTS y síntesis de audio | `hexgrad/Kokoro-82M` (Hugging Face) | **Apache License 2.0** (uso comercial permitido, sin regalías) |
| **kokoro-onnx (`0.4.7`)** | Motor de inferencia local en CPU (`ONNX Runtime`) | `thewh1teagle/kokoro-onnx` (GitHub) | **MIT License** |
| **Voz Inglés (`af_heart`)** | Pronunciación nativa cálida y pausada (`en-us`, `0.84x`) | Paquete oficial `voices-v1.0.bin` de Kokoro-82M | **Apache License 2.0** |
| **Voz Francés (`ff_siwis`)** | Pronunciación nativa suave y clara (`fr-fr`, `0.84x`) | Paquete oficial `voices-v1.0.bin` de Kokoro-82M (basado en el corpus SIWIS French Speech Synthesis Database, Idiap Research Institute) | **Apache License 2.0** + **CC-BY 4.0** (con atribución incluida abajo) |
| **Codificación MP3 (`libmp3lame` / `ffmpeg`)** | Exportación mono `24 kHz`, `96 kbps`, sin metadatos personales (`-map_metadata -1`) | FFmpeg | Salida MP3 libre de metadatos personales y libre para distribución |

## Atribución requerida (CC-BY 4.0 / Apache 2.0)
- Modelo TTS: **Kokoro-82M** por *hexgrad* bajo licencia **Apache 2.0**.
- Voz en francés (`ff_siwis`): entrenada a partir del conjunto de datos **SIWIS French Speech Synthesis Database** (*Idiap Research Institute*, https://datashare.ed.ac.uk/handle/10283/2353) bajo licencia **Creative Commons Attribution 4.0 International (CC BY 4.0)**.
- Nota técnica sobre `espeak-ng`: la librería de fonemización se utiliza únicamente de forma interna durante la generación local; en los canales de publicación (GitHub Pages / web) solo se distribuyen los archivos de audio `.mp3` resultantes.
