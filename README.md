# COSTP - Website do Comité Olímpico de São Tomé e Príncipe

## Descrição

Website oficial do Comité Olímpico de São Tomé e Príncipe (COSTP), desenvolvido com React e otimizado para hospedagem no GitHub Pages. O website inclui sistema de gestão de conteúdo, áreas restritas para federações, e funcionalidades específicas para o movimento olímpico santomense.

## Funcionalidades

### Área Pública
- **Página Principal**: Apresentação do COSTP, notícias de destaque, eventos atuais
- **Seção Institucional**: História, missão, equipa, contactos
- **Notícias**: Sistema de notícias com filtros e pesquisa
- **Calendário de Eventos**: Competições, formações, reuniões
- **Federações**: Informações sobre as federações desportivas
- **Documentos**: Regulamentos, formulários, documentos oficiais

### Área Restrita (Dashboard)
- **Sistema de Login**: Autenticação para federações e administradores
- **Gestão de Notícias**: Criar, editar, publicar notícias
- **Gestão de Eventos**: Criar, editar, gerir eventos
- **Controlo de Permissões**: Diferentes níveis de acesso
- **Estatísticas**: Visão geral das atividades

## Tecnologias Utilizadas

- **Frontend**: React 18, Vite
- **Styling**: Tailwind CSS, shadcn/ui
- **Ícones**: Lucide React
- **Roteamento**: React Router DOM
- **Hospedagem**: GitHub Pages
- **Autenticação**: Sistema local com localStorage

## Estrutura do Projeto

```
costp-website/
├── public/
│   ├── favicon.ico
│   └── index.html
├── src/
│   ├── components/
│   │   ├── ui/           # Componentes base (shadcn/ui)
│   │   ├── Header.jsx    # Cabeçalho do website
│   │   ├── Hero.jsx      # Seção hero da página principal
│   │   ├── NewsSection.jsx
│   │   ├── EventsSection.jsx
│   │   ├── FederationsSection.jsx
│   │   ├── Footer.jsx
│   │   ├── LoginModal.jsx
│   │   ├── ProtectedRoute.jsx
│   │   ├── NewsForm.jsx  # Formulário de notícias
│   │   └── EventForm.jsx # Formulário de eventos
│   ├── contexts/
│   │   └── AuthContext.jsx # Contexto de autenticação
│   ├── pages/
│   │   ├── NewsPage.jsx
│   │   ├── CalendarPage.jsx
│   │   ├── DocumentsPage.jsx
│   │   ├── AboutPage.jsx
│   │   ├── DashboardPage.jsx
│   │   ├── NewsManagementPage.jsx
│   │   └── EventManagementPage.jsx
│   ├── assets/
│   │   └── hero-bg.jpg
│   ├── App.jsx
│   ├── App.css
│   └── main.jsx
├── dist/                 # Build de produção
├── package.json
└── README.md
```

## Instalação e Desenvolvimento

### Pré-requisitos
- Node.js 18+
- npm ou yarn

### Instalação
```bash
# Clonar o repositório
git clone [URL_DO_REPOSITORIO]
cd costp-website

# Instalar dependências
npm install

# Executar em modo de desenvolvimento
npm run dev
```

### Build para Produção
```bash
# Criar build de produção
npm run build

# Testar build localmente
cd dist
python3 -m http.server 8080
```

## Hospedagem no GitHub Pages

### Configuração
1. O projeto está configurado para usar HashRouter para compatibilidade com GitHub Pages
2. Ficheiro `.nojekyll` incluído para evitar processamento Jekyll
3. Página `404.html` configurada para redirecionamento SPA
4. Meta tags SEO incluídas

### Deploy
1. Fazer push do código para o repositório GitHub
2. Ativar GitHub Pages nas configurações do repositório
3. Selecionar a branch `main` e pasta `/dist` como fonte
4. O website estará disponível em `https://[username].github.io/[repository-name]`

## Sistema de Autenticação

### Credenciais de Demonstração

**Administrador:**
- Email: `admin@costp.st`
- Password: `admin123`

**Federação de Atletismo:**
- Email: `atletismo@costp.st`
- Password: `atletismo123`

**Federação de Natação:**
- Email: `natacao@costp.st`
- Password: `natacao123`

**Federação de Futebol:**
- Email: `futebol@costp.st`
- Password: `futebol123`

### Níveis de Permissão
- **Administrador**: Acesso total a todas as funcionalidades
- **Gestor de Federação**: Acesso limitado ao conteúdo da sua federação

## Funcionalidades do CMS

### Gestão de Notícias
- Criar, editar, eliminar notícias
- Estados: Rascunho, Publicado, Arquivado
- Categorias: Olimpíadas, Parcerias, Competições, Juventude, Formação, Infraestruturas
- Sistema de filtros e pesquisa
- Controlo de permissões por federação

### Gestão de Eventos
- Criar, editar, eliminar eventos
- Tipos: Competição, Formação, Reunião, Cerimónia
- Estados: Planeamento, Confirmado, Em Curso, Concluído, Cancelado
- Informações detalhadas: data, hora, local, participantes
- Vista de calendário e lista

## Design e Identidade Visual

### Cores Olímpicas
- **Azul Olímpico**: `#0066CC` (Primário)
- **Verde Olímpico**: `#00A651` (Secundário)
- **Vermelho Olímpico**: `#EE334E` (Destaque)
- **Amarelo Olímpico**: `#FCB131` (Accent)
- **Preto Olímpico**: `#000000` (Texto)

### Tipografia
- **Títulos**: Poppins (Google Fonts)
- **Corpo**: Inter (Google Fonts)

### Responsividade
- Design mobile-first
- Breakpoints: sm (640px), md (768px), lg (1024px), xl (1280px)
- Componentes totalmente responsivos

## Estrutura de Dados

### Notícias
```javascript
{
  id: number,
  title: string,
  description: string,
  content: string,
  category: string,
  status: 'draft' | 'published' | 'archived',
  date: string,
  author: string,
  federation: string,
  image: string,
  views: number
}
```

### Eventos
```javascript
{
  id: number,
  title: string,
  description: string,
  date: string,
  time: string,
  location: string,
  participants: string,
  type: 'competition' | 'training' | 'meeting' | 'ceremony',
  status: 'planning' | 'confirmed' | 'ongoing' | 'completed' | 'cancelled',
  federation: string,
  createdBy: string
}
```

## Manutenção e Atualizações

### Adicionar Nova Federação
1. Atualizar `AuthContext.jsx` com novas credenciais
2. Adicionar informações da federação em `FederationsSection.jsx`
3. Atualizar filtros e permissões conforme necessário

### Adicionar Nova Categoria de Notícia
1. Atualizar array `categories` em `NewsForm.jsx` e `NewsManagementPage.jsx`
2. Adicionar cor correspondente se necessário

### Adicionar Novo Tipo de Evento
1. Atualizar array `eventTypes` em `EventForm.jsx` e `EventManagementPage.jsx`
2. Definir cor correspondente para o tipo

## Suporte e Contacto

Para questões técnicas ou suporte, contactar:
- Email: info@costp.st
- Telefone: +239 222 1234

## Licença

© 2025 COSTP - Comité Olímpico de São Tomé e Príncipe. Todos os direitos reservados.

