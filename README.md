# Estética Automotiva 3D

Site com hero 3D, configurador de veículos com pontos clicáveis, níveis de tratamento,
orçamento, agendamento e painel administrativo (`/#admin`).

É um site estático: não precisa de build nem de `npm install`.

## Estrutura

```
estetica-automotiva-3d/
├── public/
│   ├── index.html     # site completo (design, 3D, agendamento e painel)
│   └── robots.txt
├── vercel.json        # configuração da Vercel e cabeçalhos de segurança
├── package.json       # scripts para rodar localmente
├── .gitignore
└── README.md
```

## Rodar no computador

Requer Node.js 18 ou superior.

```
npm run dev
```

Abra http://localhost:3000

## Publicar na Vercel (via GitHub)

1. Crie um repositório vazio no GitHub.
2. Na pasta do projeto:
   ```
   git init
   git add .
   git commit -m "Primeira versão"
   git branch -M main
   git remote add origin https://github.com/SEU-USUARIO/SEU-REPOSITORIO.git
   git push -u origin main
   ```
3. Em vercel.com, clique em **Add New → Project**, importe o repositório e clique em **Deploy**.
   Não altere nenhuma configuração: o `vercel.json` já define a pasta `public`.

Alternativa sem GitHub: `npx vercel` na pasta do projeto, ou arraste a pasta em vercel.com/new.

## Primeiros passos após publicar

1. Abra `seu-site.vercel.app/#admin` e crie a senha de administrador.
2. Em **Serviços**, preencha preços e tempos. Em **Configurações**, preencha nome, WhatsApp e horários.

## Limitações

- Os dados (agendamentos, preços, textos) ficam no `localStorage` do navegador. Agendamentos de
  clientes não aparecem no painel de outro aparelho, e a senha do painel não é segura.
- As bibliotecas Three.js e as fontes vêm de CDN (cdnjs e Google Fonts).
- Próxima etapa para uso real: backend com banco de dados e login (ex.: Supabase) e, depois,
  loja com Mercado Pago ou Stripe.
