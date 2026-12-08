# **Tecnologia para BackEnd (PHP 8.2+ / Laravel 12.x)**

## Condições de Conclusão

Para adaptar o **Spec-Driven Development (SDD)** especificamente ao ecossistema **PHP 8.2+ (compatível com XAMPP e PHP 8.3+) com Laravel 12.x (MVC)**, este documento define a arquitetura padrão da API RESTful stateless e o mapeamento relacional **1:N (Um-para-Muitos)** no Eloquent ORM com persistência exclusiva em **MySQL 8.0 / MariaDB via XAMPP**.

No modelo relacional **1:N (Um-para-Muitos)**, cada fornecedor possui múltiplos produtos e cada produto pertence obrigatoriamente a um único fornecedor, com mapeamento realizado por meio dos métodos `hasMany()` e `belongsTo()` nos Models (`app/Models/`), mantendo os atributos de aquisição (`preco_custo` e `prazo_entrega_dias`) diretamente na tabela `produtos` (`RN01`, `RN02`).

Abaixo estão as especificações técnicas oficiais para o desenvolvimento em Laravel 12.x.

## 1. Stack e Dependências Principais (`composer.json`)

* **Laravel API Controllers & Routing:** Controllers finos em `app/Http/Controllers/Api/` registrados exclusivamente em `routes/api.php` (arquitetura RESTful stateless, sem rotas web/Blade).
* **Eloquent ORM & Migrations:** Mapeamento objeto-relacional com Models em `app/Models/` e controle de versão do schema em `database/migrations/`.
* **Database (MySQL via XAMPP):** Persistência relacional padronizada exclusivamente em **MySQL 8.0 / MariaDB** inicializado via **XAMPP Control Panel (Porta 3306)** com engine InnoDB, transações ACID, Foreign Keys ativas e administração visual pelo **phpMyAdmin** (`http://localhost/phpmyadmin`).
* **Recursos Nativos do PHP 8.2+:** Constructor Property Promotion e tipagem estrita (`declare(strict_types=1);`) para código limpo e seguro sem boilerplate.
* **Form Requests & API Resources:** Form Requests dedicados em `app/Http/Requests/` para validação com `rules()` (retornando HTTP 422) e API Resources em `app/Http/Resources/` para transformação e padronização JSON (convertendo `preco_custo` para `float`).
* **Laravel Sanctum (Bearer Token Stateless):** Autenticação stateless da API via Personal Access Tokens (`Bearer <token>`) e controle de acesso protegido por middleware `auth:sanctum` (`RN05`).

## 2. Configuração de Conexão (`.env`) e Ordem de Inicialização

> **Importante:** Após criar o projeto com `composer create-project laravel/laravel:^12.0 backend`, inicie o MySQL no XAMPP, crie o banco `gestao_fornecedores` e configure o `.env` abaixo **antes** de executar `php artisan install:api` (para que a migration do Laravel Sanctum rode diretamente no MySQL).

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=gestao_fornecedores
DB_USERNAME=root
DB_PASSWORD=
```

## 3. Mapeamento de Banco de Dados, Relacionamentos e Governança

No Eloquent ORM, o relacionamento **1:N** entre `Fornecedor` e `Produto` é mapeado via `hasMany(Produto::class, 'fornecedor_id')` em `Fornecedor` e `belongsTo(Fornecedor::class, 'fornecedor_id')` em `Produto`. Nas migrations do MySQL (engine InnoDB), a integridade referencial impõe a trava `restrictOnDelete()` (`ON DELETE RESTRICT`), garantindo o bloqueio de exclusão de fornecedores com produtos vinculados (`RN04`, HTTP 409 Conflict).

Os testes automatizados (`php artisan test`) utilizam a trait `RefreshDatabase` conectada ao banco MySQL/XAMPP, respeitando o princípio de TDD inegociável da Constituição.

A governança do projeto segue rigorosamente o Spec-Driven Development (SDD), com suporte às diretrizes de IA via Laravel Boost (`.ai/guidelines/*`) e a constituição técnica central do projeto mantida em `memory/constitution.md` (GitHub Spec Kit).

Pesquisado e desenvolvido por Gabriel Ferreira da Silva
