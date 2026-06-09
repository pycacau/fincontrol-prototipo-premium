# FinControl

Protótipo premium de um dashboard financeiro responsivo, desenvolvido para a
atividade **Muito Estilo sem Sofrimento e Rede Social dos Desenvolvedores**, da
FIAP.

O projeto apresenta uma visão clara da vida financeira do usuário e adapta toda
a experiência de navegação ao tamanho da tela. Em dispositivos móveis, o
dashboard assume a aparência de um aplicativo financeiro.

## Funcionalidades apresentadas

- Visão geral de saldo, receitas, despesas e economia;
- gráfico visual do fluxo financeiro mensal;
- distribuição de gastos por categoria;
- histórico de movimentações recentes;
- formulário rápido para registrar movimentações;
- insight inteligente com sugestão de economia;
- layouts específicos para desktop, tablet e mobile.

## Tecnologias

- HTML5;
- CSS3;
- Tailwind CSS via CDN;
- design responsivo com media queries.

## Como executar

O FinControl é um projeto estático e não exige instalação de dependências.

1. Clone este repositório:

   ```bash
   git clone https://github.com/pycacau/fincontrol-prototipo-premium.git
   ```

2. Acesse a pasta do projeto:

   ```bash
   cd fincontrol-prototipo-premium
   ```

3. Abra o arquivo `index.html` no navegador.

Também é possível usar uma extensão como o **Live Server** para acompanhar
alterações durante o desenvolvimento.

## Responsividade

### Desktop e tablet

Exibe o dashboard completo, com menu lateral, indicadores financeiros, gráfico,
categorias, histórico e formulário de nova movimentação.

### Mobile

Apresenta uma interface inspirada em aplicativos, com resumo financeiro, ações
rápidas, categorias em cards, histórico otimizado para toque e navegação
inferior.

## Estrutura do projeto

```text
fincontrol-prototipo-premium/
|-- assets/
|   `-- .gitkeep
|-- index.html
|-- style.css
`-- README.md
```

## Observação

Este repositório contém um protótipo visual. Os dados exibidos são estáticos e
os botões e formulários ainda não possuem integração com backend ou persistência
de dados.
