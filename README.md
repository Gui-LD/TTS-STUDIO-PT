# 🎙️ Estúdio TTS Português — ONNX Local (WebGPU & WebAssembly)

Aplicação web *single-file* (`index.html`) para **síntese de fala (Text-to-Speech — TTS) em português** executada diretamente no navegador, sem necessidade de instalação de servidores locais ou dependências externas. Combina inferência neural local via **ONNX Runtime Web** / **Transformers.js** (acelerada por **WebGPU** e **WebAssembly SIMD**) com **Web Speech API** nativa do sistema operacional.

---

## ✨ Principais Recursos

- **Execução 100% Local no Navegador**: Modelos ONNX baixados sob demanda do Hugging Face e armazenados de forma persistente na **Cache API** do navegador, ou carregados diretamente do disco (`.onnx` + `.onnx.json`).
- **Aceleração de Hardware Automática**: Detecção automática de **WebGPU** e **WebAssembly SIMD**, com seleção de backend (`Automático`, `WebGPU` ou `WebAssembly`) e fallback automático em caso de incompatibilidade de kernel.
- **Fonemização IPA em Português**: Conversão de grafemas para fonemas IPA via **eSpeak-NG WebAssembly** (`espeak-phonemizer`) com fallback G2P embutido para `pt-BR`.
- **Streaming Frase a Frase**: Segmentação automática por sentenças para síntese progressiva e menor latência percebida.
- **Visualizador & Exportação WAV**: Osciloscópio em tempo real via **Web Audio API** (`AnalyserNode`), cálculo de **RTF (*Real-Time Factor*)**, player integrado e exportação direta em **WAV PCM 16-bit**.
- **Console Técnico Integrado**: Monitoramento em tempo real de carregamento de modelos, sessões ONNX, uso de cache e diagnóstico de vozes.

---

## 🗣️ Catálogo de Motores e Vozes em Português

### 1. Piper TTS (`ONNX VITS Local`)
Modelos acústicos VITS leves e rápidos executados localmente via `onnxruntime-web`:
- **Faber** (`pt_BR-faber-medium` • Masculina • 22.05 kHz)
- **Cadu** (`pt_BR-cadu-medium` • Masculina • 22.05 kHz)
- **Jeff** (`pt_BR-jeff-medium` • Masculina • 22.05 kHz)
- **Edresson** (`pt_BR-edresson-low` • Masculina • 16 kHz)
- **Dii** (`dii_pt-BR` • Feminina • 22.05 kHz via `OpenVoiceOS/pipertts_pt-BR_dii`)

### 2. Supertonic (`ONNX Multilíngue • 44.1 kHz`)
Execução via `@huggingface/transformers` v4 (`open-world-group/Supertonic-3-ONNX`) com suporte nativo à tag `<pt>...</pt>` e 10 presets de timbre:
- **Masculinas**: `M1`, `M2`, `M3`, `M4`, `M5`
- **Femininas**: `F1`, `F2`, `F3`, `F4`, `F5`

### 3. Kokoro TTS (`Kokoro-82M v1.0 ONNX`)
- **Alex** (`pm_alex` • Masculina) — *Em Breve*
- **Dora** (`pf_dora` • Feminina) — *Em Breve*
- **Santa** (`pm_santa` • Masculina) — *Em Breve*
> *Nota: O build atual do `Kokoro-82M-v1.0-ONNX` ainda não disponibiliza os checkpoints de voz em português/espanhol; a interface trata esse estado automaticamente.*

### 4. Serviços Neurais & Web Speech API
Integração com as vozes neurais e nativas disponíveis no navegador/sistema operacional e suporte opcional a endpoints compatíveis com API de streaming:
- **Português (Brasil)**: Antônio, Daniel, Francisca, Maria, Thalita, **Voz Google** (Chrome) e **Voz Siri / Luciana** (Safari/macOS/iOS).
- **Português (Portugal)**: Duarte, Raquel e **Voz Siri / Joana** (Safari/macOS/iOS).

---

## 🚀 Como Usar

1. **Abrir o Projeto**:
   - Basta abrir o arquivo `index.html` em qualquer navegador moderno (Chrome, Edge, Brave, Firefox ou Safari).
   - Para melhor desempenho em WebGPU e threads WebAssembly, recomenda-se servir via servidor HTTP local simples:
     ```bash
     npx serve .
     # ou com Python
     python -m http.server 8080
     ```
2. **Escolher Motor e Voz**:
   - Selecione a arquitetura desejada (**Piper TTS**, **Supertonic**, **Kokoro TTS** ou **Serviços Neurais**) e clique na voz em português.
3. **Carregar Modelo (Opcional / Offline)**:
   - Clique em **Baixar / Carregar Modelo ONNX** para fazer o download antecipado para o cache do navegador, ou abra **Modelos ONNX & Cache → Abrir .onnx local** para carregar arquivos `.onnx` e `.onnx.json` do seu computador sem acesso à internet.
4. **Sintetizar e Exportar**:
   - Digite ou escolha um dos textos de exemplo (*Notícia*, *Narração Literária*, *Diálogo Técnico*, *Trava-línguas*), ajuste **Velocidade**, **Tom**, **Volume** e **Quantização** (`q8`, `fp16`, `fp32`), e clique em **Sintetizar & Reproduzir**.
   - Utilize **Baixar WAV** para salvar o áudio gerado em formato `.wav` sem perdas.

---

## 🛠️ Tecnologias Utilizadas

- **HTML5 & Tailwind CSS** (via CDN)
- **ONNX Runtime Web (`onnxruntime-web@1.20.1`)** — Execução local de grafos VITS/ONNX
- **Hugging Face Transformers.js (`@huggingface/transformers@4`)** — Pipeline Supertonic-3 ONNX
- **eSpeak-NG WASM (`espeak-phonemizer@0.2.0`)** — Conversão texto-para-fonema IPA em `pt-BR`
- **Web Speech API, Web Audio API & Cache Storage API** — Síntese nativa, análise espectral e persistência offline
