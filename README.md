<h1 align="center">Deyvid Nunes</h1>

<p align="center">
  Desenvolvedor Backend · Python e TypeScript<br>
  Bacharelado em Ciência da Computação · UFAPE<br>
  Garanhuns, PE
</p>

<p align="center">
  <a href="https://linkedin.com/in/deyvid-nunes"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:deyvidnunes99@gmail.com"><img src="https://img.shields.io/badge/E--mail-D14836?style=for-the-badge&logo=gmail&logoColor=white" /></a>
</p>

---

## Sobre

Desenvolvo APIs com foco em regras de negócio consistentes, segurança e confiabilidade em produção. Trabalho com **Python** e **TypeScript/NestJS** no backend, e uso **React** e **Next.js** para entregar soluções de ponta a ponta.

Atualmente, aprofundo meus conhecimentos em arquitetura de software, LLMs e RAG.

## Projeto em destaque

### Lume · E-commerce Fullstack (2026)

[**Ver demo**](https://ecommerce-seven-wine.vercel.app) · [**Código**](https://github.com/DeyvidNunes/Lume_E-commerce-Fullstack)

[![Página inicial da loja Lume](assets/lume-home.png)](https://ecommerce-seven-wine.vercel.app)

Loja virtual com catálogo, checkout e painel administrativo, em que preço, pagamento e estoque precisam continuar corretos mesmo quando algo foge do fluxo ideal.

- **Preço confiável:** o valor não pode depender do que chega do navegador. O backend calcula tudo em centavos e grava um snapshot dos produtos em cada pedido.
- **Webhooks repetidos:** a Stripe pode reenviar um evento. Assinatura validada, processamento idempotente e transações evitam baixa de estoque ou e-mail duplicados.
- **Falhas de notificação:** o e-mail de confirmação (Resend) só sai após o commit, então um erro no envio não desfaz a compra.
- **Acesso e abuso:** autenticação com Clerk/JWT, perfis de cliente e admin, rate limiting de 100 requisições por minuto no geral e 5 no checkout, e validação de uploads pelo conteúdo do arquivo.
- **Leituras repetidas:** o catálogo tem cache de 60 segundos, para não consultar o banco a cada visita.

**Em produção:** API no Render, frontend na Vercel e banco no Supabase · 19 endpoints documentados em Swagger · testes em Jest para carrinho, checkout e webhook · 7 cenários ponta a ponta com pagamentos em modo de teste

**Stack:** NestJS · TypeScript · PostgreSQL · TypeORM · Next.js · Stripe · Clerk · Resend

---

## Tecnologias

**Linguagens**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)

**Backend**

![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white)

**Bancos de dados e ORM**

![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![TypeORM](https://img.shields.io/badge/TypeORM-FE0803?style=flat-square&logo=typeorm&logoColor=white)
![Sequelize](https://img.shields.io/badge/Sequelize-52B0E7?style=flat-square&logo=sequelize&logoColor=white)

**Frontend**

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![Fetch API](https://img.shields.io/badge/Fetch_API-005A9C?style=flat-square)

**Deploy e ferramentas**

![Render](https://img.shields.io/badge/Render-46E3B7?style=flat-square&logo=render&logoColor=black)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white)
![Swagger](https://img.shields.io/badge/Swagger-85EA2D?style=flat-square&logo=swagger&logoColor=black)
![Jest](https://img.shields.io/badge/Jest-C21325?style=flat-square&logo=jest&logoColor=white)
![Docker](https://img.shields.io/badge/Docker_(noções)-2496ED?style=flat-square&logo=docker&logoColor=white)

## GitHub Contributions

<p align="center">
  <picture>
    <source
      media="(prefers-color-scheme: dark)"
      srcset="https://raw.githubusercontent.com/DeyvidNunes/DeyvidNunes/output/github-snake-dark.svg"
    />
    <source
      media="(prefers-color-scheme: light)"
      srcset="https://raw.githubusercontent.com/DeyvidNunes/DeyvidNunes/output/github-snake.svg"
    />
    <img
      alt="GitHub contribution snake animation"
      src="https://raw.githubusercontent.com/DeyvidNunes/DeyvidNunes/output/github-snake.svg"
    />
  </picture>
</p>
