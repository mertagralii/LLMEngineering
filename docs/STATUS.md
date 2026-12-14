# Durum

## Yapıldı

- 2026-12-14: Embedding sağlayıcısı Ollama'dan LM Studio'ya taşındı (Modül 5, 6, 7).
  - `OllamaSharp` paketi kaldırıldı; yerine `Microsoft.Extensions.AI.OpenAI` geldi. Modül 7'ye ayrıca `Microsoft.Extensions.AI` eklendi (`AsBuilder`, `UseFunctionInvocation` için).
  - Model: `text-embedding-bge-m3` (`ggml-org/bge-m3-Q8_0-GGUF`), adres `http://localhost:1234/v1`.
  - Üç modül derleniyor; Modül 5 `/search` ucu LM Studio üzerinden gerçek istekle denendi.
  - README'lerin kurulum ve çalıştırma bölümleri ile CLAUDE.md stack tablosu güncellendi. Eski ölçüm notları (Ollama ile yapılan) olduğu gibi bırakıldı.

## Kalan

- Modül 6 ve 7 Claude anahtarı gerektirdiği için uçtan uca denenmedi; yalnızca derlendi.
- `homeworkdocs/` ve `docs/` altındaki Modül 5 README kopyaları eski (Ollama) haliyle duruyor.

## Sırada

- Modül 6 ve 7'yi Claude anahtarıyla çalıştırıp `/ask` ucunu denemek.
- Her şey çalışınca Mac'teki Ollama kaldırılabilir.
