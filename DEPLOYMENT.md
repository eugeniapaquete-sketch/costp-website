# Guia de Deployment - GitHub Pages

## Preparação para Deployment

### 1. Configuração do Projeto

O projeto já está configurado para GitHub Pages com:
- **HashRouter**: Para compatibilidade com GitHub Pages
- **Ficheiro .nojekyll**: Evita processamento Jekyll
- **Página 404.html**: Redirecionamento para SPA
- **Meta tags SEO**: Otimização para motores de busca

### 2. Build de Produção

```bash
# Navegar para o diretório do projeto
cd costp-website

# Instalar dependências (se necessário)
npm install

# Criar build de produção
npm run build
```

O build será criado na pasta `dist/` com todos os ficheiros otimizados.

## Deployment no GitHub Pages

### Opção 1: Deploy Manual

1. **Criar Repositório no GitHub**
   ```bash
   # Inicializar repositório Git (se ainda não foi feito)
   git init
   
   # Adicionar remote do GitHub
   git remote add origin https://github.com/[USERNAME]/costp-website.git
   ```

2. **Preparar Ficheiros**
   ```bash
   # Adicionar todos os ficheiros
   git add .
   
   # Commit inicial
   git commit -m "Initial commit - COSTP Website"
   
   # Push para GitHub
   git push -u origin main
   ```

3. **Configurar GitHub Pages**
   - Ir para Settings > Pages no repositório GitHub
   - Selecionar Source: "Deploy from a branch"
   - Selecionar Branch: `main`
   - Selecionar Folder: `/ (root)` ou `/dist` se preferir
   - Clicar em "Save"

### Opção 2: Deploy Automático com GitHub Actions

Criar ficheiro `.github/workflows/deploy.yml`:

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    
    steps:
    - name: Checkout
      uses: actions/checkout@v3
      
    - name: Setup Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '18'
        cache: 'npm'
        
    - name: Install dependencies
      run: npm ci
      
    - name: Build
      run: npm run build
      
    - name: Deploy to GitHub Pages
      uses: peaceiris/actions-gh-pages@v3
      if: github.ref == 'refs/heads/main'
      with:
        github_token: ${{ secrets.GITHUB_TOKEN }}
        publish_dir: ./dist
```

## Configuração de Domínio Personalizado (Opcional)

### 1. Configurar DNS
Se tiver um domínio personalizado (ex: `www.costp.st`):

1. Criar ficheiro `CNAME` na pasta `dist/`:
   ```
   www.costp.st
   ```

2. Configurar DNS do domínio:
   ```
   CNAME www [USERNAME].github.io
   ```

### 2. Configurar HTTPS
- GitHub Pages ativa automaticamente HTTPS para domínios personalizados
- Verificar em Settings > Pages > "Enforce HTTPS"

## Verificação do Deployment

### 1. Testar Localmente
```bash
# Testar build local
cd dist
python3 -m http.server 8080

# Abrir http://localhost:8080
```

### 2. Verificar no GitHub Pages
- URL será: `https://[USERNAME].github.io/[REPOSITORY-NAME]`
- Verificar todas as páginas e funcionalidades
- Testar sistema de login
- Verificar responsividade

## Troubleshooting

### Problemas Comuns

1. **Página em branco**
   - Verificar se o build foi criado corretamente
   - Verificar console do browser para erros JavaScript
   - Confirmar que o HashRouter está configurado

2. **Recursos não carregam (404)**
   - Verificar caminhos relativos vs absolutos
   - Confirmar que ficheiro `.nojekyll` existe
   - Verificar configuração do Vite para GitHub Pages

3. **Roteamento não funciona**
   - Confirmar que está a usar HashRouter
   - Verificar se página `404.html` está configurada
   - Testar navegação direta para URLs

### Logs e Debug

1. **GitHub Actions Logs**
   - Ir para Actions tab no repositório
   - Verificar logs de build e deploy

2. **Browser Console**
   - Abrir DevTools (F12)
   - Verificar erros na consola
   - Verificar Network tab para recursos falhados

## Atualizações e Manutenção

### Processo de Atualização

1. **Fazer alterações localmente**
2. **Testar em desenvolvimento**
   ```bash
   npm run dev
   ```
3. **Criar novo build**
   ```bash
   npm run build
   ```
4. **Testar build localmente**
5. **Commit e push**
   ```bash
   git add .
   git commit -m "Update: [descrição das alterações]"
   git push
   ```

### Backup e Versionamento

1. **Tags de Versão**
   ```bash
   git tag -a v1.0.0 -m "Versão 1.0.0 - Launch inicial"
   git push origin v1.0.0
   ```

2. **Branches de Desenvolvimento**
   ```bash
   git checkout -b feature/nova-funcionalidade
   # Fazer alterações
   git push origin feature/nova-funcionalidade
   # Criar Pull Request
   ```

## Monitorização

### Analytics (Opcional)
Adicionar Google Analytics ao `index.html`:

```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_MEASUREMENT_ID');
</script>
```

### Performance
- Usar Lighthouse para auditoria de performance
- Monitorizar Core Web Vitals
- Otimizar imagens e recursos

## Segurança

### Boas Práticas
1. **Não incluir credenciais reais** no código
2. **Usar HTTPS** sempre
3. **Validar inputs** no frontend
4. **Implementar CSP headers** se possível
5. **Manter dependências atualizadas**

### Credenciais de Demonstração
As credenciais incluídas são apenas para demonstração. Em produção:
- Implementar sistema de autenticação real
- Usar base de dados segura
- Implementar encriptação de passwords
- Configurar sessões seguras

## Contacto e Suporte

Para questões técnicas sobre o deployment:
- Documentação GitHub Pages: https://docs.github.com/pages
- Documentação Vite: https://vitejs.dev/guide/static-deploy.html
- Issues do projeto: [URL_DO_REPOSITORIO]/issues

