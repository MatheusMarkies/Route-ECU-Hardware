# Route ECU — Hardware

A Route ECU é uma unidade de controle para motores de combustão interna. O **STM32H743VIT6** (H7) controla o sincronismo, os quatro injetores de alta impedância, a ignição e a borboleta eletrônica. O **STM32G071RBT6** (G0) cuida das rodas, das temperaturas, das saídas PWM e da comunicação CAN FD. O circuito de plausibilidade de frenagem (BSPD) usa lógica dedicada em hardware.

[Esquemático em PDF](ECTU.pdf) · [Projeto Altium](ECTU.PrjPcb) · [Pinagem do chicote](docs/ALOCACAO_CONECTORES.md) · [Licença de uso pessoal e acadêmico](LICENSE)

**Em desenvolvimento.** A exportação de 23/12/2026 reúne 13 folhas. A revisão elétrica e os testes de bancada ainda estão pendentes. A [licença](LICENSE) permite uso pessoal e acadêmico sem fins comerciais e proíbe a venda do hardware, dos kits e dos arquivos do projeto.

> [!WARNING]
> **O pino J11-E2 agora é uma saída para a bobina do relé do BSPD.** Nas versões anteriores, essa posição foi usada por AUX6 e depois ficou reservada. Antes de reutilizar um chicote, confira também J11-D4 e J11-E1, agora destinados aos sensores de pressão de freio.

## O que mudou nesta revisão

| Área | Alteração em relação à exportação de outubro |
|---|---|
| Injeção | Quatro drivers VNL5050S5-E substituem os estágios de pico e sustentação com LM1949 e TIP142. Cada canal tem retorno de diagnóstico para o H7. |
| Rotação e fase | Dois multiplexadores substituem os jumpers de seleção VR/Hall. O H7 pode selecionar CKP e CMP de forma independente. |
| Pedal | APP2 entra por J11-B4 e ocupa o canal de U7 antes usado por AUX6. APP1 continua em U6. |
| Aquisição de freio · 23/12 | A folha 3 agora liga as pressões traseira e dianteira aos canais 3 e 4 de U7. Os mesmos sinais continuam ligados ao BSPD. U12 faz a proteção dessas entradas. |
| Freios e borboleta | A nova folha 13 reúne o BSPD. A folha 9 inclui sua alimentação e a folha 11 traz as duas entradas de freio e a saída para o relé. |
| Distribuição entre MCUs | Os quatro comandos PWM, a seleção de nível e a leitura de pós-chave passaram para o G0. O H7 recebeu os diagnósticos dos injetores e mudou o comando do relé 2 para PB5. |
| Interfaces | A revisão acrescenta resistores de polarização no microSD, nas seleções dos ADCs, do CAN e do conversor EGT e no barramento de temperatura. A interrupção `CAN_CTRL_INT1_N` está em PD2 do G0. |

![Arquitetura da Route ECU com os dois STM32, aquisição, atuadores e interfaces](docs/images/architecture.png)

## Injeção, ignição e sincronismo

A folha [SparkAndFuel](SparkAndFuel.SchDoc) usa quatro saídas *low-side* para injetores **High-Z**. O H7 envia o comando e recebe o estado de cada driver por linhas separadas. Cada linha de diagnóstico indica o estado do driver, sem fornecer uma medição da corrente do injetor.

| Canal | Comando no H7 | Driver | Saída no chicote | Diagnóstico no H7 |
|---|---|---|---|---|
| 1 | PA0 | U41 | J12-24 · `INJ1_LS` | PD10 |
| 2 | PA1 | U42 | J12-25 · `INJ2_LS` | PD11 |
| 3 | PA2 | U43 | J12-26 · `INJ3_LS` | PD12 |
| 4 | PA3 | U44 | J12-27 · `INJ4_LS` | PD13 |

U13 e U14 (TC4424) comandam quatro bobinas com ignitor integrado pelos pinos J12-13 a J12-16. O J12-17 é a referência desses comandos. O projeto prevê um caminho separado no chicote para a corrente de potência das bobinas.

