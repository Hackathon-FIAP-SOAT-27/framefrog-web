# framefrog-web

Interface web do FrameFrog: SPA em **React + Vite + TypeScript**, publicada em
`https://app.framefrog.com.br` (S3 + CloudFront). É por ela que o usuário faz login, envia
vídeos, acompanha o status em tempo real e baixa os zips.

> **Status:** repositório inicializado. Código será gerado na Construction (AI-DLC).
> Detalhes marcados como *proposta* serão confirmados na Inception.
> Documentação geral: [framefrog-docs](https://github.com/Hackathon-FIAP-SOAT-27/framefrog-docs).

## Telas

| Tela | O que faz |
|---|---|
| Login / cadastro | Redireciona para o Keycloak (Authorization Code + PKCE); MFA TOTP opcional |
| Meus vídeos | Lista com status atualizado em tempo real (WebSocket) e botão de download |
| Enviar vídeos | Um ou mais arquivos; upload multipart direto no S3, em paralelo, com progresso e retomada |
| Detalhe do vídeo | Histórico de status e motivo do erro, quando houver |
| Preferências | Liga/desliga o e-mail de conclusão (o de erro é sempre enviado) |
| Minha conta | Exportar meus dados e excluir a conta (LGPD) |
| Admin | Só para o papel `admin`: todos os vídeos (metadados), reprocessar falhas, cotas |

## Arquitetura

```mermaid
flowchart LR
  B[Navegador] -->|HTML/JS| CF[CloudFront] --> S3W[(S3 do site)]
  B -->|PKCE| KC[Keycloak<br/>auth.framefrog.com.br]
  B -->|REST + Bearer| API[api.framefrog.com.br]
  B -->|WSS| WS[ws.framefrog.com.br]
  B -->|PUT partes pré-assinadas| S3V[(S3 de vídeos)]
```

### Estrutura (proposta)

```text
src/
├── app/            # Rotas, providers (auth, query client), layout
├── features/
│   ├── videos/     # Lista, detalhe, download
│   ├── upload/     # Upload multipart (fila de partes, retry, retomada)
│   ├── realtime/   # Cliente WebSocket com reconexão
│   ├── account/    # Preferências, exportação e exclusão de conta
│   └── admin/
├── shared/         # Cliente HTTP, componentes, utilitários
└── main.tsx
```

## Segurança

- Login só por Authorization Code + PKCE; nenhuma senha passa pela SPA.
- Tokens mantidos em memória (não em `localStorage`); renovação silenciosa pelo refresh token.
- Rotas de admin protegidas na interface **e** no backend (a interface não é a barreira).
- Bucket do site privado, acessível só pelo CloudFront (Origin Access Control), com TLS.
- Sem segredos no bundle: apenas URLs públicas e o `client_id` público.

## Stack

React, Vite, TypeScript, biblioteca OIDC com PKCE (*proposta:* `react-oidc-context`),
Vitest + Testing Library, Playwright.

## Testes

- Unitários e de componentes (Vitest + Testing Library), com cobertura ≥ 80%.
- **E2E com Playwright**: login, envio de vídeo, status em tempo real, download e erro.
- SonarCloud, CodeQL, Dependabot e Gitleaks no PR.

## CI/CD

PR: lint, type-check, testes, cobertura, SonarCloud, CodeQL, Gitleaks.
`master`: build → `s3 sync` → invalidação do CloudFront → Playwright contra o ambiente
publicado.

## Rodar localmente (Onda 1)

```bash
npm install
npm run dev      # aponta para a plataforma do docker-compose em framefrog-docs
```
