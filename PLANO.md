# 📋 Plano do projeto: AssistenteJuridico-Netlify-Limpo-2026-08-21

_Gerado em 02/12/2026, 05:27:23 — sem IA, lendo os arquivos._

## 📊 Visão geral
| Item | Valor |
|---|---|
| Arquivos | 22 |
| Linhas | 58.936 |
| Telas/páginas | 19 |
| Rotas do backend | 0 |
| Chamadas do app | 48 |
| Tabelas do banco | 0 |
| Variáveis de ambiente | 0 |

**Linguagens:** JavaScript (10), Imagem (3), Outros (2), HTML (2), Imagem SVG (2), Markdown (2), CSS (1)

## 💡 O que fazer (em ordem)
1. 🔌 O app chama 47 endereço(s) que o backend deste projeto NÃO tem — veja "O que falta no backend"
2. 📝 Criar um README.md explicando como rodar
3. 🚫 Criar .gitignore (não mandar node_modules ao GitHub)

## 🚀 Por onde começa
- `index.html`

## 📱 Telas e páginas
| Endereço | Arquivo |
|---|---|
| `/` | assets/index-DkhdfBQ3.js |
| `/jurisprudencia` | assets/index-DkhdfBQ3.js |
| `/playground` | assets/index-DkhdfBQ3.js |
| `/token` | assets/index-DkhdfBQ3.js |
| `/comparador` | assets/index-DkhdfBQ3.js |
| `/auditoria` | assets/index-DkhdfBQ3.js |
| `/consulta` | assets/index-DkhdfBQ3.js |
| `/painel` | assets/index-DkhdfBQ3.js |
| `/corporativo` | assets/index-DkhdfBQ3.js |
| `/pdpj` | assets/index-DkhdfBQ3.js |
| `/tramitacao` | assets/index-DkhdfBQ3.js |
| `/filtrador` | assets/index-DkhdfBQ3.js |
| `/previdenciario` | assets/index-DkhdfBQ3.js |
| `/robo-djen` | assets/index-DkhdfBQ3.js |
| `/codigo` | assets/index-DkhdfBQ3.js |
| `/comunicacoes` | assets/index-DkhdfBQ3.js |
| `/configuracoes` | assets/index-DkhdfBQ3.js |
| `auditoria.html` | auditoria.html |
| `index.html` | index.html |

## 🖥️ Rotas do backend
_Nenhum encontrado._

## 📡 O que o app pede ao servidor
| Método | Endereço | Onde |
|---|---|---|
| POST | `/api/code/run` | assets/index-DkhdfBQ3.js |
| POST | `/api/tts` | assets/index-DkhdfBQ3.js |
| POST | `/api/voice-chat` | assets/index-DkhdfBQ3.js |
| POST | `/api/doc-templates/upload-docx` | assets/index-DkhdfBQ3.js |
| POST | `/api/export/word-with-template` | assets/index-DkhdfBQ3.js |
| POST | `/api/jurisprudencia/buscar` | assets/index-DkhdfBQ3.js |
| POST | `/api/code-assistant` | assets/index-DkhdfBQ3.js |
| POST | `/api/upload/transcribe` | assets/index-DkhdfBQ3.js |
| POST | `/api/ai/process` | assets/index-DkhdfBQ3.js |
| POST | `/api/ai/refine` | assets/index-DkhdfBQ3.js |
| POST | `/api/git-push` | assets/index-DkhdfBQ3.js |
| POST | `/chat/completions` | assets/index-DkhdfBQ3.js |
| GET | `/api/jwt/status` | assets/index-DkhdfBQ3.js |
| POST | `/api/jwt/generate` | assets/index-DkhdfBQ3.js |
| POST | `/api/datajud/consulta` | assets/index-DkhdfBQ3.js |
| POST | `/api/datajud/consulta-oab` | assets/index-DkhdfBQ3.js |
| GET | `/api/corporativo/advogado/cpf/${R}` | assets/index-DkhdfBQ3.js |
| GET | `/api/corporativo/advogado/oab/${d}/${R}` | assets/index-DkhdfBQ3.js |
| GET | `/api/corporativo/magistrados/${w}` | assets/index-DkhdfBQ3.js |
| GET | `/api/pdpj/status` | assets/index-DkhdfBQ3.js |
| POST | `/api/pdpj/test-connection` | assets/index-DkhdfBQ3.js |
| POST | `/api/pdpj/comunicacoes` | assets/index-DkhdfBQ3.js |
| POST | `/api/pdpj/representados` | assets/index-DkhdfBQ3.js |
| POST | `/api/pdpj/habilitacao` | assets/index-DkhdfBQ3.js |
| POST | `/api/pdpj/pessoa` | assets/index-DkhdfBQ3.js |
| GET | `/api/tramitacao/test` | assets/index-DkhdfBQ3.js |
| GET | `/api/tramitacao/clientes?page=${d}&per_page=20` | assets/index-DkhdfBQ3.js |
| GET | `/api/tramitacao/clientes/${h.id}` | assets/index-DkhdfBQ3.js |
| GET | `/api/tramitacao/usuarios` | assets/index-DkhdfBQ3.js |
| GET | `/api/djen/config` | assets/index-DkhdfBQ3.js |
| POST | `/api/djen/gerar-token` | assets/index-DkhdfBQ3.js |
| GET | `/api/pesquisa/oab?${A}` | assets/index-DkhdfBQ3.js |
| GET | `/api/pesquisa/processo?${A}` | assets/index-DkhdfBQ3.js |
| POST | `/api/upload/extract-text` | assets/index-DkhdfBQ3.js |
| POST | `/api/cnj/comunicacoes` | assets/index-DkhdfBQ3.js |
| POST | `/api/settings/test-ai-key` | assets/index-DkhdfBQ3.js |
| GET | `/api/snippets` | assets/index-DkhdfBQ3.js |
| GET | `/api/custom-actions` | assets/index-DkhdfBQ3.js |
| GET | `/api/ementas` | assets/index-DkhdfBQ3.js |
| GET | `/api/ai-history` | assets/index-DkhdfBQ3.js |
| GET | `/api/prompt-templates` | assets/index-DkhdfBQ3.js |
| GET | `/api/doc-templates` | assets/index-DkhdfBQ3.js |
| GET | `/api/processos` | assets/index-DkhdfBQ3.js |
| GET | `/api/settings/tramitacao_token` | assets/index-DkhdfBQ3.js |
| GET | `/api/tramitacao/notas` | assets/index-DkhdfBQ3.js |
| GET | `/api/tramitacao/publicacoes` | assets/index-DkhdfBQ3.js |
| GET | `/api/djen/clientes` | assets/index-DkhdfBQ3.js |
| GET | `/api/djen/publicacoes` | assets/index-DkhdfBQ3.js |

