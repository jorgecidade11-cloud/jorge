# 09 · Controle de pendências, validações e indicadores

## 1. Como funciona o controle de pendências

Toda pendência é registrada na aba **"Pendências"** da [planilha de controle](controle-rh-brj.xlsx) com:

| Campo | Exemplo |
|---|---|
| Data de abertura | 09/12/2026 |
| Colaborador / processo | João S. — admissão motorista |
| Descrição | Falta comprovante de residência |
| Categoria | Admissão / Benefícios / SST / Folha / Desligamento / R&S |
| Criticidade | **Crítica** · Alta · Normal |
| Responsável | AS1 |
| Prazo | 11/12/2026 |
| Status | Aberta · Em andamento · Aguardando terceiro · Concluída |
| Evidência de conclusão | Link do documento |

### Classificação de criticidade

| Criticidade | Definição | Prazo máximo de solução | Escalação |
|---|---|---|---|
| **Crítica** | Risco legal, multa ou impedimento de trabalho: ASO vencido, CNH vencida, S-2200 não enviado, rescisão perto do 10º dia, CAT atrasada, contrato de experiência vencendo sem decisão, EPI sem CA | **24 horas** | Imediata ao GRH |
| Alta | Afeta pagamento ou benefício do colaborador: benefício não incluído, erro de folha, desconto indevido | **3 dias úteis** | GRH na reunião de segunda |
| Normal | Documentação complementar, arquivo, atualização cadastral | **10 dias úteis** | ADP |

**Regra de escalação:** pendência vencida → na reunião de segunda o responsável explica a causa e define nova data **uma única vez**. Segunda reprogramação → GRH assume a tratativa.

## 2. Pontos de validação (4 olhos)

| Processo | Quem executa | Quem valida | O que é validado | Quando |
|---|---|---|---|---|
| Documentação admissional | AS1 | ADP | Checklist 100%, dados do cadastro = documentos | Antes do S-2200 |
| ASO / toxicológico | AS2 | ARH | Apto, data, exames conforme PCMSO, assinatura médica | Antes do início / retorno |
| S-2200 / S-2299 | ADP | GRH | Amostragem semanal (admissões) e 100% (desligamentos) | Antes do envio |
| Benefícios | AS1 | ADP | Inclusões/exclusões x movimentação do mês | Conciliação mensal |
| Ponto | AS2 | Gestor da área | Espelho, HE, faltas | Dia 27 |
| Folha | ADP | GRH | Variação > 5% vs. mês anterior, rescisões, novos | Prévia |
| Rescisão | ADP | GRH | 100% das rescisões | Antes do pagamento |
| Fichas de EPI | AS2 | ARH | 10% sorteadas por mês | Dia 15 |
| Prestadora de R&S | PRS | ARH | SLA e qualidade | Mensal |

## 3. Indicadores (painel mensal até o dia 5)

| Indicador | Fórmula | Meta sugerida | Fonte | Responsável |
|---|---|---|---|---|
| Headcount | Ativos no último dia do mês (separar administrativos, operacionais, motoristas D/E) | – | Folha | ADP |
| Turnover | ((admissões + desligamentos) / 2) / headcount médio | Definir após 3 meses de base | Folha | ADP |
| Turnover de motoristas D/E | Idem, só motoristas | Acompanhar separadamente | Folha | ADP |
| Turnover < 90 dias | Desligados com menos de 90 dias / admitidos no período | < 10% | Folha | ARH |
| Absenteísmo | Horas ausentes / horas previstas | < 3% | Ponto | AS2 |
| Horas extras | Horas extras / horas normais; custo de HE | Tendência de queda | Ponto/Folha | ADP |
| **ASO em dia** | ASOs válidos / colaboradores ativos | **100%** | Planilha | AS2 |
| **CNH e toxicológico em dia (motoristas)** | Motoristas regulares / motoristas ativos | **100%** | Planilha | AS2 |
| Fichas de EPI conformes | Fichas conformes na auditoria / fichas auditadas | 100% | Auditoria | ARH |
| Admissões sem pendência | Admissões com checklist 100% no D-1 / total de admissões | 100% | Planilha | AS1 |
| Rescisões no prazo | Rescisões pagas até T+10 / total | **100%** | Folha | ADP |
| Eventos eSocial no prazo | Eventos no prazo / total | 100% | eSocial | ADP |
| Pendências críticas abertas | Contagem no fim do mês | **0** | Planilha | GRH |
| Tempo de fechamento de vagas | Média de dias vs. SLA | Dentro do SLA | Planilha R&S | ARH |
| Acidentes de trabalho | Nº de acidentes, dias perdidos | 0 | CATs | ARH |
| Divergências de benefícios | Itens divergentes na conciliação | 0 recorrentes | Conciliação | AS1 |
