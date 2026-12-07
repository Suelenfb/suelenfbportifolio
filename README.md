# Portfólio · Suelen Bueno

Landing page de portfólio de Suelen Bueno, desenvolvedora front-end de Santo André (SP). A página apresenta os serviços (sites, agentes de WhatsApp e sistemas sob medida), mostra projetos no ar e leva o visitante direto para o WhatsApp.

**Site no ar:** https://suelenfbportifolio.vercel.app/

## Seções da página

- **Hero:** proposta de valor e simulação de conversa de WhatsApp
- **O problema:** comparação "Hoje, sem estrutura" × "Depois, comigo"
- **Serviços:** site que vende, agente no WhatsApp e sistema sob medida
- **Projetos:** sites já publicados, com imagem da página e link para abrir
- **Como funciona:** três passos, do primeiro contato até a entrega
- **Quem sou:** apresentação e foto
- **Chamada final e rodapé:** botão de WhatsApp e contatos

## Projetos em destaque

| Projeto | Descrição | Link |
| --- | --- | --- |
| Coffee | Cafeteria em Santo André: história da marca, cardápio, avaliações e horários | https://cafe-sa.vercel.app/ |
| Studio Nails | Estúdio de unhas: serviços, contato e agendamento pelo WhatsApp | https://studionails-suelen1.vercel.app/ |

## Tecnologias

- HTML e CSS puros, em um único arquivo (`index.html`), sem build e sem dependências
- Fontes do Google Fonts: **Bricolage Grotesque** (títulos) e **Manrope** (textos)
- Hospedagem na **Vercel**

## Estrutura do repositório

```
.
├── index.html          # página inteira (HTML + CSS)
├── foto/
│   └── foto_perfil.webp
├── projetos/           # prints dos sites do bloco Projetos (a criar)
└── .vscode/
    └── settings.json   # porta do Live Server (5501)
```

## Como rodar localmente

1. Abra a pasta no VS Code.
2. Com a extensão **Live Server**, clique em "Go Live". A página abre na porta `5501`.

Também funciona abrindo o `index.html` direto no navegador.

## Como publicar

A Vercel publica sozinha a cada `git push` na branch principal.

```bash
git add .
git commit -m "descrição da alteração"
git push
```

## Identidade visual

| Uso | Cor |
| --- | --- |
| Destaque, botões e links | `#7c3aed` |
| Destaque claro (rótulos, ícones) | `#a855f7` |
| Hover dos botões | `#4c1d95` |
| Fundo das seções | `#1a1a1d` a `#2c2c31` |
| Cards | `#2a2a30` com borda `#3a3a40` |
| Texto principal | `#f5f3fa` |
| Texto secundário | `#b8b3c2` |

Os estilos ficam inline nos elementos, mais um bloco `<style>` no `<head>` com hover, animações e regras responsivas (ponto de quebra em 900px).

## Como adicionar um novo projeto

1. Tire um print da página inicial do site e salve em `projetos/`, por exemplo `projetos/meu-site.webp`.
2. No `index.html`, dentro da seção `<!-- PROJETOS -->`, copie um dos blocos `<article class="hv-card">`.
3. Troque o link (`href`, em dois lugares), o `src` e o `alt` da imagem, o título e a descrição.
4. Faça o commit e o push.

> No bloco Projetos, as imagens usam hoje uma captura automática (thum.io). Para ficar mais rápido e independente de terceiros, troque o `src` por um print salvo em `projetos/`.

## Contato

WhatsApp e e-mail estão no próprio site: https://suelenfbportifolio.vercel.app/
