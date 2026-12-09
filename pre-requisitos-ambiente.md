# Pré-requisitos de Ambiente — Projeto Guiado (PHP/Laravel + React + SDD)

Este documento reúne tudo o que você precisa preparar na sua máquina **antes de iniciar o projeto guiado** com o agente de IA e o **GitHub Spec Kit (SDD)**.

> **Importante:** Você **não** precisa baixar o **Laravel** nem o **React** manualmente. Com as ferramentas base abaixo instaladas, o agente de IA executará os comandos de terminal descritos nos arquivos `.md` para baixar e configurar todo o backend e o frontend automaticamente.

---

## 1. O que você precisa instalar previamente

Instale as seguintes ferramentas antes da primeira aula/etapa prática:

| Ferramenta | Versão Recomendada | Para que será usada no projeto |
| :--- | :--- | :--- |
| **XAMPP** | Com **PHP 8.2+** | Fornece o interpretador **PHP**, o banco de dados **MySQL/MariaDB** (porta `3306`) e o **phpMyAdmin** (via Apache, porta `80`). |
| **Composer** | Última versão estável | Gerenciador de dependências do PHP. Usado pelo agente para baixar o **Laravel 12.x**, o **Laravel Sanctum** e os pacotes do backend. |
| **Node.js (LTS)** | Versão LTS atual (inclui `npm`) | Ambiente JavaScript e gerenciador de pacotes. Usado pelo agente para criar e baixar o frontend em **React 18, Vite, TypeScript 5, Tailwind CSS, React Router e Axios**. |
| **Git** *(recomendado)* | Última versão estável | Controle de versão do repositório e integração com o fluxo do **GitHub Spec Kit**. |

---

## 2. O que o agente de IA baixa e configura automaticamente

Após a instalação das ferramentas base acima, o próprio agente cuidará de:

- **Backend (Laravel 12.x):**
  - Criar o projeto (`composer create-project laravel/laravel:^12.0 backend`);
  - Instalar dependências (`composer install`) e configurar a API com Sanctum (`php artisan install:api`);
  - Gerar o arquivo `.env`, migrations, models, controllers, requests, resources e testes automatizados.
- **Frontend (React 18 SPA):**
  - Criar o projeto com Vite + TypeScript e instalar as dependências (`npm install`);
  - Configurar Tailwind CSS, Axios, rotas protegidas e as 4 telas da aplicação.

---

## 3. Validação rápida no terminal

Abra um terminal (PowerShell, Prompt de Comando ou terminal integrado da IDE) e execute os comandos abaixo para confirmar que tudo está instalado e acessível:

```bash
php -v
composer -V
node -v
npm -v
git --version
```

Todos os comandos devem retornar o número da versão instalada, sem mensagens de erro como *"não é reconhecido como um comando interno ou externo"*.

---

## 4. Configurações importantes no Windows e no XAMPP

### 4.1. Adicionar o PHP do XAMPP ao `PATH` (se `php -v` falhar)
Se o XAMPP estiver instalado, mas o comando `php -v` não funcionar no terminal:
1. Abra o menu Iniciar e pesquise por **Editar as variáveis de ambiente do sistema**.
2. Clique em **Variáveis de Ambiente...**.
3. Em **Variáveis do sistema** (ou do usuário), selecione **Path** e clique em **Editar**.
4. Clique em **Novo** e adicione: `C:\xampp\php`
5. Confirme em **OK** em todas as janelas e **reabra o terminal** (ou a IDE).

### 4.2. Conferir extensões no `php.ini` do XAMPP
O Composer e o Laravel 12 dependem de algumas extensões do PHP ativas. Abra o arquivo `C:\xampp\php\php.ini` e verifique se as linhas abaixo estão **sem o ponto e vírgula (`;`)** no início:

```ini
extension=zip
extension=fileinfo
extension=pdo_mysql
extension=mbstring
extension=openssl
```

> Caso faça alguma alteração no `php.ini`, salve o arquivo e reinicie o Apache/XAMPP se estiverem abertos.

### 4.3. Instalar e configurar o Composer com o PHP do XAMPP
> **Ordem recomendada:** Instale o **XAMPP primeiro**, depois o **Composer**, pois o instalador do Composer precisa ser apontado para o `php.exe` do XAMPP.