Na folha [CrankAndCam](CrankAndCam.SchDoc), o MAX9924 condiciona o sinal VR de cada sensor. Os multiplexadores 74LVC1G157 selecionam o sinal condicionado ou o caminho Hall. R122 e R123 mantêm a seleção em nível baixo por padrão, correspondente a Hall no esquema.

| Sinal | Seletor | Seleção no H7 | Captura no H7 |
|---|---|---|---|
| Rotação do virabrequim (CKP) | IC4 | PB1 · `CKP_SRC_SEL` | PB10 · `CKP_MCU` |
| Fase do comando (CMP) | IC3 | PB2 · `CMP_SRC_SEL` | PB11 · `CMP_MCU` |

## BSPD e circuito de desligamento

O *Brake System Plausibility Device* (BSPD) acompanha os sinais de pressão de freio e de posição da borboleta. A [folha 13](BSPD.SchDoc) implementa a detecção e o comando do relé por comparadores, temporizadores e lógica discreta. O caminho de decisão independe da execução do firmware dos STM32.

| Etapa | Implementação no esquema |
|---|---|
| Entradas | TPS1 e TPS2 chegam por J11-B1 e B2. A pressão traseira entra por D4 (`BSE_R_ADC`) e a dianteira por E1 (`BSE_F_ADC`). |
| Supervisão | U37 a U40 verificam a faixa dos quatro sinais. U45 monitora a alimentação dos sensores e a tensão do ramo do BSPD. |
| Frenagem e abertura | U47 compara os sinais TPS com as referências de abertura. U51 compara as pressões com os limites ajustáveis por R188 e R189. |
| Temporização e memória | Há temporizações separadas para falha de sensor e para frenagem forte com a borboleta aberta. U48 compara as rampas de tensão e U52 retém o estado da lógica. |
| Alimentação e saída | J5 expõe `VBAT_ECU` e `BSPD_VBAT` em pinos distintos. VR2 gera `BSPD_5V`. IC5 (BTS4140N) comanda a bobina do relé externo por `BSPD_COIL_HS` em J11-E2. |

### Leitura das pressões de freio

Cada sensor envia o mesmo sinal aos comparadores do BSPD e ao ADS8688 (U7). Os comparadores avaliam a frenagem em hardware, enquanto o H7 pode ler a tensão dos sensores por SPI. Na [folha 3 do esquemático](ExternalInterface.SchDoc), o SP721 (U12) protege as duas entradas.

| Freio | Entrada no chicote | Rede | Proteção em U12 | Comparadores do BSPD | Entrada de U7 |
|---|---|---|---|---|---|
| Traseiro | J11-D4 | `BSE_R_ADC` | Pino 6 | U40 e U51 | AIN_3P · pino 23 |
| Dianteiro | J11-E1 | `BSE_F_ADC` | Pino 5 | U39 e U51 | AIN_4P · pino 25 |

Para exibir as pressões no Workbench, o firmware precisa ler os canais 3 e 4 e aplicar a curva de cada sensor. A conversão de tensão em pressão ainda precisa de validação em bancada.

[![Folha 13 — supervisão dos sensores, temporização e comando do relé do BSPD](docs/images/schematic-bspd.png)](docs/images/schematic-bspd.png)

Ainda é preciso verificar os limiares, tempos de atuação, retenção de falha, comportamento na energização e integração com o circuito externo de desligamento. A presença do BSPD no esquemático não comprova conformidade com o regulamento da competição.

## Aquisição e controle

Os dois ADS8688 compartilham o barramento SPI do H7 e têm seleções independentes. A tabela segue a ordem de AIN_0P a AIN_7P na [folha de aquisição analógica](ExternalInterface.SchDoc).

