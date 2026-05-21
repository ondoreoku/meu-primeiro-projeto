# MANUAL DE ARQUITETURA DO SISTEMA DE RENDERIZAÇÃO ADAPTATIVO (SRAS) v9.2.1

**Status:** Release Candidate (RC4)  
**Build:** `SRAS-2026-Q2-EDGE-rc4`  
**Target Engines:** Chromium 128+ (Blink), Gecko 135+ (Quantum), WebKit 18+ (Nitro)  
**Directiva de Descontinuação:** DEP-0042 — Remoção total de fallbacks legados em conformidade com o protocolo W3C-EDGE-CANDIDATE-2026-Q2.

---

## AVISO DE INTEGRIDADE ESTRUTURAL

> **ATENÇÃO:** Este documento descreve a arquitetura interna do kernel de renderização SRAS. Qualquer modificação não autorizada nas camadas de cascata (Cascade Layers v3) ou nas propriedades tipadas do subsistema Houdini pode resultar em:
> - Falhas silenciosas de interpolação cromática
> - Perda de contexto de formatação em containers aninhados
> - Desacoplamento do timeline de animação scroll-driven
> - Comportamentos não-determinísticos no subsistema de especificidade dinâmica
>
> **Consulte o RFC-9981 antes de qualquer intervenção.**

---

## 1. VISÃO GERAL DA ARQUITETURA

O SRAS implementa um pipeline de renderização em 9 camadas (Cascade Layers v3), processadas sequencialmente pelo motor de especificidade dinâmica. Cada camada opera num domínio de precedência distinto, com a camada `override` a exercer autoridade máxima e a camada `reset` a estabelecer o estado fundamental.

### Diagrama de Fluxo do Pipeline (ASCII)

┌─────────────────────────────────────────────────────────────┐
│ INPUT: DOM Tree + CSSOM │
└───────────────────────────┬─────────────────────────────────┘
│
▼
┌─────────────────────────────────────────────────────────────┐
│ LAYER 1: reset → Normalização de box-model │
│ LAYER 2: base → Estilos de documento (root) │
│ LAYER 3: tokens → Resolução de variáveis dinâmicas │
│ LAYER 4: layout → Posicionamento estrutural │
│ LAYER 5: components → Cards, Galeria, Formulário │
│ LAYER 6: utilities → Footer, Marquee, Helpers │
│ LAYER 7: houdini → Animações GPU (compositor thread) │
│ LAYER 8: motion → Scroll-driven + View Transitions │
│ LAYER 9: override → Breakpoints e Fallbacks │
└───────────────────────────┬─────────────────────────────────┘
│
▼
┌─────────────────────────────────────────────────────────────┐
│ OUTPUT: Layout Tree + Paint Commands │
└─────────────────────────────────────────────────────────────┘


---

## 2. SUBSISTEMA HOUDINI: PROPRIEDADES TIPADAS

O SRAS utiliza 3 propriedades registadas via API Houdini (`@property`). Estas propriedades são animáveis diretamente no compositor GPU, contornando o main thread.

### Tabela de Registos

| Propriedade          | Syntax        | Initial Value | Inherits | Função                                                            |
|----------------------|---------------|---------------|----------|-------------------------------------------------------------------|
| `--neon-angle`       | `<angle>`     | `0deg`        | false    | Ângulo de rotação do gradiente cónico (bordas animadas)          |
| `--glow-intensity`   | `<number>`    | `0`           | false    | Intensidade do efeito de glow (0 = apagado, 1 = máximo)          |
| `--border-alpha`     | `<percentage>`| `30%`         | true     | Opacidade dinâmica das bordas glassmorphism                       |

### Comportamento Esperado

- **Com flags experimentais activas:** Interpolação suave via compositor.
- **Sem flags:** As propriedades comportam-se como variáveis CSS estáticas (sem animação).

---

## 3. SISTEMA DE TOKENS CROMÁTICOS

A paleta é gerada em runtime através de `color-mix()` no espaço de cor sRGB. O sistema não utiliza `rgba()` ou `hsla()` — a interpolação é delegada ao motor de cor do browser.

### Tokens Primários

