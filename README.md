# Sistema Inteligente de Desorbitação de Satélites: 
https://www.tinkercad.com/things/jc34LzH8XtN/editel?returnTo=%2Fdashboard&sharecode=98oB7wA3i1WuG8nJT3nAhe9HLM3efiJStdZFk30TgjQ

## Descrição do Projeto

O Sistema Inteligente de Desorbitação de Satélites é um projeto desenvolvido para simular o gerenciamento do fim da vida útil de satélites em órbita terrestre. A solução monitora continuamente o nível de energia disponível e, quando a bateria atinge um nível crítico, inicia automaticamente um procedimento de desorbitação controlada.

O projeto foi criado com foco na redução do lixo espacial, um dos principais desafios da indústria espacial moderna. A proposta busca demonstrar como sistemas embarcados podem contribuir para a sustentabilidade orbital e para a prevenção de colisões causadas por satélites abandonados em órbita.

---

## Objetivo da Solução

Desenvolver um sistema capaz de monitorar a carga da bateria de um satélite e executar automaticamente uma manobra de desorbitação quando os níveis de energia se tornarem insuficientes para manter sua operação segura.

### Objetivos Específicos

Monitorar continuamente o nível da bateria.
Exibir informações do sistema em tempo real.
Identificar situações críticas de energia.
Acionar automaticamente o sistema de desorbitação.
Demonstrar uma aplicação prática de eletrônica embarcada na indústria espacial.

---

## Componentes Utilizados

| Quantidade | Componente          | Função                                       |
| ---------- | ------------------- | -------------------------------------------- |
| 1          | Arduino Uno R3      | Controle principal do sistema                |
| 1          | Display LCD 16x2    | Exibição das informações                     |
| 2          | Potenciômetros 10kΩ | Controle de contraste e simulação da bateria |
| 1          | Motor DC            | Simulação do propulsor de desorbitação       |
| 1          | Transistor PN2222   | Acionamento seguro do motor                  |
| 1          | Diodo 1N4007        | Proteção contra corrente reversa             |
| 1          | Resistor 220Ω       | Alimentação do backlight do LCD              |
| 1          | Resistor 1kΩ        | Limitação de corrente na base do transistor  |
| 1          | Protoboard          | Montagem do circuito                         |
| Diversos   | Jumpers             | Conexões elétricas                           |

---

## Explicação do Funcionamento

### Inicialização

Ao ligar o sistema, o LCD exibe uma mensagem indicando que o satélite está ativo e pronto para operação.

### Monitoramento da Bateria

Um potenciômetro conectado ao pino analógico A0 simula a carga da bateria do satélite. O Arduino realiza leituras contínuas desse valor e converte os dados em porcentagem.

### Operação Normal

Quando a bateria está acima de 20%, o satélite permanece em operação normal.

Mensagem exibida:

BATTERY: XX%
SYS: ORBIT OK

### Situação Crítica

Quando a bateria fica abaixo de 20%, o sistema entra em estado de emergência.

Nesse momento:

O motor de desorbitação é acionado.
O LCD exibe um alerta crítico.
O satélite inicia sua retirada controlada de órbita.

Mensagem exibida:

BATTERY: XX%
CRITICAL! DEORBIT

---

## Estrutura do Circuito

### Display LCD 16x2

| LCD | Arduino                    |
| --- | -------------------------- |
| RS  | D12                        |
| E   | D11                        |
| D4  | D5                         |
| D5  | D4                         |
| D6  | D3                         |
| D7  | D2                         |
| RW  | GND                        |
| VSS | GND                        |
| VDD | 5V                         |
| VO  | Potenciômetro de contraste |

### Potenciômetro de Contraste

Extremidade 1 → GND
Centro → VO do LCD
Extremidade 2 → 5V

### Potenciômetro da Bateria

Extremidade 1 → GND
Centro → A0
Extremidade 2 → 5V

### Circuito do Motor

#### Transistor PN2222

Base → Resistor 1kΩ → Pino D9
Emissor → GND
Coletor → Terminal negativo do motor

#### Motor DC

Positivo → 5V
Negativo → Coletor do transistor

#### Diodo 1N4007

Catodo (faixa) → 5V
Anodo → Coletor do transistor

---

## Instruções de Execução

### Pré-requisitos

Tinkercad Circuits ou Arduino IDE
Componentes eletrônicos listados anteriormente

### Passo a Passo

Monte o circuito conforme o esquema apresentado.
Copie o código para o Arduino.
Inicie a simulação.
Ajuste o potenciômetro da bateria.
Observe as informações exibidas no LCD.

### Testes

Bateria acima de 20% → Operação normal.
Bateria abaixo de 20% → Acionamento do motor e alerta crítico.

---

## Resultados Obtidos

O protótipo demonstrou a capacidade de monitorar continuamente o nível de energia e executar automaticamente uma ação corretiva quando uma condição crítica é detectada.

### Benefícios da Solução

Redução potencial de lixo espacial.
Maior segurança operacional.
Automação de procedimentos de fim de missão.
Aplicação prática de sistemas embarcados.

---

## Aplicação na Indústria Espacial

A solução simula um mecanismo de fim de vida útil para satélites artificiais. Sistemas semelhantes podem ser utilizados para garantir que satélites desativados sejam removidos de órbita de forma segura, reduzindo riscos de colisão e contribuindo para a sustentabilidade das operações espaciais.

---

## Tecnologias Utilizadas

Arduino Uno R3
Linguagem C/C++ (Arduino)
Tinkercad Circuits
Sistemas Embarcados
Eletrônica Digital
Sustentabilidade Orbital
Remoção Ativa de Detritos Espaciais (ADR)

---

## Integrantes do Grupo

| Nome Completo | RM         |
| ------------- | ---------- |
| João Mattos   | 571389     |
| Matheus Akira | 572830     |
| Kelvyn Lukas  | 572950     |

---

## Licença

Projeto desenvolvido exclusivamente para fins acadêmicos na disciplina de Engenharia de Software.