| Canal | ADC1 · U7 | ADC2 · U6 |
|---|---|---|
| 0 | AUX1 | Tensão da bateria |
| 1 | AUX2 | MAP externo |
| 2 | AUX3 | MAF externo |
| 3 | Pressão de freio traseira · `BSE_R_ADC` | Pressão de combustível |
| 4 | Pressão de freio dianteira · `BSE_F_ADC` | Pressão de óleo |
| 5 | APP2 | TPS1 |
| 6 | CJ125 · UA | TPS2 |
| 7 | CJ125 · UR | APP1 |

O H7 também lê o MAP interno em PC1 e a alimentação dos sensores em PC0, por meio de `VSENS_MCU_ADC`. O monitoramento de tensão complementa as leituras dos ADCs externos, que usam a própria rede `V5V0_SENS`.

| Subsistema | Circuito e interface |
|---|---|
| Temperaturas | O ADS1115 lê IAT, CHT, ECT e EOT. O PCA9306 interliga o barramento de temperatura ao G0. |
| Gases de escape | O ADG729 seleciona um dos quatro termopares tipo K para leitura sequencial pelo MAX31856. |
| Rodas | O G0 recebe os sinais dianteiros esquerdo e direito em PA0 e PA1 e os traseiros em PA2 e PA3. |
| Lambda de banda larga | O H7 comunica-se com o CJ125 por SPI, lê UA e UR em U7 e controla o aquecedor por PWM. |
| Borboleta eletrônica | A ponte H DRV8873H aciona o motor. O H7 fornece os comandos e recebe `ETC_FAULT_N`. |
| Marcha lenta e relés | U25 (VNL5050S5-E) aciona a IAC e fornece diagnóstico ao H7. Os relés 1 e 2 recebem comandos de PD7 e PB5 do H7. |
| Saídas PWM | Na ordem PWM1 a PWM4, o G0 usa PB4, PB5, PB0 e PB1 para comando e PB2, PB3, PB6 e PB7 para seleção de nível. |
| Alimentação | Entrada nominal de 12 V, reguladores de 5 V e 3,3 V, alimentação filtrada dos sensores e ramo dedicado ao BSPD. |

## Comunicação, armazenamento e programação

O enlace dedicado entre os controladores usa SPI4 no H7 e SPI2 no G0. O H7 inicia as transferências e controla `MCU_COM_NSS`. O G0 pode sinalizar dados disponíveis por `MCU_COM_SYNC_IRQ`. O firmware precisa identificar dados vencidos ou inválidos, sobretudo após uma falha de comunicação ou um reset.

- **CAN FD e EGT.** O MCP2518FD e o MAX31856 compartilham o SPI auxiliar do G0 com seleções independentes. O MCP2562FD faz a interface elétrica com o CAN.
- **Armazenamento.** A FRAM MB85RC1MT e o ADG729 compartilham o I²C2 do G0. O microSD usa o SDMMC de quatro bits do H7.
- **Programação.** Cada STM32 tem interface SWD e reset próprios. O H7 pode solicitar o reset do G0 por `AUX_RESET_CMD`. O G0 recebe o sinal de pós-chave `IGN_SW_N` em PC3.
- **Workbench.** O USB Full Speed do H7 é a interface prevista para telemetria, configuração e ajustes. A proposta usa DMA, filas limitadas e confirmação dos comandos para manter a prioridade das tarefas de controle do motor.

<details>
<summary>Ver proposta de comunicação entre os dois STM32 e o Workbench</summary>

![Fluxo previsto de aquisição, telemetria e configuração](docs/images/communication-flow.png)

O protocolo, as taxas de atualização e as latências precisam ser verificados durante a integração do firmware.

</details>

## Conectores e chicote

A [tabela de alocação](docs/ALOCACAO_CONECTORES.md) e o [CSV](docs/ALOCACAO_CONECTORES.csv) identificam as **83 posições principais**, das quais 77 estão ligadas e seis permanecem sem rede. A numeração segue os símbolos do Altium. Antes de montar o chicote, confira a orientação dos conectores e a correspondência entre pinos e cavidades.

