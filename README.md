# Programação | Operações

Site com a programação semanal realizada pela área de Operações da KVM Pro AV (Clientes Diversos).

**Endereço:** https://wandersonkvmproav.github.io/OPM_Atividades-Semanal/

## O que dá para fazer no site
- **Programação / Dashboards**: alterna entre a semana em cards e os gráficos;
- **Card**: ao clicar, abre o detalhe completo da atividade;
- **Semana**: consultar as semanas anteriores ou abrir o resumo do mês;
- **Meses**: resumo mensal com o calendário do mês e as horas por semana, por cliente;
- **Técnico**: ver só as atividades de um técnico, com os totais dele;
- **Modo diurno / noturno**: alterna o visual (a escolha fica salva no navegador).

Na aba **Dashboards**: horas trabalhadas por semana (com média), horas por tipo de demanda,
por cliente, por técnico e por dia da semana. Todos os valores aparecem escritos nos gráficos.
O site se adapta a telas menores (notebook, tablet e celular).

## Endereços úteis
| Parâmetro | Efeito |
|---|---|
| `?semana=2026-11-23` | abre a semana que começa nessa segunda |
| `?mes=2026-11` | abre o resumo do mês |
| `?tecnico=Nome do Técnico` | abre já filtrado por técnico |
| `?vista=dashboards` | abre a aba Dashboards (com `&periodo=2026-11` para um mês) |
| `?tema=claro` | abre no modo diurno |
| `?tv=1` | esconde a navegação, para exibir em uma TV |

## Como atualizar
Todos os dados ficam no `index.html`, na lista `SEMANAS`. Cada semana nova é um item adicionado
no fim da lista; o site abre sempre na semana mais recente.
