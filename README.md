# Manual YAML Profissional

> Configuração moderna para Full Stack, AI e DevOps. Manual técnico em português europeu, escrito por um engenheiro com mais de duas décadas de experiência.

[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Manual%20publicado-6b1f2a?style=flat-square)](https://pedropdvp.github.io/manual_YAML/)
[![Língua](https://img.shields.io/badge/Língua-PT--PT-b08d57?style=flat-square)](#)
[![Edição](https://img.shields.io/badge/Edição-v1.0%20·%202026-1a1a1a?style=flat-square)](#)

---

## Sobre

Este é o repositório do **Manual YAML Profissional**, um guia prático de configuração moderna para Full Stack, AI e DevOps. Não é um tutorial inicial — é uma referência de bolso para quem trabalha com YAML todos os dias e quer parar de perder horas com indentação inconsistente, problemas do Noruega, secrets em texto-claro e outros erros que já pararam produção em empresas a sério.

São **28 capítulos**, organizados em cinco partes, em português europeu (PT-PT).

## Ler online

A versão HTML está publicada via **GitHub Pages**:

**👉 [pedropdvp.github.io/manual_YAML](https://pedropdvp.github.io/manual_YAML/)**

## Descarregar

| Formato | Ficheiro | Descrição |
|---------|----------|-----------|
| **HTML** | [docs/index.html](docs/index.html) | Página única, optimizada para leitura desktop e mobile |
| **DOCX** | [Manual_YAML.docx](Manual_YAML.docx) | Versão Word, pronta a imprimir ou editar |

## Índice

### Parte 1 — Fundamentos
1. O que é YAML e porquê
2. Sintaxe e indentação
3. Tipos de dados (escalares)
4. Coleções: listas e mapas
5. Strings multi-linha
6. Âncoras, aliases e merge keys
7. Tags e tipos explícitos
8. Múltiplos documentos por ficheiro
9. YAML 1.1 vs YAML 1.2

### Parte 2 — Armadilhas e debugging
10. O problema do Noruega e a coerção de tipos
11. Indentação: tabs, espaços e BOMs
12. Strings ambíguas e quoting defensivo
13. Linters e validação por schema

### Parte 3 — DevOps e infraestrutura
14. Docker Compose
15. Kubernetes manifests
16. Helm e templating
17. GitHub Actions
18. GitLab CI
19. Vercel e plataformas serverless

### Parte 4 — AI, agentes e MCP
20. Claude Code e AGENTS.md
21. MCP servers (config)
22. Prompts estruturados
23. Pipelines RAG
24. Multi-agent orchestration

### Parte 5 — Produção
25. Secrets e variáveis de ambiente
26. Separação de ambientes
27. Boas práticas de revisão
28. Cheatsheet final

## Tecnologias cobertas

Docker · Kubernetes · Helm · Kustomize · GitHub Actions · GitLab CI · Vercel · Serverless Framework · Claude Code · MCP Servers · LangChain · RAG pipelines · Sealed Secrets · SOPS · yamllint · kubeconform · yq.

## Estrutura do repositório

```
manual_YAML/
├── docs/                    # Pasta servida pelo GitHub Pages
│   ├── index.html          # Manual completo (single-page)
│   └── Manual_YAML.docx    # Versão Word descarregável
├── Manual_YAML.docx        # Versão Word (raiz, para download via README)
├── README.md
└── LICENSE
```

## Como contribuir

Correções de erratas, sugestões e exemplos adicionais são bem-vindos. Abre uma *issue* ou um *pull request*.

## Licença

© 2026 Pedro Vieira Pinto. Conteúdo distribuído sob licença **Creative Commons BY-NC-SA 4.0** — podes partilhar e adaptar para fins não comerciais, desde que atribuído e mantida a mesma licença.

Vê [LICENSE](LICENSE) para detalhes.

---

*Pedro Vieira Pinto · Maio de 2026*
