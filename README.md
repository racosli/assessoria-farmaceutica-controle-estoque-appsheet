# Solução de Governança, Rastreabilidade e Controle de Estoque Farmacêutico (Excel + AppSheet)

Projeto desenvolvido no âmbito de **Consultoria e Assessoria Técnica Farmacêutica**, focado na estruturação de processos operacionais, rastreabilidade de lotes, conciliação físico-contábil e inteligência de dados para farmácias magistrais, laboratórios de manipulação, associações terapêuticas e operações de saúde.

A solução integra uma arquitetura de dados estruturada em **Microsoft Excel** a um aplicativo mobile *no-code* em **Google AppSheet**, permitindo registros em tempo real na bancada/almoxarifado e análise gerencial para tomada de decisão técnica e regulatória.

---

## Contexto de Negócio e Problema Resolvido

Em operações farmacêuticas e laboratoriais, falhas no controle de insumos, embalagens e produtos acabados geram riscos diretos de **ruptura de atendimento**, **perda por validade**, **divergências de inventário** e **fragilidade na rastreabilidade sanitária**.

Este projeto endereça esses gargalos por meio de:
- **Padronização de cadastros e movimentações** (eliminando entradas manuais inconsistentes);
- **Segregação por classe de item** (*Produtos Acabados*, *Materiais de Embalagem/Dispensação* e *Reagentes/Insumos*), respeitando diferentes unidades de medida (`un`, `frascos`, `potes`, `g`, `mL`);
- **Conciliação contínua entre estoque físico e sistema de referência**, com histórico de auditorias periódicas;
- **Alertas automáticos de reposição e ruptura** baseados em estoque mínimo técnico.

---

## Arquitetura da Solução

A base de dados foi modelada em cinco camadas funcionais:

| Módulo / Aba | Função na Consultoria e Operação | Principais Controles |
| :--- | :--- | :--- |
| **`Produtos_Saldo`** | Cadastro mestre e posição consolidada de estoque (25 SKUs mapeados) | `ID_Item`, `Classe`, `Apresentacao`, `Lote_Atual`, `Estoque_Fisico`, `Total_Entradas`, `Total_Saidas`, `Saldo_Atual`, `Saldo_Sistema_Ref`, `Divergencia_Real_Sis`, `Estoque_Minimo`, `Status_Estoque` |
| **`Movimentacoes`** | Livro-razão operacional com rastreabilidade por evento e lote | `ID_Mov`, `Data_Hora`, `ID_Item`, `Tipo_Movimento` (*Entrada*, *Saída*, *Ajuste Inventário*), `Quantidade`, `Lote`, `Motivo_Origem`, `Responsavel`, `Observacao` |
| **`Conferencia_Inventario`** | Trilha de auditoria e acuracidade de inventário ao longo do tempo | Comparativo histórico entre contagem física, saldo do sistema e variações apuradas por ciclo de conferência |
| **`Configuracoes`** | Governança de dados e tabelas de domínio (listas de validação) | Padronização de classes, tipos de movimentação, motivos operacionais e responsáveis técnicos/operacionais |
| **`Dashboard`** | Painel executivo e indicadores de desempenho (KPIs) | Alertas de itens críticos/zerados, fluxo temporal de entradas vs. saídas, cobertura vs. estoque mínimo e evolução de divergências |

---

## Entregáveis de Consultoria e Competências Aplicadas

### 1. Rastreabilidade Sanitária e Boas Práticas Operacionais
- Vínculo obrigatório de **lote**, **data/hora**, **motivo da operação** (*Produção Interna*, *Dispensação / Pedido*, *Compra / Recebimento*, *Conferência Física*, *Perda / Avaria*) e **responsável** em cada movimentação.
- Estrutura preparada para suportar auditorias internas, investigação de desvios e inspeções da Vigilância Sanitária (VISA/ANVISA).

### 2. Gestão de Inventário, Acuracidade e Prevenção de Ruptura
- Regras automatizadas de criticidade (`OK`, `REPOR ESTOQUE`, `ZERADO / CRÍTICO`) para antecipar necessidades de compra de embalagens/reagentes e programação de lotes de manipulação.
- Monitoramento longitudinal de divergências entre o estoque físico e o sistema legado (`Divergencia_Real_Sis` e histórico em `Conferencia_Inventario`), permitindo identificar gargalos de processo.

### 3. Transformação Digital *No-Code* e Business Intelligence
- **Coleta Mobile (AppSheet):** formulários validados com preenchimento automático de data/hora (`NOW()`), relacionamento via chaves referenciais (`Ref`) entre `Movimentacoes` e `Produtos_Saldo`, e *Slices* dedicados para alertas críticos.
- **Modelagem de Expressões:** uso de colunas virtuais para séries temporais (`DATE([Data_Hora])`), cálculo de fluxo líquido (`IFS(...)`) e agregações dinâmicas (`SUM(SELECT(...))`).
- **Visualização Gerencial:** separação entre camada de ingestão de dados e views analíticas interativas (`Dashboard` com gráficos temporais, distribuição por classe e lista prioritária de reposição).

---

## Estrutura Sugerida do Repositório

```text
consultoria-estoque-farmaceutico-appsheet/
├── README.md
├── planilha/
│   └── Dashboard_Controle_Estoque_AppSheet.xlsx
├── appsheet/
│   ├── expressoes-e-regras-negocio.md
│   └── arquitetura-views-e-slices.md
└── docs/
    └── protocolo-conferencia-inventario.md
```

---

## Guia Rápido de Implantação

1. **Base de Dados:** Hospede a planilha `Dashboard_Controle_Estoque_AppSheet.xlsx` em ambiente em nuvem (Google Drive ou OneDrive).
2. **Conexão AppSheet:** Conecte as tabelas `Produtos_Saldo`, `Movimentacoes`, `Conferencia_Inventario` e `Configuracoes` como fontes de dados, mantendo a aba `Dashboard` do Excel exclusiva para visualização gerencial em desktop.
3. **Configuração de Regras:** Aplique as chaves primárias (`ID_Item`, `ID_Mov`), referências (`Ref`), colunas virtuais de cálculo e *Slices* de criticidade (`[Status_Estoque] <> "OK"`).
4. **Painel Interativo:** Configure a view `Dashboard` no AppSheet em modo interativo combinando alertas de reposição, série temporal de consumo/entradas e saldo por classe.

---

## Aplicação Profissional

Este modelo faz parte de um portfólio de soluções voltadas à **Assessoria Técnica, Gestão da Qualidade, Auditoria em Saúde e Operações Farmacêuticas**, demonstrando como ferramentas acessíveis podem elevar o nível de governança, rastreabilidade e eficiência operacional em estabelecimentos de saúde e laboratórios.

> *Nota: Os registros de produtos, lotes e movimentações presentes no arquivo modelo são ilustrativos para demonstração técnica da arquitetura e devem ser parametrizados conforme os Procedimentos Operacionais Padrão (POPs) e exigências regulatórias de cada operação.*
