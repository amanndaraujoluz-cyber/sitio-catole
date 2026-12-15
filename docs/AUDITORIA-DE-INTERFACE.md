# Inventário para revisão da interface do Sítio Catolé

Base auditada: `c4a1149c3d8cb22b4a7cf76192a7357539459dd0`. A árvore do commit contém uma única página HTML, `index.html`. O inventário abaixo veio do HTML e do script, não de uma navegação em produção. Não foram feitos pedidos, contatos nem alterações no site.

## Cobertura por seção e controle

| Superfície | Controles e conteúdo atuais | O que validar na revisão |
|---|---|---|
| Navegação, [linhas 182–188](../index.html#L182-L188) | Marca → Topo; Processo; Produtos; Pré-venda; Pedir tabela | Alvos de âncora e foco após o salto, barra clara e estável, contato disponível mesmo quando a largura reduz a navegação. O link de tabela abre um rascunho externo; não registra pedido. |
| Abertura, [190–213](../index.html#L190-L213) | Fazer pedido; Reservar próxima safra; abas O canavial / O sítio / A rapadura / A cana | Um CTA dominante sem esconder a alternativa. Cada seleção troca foto e estado da aba; foco, rótulo, setas/teclado quando cabível, texto alternativo e redução de movimento. Ver também o temporizador, sem depender do gesto de arrastar. |
| Dados rápidos, [215–220](../index.html#L215-L220) | Peso por barra, carga, ingrediente, estoque; sem botão | Números e unidades legíveis em uma olhada, sem transformar blocos informativos em botões ou apresentar estoque desatualizado como atual. |
| Processo, [222–235](../index.html#L222-L235) | Foto/legenda e seis etapas: Cana, Moenda, Caldo, Tacho, Ponto, Forma | Hierarquia, leitura da ordem e qualidade da foto; nenhuma etapa oculta no celular. |
| Próxima safra e faixa, [237–245](../index.html#L237-L245) | Foto do sítio, chamada de safra e faixa decorativa de produtos; sem ação | Distinguir ilustração, próxima safra e oferta atual. Redução de movimento e leitura sem animação; não duplicar a faixa para tecnologias assistivas. |
| Produtos, [247–269](../index.html#L247-L269) | Cartões Rapadura tradicional e Linha completa; marcadores de pronta entrega e próxima safra; especificações e lista; sem CTA próprio | Resumo visual curto, estado legível além da cor, sem induzir clique onde não há controle. Rever consistência entre itens anunciados e opções de formulário sem inventar disponibilidade. |
| Fotos e carga, [271–278](../index.html#L271-L278) | Duas fotos com legendas; Quero uma carga | Foto e legenda juntas; link de carga homologado com fixture; conteúdo abaixo da dobra não deve competir com o CTA principal. |
| Para quem vendemos, [280–287](../index.html#L280-L287) | Atacado e distribuidoras, Mercadinhos e empórios, Indústria; sem links | Três cartões compactos e completos; não transformar segmentos em menus falsos. |
| Pedido e pré-venda, [289–307](../index.html#L289-L307) | Nome, Cidade/UF, Compro como (4 opções), Quantidade (4), Quando (2), Produtos (5 caixas) e Observação | Percorrer cada controle com foco/rótulo, tocar sem zoom forçado, conservar os dados ao voltar de um erro. Testar vazio, preenchimento parcial, nenhuma caixa, várias caixas, ambos os valores de Quando, acentos e texto longo, sempre com exemplo fictício. Confirmar que fazer/preparar uma reserva não promete disponibilidade ou aprovação comercial. |
| Prévia e saída, [309–315](../index.html#L309-L315) e [362–384](../index.html#L362-L384) | Prévia da mensagem; Enviar pelo WhatsApp; Copiar; aviso de estado | Sem nome/cidade, não navegar nem perder foco; rascunho deve bater com a prévia íntegra. Simular WhatsApp aberto/indisponível, cópia OK e área de transferência indisponível. A confirmação é “rascunho pronto”, “abriu no WhatsApp” ou “copiado” apenas se a respectiva ação ocorreu; nunca “pedido recebido/enviado” por abrir link. Não mandar mensagem no ensaio. |
| Rodapé, [318–326](../index.html#L318-L326) | Identidade, contato exibido, Ver localização no Google Maps e crédito das fotos | Texto e link separados, rótulo de serviço externo e destino confirmado sem abrir uma conversa; créditos e diferença entre imagem real/ilustrativa legíveis. |
| Recursos e descoberta | `img/` e `ofertas/` são assets, não páginas; não há cadastro, checkout, admin nem páginas adicionais de HTML neste SHA | Conferir assets faltantes e alternativas de texto, arquivos de oferta fora da navegação e 404 da hospedagem como caso negativo, sem presumir página personalizada. |

## Como aceitar

1. Para cada linha, anotar **checado / ajustar / não se aplica / bloqueado**, combinação de viewport e estado, evidência e próximo passo. Não encerrar com checklist só da abertura.
2. Percorrer a página em **390×844** e **1280×800**, também com teclado e zoom. Validar foco visível, navegação sem gesto obrigatório, sem rolagem horizontal nem CTA coberto, texto legível e contraste. Celular usa ordem resumida e rolagem natural; desktop mantém hierarquia, sem esconder seções. Uso de ícones não elimina nome e estado acessíveis.
3. Voltar aos links profundos de processo, produtos e pré-venda pela URL; verificar formulário inválido/ok, movimento reduzido, foto indisponível, texto longo e dependência externa interrompida. Capturas e rede com dados fictícios, em ambiente isolado. Medir carregamento em vez de prometer resultado.
4. Prioridade recomendada: contato e retorno verdadeiro; depois acessibilidade do carrossel e navegação; por fim densidade das seções e peso da mídia. Alteração comercial ou de conteúdo é decisão separada.

Só documentação. Não há confirmação de dispositivo, estoques, destino no aparelho, recebimento ou deploy. Não alterar a `main`, fluxos de contato, DNS ou hospedagem nesta revisão.
