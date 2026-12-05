# Fernando Sousa

**Full-stack developer & IT lead** — Rio de Janeiro, Brasil.

Eu projeto, construo e opero os sistemas que um cartório de registro civil usa todos os dias: do banco de dados ao deploy, com usuários e prazos reais. Portfólio completo com estudos de caso: **[fernando-sousa.pages.dev](https://fernando-sousa.pages.dev)**

## Em produção

| Sistema | O que é | Stack |
|---|---|---|
| **Central Prime** | Helpdesk & ITSM multitenant para dois cartórios — chamados com SLA, inventário com agente nativo Windows, comunicador interno, qualidade, auditoria imutável (ISO 27001 / ITIL v4 / LGPD). 1.083 testes. | TypeScript · React · PostgreSQL (RLS) · Docker · C# |
| **PALEO** | Leitura e indexação de livros registrais: PDF/foto → campos com evidência → revisor humano → XML validado no XSD do sistema oficial. 600+ testes, 91% de cobertura no pipeline. | Python · FastAPI · PostgreSQL · React |
| **Terrax** | Geoportal de análise de imóveis rurais: pipeline geoespacial com 6 fontes públicas (Copernicus, Sentinel-2, MapBiomas, INPE, ANM, SICAR), PWA 3D offline e app iOS. | Python/GDAL · MapLibre · SwiftUI |
| **Bots financeiros** | Automação de contas a pagar e lançamentos no WhatsApp: deduplicação, planilha/Drive, backup cifrado em 3 destinos. 240+ testes. | Python · FastAPI · Docker |
| **Triagem de e-mail** | Classificação da caixa de atendimento com checklists oficiais e rascunho de resposta; painel com métricas. 2.171 e-mails/mês. | Node.js · Gmail API · Docker |

Os repositórios acima são privados (dados de cartório). Arquitetura, decisões e métricas estão nos estudos de caso do [portfólio](https://fernando-sousa.pages.dev).

## Open source

- **[godlypaper](https://github.com/fsilva-it/godlypaper)** — live wallpapers para macOS (vídeo + web), Swift nativo, CI, releases com Sparkle
- **[godlypaper-gallery](https://github.com/fsilva-it/godlypaper-gallery)** — galeria comunitária com moderação por PR, zero infra
- **[homebrew-godlypaper](https://github.com/fsilva-it/homebrew-godlypaper)** — tap do Homebrew
- **[python-automation](https://github.com/fsilva-it/python-automation)** — scripts de automação para tarefas reais

## Stack

`TypeScript/Node` `Python/FastAPI` `React` `PostgreSQL` `Swift` `C#` `Docker` `Linux` `Windows Server/AD` `Cloudflare` `PowerShell` `Git`

## Como eu trabalho

- Testes antes de publicar; correção provada por mutação quando dá
- Segurança como requisito: segredos fora do código, RBAC default-deny, criptografia em repouso
- Documentação viva: ponto de retomada, changelog e decisões em todo projeto
- Operação de verdade: backup com restauração provada, monitoramento, plano de volta em cada deploy

📫 **Contato:** [GitHub](https://github.com/fsilva-it) · [fernandosilva5919@outlook.com](mailto:fernandosilva5919@outlook.com)
