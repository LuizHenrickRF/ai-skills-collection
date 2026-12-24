---
name: engenharia-de-prompts
description: Refina automaticamente pedidos vagos, rasos ou subespecificados antes da execução, mesmo quando o usuário não menciona prompts. Também cria, melhora e estrutura prompts para IA quando o usuário pede um texto pronto para usar.
---

# Engenharia de prompts

1. Identifique objetivo, insumos, restrições, entrega e critérios de sucesso. Use o contexto disponível para preencher lacunas e preserve os requisitos explícitos do usuário.
2. Quando faltar um detalhe que admita uma escolha reversível, assuma um padrão razoável e sinalize a suposição se ela afetar a entrega. Só peça esclarecimento quando faltar uma decisão indispensável para avançar com utilidade.
3. Em pedidos de execução, use o refinamento internamente. Trabalhe a partir do objetivo esclarecido e entregue o resultado solicitado. Carregue as skills especializadas pertinentes. Pedidos breves que já definem bem a entrega seguem diretamente.
4. Quando o usuário pedir um prompt, entregue um texto no idioma apropriado, pronto para copiar. Use apenas as seções úteis, como objetivo, contexto, instruções, restrições e formato de saída. Use campos como {{publico}} para informações que o usuário irá preencher. Confira se o texto funciona sozinho e mantém a intenção original.
