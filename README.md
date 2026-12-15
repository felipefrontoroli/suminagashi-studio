# 墨流 Suminagashi Studio

Estúdio interativo de marmorização vetorial (Sumigashi) baseado em mapeamentos incompressíveis de fluidos, *curl noise* e geometria vetorial pura em escala física real (milímetros e centímetros).

## Recursos Principais

* **Estilos e Formatos Físicos:**
  * 7 estilos de partida (*Veios*, *Redemoinho*, *Mármore*, *Chuva e ondas*, *Fumaça*, *Gotas* e *Em branco*)[cite: 10].
  * Molduras pré-definidas (*Retângulo vertical*, *Retângulo horizontal*, *Quadrado* e *Círculo*) e dimensões customizáveis em centímetros com réguas visuais e resolução de saída configurável (150, 300 ou 600 DPI)[cite: 10].
* **Ferramentas de Manipulação (Atalhos `1` a `6`):**
  * **Pingar (`1`):** Deposição de anéis concêntricos com área exata e extensão configurável em milímetros (`5` a `100 mm`, ajustável pelos atalhos `[` e `]`)[cite: 10].
  * **Soprar (`2`):** Empurra a tinta na direção do arrasto com controle de raio, força e alcance radial[cite: 10].
  * **Girar (`3`):** Cria vórtices em sentido horário ou anti-horário com alcance ajustável[cite: 10].
  * **Pentear (`4`):** Pente de 1 a 9 dentes para puxar pontas finas com controle de alcance[cite: 10].
  * **Afinar (`5`) e Engrossar (`6`):** Pincéis locais com detecção espacial de vizinhança que alteram a espessura das faixas sem cruzar contornos[cite: 10].
* **Controle Avançado de Linhas e Água:**
  * Perfis de espessura *Uniforme*, *Variada* ou *Bordas* (*Bordas finas* ou *Bordas grossas*), além de **Menu Avançado** com intervalos duplos (`DualRange`) sorteados a cada gota e simulação de absorção capilar no papel[cite: 10].
  * Simulação contínua da água com correntes (*curl noise*), controle interativo de inclinação da bandeja (`TiltBall`) e histórico temporal de até 10 segundos (*Voltar a água 1 s*)[cite: 10].
* **Papel, Paletas e Reprodutibilidade:**
  * Fundos de papel (*Washi*, *Creme*, *Branco*, *Preto* ou *Transparente*) e 11 paletas cromáticas (*Shogōki*, *Sunset*, *Neon Nights*, *Haruka*, *Seiko*, *Budapeste*, *Sumi clássico*, *Aizome*, *Shu & Ouro*, *Névoa* e *Sakura*), além de sequências personalizadas com pesos por cor[cite: 10].
  * Sistema determinístico de **Seed**, histórico clicável com desfazer/refazer, reprodução animada do processo e salvamento completo do projeto em `.json`[cite: 10].
* **Exportação Profissional 1:1:**
  * **SVG único** em milímetros com camadas agrupadas por cor[cite: 10].
  * **ZIP separado por cor** (SVGs individuais + PNGs opcionais + `manifesto.json`) para serigrafia[cite: 10].
  * **ZIP por ilha topológica** (formas disjuntas em camadas separadas) para plotter de recorte e corte a laser[cite: 10].
  * **PNG e TIFF** sem compressão com metadados de resolução física embutidos[cite: 10].

## Como Executar

O projeto funciona diretamente no navegador sem necessidade de instalação ou etapa de *build*:

1. Baixe ou clone este repositório.
2. Abra o arquivo `index.html` em qualquer navegador moderno (Chrome, Edge, Firefox ou Safari).