| Conector | Função | Ligadas | Sem rede |
|---|---|---:|---|
| J11 · Molex CMC48 | Sensores, CAN, alimentação dos sensores e saída do BSPD | 43 | L4, M1, M2, M3 e M4 |
| J12 · TE 1-776163-1 | Alimentação, atuadores, pós-chave e lambda | 34 | 23 |

![Distribuição do chicote entre J11, J12, termopares e interfaces de serviço](docs/images/connector-partition.png)

| J11 · Sensores, CAN e BSPD | J12 · Atuação, alimentação e lambda |
|---|---|
| [![Detalhe de J11](docs/images/schematic-j11-detail.png)](docs/images/schematic-j11-detail.png) | [![Detalhe de J12](docs/images/schematic-j12-detail.png)](docs/images/schematic-j12-detail.png) |

<details>
<summary>Ver redes do chicote agrupadas por função</summary>

| Grupo | Redes na interface externa |
|---|---|
| Alimentação | `VBAT_IN`, `V5V0_SENS`, `GND` |
| Sensores analógicos | `MAP_EXT_IN`, `MAF_EXT_IN`, `TPS1_ADC`, `TPS2_ADC`, `APP1_ADC`, `APP2_ADC`, `OIL_PRESS_ADC`, `FUEL_PRESS_ADC`, `AUX1_ADC`, `AUX2_ADC`, `AUX3_ADC` |
| BSPD | `BSE_R_ADC`, `BSE_F_ADC`, `BSPD_COIL_HS` |
| Temperaturas NTC | `IAT_ADC`, `IAT_RETURN`, `CHT_ADC`, `CHT_RETURN`, `ECT_ADC`, `ECT_RETURN`, `EOT_ADC`, `EOT_RETURN` |
| Termopares EGT | `EGT1_TC_POS`, `EGT1_TC_NEG`, `EGT2_TC_POS`, `EGT2_TC_NEG`, `EGT3_TC_POS`, `EGT3_TC_NEG`, `EGT4_TC_POS`, `EGT4_TC_NEG` |
| Neutro e pós-chave | `NEUTRAL_SW_IN`, `IGN_SW_12V` |
| CAN | `CAN_H`, `CAN_L` |
| Lambda | `LSU_IP`, `LSU_IA`, `LSU_UN`, `LSU_VM`, `LSU_HEATER_VBAT`, `LSU_HEATER_LS` |
| Rotação e fase | `CKP_VR_POS`, `CKP_VR_NEG`, `CKP_HALL_IN`, `CMP_VR_POS`, `CMP_VR_NEG`, `CMP_HALL_IN` |
| Velocidade das rodas | `WHEEL_FL_IN`, `WHEEL_FR_IN`, `WHEEL_RL_IN`, `WHEEL_RR_IN` |
| Injetores | `INJ1_LS`, `INJ2_LS`, `INJ3_LS`, `INJ4_LS` |
| Comandos de ignição | `IGN1_CONN`, `IGN2_CONN`, `IGN3_CONN`, `IGN4_CONN` |
| Motor da borboleta | `ETC_OUT1`, `ETC_OUT2` |
| Marcha lenta | `IAC_LS`, `IAC_VBAT` |
| Relés auxiliares | `RELAY1_LS`, `RELAY1_VBAT`, `RELAY2_LS`, `RELAY2_VBAT` |
| Saídas PWM | `PWM1_OUT`, `PWM2_OUT`, `PWM3_OUT`, `PWM4_OUT` |

</details>

**Relés auxiliares.** No J12, o par 34/31 atende à bobina do relé 1 e o par 35/32 à do relé 2. Em cada par, o primeiro pino fornece o positivo de `VBAT_ECU` por NT5 ou NT6 e o segundo é o retorno chaveado. Os contatos de potência ficam no circuito externo. O comando do relé do BSPD tem um estágio próprio em J11-E2.

