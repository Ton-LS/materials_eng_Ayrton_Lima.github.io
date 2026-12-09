[← Voltar para o Início](../index.html)

# Inspeção e Análise de Corrosão em Componente Industrial

| Categoria | Ferramentas Utilizadas | Entregáveis |
| :--- | :--- | :--- |
| Integridade Estrutural & Falhas | Normas ASTM G1/G46, NACE, Metalografia, Ultrassom | Laudo Técnico de Falha, Cálculo de Vida Remanescente, Plano de Mitigação |

---

## 1. Desafio e Contexto Operacional
Investigar a degradação prematura em um trecho de tubulação de aço carbono (ASTM A106 Grau B) operando em ambiente industrial/marinho com presença de cloretos e umidade condensada, determinando a causa raiz do dano, a taxa de corrosão atual e a viabilidade de continuidade operacional.

## 2. Metodologia de Inspeção e Caracterização
O diagnóstico seguiu protocolo normatizado de avaliação de integridade:
* **Inspeção Visual e END:** Mapeamento fotográfico da superfície e medição de espessura remanescente por ultrassom (ensaio pontual em malha).
* **Limpeza Química e Gravimetria:** Remoção dos produtos de corrosão segundo a norma **ASTM G1** para determinação precisa da perda de massa e profundidade máxima de ataque.
* **Análise Microestrutural:** Preparação metalográfica da seção transversal para identificar o perfil de penetração e confirmar a ausência de trincas assistidas pelo ambiente (CST).

![Morfologia da Corrosão e Micrografia](../assets/images/corrosao/micrografia-pites.png)

## 3. Diagnóstico e Cálculo de Vida Remanescente
A análise revelou predominância de **corrosão localizada por pites** associada à quebra localizada da película de óxido em regiões de estagnação de eletrólito:
* **Taxa de Corrosão Uniforme Equivalente:** 0,28mm/ano.
* **Fator de Pite (ASTM G46):** Razão entre a profundidade do pite mais profundo e a penetração média igual a 4,2, caracterizando ataque severamente localizado.
* **Vida Útil Remanescente Estimada:** X anos até atingir a espessura mínima admissível de projeto (t).

![Gráfico de Perda de Espessura](../assets/images/corrosao/grafico-taxa-corrosao.png)

## 4. Análise Econômica: Mitigação vs. Falha (CAPEX e OPEX)

Com base na taxa de corrosão medida (0,28mm/ano) e na vida remanescente calculada, comparou-se o custo de manter a operação atual com duas alternativas de engenharia ao longo de um horizonte de 10 anos:

| Estratégia de Engenharia | CAPEX (Implantação) | OPEX (Manutenção / 10 anos) | Custo Total (10 anos) | Risco Operacional |
| :--- | :--- | :--- | :--- | :--- |
| **Cenário 1: Manter Aço Carbono sem proteção** | R$ 0,00 | R$ 85.000,00 *(2 paradas não programadas + troca)* | R$ 85.000,00 | **Alto** (vazamento e parada emergencial) |
| **Cenário 2: Jateamento + Pintura Epóxi/PU** | R$ 18.000,00 | R$ 22.000,00 *(1 repintura programada no ano 5)* | **R$ 40.000,00** | **Baixo** (inspeção visual periódica) |
| **Cenário 3: Substituição por Inox Duplex** | R$ 64.000,00 | R$ 5.000,00 *(apenas inspeção de rotina)* | R$ 69.000,00 | **Muito Baixo** (alta resistência ao pite) |

* **Decisão Recomendada:** O **Cenário 2** apresenta o melhor retorno financeiro imediato (redução de **53% no custo total** em 10 anos), enquanto o **Cenário 3** justifica-se exclusivamente em trechos de difícil acesso onde paradas de manutenção são inviáveis.

## 5. Recomendação de Engenharia e Mitigação
* **Proteção por Revestimento:** Especificação de preparação de superfície por jateamento abrasivo ao metal quase branco (Sa 212) seguido de sistema de pintura epóxi de alta espessura (primer rico em zinco + acabamento poliuretano).
* **Alternativa de Material:** Para trechos críticos com dificuldade de manutenção, recomendação de transição para Aço Inoxidável Duplex (UNS S32205) devido ao seu elevado número equivalente de resistência ao pite (PREN>34).

---
[← Voltar para o Início](../index.html)
