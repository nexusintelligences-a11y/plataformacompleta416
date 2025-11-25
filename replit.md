# ExecutiveAI Pro - Replit Configuration

## Overview
ExecutiveAI Pro is a full-stack Business Management SaaS Platform designed to centralize and automate key business operations. It offers an integrated suite of tools including an executive dashboard, advanced workspace features (Notion-style), and critical third-party integrations to streamline management and communication. Key capabilities include real-time metrics, WhatsApp Business integration, biometric authentication, Google Calendar synchronization, banking integration (Pluggy for Brazilian banks), PWA support with push notifications, and a professional Canva-style label designer with thermal printer support. The platform is built with a multi-tenant architecture, ensuring secure and efficient operation for multiple organizations.

## User Preferences
No specific user preferences were provided in the original `replit.md` file.

## Recent Changes

**GitHub Import Setup - COMPLETED (November 24, 2025):**
- ✅ PostgreSQL database configured with DATABASE_URL
- ✅ Required secrets set up: JWT_SECRET, SESSION_SECRET
- ✅ Database schema synchronized using Drizzle ORM (npm run db:push)
- ✅ Workflow configured for integrated server (frontend + backend on port 5000)
- ✅ Vite configured with allowedHosts for Replit proxy support
- ✅ Application running successfully on port 5000
- ✅ Deployment configured for VM with build and run commands
- ✅ Default admin user: admin@example.com (password generated on first run)
- ⚠️ Optional integrations (Supabase, Redis) not configured - system works with local PostgreSQL
- 📝 All dependencies installed with --legacy-peer-deps to resolve date-fns peer dependency

**Sistema de Campos Padrão para Formulários - IMPLEMENTADO (November 24, 2025):**
- ✅ Criado serviço canônico com 11 campos padrão de cadastro completo:
  - CPF/CNPJ (com validação específica)
  - Nome/Razão Social
  - Data de nascimento
  - E-mail (campo obrigatório)
  - Contato/Telefone (campo obrigatório)
  - Endereço (rua/avenida)
  - Número do endereço
  - Bairro
  - Cidade (formato: CIDADE - UF)
  - CEP (com validação de formato)
  - Redes sociais/Instagram
- ✅ Sistema multi-tenant com isolamento completo implementado
- ✅ API endpoints criados e protegidos com middleware requireTenant:
  - `POST /api/formularios/form-templates/complete-registration` - Cria template padrão para o tenant
  - `POST /api/formularios/forms/from-template/:templateId` - Clona formulário a partir do template
  - `POST /api/formularios/forms/:formId/add-standard-fields` - Adiciona campos padrão sem duplicar CPF/CNPJ
- ✅ Lógica de prevenção de duplicação implementada (verifica campos existentes antes de adicionar)
- ✅ Compatível com Supabase e PostgreSQL local
- ✅ Todas as correções de segurança validadas pelo architect
- ✅ Sistema pronto para uso através das APIs de formulários

**Arquivos criados:**
- `server/formularios/services/standardFields.ts` - Definição canônica dos campos
- `server/formularios/services/templateSeeder.ts` - Serviço de gerenciamento de templates
- `server/formularios/services/STANDARD_FIELDS_README.md` - Documentação completa do sistema
- `server/formularios/scripts/test-standard-fields.ts` - Suite de testes

**Arquivos modificados:**
- `server/routes/formularios.ts` - 3 novos endpoints adicionados com segurança multi-tenant

**Correção Crítica: Bug de Recarregamento da Página de Formulários - RESOLVIDO (November 24, 2025):**
- ✅ **Problema identificado**: A página de Formulários não recarregava automaticamente quando o usuário conectava o Supabase através de Configurações
- ✅ **Causa raiz**: A página de Configurações salvava credenciais do Supabase mas não invalidava as queries do React Query
- ✅ **Solução implementada**: Adicionada invalidação de queries usando `useQueryClient()` hook (não singleton)
- ✅ **Queries invalidadas**: `/api/forms` e `/api/formularios/ativo` após salvar ou remover credenciais
- ✅ **Revisão do Architect**: PASS - Confirmado que useQueryClient() garante cache correto e elimina problemas de instância
- ✅ **Padrão consistente**: Agora todas as páginas (Workspace, Produtos, Calendário, Formulários) recarregam corretamente ao conectar Supabase
- ✅ **Garantia**: Bug não acontecerá novamente - correção robusta e completa

**Arquivo modificado:**
- `src/features/formularios-platform/pages/Configuracoes.tsx` - Adicionada invalidação de queries com `useQueryClient()` hook

**Sistema de Formulário Multi-Páginas (Wizard) - IMPLEMENTADO (November 24, 2025):**
- ✅ **Formulário público transformado em wizard step-by-step** com navegação sequencial entre páginas
- ✅ **Estrutura de páginas implementada:**
  1. **Página de Boas-vindas**: Título e descrição personalizáveis (`welcomeConfig`) com botão "Começar"
  2. **Página de Dados Pessoais**: Nome (obrigatório), Email (obrigatório), Telefone (opcional)
  3. **Página de Dados de Endereço**: CEP, rua, número, complemento, bairro, cidade, estado
  4. **Páginas de Perguntas**: UMA pergunta por página com indicador "Pergunta X de Y"
  5. **Página de Conclusão**: Resultado personalizado com pontuação e mensagem de sucesso/falha
