# Estrutura e Semântica do Documento (HTML)

## 1. Organização Hierárquica
A estrutura do documento foi planejada de cima para baixo, garantindo que cada seção tenha seu propósito bem definido. A hierarquia simplificada do código segue este modelo:

* **`<!DOCTYPE html>`:** Define o padrão HTML5 moderno.
* **`<head>`:** Metadados, links de fontes e CSS.
* **`<body>`:**
    * **`<header>`:** Contém a Logo e a Navegação (`<nav>`).
    * **`<section id="home">`:** Carrossel principal (Hero Section).
    * **`<section id="equipe">`:** Grid com os membros.
    * **`<section id="mvv">`:** Missão, Visão e Valores.
    * **`<section id="contato">`:** Formulário e redes sociais.
    * **`<footer>`:** Direitos autorais e links finais.

## 2. Navegação por Âncoras (Smooth Scroll)
Utilizamos o sistema de **IDs** nas tags `<section>` para criar a navegação interna.
* No menu, o link `<a href="#equipe">` se conecta diretamente ao `<section id="equipe">`.
* Isso permite que o usuário navegue rapidamente para pontos específicos da Landing Page sem recarregar a página.

## 3. SEO e Acessibilidade
Preocupamo-nos com a leitura do código por robôs e leitores de tela:
* **Tags Alt:** Todas as imagens (`<img>`) possuem o atributo `alt` descrevendo o conteúdo (ex: "Logo da Codimbus"), essencial para acessibilidade visual.
* **ViewPort:** A meta tag `viewport` foi configurada para garantir que o site entenda a escala de telas de celulares (`width=device-width`).