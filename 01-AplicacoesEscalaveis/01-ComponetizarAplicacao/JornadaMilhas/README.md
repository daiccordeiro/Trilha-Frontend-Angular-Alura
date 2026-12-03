# Angular: componentização e design com Angular Material - Angular 16 | JornadaMilhas

> Projeto de estudos desenvolvido durante o curso **Angular: Componentização e design com Angular Material**, focado na estruturação da aplicação, aplicando boas práticas de componentização, estilização com SCSS e componentes visuais do Angular Material.

---

## O que foi estudado

### Aula 1 – Iniciando a Jornada da Componetização
> Objetivo: Criar a estrutura inicial do projeto e estilizar componentes compartilhados utilizando Angular Material e SCSS.
	
- Comandos do Angular CLI usados:	
  ```	
  - ng new JornadaMilhas
  - ng g c shared/header
  - ng g c shared/footer
  - ng g c shared/banner
  - ng g c shared/card

  - ng add @angular/material
  ```

- O que foi feito:
  - Criação do projeto `JornadaMilhas` e instalação do `@angular/material`;
  - Geração dos componentes base na pasta shared: `header`, `footer`, `banner` e `card`;
  - Construção do cabeçalho com o `mat-toolbar` e botões estilizados com o `mat-button`;
			
- Conceitos apresentados:
  - `Angular Material`: Coleção de componentes visuais prontos (botões, menus, cards) mantida pelo próprio Angular.
  - `SCSS`: Uma extensão do CSS que permite colocar regras dentro de regras (aninhamento), evitando repetição de código.
  - `mat-toolbar`: Componente do Angular Material usado como barra de ferramentas ou cabeçalho da página.
  - `mat-button`: Diretiva do Angular Material que transforma um botão HTML comum em um botão estilizado.
---

### Aula 2 – Criando componentes reutilizáveis
> Objetivo: Construir componentes e containers flexíveis e reutilizáveis utilizando a diretiva `ng-content` e o Angular Material.

- Comandos do Angular CLI usados:	
  ```
  - ng g c shared/container	
  - ng g c shared/card-busca
  - ng g c shared/card-depoimento
  - ng g c pages/home
  ```

- O que foi feito:
  - Geração dos componentes de página `home` e de interface compartilhada: `container`, `card-busca`, `card-depoimento`;
  - Implementação de componentes com conteúdo flexível, como o `banner` e o `título` da página;
  - Um container flexível com a diretiva `ng-content`;
  - `Cards` reaproveitáveis com variação de estilos;
  - Card de busca utilizando o `mat-card` do Angular Material.

- Conceitos apresentados:
  - `ng-content` (Projeção de Conteúdo): Funciona como um "espaço reservado" para encaixar qualquer HTML ou outro componente vindo de fora.
  - `Componentes Reutilizáveis`: Peças visuais genéricas que você cria uma única vez e reaproveita em várias telas mudando apenas o conteúdo.
  - `mat-card`: Um modelo pronto de cartão visual do Angular Material usado para organizar informações e botões em um único bloco.
---

### Aula 3 – Criando o formulário de busca
> Objetivo: Montar o formulário de busca de passagens com campos de origem, destino, datas e seletores visuais usando Angular Material.

- Comandos do Angular CLI usados:
  ```
  - ng g c shared/form-busca
  ```

- O que foi feito:	
  - Criação do componente `form-busca` na pasta shared;
  - Estruturação dos campos de origem e destino do JornadaMilhas;
  - Uso de `mat-button-toggle` e `chips` para seleção de opções e filtros visuais;
  - Adição de campos de data com o `datepicker` do Angular Material;
  - Importação dos módulos do Angular Material (`MatButtonToggleModule`, `MatIconModule`, `MatChipsModule`, `MatFormFieldModule`, `MatInputModule`, `MatDatepickerModule`).

- Conceitos apresentados:
  - `mat-button-toggle`: componente do Angular Material que cria botões de alternância, permitindo ligar ou desligar estados (ativo/inativo).
  - `mat-icon` com `matPrefix` e `matSuffix`: diretivas para posicionar ícones no início (matPrefix) ou no fim (matSuffix) de um campo de entrada.
  - `datepicker`: componente de calendário do Angular Material para escolher datas de forma visual e padronizada.	
---

### Aula 4 – Criando o modal
> Objetivo: Construir uma janela modal para seleção de passageiros e classes utilizando o MatDialog e botões reutilizáveis.

- Comandos do Angular CLI usados:
  ```
  - ng g c shared/modal
  - ng g c shared/botao-controle
  ```

- O que foi feito:
  - Criação do componente `modal` utilizando o `MatDialog` do Angular Material;
  - Configuração da lógica para abrir o modal a partir do formulário de busca;
  - Criação do componente `botao-controle` para padronizar os botões de aumentar (+) e diminuir (-) passageiros;
  - Redução de código repetido através do reaproveitamento de componentes no template do modal.

- Conceitos apresentados:
  - `MatDialog`: serviço do Angular Material usado para abrir janelas flutuantes (modais) por cima da tela principal.
  - `Componentização de Controles`: isolamento de elementos repetitivos (como botões de incremento/decremento) em um componente próprio para facilitar a manutenção.
---

## Preview do projeto
<p align="center">
	<img src="./images/JornadaMilhas.gif" alt="Demonstração JornadaMilhas" width="100%"/>
</p>
<!--<img src="./Print-JornadaMilhas.png" alt="Tela JornadaMilhas" width="500"/>-->

## Tecnologias
- [Angular 16.0.0](https://angular.dev/)
- Typescript
- HTML / SCSS
- Node.js v18.18.2
- [Figma](https://www.figma.com/design/PnbYDKjKLouCOAwY4GRxYv/Jornada-Milhas?node-id=0-1&p=f)
- [Angular Material](https://material.angular.dev/components/categories)

## Como executar
```
- npm install
- ng serve
- Acesse no navegador: http://localhost:4200
```
---

## Anotações importantes
- Separar componentes genéricos na pasta `shared` facilita o reaproveitamento e mantém a arquitetura clara.
- Projetar conteúdo com `ng-content` permite criar containers e cards flexíveis sem engessar o componente.
- Importar apenas os módulos específicos do `Angular Material` necessários mantém o projeto organizado e evita excessos.
- Usar `matPrefix` e `matSuffix` melhora a leitura visual dos campos (como ícones de origem, destino ou calendário).
- O componente `form-busca` na pasta shared já fica pronto para ser reaproveitado onde o fluxo de busca for necessário.
- O `MatDialog` permite carregar qualquer componente Angular dentro de uma janela modal, mantendo a lógica isolada e limpa.
- Criar o componente `botao-controle` evita duplicar a estrutura e o estilo dos botões de + e - para cada categoria de passageiro (adultos, crianças, bebês).
- Usar o protótipo no `Figma` como guia ajuda a manter espaçamentos, ícones e estados visuais consistentes.
