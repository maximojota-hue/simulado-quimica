# Auditoria do simulado de Química Orgânica — instruções para a IA

Documento para outra IA auditar/expandir este simulado. Leia inteiro antes de mexer.

---

## Histórico de versões

### v1 — 2026-12-05 (por Kiro) — criado, NÃO publicado ainda

Simulado completo de Química Orgânica, montado a partir do material do Gabriel em
`F:\aulas gabriel para ia\quimica` (folha de exercícios Prof. Rafael Lopes / Firjan SESI 2º ano,
vídeo "TODA A QUÍMICA ORGÂNICA em 25 min" do canal chemistry maps, e questões reais do ENEM).

- **26 questões, 11 aulas, 5 figuras SVG** (10 questões usam figura).
- Cobre os 8 eixos: história/vitalismo, hibridização e fórmulas, classificação de carbonos,
  classificação de cadeias, funções orgânicas, nomenclatura, hidrocarbonetos e aromáticos (benzeno),
  isomeria, combustão/GNV e reações orgânicas.
- **Questões do ENEM** incluídas e citadas por ano no enunciado/porque: ENEM 2012 (funções: cetona+éster),
  ENEM 2018 PPL (isomeria óptica), ENEM 2024 (combustão incompleta), além de combustão/GNV (tema que o Gabriel pediu).
- **Bizu (macete) em todas as 26 questões** no campo `conceito`.
- Figuras SVG: grupos funcionais, benzeno (anel aromático), combustão completa×incompleta do metano,
  isomeria cis-trans e os 4 critérios de classificação de cadeia.
- Motor (CSS+JS) reaproveitado do `simulado-organica` (cronômetro, confirmação, gabarito comentado, aulas em modal).

> Material-fonte salvo em `material-de-estudo/`: transcrição do vídeo + as 2 fotos da folha.
> O áudio de 46 min da aula da professora (em `F:\aulas gabriel para ia\quimica`) não foi transcrito a tempo
> (Whisper em CPU é lento para 46 min); o conteúdo dele é a mesma matéria, já coberta pelo vídeo e pela folha.

---

## O comando

```bash
cd "C:/Users/jcarlos/Documents/simulado-quimica" && node verificar.js simulado.html
```

Saída esperada: `Questoes: 26`, `Aulas: 11`, `Figuras: 10`, `OK: ... Pode publicar.`
O aviso "TODAS as corretas estao na letra a" é normal (o `montarQuiz()` embaralha em tempo de execução).

**O validador só checa ESTRUTURA** (1 correta por questão, 5 alternativas, `porque`≥25, aula existe,
sem alternativas duplicadas, figura válida). NÃO checa se a química está certa — isso é a auditoria.

---

## Estrutura do arquivo (`simulado.html`)

No `<script>`:
```js
const SVG_FUNCOES = `...`;  // 5 figuras SVG embutidas
const SVG_BENZENO = `...`;
const SVG_COMBUSTAO = `...`;
const SVG_ISOMERIA = `...`;
const SVG_CADEIAS = `...`;
const QUESTIONS = [ ... ];   // 26 questões; campo "licao" inline, "figura" opcional, "conceito" tem o Bizu
const LICOES = { ... };      // 11 aulas
const LICAO_POR_QUESTAO = QUESTIONS.map(q => q.licao);
```

> ⚠️ **Armadilha herdada do molde**: o `montarQuiz()` reconstrói a questão campo a campo. Todo campo
> novo (figura, estrutura, licao) PRECISA estar listado no `return` do `montarQuiz()`, senão some
> depois do 1º sorteio. Confira com os 20 sorteios (seção de testes).

---

## O que auditar (ordem)

1. **Gabarito** — a alternativa `ok:true` está certa? Pontos sensíveis:
   - Hibridização: conte nuvens (4→sp³, 3→sp², 2→sp).
   - Funções: C=O na ponta=aldeído, no meio=cetona; R–O–R'=éter, R–COO–R'=éster (lactona=éster cíclico); carbonila+N=amida.
   - Combustão completa do metano: `CH₄ + 2 O₂ → CO₂ + 2 H₂O`. Incompleta: CO/fuligem + menos energia.
   - Isomeria: óptica=carbono quiral (desvia luz polarizada); geométrica=cis-trans (dupla sem giro); de função/cadeia/posição=plana.
2. Cada `porque` descreve um erro real e específico.
3. A `licao` de cada questão aponta para uma aula existente.
4. Aulas conferidas contra o material (`material-de-estudo/`).
5. Figuras sem texto fora do viewBox (abra no navegador; teste no console).

---

## Testes (console do navegador, F12)

```js
QUESTIONS.length === 26
Object.keys(LICOES).length === 11
QUESTIONS.every(q => q.alternativas.filter(a=>a.ok).length === 1)
QUESTIONS.every(q => q.alternativas.length === 5)
QUESTIONS.every(q => q.alternativas.every(a => a.porque && a.porque.length >= 25))
QUESTIONS.every(q => q.licao && LICOES[q.licao])
// sorteio preserva licao e figura (roda 20x):
(()=>{let pL=0,pF=0;for(let k=0;k<20;k++)montarQuiz().forEach((q,i)=>{if(QUESTIONS[i].licao&&!q.licao)pL++;if(QUESTIONS[i].figura&&!q.figura)pF++;});return{pL,pF};})()
```

---

## Publicar (só com aval do dono)

O repositório/Pages ainda NÃO existe para este simulado (diferente de organica/botanica).
Para publicar: criar repo `simulado-quimica` no GitHub de maximojota-hue, apontar o Pages para `main`,
e usar o `publicar.sh`. **CUIDADO conhecido** (dos outros simulados): o `publicar.sh` via bash no Windows
gera o zip com 0 bytes e trava no loop de espera do Pages — regenere o zip com `Compress-Archive` e push manual.

---

## Regras

1. Edite SÓ `simulado.html`. `index.html` é gerado.
2. Não altere o material-fonte em `F:\aulas gabriel para ia\quimica`.
3. Não publique sem avisar o dono.
4. Toda figura química em SVG embutido (offline); não gerar imagem por IA (erra ligações e rótulos).
