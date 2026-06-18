# Site da Feira Cultural — IA no Trabalho

Site pronto para a feira cultural (1º ano do Ensino Médio), tema **Inteligência
Artificial no Trabalho**. Mostra os projetos dos **5 grupos**, tem **QR Code**
para acesso rápido pelo celular e foi feito para ser **fácil de editar**.

> 💡 **Agora é tudo um arquivo só** (`index.html`). Pode mover, copiar, enviar por
> e-mail ou anexar — ele continua funcionando sozinho, sem precisar de pastas ao lado.

## ✅ Não precisa instalar nada
Para ver, **dê dois cliques no arquivo `index.html`** que ele abre no navegador
(Chrome, Edge, etc.). (Para fontes e QR Code aparecerem, precisa de internet.)

## ✏️ Como editar o conteúdo
Abra o `index.html` no **Bloco de Notas** (clique com o botão direito → "Abrir
com" → Bloco de Notas) e procure a seção marcada com **`DADOS — ✏️ EDITE AQUI`**,
lá perto do final do arquivo.

Nessa seção dá para mudar, de forma simples (basta trocar o texto entre aspas):
- O título e a introdução da página inicial (`INFO`);
- O **subtema**, o **resumo** e o texto **"O que produzimos"** de cada grupo;
- A lista de **produções** de cada grupo (adicione ou remova itens);
- O **link do site** que vira o QR Code (variável `SITE_URL`).

Os **Grupos 3 e 5** já têm a aba extra **"Profissões"** criada (vazia, pronta
para receber conteúdo depois). Para ligar/desligar essa aba em qualquer grupo,
mude `temProfissoes: true` ou `false`.

## 📱 QR Code
A seção **"QR Code"** gera o código automaticamente a partir do `SITE_URL`.
Enquanto o link for o de exemplo, aparece um aviso. Depois de publicar o site
(passo abaixo), troque o `SITE_URL` pelo endereço real e o QR Code se atualiza
sozinho. Dá para baixar o QR em alta resolução para imprimir.

## 🌐 Como publicar (deixar online, de graça)
Para o QR Code funcionar na feira, o site precisa de um endereço na internet.
Como é um arquivo único, é só subir o `index.html`. Opções grátis e sem empresa:

- **Cloudflare Pages** → https://dash.cloudflare.com (conta só com e-mail) →
  *Workers & Pages → Create → Pages → Upload assets* → arraste o `index.html`.
  Gera um link `*.pages.dev` permanente.
- **Tiiny.host** → https://tiiny.host → arraste o `index.html` → link na hora
  (no plano grátis o link pode expirar em alguns dias).

Depois de publicar, copie o link gerado e cole na variável `SITE_URL` dentro do
`index.html` (seção DADOS) para o QR Code apontar para o site de verdade.

## 📁 Arquivos
```
site/
├─ index.html   → o site INTEIRO (página + visual + conteúdo, tudo aqui)
└─ LEIA-ME.md   → estas instruções
```
