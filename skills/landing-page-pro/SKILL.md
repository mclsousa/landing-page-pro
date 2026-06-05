---
name: landing-page-pro
description: Cria landing pages de captação de leads de alta conversão para qualquer profissional ou negócio (personal trainer, advogado, médico, dentista, nutricionista, psicólogo, fisioterapeuta, corretor, engenheiro, arquiteto, contador, veterinário, esteticista, barbearia, restaurante, agência, curso, e outros). A ESTRUTURA, O LAYOUT E O VISUAL são definidos por uma imagem de referência de uma landing page completa que o usuário fornece — a skill replica fielmente a estrutura, a ordem das seções e o design da imagem, SEM impor template próprio. A skill garante o que a imagem não traz: copy de alta conversão em cada bloco, compliance do conselho da profissão (OAB, CFM, CRO, CREF, CRECI, CREA, CRN, CFP, CAU, CRMV, CREFITO, CDC, etc.), textos legais (política de privacidade e termos de uso), microcopy e LGPD. Use SEMPRE que o usuário pedir "cria uma landing pra [profissão/negócio]", "landing page pra [cliente]", "skill landing-page", ou enviar imagem de referência pedindo uma página de captação. Dispare mesmo sem a palavra "skill".
---

# Landing Page Pro

Cria landing pages de captação de leads onde **a imagem de referência define toda a estrutura, ordem das seções, layout e visual**, e a skill garante o que a imagem não fornece: copy de alta conversão, compliance da profissão, textos legais e microcopy.

## Princípio central — a imagem é o mapa, não a sugestão

**A IMAGEM manda na estrutura e no visual. A SKILL manda na conversão e no compliance.**

Esta skill NÃO tem template fixo de seções. NÃO existe "ordem padrão", "hero sempre com foto à direita", "sempre tem pra-quem-é/não-é". **Tudo isso vem da imagem.** Se a imagem tem 6 seções numa certa ordem, a landing tem 6 seções naquela ordem. Se a imagem tem 14, são 14. Replique fielmente:
- a **estrutura** (quais seções existem e em que ordem)
- o **layout de cada seção** (composição, alinhamento, posição de imagem/texto)
- o **visual** (paleta, tipografia, estilo de componentes, espaçamento, tom de animação)

Duas landings de profissões diferentes (ou da mesma profissão com imagens diferentes) devem sair **visivelmente diferentes**, porque seguem imagens diferentes. Se todas saírem parecidas, a skill está errada — está impondo template em vez de seguir a imagem.

Da **skill** vêm: a copy de alta conversão que preenche cada bloco que a imagem define, o compliance do conselho, os textos legais, a microcopy e a LGPD. Isso a imagem nunca fornece — é o diferencial da skill.

## Passo 1 — Ler a imagem e mapear a estrutura

O usuário fornece a imagem de uma landing page completa. Antes de tudo, analise-a e **mapeie a estrutura real**, de cima a baixo:

1. **Liste as seções na ordem em que aparecem** (ex: "1. header com logo central + menu; 2. hero full-bleed com vídeo de fundo e título centralizado; 3. faixa de logos; 4. grid de 3 serviços; 5. depoimento único grande; 6. CTA com formulário; 7. rodapé"). Esta lista É a estrutura da landing — não uma estrutura inventada.
2. **Para cada seção, descreva o layout**: composição, alinhamento, posição de imagem vs texto, nº de colunas/cards, etc.
3. **Extraia o visual**: paleta (hex aproximado), tipografia (estilo, peso, hierarquia), estilo de botões/cards/bordas/sombras/radius, densidade, clima (minimalista/premium/energético/sóbrio), e o tom de motion sugerido.

Replique tudo isso. Se houver mais de uma imagem (até 3), use cada uma para a parte que melhor representa, mantendo coerência.

**Se o usuário NÃO enviou imagem:** peça uma referência visual em uma linha. O fluxo desta skill depende da imagem — sem ela, não há como evitar o template genérico. Só siga sem imagem se o usuário insistir, e nesse caso avise que o resultado será mais padrão.

## Passo 2 — Capturar o contexto (rápido)

Precisa de: **profissão/negócio** (obrigatório → compliance + copy), e idealmente **nicho**, **cidade**, **modalidade**, **público**, **diferencial**. Se faltar a profissão, pergunte. Para o resto, use o que foi dito e siga. Escolha a **stack** pelo pedido: Next.js (se mencionar Vercel/deploy/projeto/form real) ou HTML/CSS/JS puro (se "rápido"/"sem build"/protótipo). Na dúvida, Next.js. Consulte `references/profissoes.md` para compliance e perfil de copy.

## Passo 3 — Construir seguindo a imagem

Construa replicando a estrutura mapeada no Passo 1, com o visual da imagem, e preencha cada bloco com a copy de alta conversão (Passo 4). NÃO adicione nem remova seções por conta própria; siga a imagem. A única flexibilidade: se a imagem claramente não tem um formulário/CTA de captação e a landing é de captação, garanta que exista um ponto de conversão (formulário ou CTA de WhatsApp) — porque sem isso não é landing de captação. Fora isso, a imagem manda.

