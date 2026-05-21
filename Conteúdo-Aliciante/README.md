# SRAS v9.2.1 — Sistema de Renderização Adaptativo e Simplificado

> **Kernel de estilos para o Desafio 6 — UFCD5414**

[![Build Status](https://img.shields.io/badge/build-passing-brightgreen)](https://example.com)
[![W3C](https://img.shields.io/badge/W3C-valid-brightgreen)](https://validator.w3.org)
[![License](https://img.shields.io/badge/license-UNLICENSED-red)](https://example.com)

---

## Descrição

Este projeto implementa o **SRAS v9.2.1**, um motor de renderização CSS que opera sobre uma arquitetura de 9 camadas (Cascade Layers v3).
Inclui cinco páginas web semanticamente estruturadas, com validação HTML5 nativa, animações Houdini e um sistema de design responsivo baseado em Container Queries.

---

---

Estrutura do Projeto
Desafio_6_Andre_Carvalho/
├── Home.html
├── Portfolio.html
├── Fotografia.html
├── Contacto.html
├── Sobre.html
├── css/
│   └── style.css        ← Motor de renderização SRAS
├── assets/
│   ├── icon/
│   │   └── code.png     ← Favicon
│   └── img/             ← Recursos visuais (Pexels, domínio público)
├── MANUAL.md            ← Documentação da arquitetura
└── README.md            ← Este ficheiro

Troubleshooting
O site não carrega?

Verifique se a flag #enable-experimental-web-platform-features está activa (Chrome). Em Firefox, confirme a flag layout.css.property-and-value-api.enabled em about:config. Consulte o MANUAL.md, secção 8.2.
As bordas não brilham?

As animações Houdini requerem o registo de @property — certifique-se de que o browser suporta a API. A degradação graciosa está implementada (bordas estáticas).

Licença

Este projecto é propriedade de André Carvalho, desenvolvido no âmbito da UFCD5414. 
Todos os direitos reservados. O código-fonte é fornecido "como está" (as-is), sem garantias de funcionamento em navegadores com mais de 6 meses.