**Termopares.** Os quatro conectores EGT ficam fora das 83 posições. O modelo vinculado é `OMEGA_PCC-SMP-K-5`. Os terminais negativos dos termopares são entradas de medição separadas de GND.

| Canal | Conector | P | N |
|---|---|---|---|
| EGT1 | J17 | `EGT1_TC_POS` | `EGT1_TC_NEG` |
| EGT2 | J16 | `EGT2_TC_POS` | `EGT2_TC_NEG` |
| EGT3 | J15 | `EGT3_TC_POS` | `EGT3_TC_NEG` |
| EGT4 | J14 | `EGT4_TC_POS` | `EGT4_TC_NEG` |

[![Conectores dos quatro termopares](docs/images/schematic-egt-connectors-detail.png)](docs/images/schematic-egt-connectors-detail.png)

O intervalo de atualização de cada canal depende do tempo de acomodação do multiplexador e da conversão.

## Verificações pendentes

- Revisar o ERC, os estados durante reset e as proteções das entradas.
- Conferir a orientação dos conectores, a capacidade de corrente dos contatos e os retornos de potência e de sinal.
- Ensaiar alimentação, injetores, ignição, borboleta e BSPD em bancada, incluindo falhas de sensores, variações da alimentação e cargas simultâneas.
- Registrar as versões do hardware, do firmware e do Workbench usadas em cada ensaio de integração.

## Como abrir o projeto

Para consultar o circuito sem o Altium Designer, abra o [PDF completo](ECTU.pdf) ou selecione uma das imagens abaixo. Para trabalhar nos arquivos editáveis, clone o repositório e abra o [projeto](ECTU.PrjPcb) no Altium Designer.

```bash
git clone https://github.com/MatheusMarkies/Route-ECU-Hardware.git
cd Route-ECU-Hardware
```

Confira os caminhos das bibliotecas ao abrir o projeto em outro computador. Há referências externas ao diretório do repositório. Consulte as [orientações de bibliotecas](Libraries/LEIA-ME.md), os [modelos de folha](Templates/) e a [configuração de exportação](ECTU.OutJob).

## Esquemáticos

As imagens reproduzem as 13 folhas do PDF exportado em 23/12/2026. O PDF e a [netlist](Project%20Outputs%20for%20ECTU/ECTU.NET) antecedem a atualização de U12. Para conferir os sinais de freio nesse componente, consulte a [folha 3 editável](ExternalInterface.SchDoc). Os nomes dos arquivos abrem as fontes do Altium e as miniaturas abrem as imagens em tamanho maior. O [manifesto](docs/images/sources.json) registra as páginas, os recortes e os hashes do PDF e da netlist. As [instruções de geração](docs/images/README.md) descrevem como atualizar as figuras.

| 1 · [MCU.SchDoc](MCU.SchDoc) | 2 · [CommunicationInterfaces.SchDoc](CommunicationInterfaces.SchDoc) |
|---|---|
| [![Microcontroladores e resets](docs/images/schematic-mcus.png)](docs/images/schematic-mcus.png) | [![Comunicação e armazenamento](docs/images/schematic-communications.png)](docs/images/schematic-communications.png) |

| 3 · [ExternalInterface.SchDoc](ExternalInterface.SchDoc) | 4 · [SparkAndFuel.SchDoc](SparkAndFuel.SchDoc) |
|---|---|
| [![Entradas analógicas e PWM](docs/images/schematic-analog.png)](docs/images/schematic-analog.png) | [![Injeção e ignição](docs/images/schematic-injection-ignition.png)](docs/images/schematic-injection-ignition.png) |

| 5 · [CrankAndCam.SchDoc](CrankAndCam.SchDoc) | 6 · [LowSideSwitches.SchDoc](LowSideSwitches.SchDoc) |
|---|---|
| [![Rotação, fase e rodas](docs/images/schematic-crank-cam.png)](docs/images/schematic-crank-cam.png) | [![IAC e relés](docs/images/schematic-low-side.png)](docs/images/schematic-low-side.png) |