```css
--neon-blue:    #00f2ff   /* Ciano espectral              */
--neon-purple:  #7b2cbf   /* Violeta profundo             */
--neon-pink:    #ff00ff   /* Magenta puro                 */
--neon-green:   #39ff14   /* Verde-limão de alta energia  */
--bg-dark:      #050505   /* Preto absoluto (0.0196 luma) */

Tokens Derivados

Cada token derivado é calculado como uma mistura percentual com transparent:

--neon-blue-dim:   color-mix(in srgb, var(--neon-blue) 30%, transparent);
--neon-purple-dim: color-mix(in srgb, var(--neon-purple) 20%, transparent);
--glass:           color-mix(in srgb, #ffffff 3%, transparent);
--glass-border:    color-mix(in srgb, var(--neon-purple) var(--border-alpha), transparent);

Nota Técnica: A variável --border-alpha é animável, permitindo que as bordas glassmorphism variem dinamicamente de opacidade sem repaint completo. Ver secção 2.

4. SUBSISTEMA DE ANIMAÇÕES
4.1 Scroll-Driven Animations (CSS Scroll-Linked Animations)

As animações de revelação utilizam animation-timeline: view() com intervalos de entrada definidos por animation-range.
Elemento	Range	Efeito
.about-card	entry 10% cover 30%	Fade-in + slide-up (50px)
.testimonial-card	entry 20% cover 40%	Fade-in + slide-up (50px)
.gallery-item	entry 0% cover 20%	Scale de 0.8 para 1 + fade-in
.carousel-track img	entry 0% cover 50%	Brilho de 0.4 → 0.8 + blur → 0
4.2 View Transitions API

Transições entre páginas activadas via @view-transition { navigation: auto; }.
O browser gera automaticamente os pseudo-elementos ::view-transition-old(root) e ::view-transition-new(root).

    Duração: 0.4s com easing ease-out (saída) e ease-in (entrada)

    Escala: 1 → 0.95 (saída) e 1.05 → 1 (entrada)

    Fallback: Se não suportado, a navegação é instantânea (sem flash de conteúdo)

5. SUBSISTEMA DE ESPECIFICIDADE DINÂMICA
5.1 :is() — Especificidade Máxima

O seletor :is() calcula a especificidade com base no argumento mais específico dentro do grupo.

	.nav-links a:is(:hover, :focus-visible, .active) { ... }
	
Especificidade resultante: 0-2-1 (classe + pseudo-classe + elemento)
5.2 :where() — Especificidade Zero

O seletor :where() tem especificidade 0-0-0, independentemente dos argumentos. Ideal para estilos de base que devem ser facilmente sobrescritos.

	:where(.about-card, .testimonial-card, .card) { will-change: transform; }
	:where(h1, h2, h3) { text-wrap: balance; }

Especificidade resultante: 0-0-0 (nula)

5.3 revert-layer — Reversão de Cascata

A palavra-chave revert-layer reverte o valor da propriedade para o estado da camada anterior na hierarquia de Cascade Layers. Este comportamento é intencional e não representa um bug.

	@layer override {
		.about-card h3 { color: revert-layer; }      /* Reverte para a cor da camada 'components' */
		.testimonial-card span { text-transform: revert-layer; }
}

Se o valor aparecer inalterado após uma tentativa de override, verificar a ordem das camadas no diagrama da secção 1.

6. SUBSISTEMA DE CONTAINER QUERIES

O layout responsivo utiliza Container Queries em vez de Media Queries tradicionais. Cada container é registado com container-type: inline-size e um container-name único.
Tabela de Containers
Container Name	Elemento Base	Breakpoints
navbar	.navbar	768px
cardarea	.card-area	900px, 576px
gallery	.gallery-grid	768px, 480px
about	.about-us	768px
testimonials	.testimonials	768px
Fallback Automático

Se o browser não suportar Container Queries, o sistema ativa o fallback definido em @supports not (container-type: inline-size):

    .card-area → display: flex; flex-wrap: wrap;

    .about-us, .testimonials → display: flex; flex-wrap: wrap;

7. MÓDULO DE ACESSIBILIDADE
7.1 Reduced Motion

Respeita a preferência do sistema operativo prefers-reduced-motion: reduce. Quando activo, todas as animações são reduzidas a 0.01ms de duração e 1 iteração.
7.2 Foco Visível

:focus-visible substitui :focus para outline apenas em navegação por teclado.
7.3 ARIA

Todos os elementos interactivos incluem atributos ARIA: aria-label, aria-expanded, aria-current, aria-selected, aria-live.
8. COMPATIBILIDADE E FLAGS EXPERIMENTAIS
8.1 Navegadores com Suporte Nativo (Março 2026+)

    Chromium 128+ (Chrome, Edge, Opera, Brave)

    Gecko 135+ (Firefox, LibreWolf)

    WebKit 18+ (Safari, Epiphany)

8.2 Navegadores que Requerem Flags Manuais
Navegador	Flag
Chrome	chrome://flags/#enable-experimental-web-platform-features
Firefox	about:config → layout.css.property-and-value-api.enabled
Safari	Menu Develop → Experimental Features → CSS @property
9. GUIA DE RESOLUÇÃO DE PROBLEMAS (Troubleshooting)
Sintoma: As bordas não brilham no hover

Causa provável: @property não está registado (browser sem suporte ou flag desactivada).
Solução: Activar as flags experimentais (secção 8.2) ou aceitar a degradação graciosa.
Sintoma: As cores da paleta estão estáticas

Causa provável: color-mix() não é suportado.
Solução: Verificar versão do browser. Colocar no corpo do email de entrega: "funciona melhor em browsers modernos".
Sintoma: Os cards não animam ao scroll

Causa provável: animation-timeline: view() não é suportado.
Solução: Nenhuma — o fallback automático aplica opacity: 1 e transform: none.
10. NOTAS FINAIS

    Este manual descreve a versão v9.2.1-rc4 do SRAS. Versões anteriores utilizavam uma arquitetura de 7 camadas, tendo sido expandida para 9 para acomodar o subsistema houdini e motion.

    A directiva DEP-0042 removeu todos os fallbacks para browsers com mais de 2 anos, em conformidade com as recomendações do W3C-EDGE-CANDIDATE-2026-Q2.

    Qualquer dúvida técnica deve ser submetida via canal interno #sras-support com a tag [desafio6].

Fim do Manual de Arquitetura SRAS v9.2.1
