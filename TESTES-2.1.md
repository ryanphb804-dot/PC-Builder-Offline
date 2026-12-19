# PC Builder Offline 2.1.0 — Compatibilidade e catálogo

## Novidades
- Aba **Compat.** com verificações locais para CPU/placa-mãe, RAM/placa-mãe, dual channel, GPU/gabinete, fonte, conectores, SSD/placa-mãe, cooler e fans/RGB.
- Quatro estados: Compatível, Atenção, Incompatível e Não verificado.
- Catálogo local inicial com referências de CPUs, placas-mãe e GPUs.
- Seleção de modelo no cadastro de oferta com preenchimento automático dos campos conhecidos.
- Cadastro manual de modelos no catálogo; os registros personalizados são salvos no backup JSON.
- Kits podem guardar especificações por slot coberto; a RAM inclusa no kit é combinada com um módulo marcado como adicional, sem alterar o preço do kit.
- Catálogo e regras funcionam sem conexão com a internet.

## Limites importantes
- A base inicial é enxuta e não representa todos os SKUs/revisões. GPUs listadas como referência de chip não fornecem dimensões nem conectores da placa customizada.
- Suporte de BIOS, QVL, limites elétricos, partilha de pistas, quantidade exata de cabos e dimensões precisam ser confirmados no manual do modelo/revisão.
- A estimativa de fonte é simplificada (GPU + TDP da CPU + reserva) e não certifica qualidade nem segurança da fonte.
- Kits são identificados pelas coberturas já cadastradas. A análise não consegue decompor automaticamente um kit se os componentes individuais não tiverem suas especificações informadas.
- Nenhuma análise substitui conferência do fabricante ou teste físico. Dados ausentes resultam em Não verificado/Atenção, não em compatibilidade presumida.

## Testes realizados nesta entrega
- Verificação sintática do JavaScript com `node --check`.
- Testes automatizados das regras principais: socket diferente, DDR diferente, GPU maior que o espaço do gabinete, socket correspondente e alerta de módulo único.

## Testes manuais recomendados
1. Fazer backup JSON antes de atualizar.
2. Abrir Catálogo, selecionar um Ryzen 5 5500 ao cadastrar uma oferta de CPU e conferir preenchimento do socket/núcleos/threads/TDP.
3. Cadastrar um modelo personalizado e confirmar que permanece após fechar/abrir o app e após exportar/importar backup.
4. Testar CPU AM4 com placa AM5 (deve indicar incompatibilidade) e DDR4 com placa DDR5.
5. Preencher comprimento da GPU e limite do gabinete com valores incompatíveis.
6. Testar conectores da GPU/fonte e ARGB 5V versus RGB 12V.
7. Criar kit com CPU + placa-mãe + 1 módulo de RAM, preencher os detalhes inclusos e adicionar um segundo módulo como adicional; verificar total de módulos/capacidade e o preço sem duplicação.
8. Conferir se os dados antigos, kits, vendas e ofertas continuam presentes.
