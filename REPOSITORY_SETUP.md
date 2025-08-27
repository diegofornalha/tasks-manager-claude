# Configuração do Repositório Remoto

Este guia explica como configurar o repositório `tasks-manager-claude` em plataformas de hospedagem Git.

## 🚀 GitHub

### 1. Criar o repositório no GitHub

1. Acesse [github.com](https://github.com)
2. Clique em "New repository"
3. Nome: `tasks-manager-claude`
4. Descrição: "Sistema completo de gerenciamento de tarefas integrado com Claude AI"
5. Marque como "Public" ou "Private" conforme sua preferência
6. **NÃO** inicialize com README, .gitignore ou licença (já temos)
7. Clique em "Create repository"

### 2. Conectar o repositório local

```bash
# Adicionar o repositório remoto
git remote add origin https://github.com/SEU_USUARIO/tasks-manager-claude.git

# Ou usando SSH (recomendado)
git remote add origin git@github.com:SEU_USUARIO/tasks-manager-claude.git

# Fazer push do código
git branch -M main
git push -u origin main
```

## 🚀 GitLab

### 1. Criar o projeto no GitLab

1. Acesse [gitlab.com](https://gitlab.com)
2. Clique em "New project"
3. Escolha "Create blank project"
4. Nome: `tasks-manager-claude`
5. Descrição: "Sistema completo de gerenciamento de tarefas integrado com Claude AI"
6. Visibilidade: "Public" ou "Private"
7. Clique em "Create project"

### 2. Conectar o repositório local

```bash
# Adicionar o repositório remoto
git remote add origin https://gitlab.com/SEU_USUARIO/tasks-manager-claude.git

# Ou usando SSH
git remote add origin git@gitlab.com:SEU_USUARIO/tasks-manager-claude.git

# Fazer push do código
git branch -M main
git push -u origin main
```

## 🚀 Bitbucket

### 1. Criar o repositório no Bitbucket

1. Acesse [bitbucket.org](https://bitbucket.org)
2. Clique em "Create repository"
3. Nome: `tasks-manager-claude`
4. Descrição: "Sistema completo de gerenciamento de tarefas integrado com Claude AI"
5. Tipo: "Git"
6. Visibilidade: "Public" ou "Private"
7. Clique em "Create repository"

### 2. Conectar o repositório local

```bash
# Adicionar o repositório remoto
git remote add origin https://SEU_USUARIO@bitbucket.org/SEU_USUARIO/tasks-manager-claude.git

# Ou usando SSH
git remote add origin git@bitbucket.org:SEU_USUARIO/tasks-manager-claude.git

# Fazer push do código
git branch -M main
git push -u origin main
```

## 🔧 Configurações Adicionais

### Configurar branch padrão

```bash
# Verificar branch atual
git branch

# Se necessário, renomear para main
git branch -M main
```

### Configurar proteção de branch (GitHub/GitLab)

1. Vá para Settings > Branches
2. Adicione regra para branch `main`:
   - Require pull request reviews before merging
   - Require status checks to pass before merging
   - Include administrators

### Configurar GitHub Actions (GitHub)

Crie o arquivo `.github/workflows/ci.yml`:

```yaml
name: CI

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Setup Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '18'
        cache: 'npm'
    
    - name: Install dependencies
      run: |
        cd backend && npm install
        cd ../frontend && npm install
    
    - name: Run tests
      run: |
        cd backend && npm test
        cd ../frontend && npm test
```

## 📋 Checklist de Configuração

- [ ] Repositório criado na plataforma escolhida
- [ ] Repositório remoto adicionado localmente
- [ ] Código enviado para o repositório remoto
- [ ] Branch padrão configurada como `main`
- [ ] Proteção de branch configurada (opcional)
- [ ] CI/CD configurado (opcional)
- [ ] Documentação atualizada com URL do repositório

## 🔗 Links Úteis

- [GitHub CLI](https://cli.github.com/) - Para criar repositórios via linha de comando
- [GitHub Desktop](https://desktop.github.com/) - Interface gráfica para Git
- [GitKraken](https://www.gitkraken.com/) - Cliente Git alternativo

---

Após seguir este guia, seu projeto `tasks-manager-claude` estará disponível publicamente e pronto para colaboração!
