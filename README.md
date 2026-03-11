<img width="1535" height="878" alt="image" src="https://github.com/user-attachments/assets/9fc930b7-a9cc-4452-8083-44bfdeb5f827" /># Prototipo de Carregador

Este repositório contém o projeto completo de um **Prototipo de Carregador**, desenvolvido como um protótipo para carregadores ou alimentadores estáveis de baixa potência.

## 📌 Descrição do Projeto

O objetivo deste circuito é receber a tensão vinda de um transformador e entregar uma saída em **12 Volts**, protegendo a carga contra oscilações. É ideal para alimentar microcontroladores (como Arduino/ESP32), sensores e pequenos motores que exigem uma tensão "limpa".

---

## 🛠️ Funcionamento Etapa por Etapa

1.  **Entrada (AC) - J1:** Conector que recebe a tensão alternada do transformador.
2.  **Retificação - BR1:** Ponte de diodos que realiza a retificação de onda completa.
3.  **Filtragem Primária - C1 (1000uF):** Capacitor eletrolítico que atua como reservatório.
4.  **Regulação - U1 (7812):** Circuito Integrado regulador que garante a saída estável de 12V, mesmo com variações na entrada.
5.  **Estabilização e Ruído - C2 e C3 (100nF):** Capacitores de desacoplamento que filtram ruídos de alta frequência.
6.  **Sinalização - R1 + D1:** O resistor de **100Ω** limita a corrente para o LED indicador de funcionamento.
7.  **Saída (DC) - J2:** Terminal de saída para conexão da carga final.

<img width="1457" height="837" alt="image" src="https://github.com/user-attachments/assets/72fc120a-aa61-4066-968c-0babcaf8f2ae" />

---

## 📐 Especificações da PCB

O layout foi desenvolvido no software **Proteus**:

* **Dimensões:** 80mm x 40mm.
* **Camada:** Single Layer (Bottom Copper).
* **Fluxo Lógico:** Componentes organizados da esquerda para a direita (Entrada -> Processamento -> Saída).

<img width="1511" height="888" alt="image" src="https://github.com/user-attachments/assets/57130e63-2813-49d1-b429-6cdb06e26c7a" />


---

## 📋 Lista de Materiais

| Referência | Componente | Descrição Técnica | Qtd |
| :--- | :--- | :--- | :--- |
| **J1** | Conector de Entrada | Bloco de Terminais (AC Input) | 1 |
| **BR1** | Ponte Retificadora | Ponte de diodos 2W005G ou similar ou generico | 1 |
| **C1** | Filtro Eletrolítico | 1000uF / 25V | 1 |
| **C2, C3** | Desacoplamento | Cerâmico 100nF | 2 |
| **U1** | Regulador de Tensão | CI L7812 | 1 |
| **R1** | Resistor | 100Ω (Limitador do LED) | 1 |
| **D1** | LED Indicador | LED 5mm (Indicador de Power) | 1 |
| **J2** | Conector de Saída | Bloco de Terminais (12V DC Output) | 1 |

<img width="1535" height="878" alt="image" src="https://github.com/user-attachments/assets/be9d1a3a-9116-42c9-b850-196057e41cbf" />

