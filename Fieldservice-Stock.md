Este módulo é um complemento para o aplicativo Field Service no Odoo. Ele fornece operações de estoque e estoque.

## Instalação

Para instalar o Field Service e ter os recursos de mapeamento, você precisa instalar o GeoEngine.

Consulte as instruções de instalação disponíveis em: https://github.com/OCA/geospatial/tree/11.0/base_geoengine

## Configuração

Para configurar este módulo, você precisa:

1. Vá para **Serviço de Campo > Dados Mestre > Locais**
2. Crie ou selecione um local e defina o local do inventário
3. Vá para **Inventário > Configuração > Rotas**
4. Selecione as rotas que você deseja usar em um pedido FSM
5. Marque a caixa 'FSM Order Line' para transferência de saída
6. Marque a caixa 'FSM Return Line' para transferência de entrada

A rota 'Recebimento em 1 etapa' não possui uma regra de compras, portanto, se você deseja que os itens sejam devolvidos do local de serviço para o seu armazém, é necessário criar uma nova regra de compras para essa rota:

* Nome: Sua empresa: Retorno
* Ação: Mover de outro local
* Local da aquisição: WH / Stock
* Armazém atendido: Sua empresa
* Localização da fonte: Localizações / Clientes dos Parceiros
* Mover Método de Fornecimento: Obter Estoque
* Tipo de operação: Sua empresa: recebimentos

Se você estiver em uma situação de vários depósitos:

1. Vá para **Serviço de Campo > Configuração > Territórios**
2. Crie ou selecione um território
3. Defina o armazém que servirá este território

Os produtos podem ser convertidos automaticamente em equipamentos FSM. Isso está disponível apenas para produtos rastreados pelo número de série. Isso precisa ser ativado tanto em Tipos de operação quanto em Produtos. Por exemplo, podemos criar o equipamento FSM na entrega ou nos recibos.

Para ativar os produtos:

1. Vá para **Inventário > Dados Mestre > Produtos**
2. Abra o formulário Produto, guia Inventário
3. Na seção "Rastreabilidade", verifique se "Rastreamento" está definido como "Por número de série exclusivo"
4. Ative a caixa de seleção "Cria equipamento FSM"

Para ativar em Tipos de operação:

1. Vá para **Inventário > Configuração > Tipos de Operação**
2. Selecione o tipo de operação pretendido ("Recibos", por exemplo)
3. Na seção "Rastreabilidade", ative a caixa de seleção "Criar equipamento FSM"

## Uso

Para usar este módulo, você precisa:

1. Crie uma nova ordem de serviço
2. Na guia Inventário, selecione o armazém e adicione produtos com quantidade
3. Confirme o pedido para criar os pedidos de entrega
4. Valide as transferências no aplicativo Inventory. As quantidades entregues na linha de pedidos do FSM serão atualizadas.