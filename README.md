<p align="center">
  <img src=".github/capa.svg" width="100%" alt="Apresentação Bevilacqua: propostas e contratos em PDF" />
</p>

<p align="center">
  <a href="https://bevilacqua.vercel.app"><img src="https://img.shields.io/badge/ver%20no%20ar-000000?style=for-the-badge&logo=vercel&logoColor=white&labelColor=000000" alt="Ver no ar" /></a>
  <img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white&labelColor=000000" alt="Next.js" />
  <img src="https://img.shields.io/badge/React-000000?style=for-the-badge&logo=react&logoColor=white&labelColor=000000" alt="React" />
  <img src="https://img.shields.io/badge/TypeScript-000000?style=for-the-badge&logo=typescript&logoColor=white&labelColor=000000" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Tailwind%20CSS-000000?style=for-the-badge&logo=tailwindcss&logoColor=white&labelColor=000000" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Vercel%20Blob-000000?style=for-the-badge&logo=vercel&logoColor=white&labelColor=000000" alt="Vercel Blob" />
</p>

## Sobre
Sistema interno feito para a Bevilacqua Arquitetura e Engenharia gerar a apresentação comercial de projetos residenciais e a minuta de contrato em PDF. O painel monta a proposta com imagens ajustáveis, publica um link para o cliente e permite baixar a proposta em PDF. O contrato é gerado a partir de um modelo LaTeX.

## O que ele faz
- Exibe a apresentação em 12 etapas do projeto, do primeiro contato ao projeto executivo
- Painel `/admin` com atalhos para gerar proposta, gerar minuta e abrir a apresentação genérica
- Formulário de proposta com editor de enquadramento das fotos e layout padrão persistente
- Salva cada proposta com um slug próprio e serve o link para o cliente
- Exporta a proposta em PDF, uma seção por página A4, com html2pdf.js
- Cadastro do cliente (nome, CPF, cidade, condomínio, metragem, valor por m²) que gera a minuta em PDF, com valor total e parcela calculados
- Compila o contrato com Tectonic a partir de `contrato/contrato_template.tex`

## Como funciona
```mermaid
flowchart LR
  A[Painel /admin] --> B[Gerar proposta]
  A --> C[Cadastro da minuta]
  B --> D[(Vercel Blob)]
  D --> E[Link do cliente]
  C --> F[Modelo LaTeX]
  F --> G[Tectonic]
  G --> H[PDF do contrato]
```

Em produção as propostas ficam no Vercel Blob. Em desenvolvimento local são gravadas em `.data/propostas`. O binário do Tectonic é baixado na primeira geração de contrato.

## Tecnologias
| Camada | Ferramentas |
|---|---|
| Front-end | Next.js 16, React 19, TypeScript, Tailwind CSS 4, componentes Radix UI (estilo shadcn/ui) |
| Formulários | react-hook-form, zod |
| PDF | html2pdf.js, html2canvas, jsPDF, Tectonic (LaTeX) |
| Armazenamento e deploy | Vercel, Vercel Blob, Vercel Analytics |

## Como rodar
```bash
npm install
npm run dev
```

Abra `http://localhost:3000/admin`. Sem variáveis de ambiente, as propostas são salvas em disco local. Em produção na Vercel é preciso configurar o Vercel Blob (`BLOB_STORE_ID` ou `BLOB_READ_WRITE_TOKEN`). A variável opcional `BACKEND_URL` aponta para um backend externo de dados de proposta.

## Estrutura
```
app/
  admin/              painel interno
  apresentacao/       apresentação para o cliente
  gerar-proposta/     editor de proposta
  cadastro-minuta/    formulário do contrato
  api/contrato/       geração do PDF do contrato
  api/propostas/      CRUD, upload e layout padrão
components/proposta/  seções da apresentação e editor de imagens
lib/                  armazenamento, fases, slug, exportação em PDF
contrato/             modelo LaTeX do contrato
```

---
<sub>Feito por <a href="https://github.com/matheuscassiano07">Matheus Cassiano</a> · <a href="https://linkedin.com/in/matheus-cassiano-">LinkedIn</a></sub>
