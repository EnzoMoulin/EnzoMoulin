<div align="center">

<img src="assets/banner.png" alt="Enzo Dadalto Moulin — desenvolvedor full stack júnior: PHP, Laravel, Python, JavaScript e SQL. Vitória, ES." width="100%">

**Buscando a primeira vaga como júnior — CLT ou PJ —** em back-end, front-end ou full stack.<br>
Remota, híbrida ou presencial na Grande Vitória/ES. Também aberto a **freelas**.

[Demo do diretório](https://diretorio-contatos-v2.onrender.com) · [LinkedIn](https://www.linkedin.com/in/enzodadaltomoulin) · [E-mail](mailto:dadaltoenzo@gmail.com)

[**Roadmap**](https://github.com/users/EnzoMoulin/projects/3) · o que está aberto e o que já foi entregue, na v2 e na v3

</div>

Dois anos de estágio no TJES (09/2024–09/2026), os últimos cinco meses no Laboratório de Inovação e
IA, onde concebi e desenvolvi, em dupla, o MVP do diretório institucional de contatos: **1.807
contatos em 69 comarcas e na Sede**. O produto evoluiu em fases — Google Apps Script, Python e
Laravel — e é o eixo deste perfil.

## Diretório de Contatos

Reúne telefones, e-mails, WhatsApp e ramais de fóruns e unidades numa consulta só: busca por nome,
setor ou ramal, mapa do estado, impressão em A4 e uma área de gestão em que cada pessoa edita só a
parte que lhe cabe. Tudo isso funciona na v2; a v3 refaz o produto em Laravel e já tem o mapa
municipal como entrada, com pinos de fórum e da Sede, a consulta por comarca, local e contato, a
busca global paginada por tipo — também por endereço e CEP, com sugestões ao vivo e buscas
recentes —, os favoritos, a ficha A4 do local e a folha A4 da comarca com recorte por canal, os
telefones úteis no rail e o "Perto de mim" por CEP ou GPS, além da API de leitura. A edição por
escopo está modelada e testada, ainda sem tela.
Um produto só, em fases: os repositórios ficam separados porque a stack muda, e a v2
continua pública como evidência.

| Fase | Stack | O que entrega | Estado |
|:--|:--|:--|:--|
| **[v3](https://github.com/EnzoMoulin/diretorio-contatos-v3)** | Laravel 13 · Blade · Alpine · PostgreSQL | consulta pública com mapa municipal protagonista (pinos, Sede e zoom), comarca, local e ficha do contato, busca global paginada por tipo (inclusive endereço/CEP, com sugestões e recentes), favoritos, ficha A4 do local e folha A4 da comarca com recorte por canal, telefones úteis no rail e "Perto de mim" por CEP/GPS; API REST no formato da v2 | em desenvolvimento — falta o deploy ([#92](https://github.com/EnzoMoulin/diretorio-contatos-v3/issues/92)) |
| **[v2](https://github.com/EnzoMoulin/diretorio-contatos-v2)** | Python stdlib · SQLite | APIs REST, login Google, 102 testes e fumaça de navegador no CI | no ar · [demo](https://diretorio-contatos-v2.onrender.com) |
| **v1** | Apps Script · Sheets | MVP original, espelho sanitizado e congelado | privado (código institucional) |

<div align="center">
  <a href="https://github.com/EnzoMoulin/diretorio-contatos-v2">
    <img src="assets/produto-v2.gif" alt="Painel do demo da v2: dashboard com os números do diretório, fila de solicitações de acesso e registro de alterações, logado como demo-admin" width="720">
  </a>
  <br>
  <sub>Fase 2 (v2), painel em modo demonstração: dashboard da base inteira, fila de solicitações de acesso e registro de alterações, sem senha.</sub>
  <br>
  &nbsp;
</div>

**v3** é a versão atual, ainda em desenvolvimento: um só app Laravel serve as telas (Blade) e a API
(JSON). O CI roda Pest, Pint, Larastan e testes de acessibilidade (axe-core, critérios AA) em todo PR; a
pedido, outro job compara a API da v3 com o contrato da v2 com `--exigir-completo`; as duas lacunas
que restam estão declaradas em `docs/paridade-contrato-v2.md`, não escondidas. A consulta pública
fechou — mapa, comarca, local, contato, busca global, favoritos, ficha A4 do local, folha A4 da
comarca com recorte por canal, telefones úteis no rail e "Perto de mim" por CEP/GPS —, e o que
falta é o deploy no Render
([#92](https://github.com/EnzoMoulin/diretorio-contatos-v3/issues/92)) e o backoffice, adiado.
Para revisar código, os pontos de entrada estão na seção
[`O que olhar no código`](https://github.com/EnzoMoulin/diretorio-contatos-v3#o-que-olhar-no-código).

**v2** é a reescrita em Python só com a biblioteca padrão, sem frameworks. Está no ar em
[diretorio-contatos-v2.onrender.com](https://diretorio-contatos-v2.onrender.com), em modo somente leitura; no plano free o serviço
dorme após 15 minutos sem acesso, e o primeiro clique leva cerca de um minuto. Para ver o painel, a
entrada **Acesso administrativo** fica no rodapé da barra lateral da consulta e leva aos dois perfis de
demonstração (administrador e gestor), sem senha.

**v1** é o MVP que deu origem a tudo, feito durante o estágio; o estudo de caso das três fases está no
[README da v2](https://github.com/EnzoMoulin/diretorio-contatos-v2#estudo-de-caso-v1--v2--v3).

## Será que é golpe?

**Segundo produto** — quiz educativo sobre golpes digitais em HTML, CSS e JavaScript sem dependências,
[publicado no GitHub Pages](https://enzomoulin.github.io/sera-golpe/)
([código](https://github.com/EnzoMoulin/sera-golpe)). Atividade extensionista do curso de ADS (Gran),
pensada para aplicação remota e assíncrona.

<div align="center">
  <a href="https://enzomoulin.github.io/sera-golpe/">
    <img src="assets/sera-golpe.gif" alt="Trecho do quiz Será que é golpe?: a tela inicial, a Situação 1 aberta e o retorno de resposta correta" width="720">
  </a>
</div>

## Stack

<p>
  <img alt="PHP" src="https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white">
  <img alt="Laravel" src="https://img.shields.io/badge/Laravel-FF2D20?style=flat-square&logo=laravel&logoColor=white">
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white">
  <img alt="SQLite" src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white">
  <img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white">
</p>

No diretório de contatos: testes em todo PR nas duas versões, acessibilidade da v3 medida com axe-core
(critérios AA) e conferência do contrato da API entre as fases.
Nenhum dado real nos repositórios públicos: os demos usam base fictícia e mascarada.

---

**Contato** · [LinkedIn](https://www.linkedin.com/in/enzodadaltomoulin) ·
[dadaltoenzo@gmail.com](mailto:dadaltoenzo@gmail.com)
