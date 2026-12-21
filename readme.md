# Laravel — Pós-Graduação

Trabalho da disciplina **Programação PHP com Framework Laravel**, do curso de
Pós-Graduação em Desenvolvimento Web e Dispositivos Móveis (projeto de estudo,
entrega prevista em 01/10/2019).

É um site de posts com painel administrativo: os posts cadastrados no painel
são exibidos na home do site, organizados por categoria, com destaques e busca.

> **Status:** projeto acadêmico arquivado, mantido como registro de estudo.
> Não está em produção e não recebe manutenção ativa.

> ⚠️ **Versões antigas e inseguras:** o projeto usa **Laravel 5.8** e
> **PHP ^7.1.3**, ambos fora de suporte há anos e sem correções de segurança.
> As dependências de front-end (Laravel Mix 4, Vue 2, Bootstrap 4, axios 0.18,
> jQuery 3.2) também estão desatualizadas. **Não exponha esta aplicação na
> internet nem a use como base para um sistema real** sem antes migrar para
> versões suportadas (o Laravel atual exige PHP 8.2+ e a migração a partir da
> 5.8 é um trabalho grande, com várias etapas intermediárias). Rode apenas em
> ambiente local/isolado, para estudo.

## O que o projeto faz

### Site público

| Rota | Descrição |
| --- | --- |
| `GET /` e `GET /home` | Home: posts em destaque (até 3, `featured = 1`), demais posts e menu de categorias |
| `GET /?pg={id}` | Home filtrada pelos posts de uma categoria |
| `GET /?pesquisar={termo}` | Home filtrada por busca no título do post |
| `GET /empresa` | Página institucional |
| `GET /contato` | Página de contato |

### Autenticação

Rotas padrão do Laravel 5.8 (`Auth::routes()`), com telas próprias em
`resources/views/auth/`: login, registro, recuperação/redefinição de senha e
verificação de e-mail.

### Painel administrativo (requer login)

Prefixo `/painel`, protegido pelo middleware `auth`:

| Rota | Descrição |
| --- | --- |
| `GET /painel` e `GET /painel/home` | Página inicial do painel |
| `/painel/usuarios` | CRUD completo de usuários (resource) + `ANY /painel/usuarios/pesquisar` (busca por nome/e-mail) |
| `/painel/categorias` | CRUD completo de categorias (resource) + `ANY /painel/categorias/pesquisar` (busca por nome/descrição) |
| `/painel/posts` | CRUD completo de posts (resource) + `ANY /painel/posts/pesquisar` (busca por título/descrição) |

Detalhes de implementação:

- Categorias e posts usam um controller genérico otimizado,
  `App\Http\Controllers\Painel\StandardController` (listagem paginada de 15 em
  15, validação pelas `rules()` do model, upload de imagem, flags
  `status`/`featured` e `user_id` preenchido com o usuário logado ao criar um
  post). Usuários têm controller próprio (`UserController`), com senha
  criptografada via `bcrypt`.
- Models: `App\User` (com campos sociais: facebook, twitter, github, site,
  biografia e imagem), `App\Models\Category` e `App\Models\Post`. As regras de
  validação ficam nos próprios models, no método `rules()`.
- Banco de dados (migrations em `database/migrations/`): `users`,
  `password_resets`, `categories` e `posts` (posts com chaves estrangeiras para
  usuário e categoria, data/hora, imagem, flag de destaque e status
  `A` = ativo / `R` = rascunho).
- API: apenas a rota padrão `GET /api/user` (middleware `auth:api`), que
  retorna o usuário autenticado.
- Testes: somente os exemplos padrão do Laravel (`tests/Feature` e
  `tests/Unit`), sem cobertura das funcionalidades do projeto.

## Stack

- **Back-end:** PHP ^7.1.3, Laravel 5.8 (`laravel/framework 5.8.*`),
  `fideloper/proxy`, `laravel/tinker`; dev: PHPUnit 7.5, Faker, Mockery,
  Whoops, Collision.
