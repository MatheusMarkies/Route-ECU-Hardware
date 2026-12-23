# Alocação elétrica dos conectores — 23/12/2026

A tabela segue os símbolos de [ECUConnectors.SchDoc](../ECUConnectors.SchDoc), na folha 11 do [PDF](../ECTU.pdf), e as redes da [exportação do Altium](../Project%20Outputs%20for%20ECTU/ECTU.NET). Os pinos identificam as ligações elétricas. Antes de fabricar o chicote, confira a orientação, as cavidades e os contatos dos conectores físicos.

| Conector | Função | Posições conectadas | Sem rede | Total |
|---|---|---:|---:|---:|
| J11 | Sensores, CAN e BSPD | 43 | 5 | 48 |
| J12 | Atuação, alimentação e lambda | 34 | 1 | 35 |

Das 83 posições principais, 77 têm rede atribuída. Permanecem livres J11-L4, J11-M1 a M4 e J12-23. Os quatro conectores EGT ficam fora dessa contagem.

## Mudanças no J11

- B4 leva `APP2_ADC` ao canal AIN_5P de U7. O segundo canal do pedal ocupa a entrada do ADC antes usada por AUX6.
- D4 recebe a pressão traseira (`BSE_R_ADC`) e E1, a dianteira (`BSE_F_ADC`). Na netlist, os dois sinais chegam ao [BSPD](../BSPD.SchDoc) e aos canais AIN_3P e AIN_4P de [U7](../ExternalInterface.SchDoc), respectivamente. A [tabela das pressões de freio](../README.md#leitura-das-pressões-de-freio) indica os pinos de proteção em U12.
- **E2 agora é uma saída.** O BTS4140N (IC5) aciona a bobina do relé externo por `BSPD_COIL_HS`. Revise qualquer chicote anterior que usasse essa posição como entrada auxiliar.

No J12, o pino 17 é a referência dos comandos de ignição. Separe essa função do retorno de potência das bobinas ao planejar o chicote. O GND é comum no esquema.

## EGT e interfaces separadas

Os quatro conectores EGT estão incluídos na folha, fora das 48 + 35 posições principais. O modelo de footprint vinculado na netlist é `OMEGA_PCC-SMP-K-5` nos quatro componentes.

| Canal | Designador | Pino P | Pino N |
|---|---|---|---|
| EGT1 | J17 | `EGT1_TC_POS` | `EGT1_TC_NEG` |
| EGT2 | J16 | `EGT2_TC_POS` | `EGT2_TC_NEG` |
| EGT3 | J15 | `EGT3_TC_POS` | `EGT3_TC_NEG` |
| EGT4 | J14 | `EGT4_TC_POS` | `EGT4_TC_NEG` |

Os pinos P/N chegam aos canais correspondentes do ADG729. Os pinos S1/S2 dos quatro símbolos estão ligados a GND na netlist; essa indicação precisa ser confrontada com a função real dos terminais e elementos de fixação do componente físico. `TC_NEG` permanece separado de GND.

USB, microSD, UART e programação permanecem na folha de interfaces.

## Conferência da exportação

A [tabela em CSV](ALOCACAO_CONECTORES.csv) inclui todas as posições de J11 e J12, com o campo de rede vazio para as reservas. Os pares P/N de EGT1 a EGT4 chegam a IC2. Os oito terminais S1/S2 aparecem em GND. O [manifesto](images/sources.json) identifica o PDF e a netlist usados na conferência.

## Referências físicas

- J11: [desenho Molex SD-500762-001](https://www.molex.com/content/dam/molex/molex-dot-com/products/automated/en-us/salesdrawingpdf/500/500762/5007620483_sd.pdf). O símbolo usa `A1..M4` e a netlist indica o footprint `CONN_SD-500762-001_MOL`. Conferir a correspondência dos pinos com as cavidades.
- J12: a netlist indica o footprint `TE_1-776163-1` e os pinos `1..35`. A conferência anterior pela API do Altium encontrou esses 35 identificadores no footprint. Confira as dimensões, os contatos e as correntes do chicote.
- EGT: J14 a J17 usam o modelo `OMEGA_PCC-SMP-K-5` na netlist. Conferir desenho mecânico, terminais P/N, função de S1/S2 e montagem antes de fechar os footprints.

## Tabela de conexões

| Conector | Pino no símbolo | Rede | Função / reserva |
|---|---|---|---|
| J11 | A1 | `MAP_EXT_IN` | MAP externo |
| J11 | A2 | `MAF_EXT_IN` | MAF externo |
| J11 | A3 | `OIL_PRESS_ADC` | Pressao de oleo |
| J11 | A4 | `FUEL_PRESS_ADC` | Pressao de combustivel |
| J11 | B1 | `TPS1_ADC` | TPS 1 |
| J11 | B2 | `TPS2_ADC` | TPS 2 |
| J11 | B3 | `APP1_ADC` | APP 1 |
| J11 | B4 | `APP2_ADC` | APP 2 |
| J11 | C1 | `IAT_ADC` | Temperatura do ar |
| J11 | C2 | `CHT_ADC` | Temperatura do cabecote |
| J11 | C3 | `ECT_ADC` | Temperatura do liquido |
| J11 | C4 | `EOT_ADC` | Temperatura do oleo |
| J11 | D1 | `AUX1_ADC` | Entrada extra 1 |
| J11 | D2 | `AUX2_ADC` | Entrada extra 2 |
| J11 | D3 | `AUX3_ADC` | Entrada extra 3 |
| J11 | D4 | `BSE_R_ADC` | Pressão de freio traseira (BSPD) |
| J11 | E1 | `BSE_F_ADC` | Pressão de freio dianteira (BSPD) |
| J11 | E2 | `BSPD_COIL_HS` | Comando high-side da bobina do relé do BSPD |
| J11 | E3 | `CAN_H` | CAN H |
| J11 | E4 | `CAN_L` | CAN L |
| J11 | F1 | `CKP_VR_POS` | CKP VR + |
| J11 | F2 | `CKP_VR_NEG` | CKP VR - |
| J11 | F3 | `CKP_HALL_IN` | CKP Hall |
| J11 | F4 | `GND` | Retorno sensor CKP |
| J11 | G1 | `CMP_VR_POS` | CMP VR + |
| J11 | G2 | `CMP_VR_NEG` | CMP VR - |
| J11 | G3 | `CMP_HALL_IN` | CMP Hall |
| J11 | G4 | `GND` | Retorno sensor CMP |
| J11 | H1 | `WHEEL_FL_IN` | Roda dianteira esquerda |
| J11 | H2 | `WHEEL_FR_IN` | Roda dianteira direita |
| J11 | H3 | `WHEEL_RL_IN` | Roda traseira esquerda |
| J11 | H4 | `WHEEL_RR_IN` | Roda traseira direita |
| J11 | J1 | `NEUTRAL_SW_IN` | Neutro |
| J11 | J2 | `IAT_RETURN` | Retorno IAT |
| J11 | J3 | `CHT_RETURN` | Retorno CHT |
| J11 | J4 | `ECT_RETURN` | Retorno ECT |
| J11 | K1 | `EOT_RETURN` | Retorno EOT |
| J11 | K2 | `GND` | Retorno de sensores |
| J11 | K3 | `GND` | Retorno de sensores |
| J11 | K4 | `V5V0_SENS` | Alimentacao de sensores |
| J11 | L1 | `V5V0_SENS` | Alimentacao de sensores |
| J11 | L2 | `V5V0_SENS` | Alimentacao de sensores |
| J11 | L3 | `V5V0_SENS` | Alimentacao de sensores |
| J11 | L4 | Sem conexão — reserva | RESERVA BLINDAGEM 1 - terminacao a definir |
| J11 | M1 | Sem conexão — reserva | RESERVA BLINDAGEM 2 - terminacao a definir |
| J11 | M2 | Sem conexão — reserva | RESERVA SENSORES 1 |
| J11 | M3 | Sem conexão — reserva | RESERVA SENSORES 2 |
| J11 | M4 | Sem conexão — reserva | RESERVA SENSORES 3 |
| J12 | 1 | `LSU_IP` | Lambda IP |
| J12 | 2 | `LSU_IA` | Lambda IA |
| J12 | 3 | `LSU_UN` | Lambda UN |
| J12 | 4 | `LSU_VM` | Lambda VM |
| J12 | 5 | `LSU_HEATER_VBAT` | Positivo do aquecedor lambda |
| J12 | 6 | `LSU_HEATER_LS` | Low-side do aquecedor lambda |
| J12 | 7 | `GND` | Retorno de potencia |
| J12 | 8 | `GND` | Retorno de potencia |
| J12 | 9 | `GND` | Retorno de potencia |
| J12 | 10 | `GND` | Retorno de potencia |
| J12 | 11 | `VBAT_IN` | Entrada da alimentacao da ECU |
| J12 | 12 | `VBAT_IN` | Entrada da alimentacao da ECU |
| J12 | 13 | `IGN1_CONN` | Comando smart coil 1 |
| J12 | 14 | `IGN2_CONN` | Comando smart coil 2 |
| J12 | 15 | `IGN3_CONN` | Comando smart coil 3 |
| J12 | 16 | `IGN4_CONN` | Comando smart coil 4 |
| J12 | 17 | `GND` | Referencia de comando das smart coils - nao retorno de potencia |
| J12 | 18 | `PWM1_OUT` | PWM 1 |
| J12 | 19 | `PWM2_OUT` | PWM 2 |
| J12 | 20 | `PWM3_OUT` | PWM 3 |
| J12 | 21 | `PWM4_OUT` | PWM 4 |
| J12 | 22 | `IGN_SW_12V` | Entrada pos-chave |
| J12 | 23 | Sem conexão — reserva | RESERVA ATUACAO |
| J12 | 24 | `INJ1_LS` | Injetor 1 |
| J12 | 25 | `INJ2_LS` | Injetor 2 |
| J12 | 26 | `INJ3_LS` | Injetor 3 |
| J12 | 27 | `INJ4_LS` | Injetor 4 |
| J12 | 28 | `ETC_OUT1` | Motor ETC terminal 1 |
| J12 | 29 | `ETC_OUT2` | Motor ETC terminal 2 |
| J12 | 30 | `IAC_LS` | Comando IAC |
| J12 | 31 | `RELAY1_LS` | Comando rele 1 |
| J12 | 32 | `RELAY2_LS` | Comando rele 2 |
| J12 | 33 | `IAC_VBAT` | Positivo IAC |
| J12 | 34 | `RELAY1_VBAT` | Positivo rele 1 |
| J12 | 35 | `RELAY2_VBAT` | Positivo rele 2 |
