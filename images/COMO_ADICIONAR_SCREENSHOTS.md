# Como adicionar screenshots dos projetos

Cada projeto pode ter uma ou mais imagens. Enquanto não houver imagem, o card
mostra uma **capa colorida gerada automaticamente** com o nome do projeto — ou
seja, o portfólio já funciona bonito sem nenhuma imagem.

## Para adicionar imagens

1. Coloque os arquivos (PNG/JPG) nesta pasta: `public/images/`.
   Ex.: `public/images/sevet-dashboard-1.png`

2. Abra `app/lib/projects.ts`, encontre o projeto e preencha o array `images`:

   ```ts
   images: ["/images/sevet-dashboard-1.png", "/images/sevet-dashboard-2.png"],
   ```

   - A **1ª imagem** vira a capa do card e do topo do modal.
   - As **demais** aparecem como galeria dentro do modal.

3. Pronto. Não precisa mexer em mais nada.

## Dica
Para os projetos internos da Sevet, capriche em prints que **não exponham dados
sensíveis** (borre números/nomes reais se precisar). Diagramas de arquitetura
também ficam ótimos como "imagem" do projeto.