## 🔌 O que falta no backend
O app chama estes endereços, mas **nenhuma rota deste projeto responde**. Ou o backend ficou na Replit, ou está em outro projeto. Para recriar, cada linha vira uma rota:

| Método | Endereço | Quem chama |
|---|---|---|
| POST | `/api/code/run` | assets/index-DkhdfBQ3.js |
| POST | `/api/tts` | assets/index-DkhdfBQ3.js |
| POST | `/api/voice-chat` | assets/index-DkhdfBQ3.js |
| POST | `/api/doc-templates/upload-docx` | assets/index-DkhdfBQ3.js |
| POST | `/api/export/word-with-template` | assets/index-DkhdfBQ3.js |
| POST | `/api/jurisprudencia/buscar` | assets/index-DkhdfBQ3.js |
| POST | `/api/code-assistant` | assets/index-DkhdfBQ3.js |
| POST | `/api/upload/transcribe` | assets/index-DkhdfBQ3.js |
| POST | `/api/ai/process` | assets/index-DkhdfBQ3.js |
| POST | `/api/ai/refine` | assets/index-DkhdfBQ3.js |
| POST | `/api/git-push` | assets/index-DkhdfBQ3.js |
| GET | `/api/jwt/status` | assets/index-DkhdfBQ3.js |
| POST | `/api/jwt/generate` | assets/index-DkhdfBQ3.js |
| POST | `/api/datajud/consulta` | assets/index-DkhdfBQ3.js |
| POST | `/api/datajud/consulta-oab` | assets/index-DkhdfBQ3.js |
| GET | `/api/corporativo/advogado/cpf/${R}` | assets/index-DkhdfBQ3.js |
| GET | `/api/corporativo/advogado/oab/${d}/${R}` | assets/index-DkhdfBQ3.js |
| GET | `/api/corporativo/magistrados/${w}` | assets/index-DkhdfBQ3.js |
| GET | `/api/pdpj/status` | assets/index-DkhdfBQ3.js |
| POST | `/api/pdpj/test-connection` | assets/index-DkhdfBQ3.js |
| POST | `/api/pdpj/comunicacoes` | assets/index-DkhdfBQ3.js |
| POST | `/api/pdpj/representados` | assets/index-DkhdfBQ3.js |
| POST | `/api/pdpj/habilitacao` | assets/index-DkhdfBQ3.js |
| POST | `/api/pdpj/pessoa` | assets/index-DkhdfBQ3.js |
| GET | `/api/tramitacao/test` | assets/index-DkhdfBQ3.js |
| GET | `/api/tramitacao/clientes` | assets/index-DkhdfBQ3.js |
| GET | `/api/tramitacao/clientes/${h.id}` | assets/index-DkhdfBQ3.js |
| GET | `/api/tramitacao/usuarios` | assets/index-DkhdfBQ3.js |
| GET | `/api/djen/config` | assets/index-DkhdfBQ3.js |
| POST | `/api/djen/gerar-token` | assets/index-DkhdfBQ3.js |
| GET | `/api/pesquisa/oab` | assets/index-DkhdfBQ3.js |
| GET | `/api/pesquisa/processo` | assets/index-DkhdfBQ3.js |
| POST | `/api/upload/extract-text` | assets/index-DkhdfBQ3.js |
| POST | `/api/cnj/comunicacoes` | assets/index-DkhdfBQ3.js |
| POST | `/api/settings/test-ai-key` | assets/index-DkhdfBQ3.js |
| GET | `/api/snippets` | assets/index-DkhdfBQ3.js |
| GET | `/api/custom-actions` | assets/index-DkhdfBQ3.js |
| GET | `/api/ementas` | assets/index-DkhdfBQ3.js |
| GET | `/api/ai-history` | assets/index-DkhdfBQ3.js |
| GET | `/api/prompt-templates` | assets/index-DkhdfBQ3.js |
| GET | `/api/doc-templates` | assets/index-DkhdfBQ3.js |
| GET | `/api/processos` | assets/index-DkhdfBQ3.js |
| GET | `/api/settings/tramitacao_token` | assets/index-DkhdfBQ3.js |
| GET | `/api/tramitacao/notas` | assets/index-DkhdfBQ3.js |
| GET | `/api/tramitacao/publicacoes` | assets/index-DkhdfBQ3.js |
| GET | `/api/djen/clientes` | assets/index-DkhdfBQ3.js |
| GET | `/api/djen/publicacoes` | assets/index-DkhdfBQ3.js |

