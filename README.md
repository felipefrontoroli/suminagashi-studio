# 墨流 Suminagashi Studio

> **Estúdio interativo de marmorização vetorial (Suminagashi) baseado em física de fluidos incompressível, advecção por Curl Noise e exportação em escala real (1:1).**

[![Live Demo](https://img.shields.io/badge/demo-online-e0492f?style=flat-square)](https://felipefrontoroli.github.io/suminagashi-studio/)
![Version](https://img.shields.io/badge/version-1.2.0-5b7cfa?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-7fa653?style=flat-square)

---

## Sobre o Projeto

O **Suminagashi Studio** simula digitalmente a técnica tradicional japonesa de marmorização sobre água (*墨流し*), substituindo aproximações raster por **geometria vetorial exata**. Cada gota e movimento de pincel aplica transformações matemáticas contínuas sobre contornos poligonais adaptativos, garantindo que as faixas de tinta se estirem e afinem sem nunca se cruzarem.

🔗 **[Testar o Estúdio ao Vivo no Navegador](https://felipefrontoroli.github.io/suminagashi-studio/)**

---

## Destaques Técnicos & Engenharia

* **Física de Fluidos Incompressível (Mathematical Marbling):** Implementação do mapeamento radial preservador de área `P' = C + (P - C) * sqrt(1 + r² / |P - C|²)` para deposição de tinta e surfactante, com *Undo* em duas etapas (espaço deslocado vs. pigmento).
* **Escultura & Deformação Vetorial:** Ferramentas interativas de Sopro, Vórtice, Pente multi-dentes e pincéis de **Engrossar/Afinar** baseados em grade espacial anticolisão.
* **Estilos Procedurais & Formatos Físicos:** Gerador multi-estilo (*Veios, Redemoinho, Mármore, Chuva e ondas, Fumaça, Gotas e Em branco*) combinado com formatos físicos e recorte via `<clipPath>` nativo no SVG e no canvas raster.
* **Subdivisão Adaptativa de Contornos:** Algoritmo recursivo baseado em erro de corda e comprimento máximo de segmento, evitando facetamento mesmo após múltiplas deformações extremas, com controle automático de orçamento de vértices (*Vertex Budget Guard*).
* **Advecção Contínua (Curl Noise & Time-Travel):** Campo vetorial livre de divergência com rebobinamento temporal de 10 segundos e controle tátil 2D de inclinação gravitacional da bandeja.
* **Reprodutibilidade Determinística (PRNG):** Sistema baseado em *seeds* (`Mulberry32` + `xmur3`) e serialização completa de estado em JSON.
* **Pipeline de Exportação Industrial:**
  * **SVG 1:1 (em mm):** Polígonos anelares reais com `fill-rule="evenodd"` agrupados por cor ou análise topológica (floresta de contenção de ilhas) para plotter de recorte e corte a laser.
  * **Empacotamento ZIP Nativo:** Gerador de arquivos `.zip` (método *store* com cálculo de `CRC-32`) implementado do zero em JavaScript puro, sem dependências externas.
  * **Encoder TIFF Binário:** Escrita direta de cabeçalhos IFD/RGB(A) sem compressão com metadados físicos de DPI embutidos.
* **Áudio Procedural (WebAudio API):** Sintetizador em tempo real que gera o som orgânico das gotas e do sopro proporcionalmente à velocidade do ponteiro.

---

## Como Executar Localmente

Por utilizar arquitetura *zero-build* com transpilação client-side, basta servir o arquivo estático em qualquer servidor HTTP local:

    git clone https://github.com/felipefrontoroli/suminagashi-studio.git
    cd suminagashi-studio
    npx serve .

Em seguida, acesse o endereço local exibido no terminal (ex: `http://localhost:3000` ou `http://localhost:8080`).

---

## Atalhos de Teclado

| Tecla | Ação |
| :--- | :--- |
| `1` – `6` | Alternar ferramentas (Pingar, Soprar, Girar, Pentear, Engrossar, Afinar) |
| `Espaço + Arrastar` | Mover a bandeja (*Pan*) |
| `Scroll` | Zoom centrado no cursor |
| `R` | Ajustar papel à tela |
| `Ctrl + S` | Salvar projeto completo em JSON |
| `Ctrl + Z` / `Ctrl + Shift + Z` | Desfazer / Refazer histórico físico |

---

## Autor

Desenvolvido por **Felipe Frontoroli** — [GitHub](https://github.com/felipefrontoroli)

## Licença

Distribuído sob a licença MIT. Consulte o arquivo `LICENSE` para mais detalhes.