# ADVPL & MVC — Vídeos

Página com 28 aulas em vídeo de ADVPL e MVC (aulas 001 a 028, do canal
Terminal de Informação), reunidas por Otavio Salvatori em 2018 e
corrigidas em 2026.

- Busca de aulas no topo.
- Tela responsiva (PC, tablet e celular).
- O vídeo só carrega ao clicar na capa da aula.

## Por que a página precisa estar num site (ou servidor local)

O player incorporado do YouTube exige saber de qual página foi chamado
(cabeçalho `Referer`). Aberta direto do disco (`file://`), a página não
tem endereço web para informar e o YouTube mostra o erro 153. Publicada
em `https://` — ou servida localmente em `http://127.0.0.1` — os vídeos
tocam dentro da própria página. Aberta do disco, a página detecta isso
e abre a aula no YouTube em uma nova aba.

## Publicação

Site estático de um arquivo só: basta publicar `index.html` (e o
`.nojekyll`, no GitHub Pages) em qualquer hospedagem estática.
