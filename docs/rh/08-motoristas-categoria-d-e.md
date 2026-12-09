# 08 · Motoristas próprios — CNH categoria D e E

Aplica-se **somente** a motoristas empregados da BRJ (CLT) que dirigem veículos que exigem CNH **D** ou **E**. **Drivers do Mercado Livre estão fora** (ver regra de fronteira no [README](README.md)).

Hoje a BRJ **não** realiza os exames específicos desses motoristas. Este capítulo define o padrão e o [Plano de implantação](10-plano-de-implantacao.md) define como regularizar quem já está no quadro.

## 1. Base legal principal

- **Lei 13.103/2015** e CLT arts. 235-A a 235-G — motorista profissional: jornada, tempo de direção, descanso, controle de jornada.
- **CLT art. 168, §§ 6º e 7º** — exame **toxicológico** com janela de detecção mínima de **90 dias** na **admissão** e no **desligamento**; pode ser aproveitado o exame feito para a CNH se realizado nos **últimos 60 dias**. Direito à contraprova e confidencialidade do resultado.
- **CTB art. 148-A** — motoristas C, D e E devem fazer toxicológico periódico para manter a CNH (obrigação do motorista; a BRJ **monitora** porque CNH irregular = motorista impedido de dirigir).
- **NR-1 (PGR), NR-7 (PCMSO), NR-6 (EPI)** e CCT do sindicato de transporte aplicável.

## 2. Documentação admissional adicional

- [ ] CNH categoria **D ou E** válida, com observação **EAR** (Exerce Atividade Remunerada)
- [ ] Consulta da CNH na base oficial (validade, categoria, pontuação, suspensão/cassação) — print anexado
- [ ] Resultado do **exame toxicológico** (laboratório credenciado, janela de 90 dias) — negativo
- [ ] Cursos especializados exigidos pela operação (ex.: **MOPP** para produtos perigosos, transporte coletivo, carga indivisível) — conforme o tipo de carga da BRJ
- [ ] Certificado de **direção defensiva** (ou programar na integração)
- [ ] Teste prático de direção aprovado (formulário assinado pelo avaliador de Frota)
- [ ] Cadastro em gerenciadora de risco/seguradora, quando exigido pela apólice de carga
- [ ] Termo de ciência das regras de jornada, telemetria, uso do veículo e responsabilidade por multas

## 3. Exames (a validar com o médico coordenador do PCMSO)

| Exame | Admissional | Periódico (anual) | Retorno / mudança de risco | Demissional |
|---|---|---|---|---|
| Exame clínico | ✔ | ✔ | ✔ | ✔ |
| **Toxicológico (janela 90 dias)** | ✔ **obrigatório por lei** | Monitorar o do CTB (validade da CNH) | – | ✔ **obrigatório por lei** |
| Acuidade visual | ✔ | ✔ | ✔ | – |
| Audiometria (se exposição a ruído no PGR) | ✔ | ✔ | – | ✔ |
| Glicemia de jejum | ✔ | ✔ | – | – |
| Eletrocardiograma (ECG) | ✔ | ✔ | – | – |
| Eletroencefalograma (EEG) | Conforme critério médico | Conforme critério médico | – | – |
| Avaliação psicossocial / sonolência | Conforme PCMSO | Conforme PCMSO | – | – |
| Pressão arterial e IMC | ✔ | ✔ | ✔ | ✔ |

> A tabela é uma **referência de mercado**. Quem define os exames é o médico coordenador, com base no PGR. O AS2 deve levar esta tabela à clínica para validação formal.

## 4. Fluxo do exame toxicológico

1. AS2 emite a guia para laboratório credenciado ao Denatran/Senatran (o mesmo exigido para CNH).
2. Coleta em até **5 dias úteis** da emissão.
3. Resultado em mãos do AS2 (prazo típico 5–10 dias úteis) → registrar data e resultado na planilha.
4. **Negativo** → segue admissão/desligamento.
5. **Positivo** → comunicação **confidencial** ao GRH; garantir direito à **contraprova**. Na admissão, o candidato não é contratado. Para colaborador ativo, o GRH define com Jurídico e médico do trabalho (tratamento de dependência é questão de saúde, não automaticamente justa causa).
6. Resultado arquivado em pasta restrita (dado sensível – LGPD).

## 5. Controles de validade (planilha de controle — aba "Motoristas")

| Item | Alerta | Responsável | Ação |
|---|---|---|---|
| Validade da CNH | **60 dias** antes | AS2 | Avisar o motorista por escrito; exigir comprovante de renovação |
| Toxicológico periódico do CTB (vinculado à CNH) | **60 dias** antes | AS2 | Avisar o motorista; exigir comprovante |
| ASO periódico | 45 dias antes | AS2 | Agendar |
| Pontuação/suspensão da CNH | Consulta **trimestral** (com autorização do motorista) | AS2 | CNH suspensa/cassada → motorista **bloqueado para dirigir** imediatamente; GRH define realocação |
| Curso MOPP / especializados | 90 dias antes | ARH | Programar reciclagem |
| Direção defensiva | Reciclagem conforme matriz (ex.: a cada 2 anos) | ARH | Programar turma |

> **Regra de bloqueio:** CNH vencida, suspensa ou sem EAR, ASO vencido ou inapto → o motorista **não dirige**. AS2 comunica Operações/Frota **por escrito no mesmo dia**.

## 6. Jornada do motorista (pontos de controle do RH)

- Controle de jornada obrigatório e fidedigno (ponto eletrônico, diário de bordo, papeleta ou telemetria).
- Jornada de 8h, com até 2h extras (ou até 4h se previsto em CCT).
- Intervalo intrajornada mínimo de 1h; interjornada de **11h** em 24h (podendo ser fracionada conforme a lei).
- Tempo de direção: descanso de 30 minutos a cada 6 horas na condução em veículo de carga, podendo ser fracionado (e regras específicas para transporte de passageiros); não ultrapassar 5h30 de direção contínua no transporte rodoviário de cargas.
- Tempo de espera (carga/descarga, fiscalização) remunerado com adicional de 30% sobre a hora normal, sem ser computado como hora extra.
- AS2 roda **semanalmente** relatório de violações (interjornada, direção contínua, HE acima do limite) e envia ao gestor de Frota; reincidência vai para o GRH.

## 7. Integração específica (1º dia + acompanhamento)

1. Integração geral (ARH).
2. Integração de segurança: riscos do PGR para motoristas, uso de EPI, procedimento em acidente/assalto, CAT.
3. Regras de jornada, telemetria, uso do celular, abastecimento, checklist do veículo.
4. Entrega de EPI com ficha assinada (AS2).
5. Acompanhamento em rota com motorista experiente nos primeiros dias (Frota).
6. Avaliação de experiência com indicadores objetivos: ocorrências, telemetria, avarias, pontualidade.
