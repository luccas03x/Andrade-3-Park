<h1 align="center">Andrade 3 Park</h1>
<p align="center"><i>Site institucional desenvolvido pela Alloy</i></p>

<p align="center">
  <img src="img/banner-andrade-3-park.jpg" alt="Banner do Andrade 3 Park" width="100%">
</p>

<p align="center">
  <a href="https://luccas03x.github.io/Andrade-3-Park/"><b>🔗 Ver o site no ar</b></a>
</p>

---

## 📌 Sobre o projeto

Este site faz parte do **TCC do Técnico em Informática** (Educandário Santa Rita de Cássia, 2020). No TCC, nosso grupo criou a **[Alloy](https://github.com/luccas03x/Alloy)**, uma empresa fictícia que fazia sites para outras empresas. Para mostrar os serviços da Alloy funcionando, desenvolvemos sites para clientes, e este é um deles.

O **Andrade 3 Park** é um estacionamento de verdade, da minha família, na Lapa de Baixo, em São Paulo. Ele foi inaugurado em 2017 num terreno de cerca de 1.700 m² onde antes havia uma vila de casas antigas, numa região com pouca vaga para estacionar.

O site é uma landing page de uma página só, com estas seções:

- **Equipe:** as pessoas que cuidam do estacionamento
- **Sobre:** história, endereço, horário de funcionamento e fotos da entrada, das vagas e dos fundos
- **Preço:** tabelas de valores por tempo para pagamento em dinheiro, crédito e débito
- **Contato:** horário, endereço, telefone e e-mail

> ⚠️ **Projeto de 2020, mantido como registro.** O código foi preservado como estava na entrega do TCC para mostrar o ponto de partida da minha evolução.

## 🛠️ Tecnologias

- HTML5 e CSS3
- [W3.CSS](https://www.w3schools.com/w3css/) com o tema *Black* (grid, navbar, cards e tabelas de preço)
- Font Awesome 4 (ícones)

O layout partiu do template *Band* da [W3Schools Spaces](https://spaces.w3schools.com/) e foi adaptado com a identidade visual amarela e preta do estacionamento.

## 👤 Minha participação

Eu fiquei com a **programação** do site:

- Adaptação do template para a estrutura e o conteúdo do Andrade 3 Park
- Navbar fixa com links para cada seção da página
- Seção da equipe com fotos circulares e cards com as fotos do estacionamento
- Tabelas de preço separadas por forma de pagamento

## 💭 O que eu faria diferente hoje

Olhando para este código alguns anos depois, eu mudaria:

- **Banner responsivo:** a imagem tem `width: 100%` e `height: 750px` fixos, então ela fica esticada em telas largas e achatada no celular. Hoje eu usaria `height: auto` (ou `object-fit: cover`) e uma imagem na resolução certa.
- **Menu do celular funcionando:** o botão ☰ chama um elemento `navDemo` que não existe, e as funções `w3_open` e `w3_close` procuram uma `mySidebar` que também não existe. Resultado: no celular os links das seções somem e o menu não abre.
- **Limpeza do template:** sobrou o link para um `css/estilo.css` que não está no projeto, `<li>` vazios no fim das tabelas de preço e o comentário `<!-- colocar ir pro top -->` de uma função que ficou para depois.
- **HTML semântico e acessível:** colocar o `<!DOCTYPE html>`, usar `<header>`, `<nav>`, `<section>` e `<footer>` em vez de `<div>` e `<center>`, usar `<p>` para os textos em vez de `<h4>`, colocar `alt` nas imagens e trocar o `align="justify"` por CSS.
- **Informações consistentes:** o telefone do site é diferente do que aparece no banner, e o nome da rua está escrito "Siemes" em vez de "Siemens".
- **Contato funcional:** links clicáveis para o WhatsApp, o e-mail (`mailto:`) e o Instagram, e um mapa do Google Maps com o endereço.
- **Organização dos arquivos:** nomes sem espaços e acentos, remoção das imagens que não são usadas (`banner.jpg` e `banner 2.jpg` a `banner 5.jpg`) e imagens otimizadas.

## 👥 Equipe

| Integrante | Função |
|---|---|
| Emyle Nogueira | Documentação |
| Gustavo Henrique | Programação |
| Luccas Alberto | Programação |
| Marco Aurélio | Design |
