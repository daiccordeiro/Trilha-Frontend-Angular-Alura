# Angular: componentização e design com Angular Material - Angular 16 | JornadaMilhas

> Projeto de estudos desenvolvido durante o curso **Angular: componentização, formulários e interação com APIs**, focado na integração do frontend **JornadaMilhas** com uma API backend real utilizando serviços, injeção de dependências e formulários reativos.

---

## O que foi estudado

### Aula 1 – Serviços e injeção de dependência
> Objetivo: Configurar a API backend do projeto, estruturar ambientes (`environments`) e criar o serviço e componente de promoções para consumir dados via `HttpClient`.
	
- Comandos do Angular CLI usados:	
  ```
  - npm install -g @angular/cli@16.0.0
  - npm i
  - ng serve --open	
 
  - Backend:
    - git clone https://github.com/alura-cursos/jornada-milhas-api.git	
	- npm i na pasta da API
	- npm run start:dev para subir o servidor em http://localhost:8080
	
  - ng g s core/servicos/promocao
  - ng generate environments
  - ng g c pages/home/promocoes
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
> Objetivo:

- Comandos do Angular CLI usados:	
  ```

  ```

- O que foi feito:
  - 
  - 
  -

- Conceitos apresentados:
  - 
  - 
  - 
---

### Aula 3 – Dropdown de origem e destino
> Objetivo:

- Comandos do Angular CLI usados:	
  ```

  ```

- O que foi feito:
  - 
  - 
  -

- Conceitos apresentados:
  - 
  - 
  - 
---

### Aula 4 – Controlando a modal
> Objetivo:

- Comandos do Angular CLI usados:	
  ```

  ```

- O que foi feito:
  - 
  - 
  -

- Conceitos apresentados:
  - 
  - 
  - 
---

### Aula 5 – Ajustes finais
> Objetivo:

- Comandos do Angular CLI usados:	
  ```

  ```

- O que foi feito:
  - 
  - 
  -

- Conceitos apresentados:
  - 
  - 
  - 
---

## Preview do projeto
<p align="center">
	<img src="./images/JornadaMilhas.gif" alt="Demonstração JornadaMilhas" width="100%"/>
</p>

## Tecnologias
- [Angular 16.0.0](https://angular.dev/)
- Typescript
- HTML / SCSS
- Node.js v18.18.2
<!--- [Figma](https://www.figma.com/design/PnbYDKjKLouCOAwY4GRxYv/Jornada-Milhas?node-id=0-1&p=f)
- [Angular Material](https://material.angular.dev/components/categories)-->

## Como executar
```
- npm install
- ng serve
- Acesse no navegador: http://localhost:4200
```
---

## Anotações importantes
- A API backend precisa estar rodando `npm run start:dev na pasta jornada-milhas-api` antes de iniciar o frontend para que as requisições funcionem.
- A documentação interativa dos endpoints da API pode ser consultada no Swagger pelo endereço `http://localhost:8080/api` enquanto o servidor estiver ativo.
- Centralizar a URL da API nos arquivos de `environments` facilita trocar o endereço do servidor no futuro sem precisar alterar cada serviço manualmente.
