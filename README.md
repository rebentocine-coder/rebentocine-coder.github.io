# Site da Rebento

## Publicar uma crítica
1. Abra o arquivo `MODELO-critica.md` e copie todo o conteúdo.
2. Entre na pasta `_posts` e clique em **Add file > Create new file**.
3. Dê o nome no formato `2027-01-15-nome-do-filme.md`: data, hífens, sem acentos nem espaços.
4. Cole o modelo, troque os textos entre aspas e escreva a crítica embaixo.
5. Clique em **Commit changes**. A página entra no ar em até 10 minutos.

Se usar aspas dentro de um título, escreva aspas simples: `"O 'novo' cinema"`.

## Pôr uma imagem na crítica
1. Entre na pasta `imagens` e use **Add file > Upload files**. Nome sem acentos nem espaços.
2. Na crítica, escreva o nome do arquivo em `capa`, por exemplo `capa: "filme.jpg"`.

## Onde mudar cada coisa
- Slogan, Instagram, Telegram, link de inscrição: `_config.yml`
- Texto da página Sobre: `sobre.md`
- Página do curso: `curso.md`
- Cores: primeiras linhas de `estilo.css`
- Logos: pasta `imagens` (`logo.svg`, `logo-creme.svg`, `simbolo.svg`, `icone.svg`)
- Fonte da marca: `fontes/Rebento.woff2`

## Formatar o texto da crítica
- `*itálico*`, `**negrito**`
- `## Subtítulo`
- `> Citação`
- `[texto do link](https://endereco.com)`

## Imagens das críticas e foto do Sobre
Envie para a pasta `imagens` com estes nomes exatos (`.jpg`, `.png` ou `.webp`). Elas aparecem sozinhas:
- `a-cronologia-da-agua`, `nosso-segredo`, `vicentina-pede-desculpas`, `se-eu-fosse-vivo`
- `iakima` (foto da página Sobre)

O crédito vai no arquivo da crítica, em `credito=""`.

## Versões em inglês
Ficam na pasta `ingles`.

## Curso escondido
Para a página do curso voltar, abra `curso.md` e troque `published: false` por `published: true`.
O link no menu, o bloco verde do início e a menção no Sobre voltam juntos.
