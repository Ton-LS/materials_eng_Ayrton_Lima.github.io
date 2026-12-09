[← Voltar para o Início](../index.html)

# Design Paramétrico Automatizado Orientado a Materiais

| Categoria | Ferramentas Utilizadas | Entregáveis |
| :--- | :--- | :--- |
| Materials Informatics & CAD | Python (Pandas, NumPy, CadQuery), Exportação STEP/STL | Script de Otimização, Banco de Dados de Materiais, Modelos 3D Gerados |

---

## 1. Desafio e Objetivo
Reduzir o tempo de iteração entre a seleção de materiais e o dimensionamento geométrico inicial de componentes estruturais. O objetivo foi criar um pipeline automatizado capaz de ler condições de contorno mecânicas, consultar propriedades de diferentes classes de materiais e gerar automaticamente a geometria 3D dimensionada para cada candidato.

## 2. Arquitetura do Fluxo de Trabalho (Python)
O algoritmo integra cálculo analítico de resistência dos materiais com modelagem CAD paramétrica via código (*Code-CAD*):
1. **Entrada de Condições de Contorno:** Definição de carga aplicada (F), comprimento livre (L), fator de segurança mínimo (FS) e restrição de deflexão máxima ().
2. **Consulta ao Banco de Dados (`Pandas`):** Leitura de arquivo `.csv` contendo módulo de elasticidade (E), limite de escoamento (y), densidade () e custo por quilograma de ligas metálicas e polímeros de engenharia.
3. **Dimensionamento Analítico (`NumPy`):** Cálculo iterativo da seção transversal mínima (ex.: espessura de parede de perfil tubular ou altura de nervura) que atende simultaneamente aos critérios de resistência e rigidez.
4. **Geração Automática de Sólido (`CadQuery`):** Construção paramétrica da geometria e exportação automática nos formatos `.STEP` (para validação FEA) e `.STL`.

![Fluxograma do Pipeline Python](../assets/images/automacao/fluxograma-codigo.png)

## 3. Exemplo de Saída Comparativa
Para um suporte em balanço submetido a carga de flexão de 500 N com deflexão limite de 2,0 mm, o script gerou e comparou automaticamente três geometrias distintas:

| Material Candidato | Espessura Calculada | Massa Final da Peça | Custo Estimado de Material | Arquivo Gerado |
| :--- | :--- | :--- | :--- | :--- |
| **Aço SAE 1020** | 2,1 mm | 410 g | R$ 4,50 | `suporte_aco1020.step` |
| **Alumínio 6061-T6** | 3,4 mm | 225 g | R$ 7,80 | `suporte_al6061.step` |
| **Poliamida 6 + 30% FV** | 5,8 mm | 185 g | R$ 9,20 | `suporte_pa6gf30.step` |

![Comparativo de Geometrias Geradas](../assets/images/automacao/comparativo-cad-gerado.png)

## 4. Impacto Econômico da Automação (CAPEX e OPEX)

A substituição do fluxo manual (cálculo em planilha + modelagem CAD repetitiva) pelo pipeline automatizado em Python impacta diretamente os custos de engenharia e manufatura:

* **CAPEX (Infraestrutura de Software):** **R$ 0,00** — Desenvolvido integralmente em ecossistema *open-source* (`Python`, `Pandas`, `NumPy`, `CadQuery`), eliminando a necessidade de licenças adicionais de CAD paramétrico para estudos preliminares.
* **OPEX de Engenharia (Tempo de Projeto):** Redução de **~4 horas para < 15 segundos** por iteração de material e geometria (economia de **98% em horas-homem** na fase conceitual).
* **OPEX de Manufatura (Custo de Matéria-Prima por Lote de 1.000 peças):**
  * Dimensionamento conservador manual (Aço SAE 1020): **R$ 4.500,00** (410 kg de material).
  * Dimensionamento otimizado pelo script (Alumínio 6061-T6): **R$ 7.800,00** em matéria-prima, porém com redução de **45% no custo de frete e movimentação logística** devido à redução de massa total do lote.

## 5. Resultados e Impacto Técnico
* **Automação Completa:** Eliminação do redesenho manual a cada troca de material durante a fase conceitual do projeto.
* **Rastreabilidade:** Geração simultânea de relatório tabular ranqueando as opções por massa e custo ([Acessar Código-Fonte no Repositório](../codigo-e-cad/script-otimizacao-material/)).

---
[← Voltar para o Início](../index.html)