## 🗄️ Banco de dados
_Nenhuma tabela encontrada._

## 🔐 Variáveis de ambiente (configurar no servidor)
_Nenhuma._

## 🤖 IA usada
- api.groq.com
- openrouter.ai
- generativelanguage.googleapis.com
- api.openai.com
- api.anthropic.com
- console.groq.com
- platform.openai.com
- api.openrouter.ai

## 🌐 Serviços de fora que ele acessa
- aistudio.google.com
- api.anthropic.com
- api.groq.com
- api.openai.com
- api.openrouter.ai
- api.perplexity.ai
- api.together.xyz
- api.x.ai
- cdnjs.cloudflare.com
- comunicaapi.pje.jus.br
- console.groq.com
- datajud-wiki.cnj.jus.br
- elevenlabs.io
- generativelanguage.googleapis.com
- goo.gl
- huggingface.co
- ns.adobe.com
- openrouter.ai
- perplexity.ai
- planilha.tramitacaointeligente.com.br
- platform.openai.com
- prosemirror.net
- purl.oclc.org
- radix-ui.com
- stuk.github.io
- together.ai
- unpkg.com
- virtserver.swaggerhub.com
- www.apache.org
- www.perplexity.ai
- www.xfa.org

## 🔁 Roteiro para recriar fora da Replit
1. Importar o projeto no Mini SK e tocar em 🏗️ Preparar → ✅ Fazer tudo (tira a Replit, cria os arquivos que faltam).
2. Backend: escolher onde ele vai ficar ligado (Render/Railway grátis) — ou pedir à IA para transformar as rotas em funções do Netlify/Vercel, usando a tabela "O que falta no backend".
3. Testar a prévia; se der erro, 🤖 Mandar os erros para a IA.
4. App: 📲 Instalável (PWA), 📦 APK ou 🖥️ Desktop (.exe) pelo 🏗️ Preparar.

## 🌳 Árvore de arquivos
```
├─ 📁 assets/
│  ├─ _commonjs-dynamic-modules-TDtrdbi3.js
│  ├─ index-BgWec8kM.js
│  ├─ index-DkhdfBQ3.js
│  ├─ index-DyR0HLhG.css
│  ├─ mammoth.browser-CKl07MBh.js
│  ├─ pdf-gh-BrLFn.js
│  ├─ pdf.worker-BgryrOlp.mjs
│  ├─ tiptap-C0-As83Z.js
│  ├─ ui-oIe3ZHB5.js
│  └─ vendor-B26YdgYl.js
├─ _redirects
├─ auditoria.html
├─ favicon.svg
├─ icon-192.png
├─ icon-512.png
├─ icon.svg
├─ index.html
├─ manifest.webmanifest
├─ opengraph.jpg
├─ PLANO.md
├─ RECEITA.md
└─ sw.js
```
