# MyDashboards

**Projeto 3 – Dashboards Criativos e Integração de APIs com p5.js**  
Edições Multimédia Interativas · ISTEC Porto · 2025–26

🔗 **[Ver online →]([https://jpeterc33.github.io/MyDashboards/](https://jpeterc33.github.io/EMI_Projeto3_MyDashboards/))**



---

## Estrutura

```
MyDashboards/
├── index.html           ← Landing page principal
├── dashboard1/
│   └── index.html       ← Dashboard 1: Europe Dashboard
└── dashboard2/
    └── index.html       ← Dashboard 2: Photo Lab
```

---

## Dashboard 1 — Europe Dashboard

**Tipo:** Painel Informativo (Não-Interativo)  
**Descrição:** Infográfico digital em tempo real com meteorologia de 5 capitais europeias e ticker de câmbios do Euro.

### APIs utilizadas

#### 1. Open-Meteo API
- **URL:** `https://api.open-meteo.com/v1/forecast`
- **Gratuita, sem chave de API necessária**
- **Endpoint utilizado:**
```
https://api.open-meteo.com/v1/forecast?
  latitude=38.72,40.41,48.85,52.52,41.89&
  longitude=-9.13,-3.70,2.35,13.41,12.51&
  current_weather=true&timezone=auto
```
- **Dados obtidos:** temperatura atual, velocidade do vento, código de condição meteorológica (WMO)
- **Cidades:** Lisboa 🇵🇹, Madrid 🇪🇸, Paris 🇫🇷, Berlim 🇩🇪, Roma 🇮🇹

#### 2. ExchangeRate-API
- **URL:** `https://open.er-api.com/v6/latest/EUR`
- **Gratuita, sem chave necessária**
- **Dados obtidos:** taxas de câmbio do EUR em relação a USD, GBP, CHF, JPY, BRL, CAD, CNY, AUD

### Mapeamento visual
- Temperatura → cor do card (azul=frio, verde=ameno, amarelo=quente, vermelho=muito quente)
- Código WMO → emoji de condição meteorológica
- Câmbios → ticker deslizante animado
- Temperaturas → gráfico de barras comparativo
- Partículas ambiente em movimento contínuo

### Capturas de ecrã
*(adicionar prints após publicação)*

---

## Dashboard 2 — Photo Lab

**Tipo:** Painel de Edição e Geração Criativa (Interativo)  
**Descrição:** Pesquisa de fotos via Unsplash API com pós-processamento interativo de píxeis em tempo real usando p5.js.

### API utilizada

#### Unsplash API
- **URL:** `https://api.unsplash.com/photos/random`
- **Documentação:** https://unsplash.com/developers
- **Endpoint utilizado:**
```
https://api.unsplash.com/photos/random?
  query={termo}&
  orientation=landscape&
  client_id={ACCESS_KEY}
```
- **Dados obtidos:** URL da imagem em alta resolução, nome do fotógrafo, descrição

### Interações disponíveis
| Controlo | Efeito |
|---|---|
| Campo de pesquisa + botão | Carrega nova foto por palavra-chave |
| Botão Aleatório | Escolhe tema aleatório |
| Slider Brilho | Multiplica valores RGB (0–200%) |
| Slider Contraste | Fórmula de contraste linear |
| Slider Saturação | Interpolação com luminância |
| Slider Pixelização | Reduz e amplia resolução do canvas |
| Botão Cinza | Converte para escala de cinzas |
| Botão Inverter | Inverte todos os canais RGB |
| Botão Glitch | Deslocamento aleatório de píxeis + distorção de cor |
| Botão Duotone | Mapeia luminância para paleta azul/violeta |
| Botão Neon | Deteta bordas e aplica cor neon verde |
| Slider Scanlines | Overlay de linhas horizontais |
| Slider Noise | Ruído aleatório por píxel |
| Slider Vignette | Escurecimento radial das bordas |
| Botão Guardar | Exporta canvas como PNG |

### Técnicas p5.js utilizadas
- `loadImage()` para carregar asset externo
- `pixels[]` array para manipulação direta de píxeis
- `loadPixels()` / `updatePixels()` para aplicar filtros
- `createGraphics()` para pixelização
- Algoritmo de deteção de bordas simplificado (filtro Neon)

### Capturas de ecrã
*(adicionar prints após publicação)*

---

## Publicação

1. Criar repositório `MyDashboards` no GitHub
2. Fazer upload de todos os ficheiros
3. Settings → Pages → Source: main / root
4. Disponível em `https://jpeterc33.github.io/MyDashboards/`
