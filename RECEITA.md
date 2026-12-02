# 🧬 Receita para recriar: Assistente IA Jurídico

_Gerada sem IA, lendo 22 arquivo(s). Serve para remontar este app como HTML modular — com qualquer IA, um arquivo por vez._

## 1. O que é

- **Nome:** Assistente IA Jurídico
- **Partes de código:** 11 (3 tela, 7 logica, 0 servidor, 0 dados, 1 estilo)
- **Tem servidor (rotas /api):** não — dá para ser só HTML
- **Peças de fora (bibliotecas):** ${t}

## 2. Estrutura modular proposta

```
index.html            ← a página; chama os módulos NA ORDEM
css/app.css           ← o visual
js/00-core.js         ← a "locomotiva": cria window.APP (registrar, guardar, avisar)
js/10-commonjs-dynamic-modules-tdtrd.js← logica (era assets/_commonjs-dynamic-modules-TDtrdbi3.js)
js/15-vendor-b26ydgyl.js← logica (era assets/vendor-B26YdgYl.js)
js/20-index-bgwec8km.js← logica (era assets/index-BgWec8kM.js)
js/25-mammoth-browser-ckl07mbh.js← logica (era assets/mammoth.browser-CKl07MBh.js)
js/30-pdf-gh-brlfn.js ← logica (era assets/pdf-gh-BrLFn.js)
js/35-ui-oie3zhb5.js  ← logica (era assets/ui-oIe3ZHB5.js)
js/40-tiptap-c0-as83z.js← logica (era assets/tiptap-C0-As83Z.js)
js/45-index-dkhdfbq3.js← tela (era assets/index-DkhdfBQ3.js)
js/50-auditoria.js    ← Auditoria Financeira - Assistente Jurídico — 📊 Auditoria Financeira (era auditoria.html)
js/55-inicio.js       ← Assistente IA Jurídico (era index.html)
js/99-app.js          ← o último: monta a tela com o que embarcou
```

## 3. As partes, uma por uma

| # | Era | Vira | Tipo | O que faz | Usa |
|---|---|---|---|---|---|
| 1 | `assets/_commonjs-dynamic-modules-TDtrdbi3.js` | `js/10-commonjs-dynamic-modules-tdtrd.js` | logica | — | — |
| 2 | `assets/vendor-B26YdgYl.js` | `js/15-vendor-b26ydgyl.js` | logica | which | — |
| 3 | `assets/index-BgWec8kM.js` | `js/20-index-bgwec8km.js` | logica | — | vendor-B26YdgYl.js, _commonjs-dynamic-modules-TDtrdbi3.js |
| 4 | `assets/mammoth.browser-CKl07MBh.js` | `js/25-mammoth-browser-ckl07mbh.js` | logica | — | vendor-B26YdgYl.js, _commonjs-dynamic-modules-TDtrdbi3.js |
| 5 | `assets/pdf-gh-BrLFn.js` | `js/30-pdf-gh-brlfn.js` | logica | — | — |
| 6 | `assets/ui-oIe3ZHB5.js` | `js/35-ui-oie3zhb5.js` | logica | — | vendor-B26YdgYl.js |
| 7 | `assets/tiptap-C0-As83Z.js` | `js/40-tiptap-c0-as83z.js` | logica | — | vendor-B26YdgYl.js, ui-oIe3ZHB5.js |
| 8 | `assets/index-DkhdfBQ3.js` | `js/45-index-dkhdfbq3.js` | tela | — | ui-oIe3ZHB5.js, vendor-B26YdgYl.js, tiptap-C0-As83Z.js, pdf-gh-BrLFn.js |
| 9 | `auditoria.html` | `js/50-auditoria.js` | tela | Auditoria Financeira - Assistente Jurídico — 📊 Auditoria Financeira | — |
| 10 | `assets/index-DyR0HLhG.css` | css/app.css | estilo | — | — |
| 11 | `index.html` | `js/55-inicio.js` | tela | Assistente IA Jurídico | manifest.webmanifest, icon-192.png, icon.svg, index-DkhdfBQ3.js |

## 4. Montar passo a passo (cada bloco é um pedido pronto: 📋 Copiar → colar na IA)

### Passo 0 — combinar as regras com a IA

```text
Vamos recriar o app "Assistente IA Jurídico" como HTML MODULAR, que abre pelo index.html, sem servidor e sem nada da Replit.
Regras: (1) index.html chama os arquivos js/ na ordem, antes do </body>; (2) js/00-core.js cria window.APP com APP.registrar(modulo), APP.guardar(chave, valor) em IndexedDB/localStorage e APP.avisar(texto); (3) cada arquivo js/NN-nome.js cuida de UM assunto, começa com (function (APP) { e termina com })(window.APP); (4) js/99-app.js vem por último e monta a tela com os módulos registrados; (5) textos em português do Brasil.
Vou pedir UM arquivo por vez. Responda só com o arquivo completo, sem cortar nada. Primeiro: crie index.html, css/app.css e js/00-core.js.
```

### Passo 1 — `js/10-commonjs-dynamic-modules-tdtrd.js` (era `assets/_commonjs-dynamic-modules-TDtrdbi3.js`, 2 linhas)

