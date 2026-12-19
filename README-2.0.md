# PC Builder Offline 2.0

## Atualizações
- Nova identidade visual roxo/ciano e ícone para navegador e Android.
- Campos técnicos por categoria (CPU, GPU, placa-mãe, RAM, fonte, armazenamento, gabinete, cooler, fans e periféricos).
- Exportação de resumo e laudo com modelo, especificações e observações; loja não é mais usada como substituto do nome da peça.
- RAM aceita quantidade de módulos e capacidade por módulo; ofertas podem ser marcadas como módulo adicional à memória incluída em kit.
- Slot Kit de Fans com opção de controladora.
- Busca de referência atualiza apenas a área de resultados, com debounce, mantendo o foco do campo.
- Colagem preserva quebras de linha, converte HTML básico em texto e tenta recuperar linhas achatadas.
- Ação de copiar referência como texto puro.
- Testes de regressão de normalização GPU/CPU executados com `console.assert`.

## Dados
O formato antigo é mantido; novas propriedades (`specs`, `isAdditionalToKit`) são opcionais. Faça backup JSON antes de atualizar, por precaução.

## Observação
Compatibilidade entre componentes ainda deve ser verificada com os dados técnicos exatos dos modelos. Os campos são informativos e não substituem validação de fabricante.


## Correção 2.0.1 — especificações por oferta e ícone Android

- As especificações técnicas agora são salvas em cada oferta (`offer.specs`), não no slot.
- Cada oferta possui seu próprio nome/modelo (`offer.model`), especificações e observações.
- O resumo para IA usa os dados da oferta representante; o laudo completo lista os dados de cada oferta.
- Dados antigos que estavam em `component.specs` são migrados uma única vez para a oferta representante (ou primeira oferta), e removidos do slot.
- O editor de slot fica restrito à categoria, modelo de referência, observações gerais e estado do slot.
- O workflow instala ícones Android depois de `npx cap sync`, incluindo adaptive icons para Android 8+.

### Publicação
Envie todos os arquivos do ZIP para o repositório mantendo a estrutura de pastas. No GitHub, execute novamente a workflow **Build APK** em Actions. Instale o APK novo; se o Android mantiver o ícone antigo em cache, desinstale a versão anterior e instale o novo APK.


## Versão 2.1.0 — Compatibilidade e catálogo

Esta versão adiciona a aba de análise de compatibilidade e o catálogo local offline. Consulte `TESTES-2.1.md` para conhecer as verificações, limitações e testes manuais recomendados. Faça backup JSON antes de substituir a versão anterior.
