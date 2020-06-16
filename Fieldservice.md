Este módulo é a base do aplicativo Field Service no Odoo.

## Configuração

O módulo básico do Field Service pode ser usado com configuração inicial mínima. Ele também permite muitos recursos avançados, que exigem uma configuração mais profunda.

### Etapas da ordem
O estágio de um pedido é usado para monitorar seu progresso. Os estágios podem ser configurados com base nas necessidades comerciais específicas da sua empresa. Um conjunto básico de estágios de pedidos vem pré-configurado para uso.

1. Vá para **Serviço de Campo > Configuração > Estágios**
2. Criar ou editar um estágio
3. Defina o nome do palco.
4. Defina a ordem da sequência para o palco.
5. Selecione Tipo de pedido para aplicar este estágio aos seus pedidos.
6. Além disso, você pode definir uma cor para o palco.

Você precisa adicionar a menção de atributo abaixo com a tag <timeline> como elemento base.

* cores (opcional): permite definir determinadas cores específicas se a condição expressa (sintaxe JS) for atendida.
* custom_color (opcional): permite definir cores personalizadas para fsm.stages exemplo custom_color = "true". E há uma pequena condição a seguir para implementar isso como. Defina qualquer condição de cor de um estágio como colors="# ffffff:stage_id=='New';"

### Áreas de serviço de campo
Você pode gerenciar áreas ou locais designados para os funcionários, vendedores e outros recursos do serviço de campo. Por exemplo, os vendedores podem atender a um território específico. Pode haver vários territórios atendidos por um único local da filial. Múltiplas filiais são gerenciadas dentro de um distrito e esses distritos são gerenciados em uma região abrangente.

#### Configurar um território

1. Vá para **Serviço de Campo > Configuração > Locais > Territórios**
2. Crie ou selecione um território
3. Defina o nome e a descrição do território
4. Selecione ou crie um ramo ao qual este território atende
5. Escolha um tipo de CEP, estado ou país que defina o limite usado
6. Insira uma lista de códigos postais, estados ou países com base na configuração desejada

#### Configurar filiais, distritos e regiões

Se sua empresa exigir, defina suas filiais, distritos e regiões. Eles são encontrados em **Serviço de Campo > Configuração > Locais**

### Configurações avançadas

Recursos adicionais, automações e recursos do GeoEngine podem ser ativados no painel Configurações gerais do Field Service.

1. Vá para **Serviço de Campo > Configuração > Configurações**
2. Ativar opções adicionais
3. Configurar novas opções

#### Gerenciar equipes
As equipes podem ser usadas para organizar o processamento de ordens de serviço de campo em grupos. Equipes diferentes podem ter fluxos de trabalho diferentes que uma ordem de serviço de campo precisa seguir.

1. Vá para **Serviço de Campo > Configuração > Trabalhadores > Equipes**
2. Crie ou selecione uma equipe
3. Defina o nome da equipe, descrição e sequência

Agora você pode definir estágios personalizados para cada equipe de processamento de pedidos.

1. Vá para **Serviço de Campo > Configuração > Estágios**
2. Criar ou editar um estágio
3. Selecione as equipes para as quais esta etapa deve ser usada

#### Gerenciar categorias

As categorias são usadas para agrupar trabalhadores e o tipo de pedidos que um trabalhador pode fazer.

1. Vá para **Serviço de Campo > Configuração > Trabalhadores > Categorias**
2. Crie ou selecione uma categoria
3. Defina o nome e a descrição da categoria
4. Além disso, você pode selecionar uma categoria pai, se necessário

#### Gerenciar tags

Tags podem ser usadas para filtrar e relatar pedidos de serviço de campo

1. Vá para **Serviço de Campo > Configuração > Pedidos > Tags**
2. Crie ou selecione uma tag
3. Defina o nome da tag
4. Definir um índice de cores para a tag

#### Gerenciar modelos de pedidos

Modelos de pedidos permitem criar modelos padrão para seus pedidos.

1. Vá para **Serviço de Campo > Dados Mestre > Modelos**
2. Crie ou selecione um modelo
3. Defina o nome
4. Defina as instruções de pedido padrão

## Uso

Para usar este módulo, você precisa:

### Adicionar locais de serviço de campo

Locais são os locais específicos em que uma ordem de serviço de campo é executada.

1. Vá para **Serviço de Campo > Dados Mestre > Locais**
2. Crie um local

### Adicionar trabalhadores de serviço de campo

Trabalhadores são as pessoas responsáveis ​​por executar uma ordem de serviço de campo. Esses trabalhadores podem ser subcontratados ou funcionários da própria empresa.

1. Vá para **Serviço de Campo > Dados Mestre > Trabalhadores**
2. Crie um trabalhador

### Processar Ordens

Depois de estabelecer seus dados, você pode começar a processar ordens de serviço de campo.

1. Vá para **Serviço de Campo > Painel > Pedidos**
1. Crie ou selecione um pedido
1. Insira detalhes relevantes para o pedido
1. Processe a ordem em cada estágio, conforme definido pelos requisitos de negócios