**NÃO rodar Lighthouse, NÃO subir servidor para auditar, NÃO gerar relatórios.** Performance vem das regras técnicas, não de auditoria.

## Passo 4 — Copy de alta conversão

A copy é o que transforma visitante em lead. Preencha cada seção que a imagem definir com texto persuasivo:

- **Headline:** promessa concreta e específica ligada à dor do público — nunca vaga ("transforme sua vida", "soluções de qualidade").
- **Foco no benefício, não no recurso:** o que o cliente ganha, não o que o profissional faz.
- **Prova e especificidade:** números, autoridade, credenciais (marque os reais como placeholder).
- **CTAs específicos à ação:** "Agendar avaliação", "Conversar sobre meu caso", "Receber análise" — nunca "Saiba mais"/"Clique aqui".
- **Gatilhos de conversão** (use com ética e dentro do compliance): prova social, escassez real, autoridade, reciprocidade (ex: primeira consulta orientativa), quebra de objeção.
- **Sequência psicológica** quando a estrutura permitir: atenção → interesse → desejo → ação; conecte dor → solução → prova → ação.
- **Microcopy que converte:** rótulos de formulário curtos, CTA do botão na primeira pessoa quando couber ("Quero minha avaliação"), aviso de privacidade que reduz fricção.
- Texto separado do código (`src/content/landing.ts` no Next; objeto no topo no HTML). Nunca hardcoded.
- Tom, dores e gatilhos adaptados à profissão (`references/profissoes.md`).
- Marque claramente os **placeholders** a substituir (números, depoimentos, registro do conselho, WhatsApp).

## Compliance da profissão (crítico — ver references/profissoes.md)

Antes de escrever a copy, consulte o perfil. Regra geral: **"informar e gerar autoridade" > "prometer resultado".** Saúde (CFM, CRO, CREFITO, CRN, CFP) e advocacia (OAB) nunca prometem cura/resultado garantido; sem sensacionalismo; before/after só onde o conselho permite; depoimentos conforme a regra de cada área (psicólogo tem forte restrição). Negócios sem conselho (barbearia, restaurante, agência) seguem o CDC: sem propaganda enganosa. Ao final, liste em nota curta quais regras foram aplicadas.

## Textos legais e microcopy

- **Política de Privacidade** específica à coleta da landing (nome, e-mail, telefone, cookies): finalidade, base legal LGPD, direitos do titular, contato do controlador. Não genérica.
- **Termos de Uso**.
- **Disclaimer obrigatório:** textos legais são rascunho-base, não aconselhamento jurídico; recomende revisão por advogado para casos sensíveis.
- **Microcopy:** labels e placeholders do formulário, botão de envio, mensagens de sucesso/erro/loading, aviso LGPD do formulário, banner de cookies (com recusa real), mensagem pré-preenchida do WhatsApp.

## Regras técnicas

- **Mobile first** — a maioria do tráfego é celular.
- **Performance de imagem** — WebP/AVIF, `next/image` (ou `loading="lazy"` + `width/height` no HTML), hero priorizado.
- **Placeholders de imagem dimensionados** — todo espaço que o cliente vai preencher com imagem real recebe um placeholder visível com a dimensão escrita dentro (ex: `PNG 1080x1350`, `SVG 200x60`), na proporção que aquele espaço tem na imagem de referência. Nunca espaço vazio ou stock chumbado.
- **Motion** — coerente com o tom da imagem; animar só `transform`/`opacity`; respeitar `prefers-reduced-motion`; hero aparece sem depender de JS. Em profissões sóbrias (advogado, médico, psicólogo), conter o motion mesmo que a imagem sugira mais.
- **Formulário com fallback** — Next: envio via Resend; se falhar, cair para mailto/WhatsApp. Nunca perder o lead.
- **LGPD** — banner funcional (recusa real), aviso no formulário, `/politica-de-privacidade` específica.
- **SEO** — metadata, sitemap, robots.txt, Open Graph, Schema apropriado.
- **Acessibilidade** — h1 único → h2 → h3, listas semânticas, ARIA no menu, contraste AA.
- **Drawer mobile fora do header**; **botão flutuante WhatsApp com delay ~600ms**; **sem classes Tailwind numéricas inválidas**.

## Licenças

Fontes com licença aberta (Google Fonts, Fontshare, OFL); ícones com licença permissiva (Tabler/Lucide/Phosphor). Não usar foto de stock como se fosse cliente real. Depoimentos/números/selos são placeholders a substituir; publicar com dados falsos é propaganda enganosa.

## Entrega

Informe ao usuário: que a estrutura e o visual seguiram a imagem de referência; o que é placeholder a substituir (fotos, depoimentos, números, registro do conselho, WhatsApp); a nota de compliance aplicado; o disclaimer dos textos legais; e que o Lighthouse pode ser rodado manualmente por ele (aba anônima) se quiser medir performance.

## Referências

- `references/profissoes.md` — Perfis por profissão: compliance do conselho, tom, dores, gatilhos, prova social permitida. **Leia antes de escrever a copy.**