- **Front-end:** Laravel Mix 4 (Webpack), Vue 2, Bootstrap 4, jQuery, axios
  0.18, lodash, Popper.js, Sass. Os assets são compilados de
  `resources/js/app.js` e `resources/sass/app.scss` para `public/js` e
  `public/css` (ver `webpack.mix.js`). Não há `package-lock.json` versionado.
- **Banco:** MySQL por padrão (`.env.example`); cache/sessão em arquivo e fila
  síncrona, como no esqueleto padrão da época.

## Como rodar (ambiente local de estudo)

Pré-requisitos: PHP 7.1–7.3 (a linha compatível com o Laravel 5.8), Composer,
MySQL e Node/npm da época do projeto para compilar os assets. Versões atuais
de PHP/Node provavelmente **não** instalam nem executam este código sem
ajustes.

```bash
# 1. Dependências PHP
composer install

# 2. Ambiente
cp .env.example .env
php artisan key:generate
# ajuste DB_DATABASE, DB_USERNAME e DB_PASSWORD no .env

# 3. Banco de dados
php artisan migrate
php artisan db:seed   # opcional: cria usuários de exemplo (veja o aviso abaixo)

# 4. Assets (opcional, se for recompilar o front-end)
npm install
npm run dev

# 5. Servidor local
php artisan serve
```

Depois acesse `http://localhost:8000` (site) e
`http://localhost:8000/painel` (painel, após login/registro).

> ⚠️ O seeder (`database/seeds/UsersTableSeeder.php`) cria usuários de exemplo
> com senhas fracas e conhecidas. Use-o só localmente, troque as senhas ou
> remova esses usuários, e nunca rode esse seed em um ambiente acessível a
> terceiros.

## Estrutura

```text
app/
  Http/Controllers/
    Auth/            # login, registro, senhas, verificação
    Painel/          # Home, User, Category, Post e StandardController (CRUD genérico)
    Site/            # SiteController (home, empresa, contato)
  Models/            # Category e Post
  User.php
database/
  migrations/        # users, password_resets, categories, posts
  seeds/             # DatabaseSeeder -> UsersTableSeeder
  factories/         # UserFactory
resources/
  views/
    auth/            # telas de login/registro/senha
    painel/          # dashboard e módulos (usuarios, categorias, posts)
    site/            # home, páginas empresa/contato e template
    layouts/, errors/
  js/, sass/         # fontes dos assets (Laravel Mix)
routes/
  web.php            # site, Auth::routes() e painel
  api.php            # GET /api/user
tests/               # apenas os testes de exemplo do Laravel
```

## Sobre atualização de dependências

Esta revisão (2026) avaliou atualizar as dependências e concluiu que **não é
viável fazer isso com segurança neste repositório como ele está**:

- Subir o Laravel da 5.8 para uma versão atual exige PHP 8.2+ e atravessar
  várias versões maiores do framework (mudanças em autenticação, factories/
  seeders, rotas, Mix → Vite etc.). É uma migração, não um `composer update`.
- Atualizar só o front-end (Mix 4 → versão atual, Vue 2 → 3, Bootstrap 4 → 5,
  axios 0.18 → atual) também quebra a compilação sem reescrever a configuração
  e parte das views, e não traria ganho real para um projeto arquivado.
- Por isso, `composer.json`/`composer.lock` e `package.json` foram mantidos
  intactos, apenas documentando o estado real do projeto. Se um dia houver
  interesse em revivê-lo, o caminho recomendado é criar um projeto Laravel
  novo e portar models, migrations, rotas e views, em vez de atualizar este
  no lugar.

## Contexto original da atividade

O enunciado pedia, a partir do projeto-base da disciplina:

- controller dos posts otimizado (`StandardController`);
- CRUD de posts usando o CRUD de categorias como modelo;
- personalização das telas de login e registro;
- integração do site com o dashboard (posts do painel exibidos na home).

A documentação da época é a do
[Laravel 5.8](https://laravel.com/docs/5.8).
