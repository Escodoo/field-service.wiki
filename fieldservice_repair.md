O módulo Odoo Reparos não suporta operações de serviço de campo para produtos fora das instalações da empresa. Por outro lado, o aplicativo Field Service não suporta o gerenciamento de peças (adicionar, atualizar, remover) de um equipamento.

Este módulo permite reparar equipamentos FSM e gerenciar suas peças: adicionar, atualizar / substituir, remover

## Instalação

Para instalar o Field Service e ter os recursos de mapeamento,
você precisa instalar **fieldservice_stock** e **mrp_repair**

Consulte as instruções de instalação disponíveis em:
https://github.com/OCA/field-service/tree/12.0/fieldservice_stock

## Configuração

Para configurar este módulo, você precisa:

* Vá para **Serviço de Campo > Dados Mestre > Equipamentos**
* Defina o produto e o número de série em cada um dos seus equipamentos

## Uso

Para usar este módulo, você precisa:

* Vá para **Serviço de Campo**
* Crie um pedido FSM
* Escolha o tipo: Reparar
* Selecione o equipamento
* Ao salvar, uma ordem de reparo é criada e vinculada à ordem FSM