- ✅ **Validação por página** usando react-hook-form + zod:
  - Personal Data: nome (min 3 chars), email válido, telefone opcional
  - Address Data: todos campos obrigatórios exceto complemento, CEP (8 dígitos), estado (2 letras)
  - Questions: validação de campos obrigatórios conforme `question.required`
- ✅ **Navegação completa**:
  - Botão "Voltar": Disponível em todas as páginas exceto welcome
  - Botão "Próximo": Desabilitado se validação falhar
  - Botão "Enviar Formulário": Apenas na última pergunta
  - Feedback visual de erros abaixo dos campos
- ✅ **Barra de progresso**: Exibida em todas as páginas (exceto welcome e completion)
  - Cálculo: `progress = Math.round((currentStep / (totalSteps - 1)) * 100)`
  - `totalSteps = 1 (welcome) + 1 (personal) + 1 (address) + questions.length + 1 (completion)`
- ✅ **Tracking de progresso mantido**:
  - `registrarInicio()`: Chamado ao clicar "Começar" na welcome page
  - `atualizarProgresso()`: Atualiza a cada mudança de campo (debounce 1s)
  - `finalizarFormulario()`: Envia dados completos ao backend
- ✅ **Schema do banco atualizado** (`shared/db-schema.ts`):
  - Adicionado `welcomeConfig` JSONB ao `forms` table
  - Adicionados 7 campos de endereço ao `formSubmissions` table:
    - `addressCep`, `addressStreet`, `addressNumber`, `addressComplement`
    - `addressNeighborhood`, `addressCity`, `addressState`
  - Schema sincronizado com `npm run db:push` (sucesso confirmado)
- ✅ **UX e Design**:
  - Componentes UI consistentes: Card, Button, Input, Label, Progress
  - Cores personalizáveis do `designConfig` aplicadas
  - Ícones lucide-react: Sparkles (começar), ArrowLeft/Right (navegação), Send (enviar), CheckCircle2/XCircle (resultado)
  - Transições suaves e layout responsivo (max-w-3xl)
- ✅ **Compatibilidade total** com `leadTrackingService` existente
- ✅ **Payload de submissão inclui** todos os dados: respostas + contato + endereço completo

**Arquivo principal modificado:**
- `src/features/formularios-platform/pages/FormularioPublico.tsx` - Refatorado de 450 para 753 linhas com wizard completo

**Dependências adicionadas:**
- `react-hook-form` - Gerenciamento de formulários e validação
- `@hookform/resolvers/zod` - Integração com Zod para validação
- `zod` - Schema de validação TypeScript-first

## System Architecture
The application features a full-stack architecture with a clear separation between frontend and backend, built for multi-tenancy and high isolation.

**Frontend:**
-   **Frameworks:** React 18 with TypeScript and Vite.
-   **Styling:** Tailwind CSS, Radix UI, and Shadcn/ui for a modern, responsive, and professional user interface.
-   **State Management & Routing:** React Query (TanStack) for data fetching, React Router DOM for primary routes, and Wouter for sub-application routing within specific modules.
-   **UI/UX:** Supports PWA installation, push notifications, and biometric authentication. Adapts UI for mobile vs. desktop.
-   **Label Designer:** A Canva-style interface using Fabric.js for creating labels with text, images, barcodes, and QR codes. Supports multiple label sizes, templates, PDF generation, and ZPL conversion for thermal printers (e.g., Zebra).

**Backend:**
-   **Framework:** Express.js with TypeScript.
-   **Database:** PostgreSQL, managed with Drizzle ORM.
-   **Authentication:** JWT and session-based, designed for multi-tenant isolation where each login/dashboard is 100% independent. A development mode authentication middleware creates a temporary tenant (`dev-tenant-default`) for unauthenticated requests.
-   **Core Features:** Includes robust authentication, database connectivity, background job queues, rate limiting, and file upload support.
-   **Multi-Tenant Isolation:** Complete data and configuration separation between tenants with explicit `tenantId` filtering on all queries and configurations. Uses unique `tenantId` per email login and hard-fails for missing tenant credentials to prevent data leakage.
-   **CPF Compliance Consultant System:** Employs a dual Supabase setup ("Supabase Cliente" for workspace data and "Supabase Master" for a global, multi-tenant CPF compliance cache). Features intelligent cache reuse for BigDataCorp API, LGPD-compliant encryption (SHA-256 hash + AES-256), and automatic cost tracking.

**Deployment & Development:**
-   **Environment:** Node.js 20 on Replit with built-in PostgreSQL.
-   **Workflow:** `npm run dev` for development, `npm run build` for production, `npm start` to run the production server.
-   **Database Management:** Drizzle ORM for schema synchronization (`npm run db:push`).

## External Dependencies
The project integrates with several key third-party services and APIs:

-   **Supabase Cliente:** For synchronizing and storing form data, workspace pages, and boards.
-   **Supabase Master:** A dedicated instance for multi-tenant CPF compliance cache.
-   **BigDataCorp API:** For Brazilian CPF compliance and judicial process queries.
-   **Evolution API:** For WhatsApp Business integration.
-   **Google Calendar API:** For synchronizing calendar events.
-   **Pluggy Banking:** Integrates with over 200 Brazilian banks.
-   **Redis (e.g., Upstash):** Recommended for caching.
-   **Sentry:** For error monitoring and reporting.
-   **Resend:** For email delivery services.