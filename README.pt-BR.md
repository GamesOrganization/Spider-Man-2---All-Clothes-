# Guarda-Roupa Aranha

![Spider-Man 2 - All Clothes](imagens/social-preview-spider-man-2.png)

[English](README.md) | **Português (BR)**

Bloco de notas para dar nota aos trajes de **Marvel's Spider-Man 2**, separado entre **Peter Parker** e **Miles Morales**. Dá para jogar em dupla (ou em grupo) e comparar as notas de cada um.

> Projeto de fã, não oficial e sem fins lucrativos. Marvel's Spider-Man 2, os personagens e os trajes pertencem à Marvel, à Sony e à Insomniac Games.

## O que tem

- Uma aba para cada herói, com os trajes na ordem do menu do jogo e os nomes em português
- Cards que abrem ao clicar, mostrando a nota de cada pessoa
- Cor principal de cada traje (é a que conta na média) e as variações de cor (não contam na média)
- Cadastro de até 8 pessoas, com média geral e média de cada uma
- Busca, filtros (falta nota, favoritos, por atualização) e ordenação por nota
- Backup das notas em arquivo `.json`
- Site em português e inglês: abre no idioma do navegador e tem um botão para trocar

## Como usar

1. Baixe o projeto (botão verde **Code > Download ZIP**) e extraia
2. Abra o arquivo `index.html` no navegador (Chrome, Edge, Firefox...)
3. Abra **Pessoas e backup**, coloque o nome de quem vai avaliar e clique em **Adicionar pessoa** se precisar
4. Escolha Peter ou Miles, clique no traje e dê as notas de 0 a 10

Também funciona pelo GitHub Pages: em **Settings > Pages**, escolha a branch `main` e a pasta `/ (root)`.

## Onde as notas ficam salvas

As notas ficam salvas **só no navegador** que você usou. Se limpar os dados do site, trocar de navegador ou de computador, elas somem. Por isso:

- clique em **Baixar backup** de vez em quando e guarde o arquivo
- para voltar com as notas, abra **Pessoas e backup** e use **Restaurar backup**

## Imagens

As duas imagens das abas ficam na pasta `imagens/` (`peter.jpg` e `miles.jpg`). Se quiser trocar, coloque outra imagem com o mesmo nome. Se quiser tirar, apague as duas e remova as tags `<img>` do `index.html`.

## Avisos

- Os nomes em português são os do próprio jogo e os em inglês são os originais. As cores das variações foram reunidas de guias e do jogo. Alguns podem estar errados ou fora de ordem. Se achar um erro, abra uma issue ou um pull request.
- As variações do Novo Jogo+ (Traje Preto, Simbionte e Antivenom do Peter) aparecem pelo Nível Supremo que as libera, porque os nomes das cores não foram conferidos.
- Trajes lançados em atualizações futuras do jogo precisam ser adicionados à mão na lista do `index.html`.

## Tecnologias

HTML, CSS e JavaScript puros, em um único arquivo. Não precisa instalar nada.

## Direitos e uso

Este é um projeto de fã, feito por diversão e para uso pessoal. Ele **não é oficial** e não tem ligação, aprovação ou patrocínio da Marvel, da Sony Interactive Entertainment ou da Insomniac Games.

- **Marvel's Spider-Man 2**, o Homem-Aranha, Peter Parker, Miles Morales, os nomes e o visual dos trajes e todos os personagens e elementos do jogo pertencem aos seus respectivos donos: Marvel, Sony Interactive Entertainment e Insomniac Games. Todos os direitos reservados a eles.
- As duas imagens da pasta `imagens/` são capturas de tela do jogo, tiradas pelo autor do projeto. A arte dos personagens continua sendo dos donos originais.
- O projeto não tem fins lucrativos e não vende nada. Não use este projeto, nem as imagens, para ganhar dinheiro ou para fingir que é um produto oficial.
- Se você é dono de algum direito e quer que algo seja removido, abra uma issue neste repositório que eu tiro o mais rápido possível.
- O código (HTML, CSS e JavaScript) está sob a licença MIT, descrita no arquivo `LICENSE`. Essa licença vale **só para o código**, e não dá nenhum direito sobre o jogo, os personagens, os trajes ou as imagens.
