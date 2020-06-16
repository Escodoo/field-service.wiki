Configuração
O módulo básico do Field Service pode ser usado com configuração inicial mínima. Ele também permite muitos recursos avançados, que exigem uma configuração mais profunda.

Etapas da ordem
O estágio de um pedido é usado para monitorar seu progresso. Os estágios podem ser configurados com base nas necessidades comerciais específicas da sua empresa. Um conjunto básico de estágios de pedidos vem pré-configurado para uso.

Vá para Serviço de campo> Configuração> Estágios
Criar ou editar um estágio
Defina o nome do palco.
Defina a ordem da sequência para o palco.
Selecione Tipo de pedido para aplicar este estágio aos seus pedidos.
Além disso, você pode definir uma cor para o palco.
Você precisa adicionar a menção de atributo abaixo com a tag <timeline> como elemento base.

cores (opcional): permite definir determinadas cores específicas se a condição expressa (sintaxe JS) for atendida.
custom_color (opcional): permite definir cores personalizadas para fsm.stages exemplo custom_color = "true". E há uma pequena condição a seguir para implementar isso como. Defina qualquer condição de cor de um estágio como colors = "# ffffff: stage_id == 'New';"
Áreas de serviço de campo
Você pode gerenciar áreas ou locais designados para os funcionários, vendedores e outros recursos do serviço de campo. Por exemplo, os vendedores podem atender a um território específico. Pode haver vários territórios atendidos por um único local da filial. Múltiplas filiais são gerenciadas dentro de um distrito e esses distritos são gerenciados em uma região abrangente.

Configurar um território
Vá para Serviço de campo> Configuração> Locais> Territórios
Crie ou selecione um território
Defina o nome e a descrição do território
Selecione ou crie um ramo ao qual este território atende
Escolha um tipo de CEP, estado ou país que defina o limite usado
Insira uma lista de códigos postais, estados ou países com base na configuração desejada
Configurar filiais, distritos e regiões
Se sua empresa exigir, defina suas filiais, distritos e regiões. Eles são encontrados em Serviço de campo> Configuração> Locais

Configurações avançadas
Recursos adicionais, automações e recursos do GeoEngine podem ser ativados no painel Configurações gerais do Field Service.

Vá para Serviço de campo> Configuração> Configurações
Ativar opções adicionais
Configurar novas opções
Gerenciar equipes
As equipes podem ser usadas para organizar o processamento de ordens de serviço de campo em grupos. Equipes diferentes podem ter fluxos de trabalho diferentes que uma ordem de serviço de campo precisa seguir.

Vá para Serviço de campo> Configuração> Trabalhadores> Equipes
Crie ou selecione uma equipe
Defina o nome da equipe, descrição e sequência
Agora você pode definir estágios personalizados para cada equipe de processamento de pedidos.

Vá para Serviço de campo> Configuração> Estágios
Criar ou editar um estágio
Selecione as equipes para as quais esta etapa deve ser usada
Gerenciar categorias
As categorias são usadas para agrupar trabalhadores e o tipo de pedidos que um trabalhador pode fazer.

Vá para Serviço de campo> Configuração> Trabalhadores> Categorias
Crie ou selecione uma categoria
Defina o nome e a descrição da categoria
Além disso, você pode selecionar uma categoria pai, se necessário
Gerenciar tags
Tags podem ser usadas para filtrar e relatar pedidos de serviço de campo

Vá para Serviço de campo> Configuração> Pedidos> Tags
Crie ou selecione uma tag
Defina o nome da tag
Definir um índice de cores para a tag
Gerenciar modelos de pedidos
Modelos de pedidos permitem criar modelos padrão para seus pedidos.

Vá para Serviço de campo> Dados mestre> Modelos
Crie ou selecione um modelo
Defina o nome
Defina as instruções de pedido padrão
Uso
Para usar este módulo, você precisa:

Adicionar locais de serviço de campo
Locais são os locais específicos em que uma ordem de serviço de campo é executada.

Vá para Serviço de campo> Dados mestre> Locais
Crie um local
Adicionar trabalhadores de serviço de campo
Trabalhadores são as pessoas responsáveis ​​por executar uma ordem de serviço de campo. Esses trabalhadores podem ser subcontratados ou funcionários da própria empresa.

Vá para Serviço de campo> Dados mestre> Trabalhadores
Crie um trabalhador
Processar Ordens
Depois de estabelecer seus dados, você pode começar a processar ordens de serviço de campo.

Vá para Serviço de campo> Painel> Pedidos
Crie ou selecione um pedido
Insira detalhes relevantes para o pedido
Processe a ordem em cada estágio, conforme definido pelos requisitos de negócios