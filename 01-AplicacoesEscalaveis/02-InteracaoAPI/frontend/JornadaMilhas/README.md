# Angular: componentização, formulários e interação com APIs - Angular 16 | JornadaMilhas

> Projeto de estudos desenvolvido durante o curso **Angular: componentização, formulários e interação com APIs**, focado na integração do frontend **JornadaMilhas** com uma API backend real utilizando serviços, injeção de dependências e formulários reativos.

---

## O que foi estudado

### Aula 1 – Serviços e injeção de dependência
> Objetivo: Configurar a API backend do projeto, estruturar ambientes environments e criar o serviço e componente de promoções para consumir dados via HttpClient.
	
- Comandos do Angular CLI usados:	
  ``` 
  - ng serve --open	
  - ng g s core/servicos/promocao
  - ng generate environments
  - ng g c pages/home/promocoes
  
  - Comandos de ambiente e Backend:
    - npm install -g @angular/cli@16.0.0
    - npm i
    - git clone https://github.com/alura-cursos/jornada-milhas-api.git	
    - npm i na pasta da API
    - npm run start:dev para subir o servidor em http://localhost:8080
  ```

- O que foi feito:
  - Utilização do projeto `JornadaMilhas` do curso anterior como base;
  - Clone e inicialização da API backend `(jornada-milhas-api)` rodando na porta `8080` com documentação Swagger em `http://localhost:8080/api`;
  - Criação dos arquivos de configuração de ambiente `environments` definindo a `apiUrl: 'http://localhost:8080'`;
  - Geração do serviço `promocao.service` na pasta `core/servicos` para centralizar a comunicação com a API;
  - Geração do componente `promocoes` dentro de `pages/home` para organizar a listagem dos cards.  
			
- Conceitos apresentados:
  - `providedIn 'root'`: configuração no decorador `@Injectable` que disponibiliza uma única instância do serviço para toda a aplicação (Singleton), sem precisar registrá-lo manualmente em módulos.
  - `HttpClient`: serviço nativo do Angular utilizado para realizar `requisições HTTP` e consumir APIs externas.
  - `Environments`: arquivos de configuração usados para separar variáveis entre ambientes (como desenvolvimento e produção), evitando deixar URLs de API fixas no código.
---

### Aula 2 – Formulário controlado
> Objetivo: Centralizar o estado do formulário de busca em um serviço e criar o serviço de estados brasileiros com cache de requisições.

- Comandos do Angular CLI usados:	
  ```
  - ng g s core/services/form-busca
  - ng g s core/services/unidade-federativa
  ```

- O que foi feito:
  - Criação do serviço `form-busca` para centralizar e controlar o formulário de busca de passagens aéreas;
  - Injeção do serviço `form-busca` no componente `form-busca` e controle do campo `somenteIda` (incluindo exibição condicional de ícone no template);
  - Criação do serviço `unidade-federativa` para buscar os estados brasileiros.

- Conceitos apresentados:
  - `FormGroup`: estrutura usada para agrupar controles de formulário `FormControl` e gerenciar valores e validações de forma centralizada.
  - `ReactiveFormsModule`: módulo do Angular necessário para trabalhar com formulários reativos: `FormGroup, FormControl, diretivas reativas`.
  - `shareReplay`: operador do `RxJS` que compartilha a execução de um `Observable` e mantém em cache o último valor emitido para novos inscritos, evitando chamadas repetidas à API.
---

### Aula 3 – Dropdown de origem e destino
> Objetivo: Criar um componente de autocomplete para seleção de estados (UF) conectado à API e estruturar a seção de depoimentos consumindo dados externos.

- Comandos do Angular CLI usados:	
  ```
  - ng g c shared/form-busca/dropdown-uf
  - ng g s core/services/depoimento
  - ng g c pages/home/depoimentos
  ```

- O que foi feito:
  - Criação do componente `dropdown-uf` com funcionalidade de autocomplete para origem e destino;
  - Definição de propriedades de entrada `@Input` no componente para reutilização e configuração;
  - Integração de componentes do `Angular Material` com dados vindos da API;
  - Criação do serviço `depoimento` e do componente `depoimentos`, refatorando o `card-depoimento` para exibir os dados dinâmicos.

- Conceitos apresentados:
  - `MatAutocompleteModule`: módulo do Angular Material que adiciona sugestões filtradas dinamicamente conforme o usuário digita em um campo de texto.
  - `@Input`: mecanismo do Angular para passar dados de um componente pai para um componente filho, tornando-o configurável e reutilizável.
---

### Aula 4 – Controlando a modal
> Objetivo: Centralizar a abertura da modal no serviço, controlar os chips de tipo de passagem e gerar a descrição dinâmica de passageiros selecionados.

- O que foi feito:
  - Centralização do controle de abertura da modal através do serviço;
  - Controle de formulário para os chips de tipo de passagem `Econômica x Executiva`;
  - Implementação do método `getDescricaoPassageiros()` para montar dinamicamente o texto conforme a quantidade selecionada (passageiros, crianças e bebês).

