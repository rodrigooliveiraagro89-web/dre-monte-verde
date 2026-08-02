# DRE e Precificação — Chocolateria Monte Verde

Sistema de gestão financeira e precificação para indústria de chocolates e
bebidas, publicado como página única.

**Acesse:** https://rodrigooliveiraagro89-web.github.io/dre-monte-verde/

## O que o sistema faz

Calcula o custo real de cada produto e responde, por produto e por canal de
venda:

- qual é o preço mínimo de venda;
- qual preço atinge uma margem desejada;
- qual é a margem de contribuição e o markup;
- qual é o lucro bruto, operacional e líquido;
- qual canal de venda rende mais;
- qual é o ponto de equilíbrio da operação.

São doze módulos: produtos, ficha técnica, custos operacionais, funcionários,
impostos, canais de venda, precificação, simulador de cenários, painel
executivo, relatórios, banco de dados e segurança. Uma décima terceira tela
permite habilitar ou desabilitar cada função do sistema.

Relatórios saem em Excel, PDF e CSV. A interface funciona em computador, tablet
e celular, com tema claro e escuro.

## Como os dados funcionam nesta versão

Esta é uma **versão de demonstração**, e isso muda uma coisa importante:

- ela abre com uma base de exemplo da Chocolateria Monte Verde;
- tudo o que você editar fica salvo **apenas no seu navegador**;
- cada visitante tem a própria cópia e ninguém vê as alterações do outro;
- não há banco de dados compartilhado, login individual nem backup na nuvem.

Para guardar seu trabalho, use **Banco de dados → Backup → Baixar JSON**, e
**Importar** para trazê-lo de volta depois.

Os valores da base de exemplo — preços, custos, alíquotas, fornecedores e
clientes — são ilustrativos e servem para demonstrar os cálculos. As alíquotas
tributárias precisam de validação contábil antes de qualquer decisão comercial.

## Sobre esta página

Arquivo único, com CSS e JavaScript embutidos e nenhuma requisição externa.
Funciona sem servidor: basta abrir o `index.html`.

O código-fonte é mantido em repositório privado. Esta página é o resultado
compilado.
