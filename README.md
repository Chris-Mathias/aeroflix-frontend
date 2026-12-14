# Aeroflix Frontend

Frontend da **Aeroflix**, uma plataforma web de streaming desenvolvida como projeto da
universidade (UNIJUÍ, 2024). A visão geral do projeto está no repositório
[Aeroflix](https://github.com/Chris-Mathias/Aeroflix), e a API, no
[repositório do back-end](https://github.com/ChristianGCa/final_mission_backend).

## Funcionalidades

- Cadastro e login de usuários, integrados à API.
- Seleção de perfil e página de perfil.
- Catálogo com fileiras de títulos e rolagem horizontal.
- Componentes reutilizáveis de formulário, botões, grade e barra de navegação.

## Tecnologias

Next.js (App Router), React, Tailwind CSS e Font Awesome.

## Como executar

Requer Node.js 18 ou mais recente e a [API](https://github.com/ChristianGCa/final_mission_backend)
rodando.

```bash
npm install
echo "NEXT_PUBLIC_API_URL=<endereço da API>" > .env.local
npm run dev
```

Abra `http://localhost:3000`.

## Estrutura

```text
src/app/
├── login/  register/  profile-selection/  profile/  catalog/   # Páginas
├── components/   # Botões, formulários, grade, navegação e perfil
└── contexts/     # Estado global e chamadas à API
```
