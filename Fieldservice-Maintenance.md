O Odoo Maintenance App não suporta operações de serviço de campo para equipamentos fora das instalações da empresa. Por outro lado, o Aplicativo de Serviço de Campo não suporta uma programação de manutenção gerando solicitação de manutenção preventiva.

Este módulo permite mesclar equipamentos de serviço e manutenção de campo e ter um cronograma de manutenção para equipamentos FSM, bem como recursos de serviço de campo para equipamentos de manutenção.
Instalação
Para instalar o Field Service e ter os recursos de mapeamento, é necessário instalar fieldservice_stock e maintenance

Consulte as instruções de instalação disponíveis em: https://github.com/OCA/field-service/tree/12.0/fieldservice_maintenance

## Configuração

Para configurar este módulo, você precisa:

1. Vá para **Serviço de Campo > Dados mestre > Equipamentos ou Manutenção > Equipamentos**
2. Crie ou selecione um equipamento
3. Especifique o cronograma de manutenção

## Uso

Para usar este módulo, você precisa:

1. Solicitações de manutenção relacionadas a um equipamento FSM criarão um pedido FSM
2. Vá para Serviço de campo
3. Crie ou selecione um pedido FSM e selecione o tipo Manutenção.
4. Selecione a equipe de manutenção, o equipamento e o local
5. Ao salvar, uma solicitação de manutenção será criada com as informações do pedido FSM.