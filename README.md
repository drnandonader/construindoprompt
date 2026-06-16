# Guia Prompt — Deploy Vercel

Página estática do guia interativo "Como construir um bom prompt de texto" — Dr. Fernando Nader.

## 📁 Arquivos

```
vercel-prompt/
├── index.html      ← página principal (HTML/CSS/JS tudo num só arquivo)
├── og.png          ← imagem 1080×1080 que aparece quando o link é compartilhado
├── vercel.json     ← config de headers, cache e segurança
└── README.md       ← este arquivo
```

## 🚀 Como subir no Vercel — 3 caminhos

### Caminho 1: Drag & drop (mais fácil, 30 segundos)

1. Acessa **[vercel.com/new](https://vercel.com/new)** logado na sua conta
2. Clica em **"Deploy"** > escolhe **"Browse all templates"** ou simplesmente arrasta a **pasta inteira** `vercel-prompt/` na área de upload
3. Confirma e pronto. Vercel detecta que é um site estático e publica em segundos.
4. Você recebe uma URL tipo `vercel-prompt-xyz.vercel.app`

### Caminho 2: Via CLI (mais profissional)

```bash
# Instala a CLI uma vez
npm i -g vercel

# Dentro da pasta vercel-prompt/
cd vercel-prompt
vercel

# Pra atualizar depois (production)
vercel --prod
```

### Caminho 3: Via GitHub (recomendado pra atualizar fácil)

1. Sobe a pasta como repositório no seu GitHub
2. No Vercel, clica em **"Add New Project"** > importa o repo
3. Vercel publica automaticamente. Toda alteração que você der `git push` republica na hora.

## 🎯 Domínio personalizado (opcional)

Sugestão de URL bonita pra divulgar no Instagram:

- `prompt.drfernandonader.com.br`
- `guia.drfernandonader.com.br`
- `ia.drfernandonader.com.br`

**Como configurar:**
1. No painel do projeto na Vercel > **Settings** > **Domains**
2. Adiciona o domínio escolhido
3. Vercel mostra os registros DNS (CNAME) que você precisa criar no seu provedor (Registro.br, GoDaddy, etc.)
4. Em até 1h o domínio tá ativo com HTTPS automático

> **Importante:** depois de configurar o domínio final, atualiza as 3 ocorrências de `https://prompt.drfernandonader.com.br/` no `<head>` do `index.html` pra garantir que o Open Graph e o canonical apontem certo.

## 🔗 Como usar no Instagram

Já que Instagram não permite link clicável em legenda, sugestão de fluxo:

1. Cola o link curto no **bio** ou no **link da bio** (Linktree, beacons, etc.)
2. Na legenda do carrossel: *"Comenta PROMPT que mando o link no direct"*
3. OU: *"Link na bio pro guia completo"*

## 📊 Quer medir cliques?

A Vercel já dá analytics nativo grátis. No painel do projeto:
- **Analytics** > ativar
- Vê visitas, países, dispositivos, tempo na página, sem precisar configurar nada

## ✏️ Atualizar o conteúdo

Edita o `index.html` localmente, salva e:
- **Drag & drop:** arrasta a pasta de novo
- **CLI:** `vercel --prod`
- **GitHub:** `git push` e pronto

---

Feito por Claude pra Dr. Fernando Nader · IA na Prática · 2026
