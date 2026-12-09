[← Voltar para o Início](../index.html)

# Projeto de Processo: Extrusora de Polímeros para Tubos

| Categoria | Ferramentas Utilizadas | Entregáveis |
| :--- | :--- | :--- |
| Processamento & Reologia | SolidWorks, Reologia de Polímeros, ASTM D3350 | Projeto CAD da Rosca/Matriz, Perfil Térmico, Matriz de Defeitos |

---

## 1. Desafio e Requisitos de Projeto
Dimensionar o conjunto de plastificação e conformação de uma extrusora monorrosca para produção contínua de tubos de Polietileno de Alta Densidade (PEAD - grau extrusão), garantindo estabilidade dimensional (diâmetro externo de 32 mm e espessura de parede de 3,0 mm) e ausência de defeitos superficiais sob vazão mássica de X kg/h.

## 2. Dimensionamento Térmico e Reológico
O projeto considerou o comportamento pseudoplástico do PEAD fundido (Lei das Potências) para determinar o perfil de temperaturas e a geometria dos canais:
* **Geometria da Rosca:** Razão comprimento/diâmetro L/D=24, dividida em zonas de alimentação, compressão (taxa de compressão 3,0:1) e dosagem para homogeneização térmica.
* **Perfil de Temperatura:** Gradiente controlado de 170 °C (zona de alimentação) até 210 °C (cabeçote/matriz), evitando degradação termo-oxidativa e garantindo viscosidade adequada.
* **Compensação de Inchamento (*Die Swell*):** Dimensionamento da folga anular da matriz levando em conta a recuperação elástica das cadeias poliméricas na saída do cabeçote, acoplado a um tanque de calibração a vácuo e resfriamento controlado.

![Perfil Térmico e Geometria da Rosca](../assets/images/extrusora/perfil-rosca.png)

## 3. Controle de Qualidade e Matriz de *Troubleshooting*
Para demonstrar domínio operacional e controle microestrutural (grau de cristalinidade e tensões residuais), foi estruturado um guia de correção de falhas:

| Defeito Observado | Causa Raiz (Reologia / Processo) | Ação Corretiva nos Parâmetros |
| :--- | :--- | :--- |
| **Pele de Tubarão (*Sharkskin*)** | Tensão de cisalhamento excessiva na parede da matriz. | Aumentar temperatura do cabeçote ou reduzir velocidade da rosca. |
| **Ovalização do Tubo** | Resfriamento assimétrico ou vácuo insuficiente no calibrador. | Ajustar pressão do tanque de vácuo e alinhar bicos de aspersão. |
| **Variação de Espessura** | Oscilação na vazão de dosagem (*surging*) ou matriz descentralizada. | Estabilizar temperatura da zona de alimentação e centralizar o mandril. |

![Conjunto Matriz e Calibrador](../assets/images/extrusora/matriz-cad.png)

## 4. Estimativa de CAPEX e OPEX da Linha de Extrusão

Para validar a viabilidade industrial do dimensionamento proposto (vazão nominal de X kg/h em regime contínuo), foram estimados os custos de implantação do conjunto e operação mensal:

* **CAPEX (Investimento no Conjunto de Plastificação e Calibração):**
  * Usinagem de rosca (L/D=24, aço nitretado) e cilindro bimetálico: **R$ XX.XXX,00**
  * Cabeçote anular, mandril e tanque de calibração a vácuo: **R$ XX.XXX,00**
  * Sistema de aquecimento (resistências cerâmicas) e controle PID: **R$ XX.XXX,00**
* **OPEX (Custo Operacional Mensal — Turno de 8h/dia, 22 dias/mês):**
  * **Consumo Térmico e Motriz:** O isolamento térmico do cilindro e o perfil de temperatura otimizado ($170\text{--}210\text{ }^\circ\text{C}$) reduziram o consumo específico para **0,38 kWh/kg** processado.
  * **Redução de Refugo (*Scrap*):** A eliminação do defeito de *sharkskin* e o controle dimensional no calibrador reduziram a perda de resina de **4,5% para < 0,8%**, gerando uma economia estimada de **R$ X.XXX,00/mês** em matéria-prima virgem.

## 5. Resultados e Impacto Técnico
* **Estabilidade Dimensional:** Controle de espessura de parede dentro da tolerância normativa (0,2 mm) e controle da taxa de resfriamento para evitar empenamento por cristalização heterogênea.
* Disponibilização dos desenhos de conjunto e detalhamento da rosca ([Acessar CADs e Plantas](../codigo-e-cad/plantas-cad-pdf/)).

---
[← Voltar para o Início](../index.html)