| 7 · [PressureAirflow.SchDoc](PressureAirflow.SchDoc) | 8 · [LambdaWidebandController.SchDoc](LambdaWidebandController.SchDoc) |
|---|---|
| [![Pressão e fluxo de ar](docs/images/schematic-pressure-airflow.png)](docs/images/schematic-pressure-airflow.png) | [![Sonda lambda e aquecedor](docs/images/schematic-lambda.png)](docs/images/schematic-lambda.png) |

| 9 · [PowerManagement.SchDoc](PowerManagement.SchDoc) | 10 · [ETC.SchDoc](ETC.SchDoc) |
|---|---|
| [![Alimentação e proteções](docs/images/schematic-power.png)](docs/images/schematic-power.png) | [![Borboleta eletrônica](docs/images/schematic-etc.png)](docs/images/schematic-etc.png) |

| 11 · [ECUConnectors.SchDoc](ECUConnectors.SchDoc) | 12 · [TemperatureSensors.SchDoc](TemperatureSensors.SchDoc) |
|---|---|
| [![Conectores e chicote](docs/images/schematic-connectors.png)](docs/images/schematic-connectors.png) | [![NTCs e termopares](docs/images/schematic-temperatures.png)](docs/images/schematic-temperatures.png) |

**13** · [BSPD.SchDoc](BSPD.SchDoc) · [Abrir a folha do BSPD em tamanho maior](docs/images/schematic-bspd.png)

## Repositórios e contribuições

| Repositório | Conteúdo |
|---|---|
| [Route ECU Hardware](https://github.com/MatheusMarkies/Route-ECU-Hardware) | Esquemáticos, bibliotecas e documentação de hardware. |
| [Route ECU Firmware](https://github.com/MatheusMarkies/Route-ECU-Firmware) | Firmware embarcado dos controladores. |
| [Route ECU Workbench](https://github.com/MatheusMarkies/Route-ECU-Workbench) | Aplicação de telemetria, configuração e ajuste da ECU. |

Para relatar um problema, abra uma *issue* com a revisão ou o commit, a folha, o designador e a rede envolvidos. Em um *pull request*, descreva a alteração, a justificativa e as verificações realizadas.

## Autor e licença

Copyright © 2026 [Matheus Markies](https://github.com/MatheusMarkies). O hardware e a documentação original da Route ECU estão disponíveis para **uso pessoal e acadêmico, sem exploração comercial**, conforme a [licença completa](LICENSE).

| Uso | Condições |
|---|---|
| Estudar, copiar, modificar, fabricar, montar e testar | Permitido para uso pessoal, ensino, pesquisa, TCC e equipes estudantis, incluindo Fórmula SAE, sem finalidade comercial. |
| Compartilhar os arquivos | Distribua gratuitamente para as mesmas finalidades. Mantenha os créditos, o link e a licença. Identifique as mudanças e cite o autor e o repositório em trabalhos acadêmicos. |
| Contratar fabricação ou montagem | É permitido pagar pela produção das unidades para o próprio projeto. O prestador só pode usar os arquivos necessários para aquela encomenda, sem estoque ou revenda. |
| Vender hardware, kits ou arquivos | **Proibido, inclusive a preço de custo e em versões modificadas**, salvo autorização prévia e por escrito do titular. |
| Incorporar o projeto a produtos comerciais, alugar, licenciar mediante pagamento ou prestar serviços remunerados | Exige autorização prévia e por escrito, ressalvada a fabricação sob encomenda prevista na seção 3 da licença. |

A licença cobre os materiais originais sobre os quais o autor detém direitos. Bibliotecas e modelos de terceiros mantêm seus próprios termos, incluindo as [restrições de redistribuição dos modelos da SamacSys](Libraries/IntLib/LIB_74LVC1G157GV-Q100H/license.txt). Os repositórios de firmware e do Workbench ficam fora desta licença.