```text
Crie js/10-commonjs-dynamic-modules-tdtrd.js. Ele é uma parte de logica do app.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 2 — `js/15-vendor-b26ydgyl.js` (era `assets/vendor-B26YdgYl.js`, 2 linhas)

```text
Crie js/15-vendor-b26ydgyl.js. Ele é uma parte de logica do app.
No app original ele tinha estas funções/partes: which.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 3 — `js/20-index-bgwec8km.js` (era `assets/index-BgWec8kM.js`, 222 linhas)

```text
Crie js/20-index-bgwec8km.js. Ele é uma parte de logica do app.
Ele usa o que já foi criado em: js/15-vendor-b26ydgyl.js, js/10-commonjs-dynamic-modules-tdtrd.js (pelo APP).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 4 — `js/25-mammoth-browser-ckl07mbh.js` (era `assets/mammoth.browser-CKl07MBh.js`, 221 linhas)

```text
Crie js/25-mammoth-browser-ckl07mbh.js. Ele é uma parte de logica do app.
Ele usa o que já foi criado em: js/15-vendor-b26ydgyl.js, js/10-commonjs-dynamic-modules-tdtrd.js (pelo APP).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 5 — `js/30-pdf-gh-brlfn.js` (era `assets/pdf-gh-BrLFn.js`, 13 linhas)

```text
Crie js/30-pdf-gh-brlfn.js. Ele é uma parte de logica do app.
O original usava as bibliotecas ${t}: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 6 — `js/35-ui-oie3zhb5.js` (era `assets/ui-oIe3ZHB5.js`, 53 linhas)

```text
Crie js/35-ui-oie3zhb5.js. Ele é uma parte de logica do app.
Ele usa o que já foi criado em: js/15-vendor-b26ydgyl.js (pelo APP).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 7 — `js/40-tiptap-c0-as83z.js` (era `assets/tiptap-C0-As83Z.js`, 150 linhas)

```text
Crie js/40-tiptap-c0-as83z.js. Ele é uma parte de logica do app.
Ele usa o que já foi criado em: js/15-vendor-b26ydgyl.js, js/35-ui-oie3zhb5.js (pelo APP).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 8 — `js/45-index-dkhdfbq3.js` (era `assets/index-DkhdfBQ3.js`, 735 linhas)

```text
Crie js/45-index-dkhdfbq3.js. Ele é uma parte de tela do app.
Ele usa o que já foi criado em: js/35-ui-oie3zhb5.js, js/15-vendor-b26ydgyl.js, js/40-tiptap-c0-as83z.js, js/30-pdf-gh-brlfn.js, js/25-mammoth-browser-ckl07mbh.js, js/20-index-bgwec8km.js (pelo APP).
Ele chamava estes endereços: /api/code/run, /api/tts, /api/voice-chat, /api/doc-templates/upload-docx, /api/export/word-with-template, /api/jurisprudencia/buscar, /api/code-assistant, /api/upload/transcribe, /api/ai/process, /api/ai/refine, /api/git-push, ${c}/chat/completions, /api/jwt/status, /api/jwt/generate, /api/datajud/consulta, /api/datajud/consulta-oab, /api/corporativo/advogado/cpf/${R}, /api/corporativo/advogado/oab/${d}/${R}, /api/corporativo/magistrados/${w}, /api/pdpj/status. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 9 — `js/50-auditoria.js` (era `auditoria.html`, 35 linhas)

```text
Crie js/50-auditoria.js. Ele faz: Auditoria Financeira - Assistente Jurídico — 📊 Auditoria Financeira.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 10 — `js/55-inicio.js` (era `index.html`, 32 linhas)

```text
Crie js/55-inicio.js. Ele faz: Assistente IA Jurídico.
Ele usa o que já foi criado em: js/45-index-dkhdfbq3.js, js/15-vendor-b26ydgyl.js, js/35-ui-oie3zhb5.js, js/40-tiptap-c0-as83z.js (pelo APP).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 11 — `js/99-app.js` e conferir

```text
Crie js/99-app.js: ele olha APP.modulos e monta o menu/abas com um botão para cada módulo. Depois, me mande o index.html atualizado com todos os <script src="js/…"> na ordem certa: js/00-core.js, js/10-commonjs-dynamic-modules-tdtrd.js, js/15-vendor-b26ydgyl.js, js/20-index-bgwec8km.js, js/25-mammoth-browser-ckl07mbh.js, js/30-pdf-gh-brlfn.js, js/35-ui-oie3zhb5.js, js/40-tiptap-c0-as83z.js, js/45-index-dkhdfbq3.js, js/50-auditoria.js, js/55-inicio.js, js/99-app.js.
```

## 5. Conferir no final

- [ ] Abrir o index.html na prévia: aparece a tela sem erro (▤ console vazio)?
- [ ] Cada botão abre a sua parte?
- [ ] Fechar e abrir de novo: os dados continuam?
- [ ] Nada com "replit", "REPL_", "@workspace" no código (🏗️ Preparar confere).
- [ ] 📱 PWA → deixar instalável; 📦 APK ou 🖥️ .exe.