1. Baixe e execute o instalador oficial para Windows (**Composer-Setup.exe**) em [getcomposer.org/download](https://getcomposer.org/download/).
2. Em **Select Install Mode**, escolha **Install for all users (recommended)** *(ou "Install for me only", caso não tenha permissão de administrador)*.
3. Em **Installation Options**, mantenha *Developer mode* desmarcado e clique em **Next**.
4. Na tela **Settings Check** *(Choose the command-line PHP you want to use)* — **etapa essencial**:
   - Verifique se o caminho selecionado é `C:\xampp\php\php.exe`. Caso não seja, clique em **Browse...** e selecione esse arquivo.
   - Marque a opção **"Add this PHP to your path?"** (isso já adiciona o PHP do XAMPP ao `PATH` automaticamente).
5. Em **Proxy Settings**, deixe desmarcado (a menos que sua rede exija proxy) e avance clicando em **Next** → **Install** → **Finish**.
6. **Feche e reabra o terminal (ou a IDE)** e valide a integração rodando:
   ```bash
   composer -V
   composer diagnose
   ```
   *(O comando `composer diagnose` confirma se o Composer está usando corretamente o PHP do XAMPP e se as extensões e a conexão estão saudáveis.)*

> **Já tinha o Composer instalado com outro PHP?** Basta executar o `Composer-Setup.exe` novamente e apontar para `C:\xampp\php\php.exe` na tela **Settings Check**.

### 4.4. Ligar o MySQL no XAMPP antes de rodar o projeto
Sempre que for criar o banco `gestao_fornecedores`, executar migrations (`php artisan migrate`), rodar testes (`php artisan test`) ou usar a aplicação:
1. Abra o **XAMPP Control Panel**.
2. Clique em **Start** no módulo **MySQL** (deve ficar verde na porta `3306`).
3. *(Opcional)* Clique em **Start** no módulo **Apache** caso queira visualizar as tabelas no **phpMyAdmin** (`http://localhost/phpmyadmin`).

---

## 5. Checklist durante a execução com o agente de IA

- **Aprovação de comandos de download:** Quando o agente rodar comandos que acessam a internet (`composer create-project`, `composer install`, `npm install`), aparecerá um pedido de confirmação na tela. Basta **aprovar** para que os downloads sejam concluídos.
- **Serviço MySQL ativo:** Confirme que o MySQL está rodando no XAMPP antes das etapas de banco de dados e testes.
- **Portas livres:** Certifique-se de que as portas padrão não estejam ocupadas por outros serviços:
  - MySQL (XAMPP): `3306`
  - API Laravel (`php artisan serve`): `8000`
  - Frontend React (`npm run dev`): `5173`

---

## 6. Solução rápida de problemas comuns

| Sintoma / Erro | Causa mais provável | Como resolver |
| :--- | :--- | :--- |
| `'php' não é reconhecido...` | `C:\xampp\php` não está no `PATH` | Siga o passo **4.1** (ou marque *"Add this PHP to your path?"* no instalador do Composer no passo **4.3**) e reabra a IDE/terminal. |
| `'composer' não é reconhecido...` ou Composer usando versão antiga do PHP | Composer não está no `PATH` ou aponta para outro `php.exe` | Reexecute o `Composer-Setup.exe` selecionando `C:\xampp\php\php.exe` (passo **4.3**) e reabra o terminal. |
| Composer lento ou erro de extensão `zip` | `;extension=zip` comentado no `php.ini` | Descomente `extension=zip` em `C:\xampp\php\php.ini` (passo **4.2**). |
| `SQLSTATE[HY000] [2002] Connection refused` | MySQL do XAMPP está desligado | Abra o **XAMPP Control Panel** e clique em **Start** no **MySQL**. |
| `Unknown database 'gestao_fornecedores'` | Banco ainda não foi criado no MySQL | Crie o banco `gestao_fornecedores` via phpMyAdmin ou deixe o agente/comando criar antes das migrations. |
| Erro de permissão/rede ao rodar `composer` ou `npm` | Comando de download não foi aprovado | Aprove a execução do comando quando o agente solicitar permissão de rede. |
