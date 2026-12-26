# spellhint-models

ruGPT-3 small, сжатая до 4 бит (GGUF, Q4_K_M, 118 МБ). Её скачивает программа Spellhint, когда включена галочка «Использовать ИИ».

- **Исходная модель:** [ai-forever/rugpt3small_based_on_gpt2](https://huggingface.co/ai-forever/rugpt3small_based_on_gpt2), авторы: команда ai-forever (SberDevices).
- **16-битный GGUF, из которого сделано сжатие:** [evilfreelancer/rugpt3:small-fp16](https://ollama.com/evilfreelancer/rugpt3).
- **Изменения:** только квантование до Q4_K_M программой `llama-quantize` из [llama.cpp](https://github.com/ggml-org/llama.cpp) b13721. Модель не дообучалась.
- **Лицензия:** Apache 2.0, как у репозитория авторов [ai-forever/ru-gpts](https://github.com/ai-forever/ru-gpts). На странице самой модели лицензия отдельно не указана.

Файл разбит на три части, потому что GitHub не принимает файлы больше 100 МБ. Собрать в Windows:

```
copy /b rugpt3small-q4.gguf.1+rugpt3small-q4.gguf.2+rugpt3small-q4.gguf.3 rugpt3small-q4.gguf
```

SHA-256 целого файла: `f31ea3b89a0d15939cbf332bc052bff17a56cb207c9e9ff48f594b446d915c4a`

## English

ruGPT-3 small by ai-forever, quantized to 4 bits (GGUF Q4_K_M) for the Spellhint app. Not fine-tuned. Concatenate the three parts to get the model file.
