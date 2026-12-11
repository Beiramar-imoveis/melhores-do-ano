# Melhores do Ano 2026 — Apuração ao vivo

Animação de apuração de votos em tempo real para a premiação **Melhores do Ano 2026 do Grupo Beiramar** (Beiramar 45 anos).

## O que tem aqui

- `index.html`: a página completa, com abertura, patrocinadores, apuração, suspense e revelação do vencedor.
- `assets/`: faixa de ilustrações e texturas de fundo.
- `fotos/`: fotos dos indicados, recortadas e ampliadas para a revelação.

## Fluxo da apresentação

1. **Abertura:** logo Beiramar 45 anos. Clique em **Iniciar apuração** (ou aperte Enter).
2. **Patrocinadores:** a tela fica 5 segundos e avança sozinha.
3. **Apuração:** escolha a categoria e aperte **espaço**. As barras disputam a liderança até chegar ao resultado real.
4. **Revelação:** "E o(a) vencedor(a) é…", seguido da foto, do nome e do confete.

## Atalhos

| Tecla | Ação |
| --- | --- |
| Espaço | Inicia a apuração |
| ← → | Troca de categoria (também pelas setas ‹ › ao lado do seletor e nas laterais da tela) |
| F | Tela cheia |
| H | Oculta ou mostra os botões |
| C | Abre "Configurar apuração" |
| R | Reinicia a categoria |

## Configuração dos votos

Em **Configurar apuração**, cada categoria recebe os votos de cada indicado e o vencedor. Os percentuais são calculados automaticamente. A animação só começa com os votos lançados e o vencedor informado, e o vencedor precisa estar entre os mais votados. Em caso de empate, o desempate é decidido pelos sócios e pela Diretoria.

**Importante:** fora do Claude (por exemplo, no GitHub Pages ou abrindo o arquivo direto), a página roda em **modo local**. Os votos e as fotos enviadas ficam salvos só no navegador em que foram lançados. Para a festa, lance os votos no mesmo computador e navegador que vai rodar o telão. A versão publicada no Claude sincroniza votos e fotos entre todos que têm acesso.

## Publicar no GitHub Pages

Em **Settings → Pages**, escolha a branch `main` e a pasta `/ (root)`.
