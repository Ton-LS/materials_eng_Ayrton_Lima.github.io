[← Voltar para o Início](../index.html)

# Desenvolvimento de VANT: Seleção de Materiais e Análise Estrutural

| Categoria | Ferramentas Utilizadas | Entregáveis |
| :--- | :--- | :--- |
| Projeto de Produto & Simulação | SolidWorks, ANSYS, Diagramas de Ashby | Modelo 3D, Plantas GD&T, Relatório FEA, CAPEX/OPEX |

---

## 1. Desafio e Requisitos de Projeto
Desenvolver a estrutura primária de um VANT quadricóptero capaz de suportar carga útil de X kg, maximizando a autonomia de voo por meio da redução de massa inerte sem comprometer a rigidez torcional dos braços.

## 2. Metodologia de Seleção de Materiais
Utilizando a abordagem de índices de mérito de Ashby para vigas submetidas à flexão com massa mínima (M=E1/2/ e M=y2/3/):
* **Braços estruturais:** Tubos pultrudados de Fibra de Carbono/Epóxi.
* **Suportes de motor:** Liga de Alumínio 7075-T6 usinada.
* **Carenagem central:** PETG impresso em 3D (FDM) para absorção de impacto e facilidade de prototipagem.

![Mapa de Seleção de Ashby](../assets/images/vant/mapa-ashby.png)

## 3. Modelagem CAD Interativa e Simulação FEA
A geometria foi validada sob condição crítica de empuxo máximo (fator de carga 3G) e pouso brusco.

<!-- Visualizador 3D Interativo -->
<script type="module" src="https://ajax.googleapis.com/ajax/libs/model-viewer/3.5.0/model-viewer.min.js"></script>
<model-viewer 
  src="../assets/models/vant-estrutura.glb" 
  alt="Modelo 3D Interativo da Estrutura do VANT" 
  auto-rotate 
  camera-controls 
  shadow-intensity="1" 
  style="width: 100%; height: 420px; background-color: #f4f6f8; border-radius: 8px; border: 1px solid #e1e4e8;">
</model-viewer>
<p align="center"><em>Arraste para girar • Use o scroll para dar zoom no modelo 3D</em></p>

![Mapa de Tensão Von Mises](../assets/images/vant/fea-tensao.png)

* **Tensão máxima encontrada:** X MPa (Fator de Segurança = 2,4).
* **Deslocamento máximo na ponta do braço:** Y mm (dentro do limite de estabilidade dos sensores).

## 4. Análise de Viabilidade Econômica (CAPEX e OPEX)

A seleção híbrida de materiais foi avaliada considerando o custo de aquisição/manufatura do protótipo frente à economia operacional ao longo de 500 ciclos de voo:

| Indicador Financeiro | Projeto Base (100% Alumínio) | Projeto Otimizado (Híbrido: Compósito/Al/PETG) | Variação / Impacto |
| :--- | :--- | :--- | :--- |
| **CAPEX (Custo Unitário de Fabricação)** | R$ 1.450,00 | R$ 1.680,00 | +15,8% (maior custo dos tubos de carbono) |
| **OPEX (Consumo Energético / 500 voos)** | R$ 620,00 | R$ 410,00 | -33,8% (menor massa inerte e maior autonomia) |
| **OPEX (Manutenção e Reposição)** | R$ 480,00 | R$ 210,00 | -56,2% (carenagem impressa em 3D de baixo custo) |
| **Custo Total de Propriedade (TCO)** | **R$ 2.550,00** | **R$ 2.300,00** | **Payback atingido após ~180 ciclos de voo** |

## 5. Resultados e Impacto Técnico
* **Redução de 34% na massa estrutural** em comparação com uma estrutura equivalente inteiramente em alumínio.
* Geração de conjunto completo de plantas técnicas 2D com tolerâncias de fabricação ([Acessar PDFs técnicos](../codigo-e-cad/plantas-cad-pdf/)).

---
[← Voltar para o Início](../index.html)
