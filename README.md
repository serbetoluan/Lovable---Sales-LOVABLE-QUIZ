# Quiz Funil de Vendas — Saúde Masculina

Funil de vendas completo estilo quiz/assessment, replicado e remodelado a partir do site `cuidarmaisvoce.com`. Construído com **React + TypeScript + TailwindCSS**, pronto para uso no **Lovable**.

---

## Como usar no Lovable

### Opção 1: Importar via GitHub (Recomendado)

1. Crie um repositório no GitHub e faça upload de todos os arquivos deste projeto.
2. Acesse [lovable.dev](https://lovable.dev) e crie um novo projeto.
3. Selecione "Import from GitHub" e conecte seu repositório.
4. O Lovable detectará automaticamente o projeto Vite + React.

### Opção 2: Criar projeto novo no Lovable e colar o código

1. Acesse [lovable.dev](https://lovable.dev) e crie um novo projeto em branco.
2. Abra cada arquivo listado abaixo e cole o conteúdo correspondente.
3. O Lovable irá compilar e exibir o resultado em tempo real.

---

## Estrutura de Arquivos

```
src/
├── App.tsx                          # Lógica principal de navegação entre telas
├── main.tsx                         # Ponto de entrada da aplicação
├── index.css                        # Estilos globais com Tailwind
├── data/
│   └── quizSteps.ts                 # Todas as perguntas e opções do quiz
└── components/
    ├── Logo.tsx                     # Componente de logo reutilizável
    ├── ProgressBar.tsx              # Barra de progresso
    ├── HeroScreen.tsx               # Tela inicial (advertorial)
    ├── QuizScreen.tsx               # Tela de perguntas do quiz
    ├── AlertScreen.tsx              # Tela de alerta sobre parasitas
    ├── AudioTestimonialScreen.tsx   # Tela com player de áudio + depoimento
    ├── LoadingScreen.tsx            # Tela de análise com loading animado
    ├── ResultScreen.tsx             # Tela de diagnóstico com porcentagens
    └── SalesPage.tsx                # Página de vendas final (VSL + checkout)
```

---

## Fluxo de Telas

| Tela | Descrição |
|------|-----------|
| Hero | Advertorial com headline e CTA inicial |
| Quiz (20 passos) | Perguntas de qualificação do lead |
| Alert | Tela de urgência sobre parasitas |
| Audio Testimonial 1 | Player de áudio + antes/depois |
| Audio Testimonial 2 | Player de áudio + botão "Gerar Protocolo" |
| Loading | Animação de análise das respostas |
| Result | Diagnóstico com barras de risco |
| Sales Page | VSL + oferta + depoimentos + FAQ |

---

## Personalização

### Alterar textos e perguntas
Edite o arquivo `src/data/quizSteps.ts`. Cada passo tem:
- `id`: identificador único
- `title`: título da pergunta
- `subtitle`: subtítulo opcional
- `type`: `single` | `multi` | `single-with-desc`
- `options`: array de opções com `id`, `label`, `emoji` e `description` opcional
- `nextScreen`: para desviar para telas especiais (`alert`, `audio-testimonial-1`, `audio-testimonial-2`)
- `showContinueButton`: exibe botão "Continuar" para perguntas de múltipla escolha

### Alterar o link de checkout
No arquivo `src/components/SalesPage.tsx`, localize a função `handleCheckout` e substitua a URL:

```typescript
const handleCheckout = () => {
  window.open("https://SEU-LINK-DE-CHECKOUT-AQUI.com", "_blank");
};
```

### Alterar cores
No arquivo `tailwind.config.js`, modifique a paleta `green` para a cor da sua marca.

### Alterar o preço
No arquivo `src/components/SalesPage.tsx`, localize as linhas com `R$ 37,90` e `R$ 8,27` e atualize.

### Alterar depoimentos
No arquivo `src/components/SalesPage.tsx`, edite o array `testimonials`.

### Alterar o tema do funil
Para adaptar para outro nicho (ex: emagrecimento, diabetes, etc.):
1. Atualize os textos em `quizSteps.ts`
2. Atualize os textos em `HeroScreen.tsx`, `AlertScreen.tsx`, `ResultScreen.tsx` e `SalesPage.tsx`
3. Ajuste as cores no `tailwind.config.js`

---

## Tecnologias

- **React 18** com TypeScript
- **TailwindCSS 3** para estilização
- **Vite 5** como bundler
- **Zero dependências externas** além do React

---

## Análise do Funil Original

O site original `cuidarmaisvoce.com` utiliza a plataforma **InLead** para construção de funis de quiz. A estrutura replicada aqui reproduz fielmente:

- O fluxo de 20+ perguntas de qualificação
- A lógica de "análise personalizada" (diagnóstico fake com barras de progresso)
- A tela de loading com animação de análise
- A página de vendas com ancoragem de preço e múltiplos CTAs
- Os elementos de prova social (depoimentos, antes/depois)
- O design mobile-first com cores verde/branco