- Conceitos apresentados:
  - `Interpolação de strings (${...})`: recurso de template literals do JavaScript/TypeScript para inserir variáveis e expressões dentro de textos de forma legível.
  - `Operador ternário (? :)`: forma curta de escrever uma condição `if/else` em uma única linha, útil para escolher valores ou textos com base em uma condição.
  - `Optional chaining (?.)`: operador seguro que acessa propriedades ou métodos de um objeto apenas se ele não for `null ou undefined`, evitando erros em tempo de execução.
---

### Aula 5 – Ajustes finais
> Objetivo: Criar um componente personalizado de seletor de passageiros integrado ao Angular Forms e concluir os ajustes de exibição e campos do formulário.

- Comandos do Angular CLI usados:	
  ```
  - ng g c shared/seletor-passageiro
  ```

- O que foi feito:
  - Criação do componente `seletor-passageiro` na pasta shared;
  - Implementação da interface `ControlValueAccessor` e registro do provider `NG_VALUE_ACCESSOR` com `forwardRef`;
  - Criação das funções de incrementar e decrementar no componente;
  - Integração do seletor personalizado aos formulários do Angular;
  - Ajustes finais na exibição da quantidade de passageiros, tipo de passagem e alteração de origem e destino.

- Conceitos apresentados:
  - `ControlValueAccessor`: interface do Angular que permite conectar um componente customizado ao Angular Forms `FormControl/formControlName`, sincronizando valor, estado desabilitado e eventos de alteração/toque.
  - `Provider NG_VALUE_ACCESSOR com forwardRef`: registro que informa ao Angular que o componente atua como um controle de formulário, usando `forwardRef` para referenciar a classe do componente antes de sua declaração completa.
---

## Preview do projeto
<p align="center">	<
  <img src="./src/assets/JornadaMilhasAPI.gif" alt="Demonstração JornadaMilhas API" width="50%"/>
</p>

## Tecnologias
- [Angular 16.0.0](https://angular.dev/)
- Typescript
- HTML / SCSS
- Node.js v18.18.2
- RxJs
- [Figma](https://www.figma.com/design/SI696t31Q9zlsXKttCoqKP/Angular--Desenvolva-Aplica%C3%A7%C3%B5es-Escal%C3%A1veis-%7C-Jornada-Milhas?node-id=4-6408)
- [Angular Material](https://material.angular.dev/components/categories)

## Como executar e testar a API
```
# 1. Instalar dependências do frontend
- npm install

# 2. Subir o backend (na pasta jornada-milhas-api)
- npm run start:dev

# 3. Em outro terminal, rodar a aplicação Angular
- ng serve

- Acesse no navegador: http://localhost:4200
```

- Com os serviços em execução, acesse o Swagger em http://localhost:8080/api para consultar os endpoints da API
---

## Anotações importantes
- A API backend precisa estar rodando `npm run start:dev na pasta jornada-milhas-api` antes de iniciar o frontend para que as requisições funcionem.
- A documentação interativa dos endpoints da API pode ser consultada no Swagger pelo endereço `http://localhost:8080/api` enquanto o servidor estiver ativo.
- Centralizar a URL da API nos arquivos de `environments` facilita trocar o endereço do servidor no futuro sem precisar alterar cada serviço manualmente.
- No serviço de `UnidadeFederativa`, o método `listar()` utiliza a variável `cache$` para armazenar um `Observable` de `UnidadeFederativa[]` com `shareReplay`, evitando novas requisições HTTP desnecessárias para a lista de estados.
- Centralizar o `FormGroup` em um serviço facilita compartilhar e manipular o estado do formulário entre diferentes componentes da aplicação.
- Reaproveitar o `dropdown-uf` para origem e destino evita duplicar lógica de autocomplete e permite filtrar os estados a partir do cache carregado no serviço de unidades federativas.
- Refatorar `card-depoimento` para receber dados via componente/serviço mantém a interface desacoplada da origem dos dados da API.
- Mover a lógica de abertura da modal para o serviço evita espalhar chamadas do `MatDialog` por vários componentes.
- Usar `optional chaining (?.)` ao ler controles ou valores do formulário protege a aplicação caso algum campo ainda não esteja inicializado ou preenchido.
- Montar a descrição de passageiros em um método dedicado (`getDescricaoPassageiros()`) mantém o template limpo e facilita ajustar regras de plural ou formatação em um único lugar.
- Implementar `ControlValueAccessor` permite tratar o `seletor-passageiro` como um controle nativo de formulário, mantendo o código do modal e do serviço mais limpo.
- O uso de `forwardRef` no `NG_VALUE_ACCESSOR` resolve a referência circular de ordem de declaração entre o provider e a classe do componente no TypeScript.
- Revisar os detalhes finais de exibição (passageiros, tipo de passagem, origem e destino) garante que todo o fluxo de busca fique consistente ponta a ponta.
