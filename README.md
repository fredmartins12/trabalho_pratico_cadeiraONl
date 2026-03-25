# 📍 Similaridade Textual em Logradouros de João Pessoa

> **Terceira Avaliação — Otimização Não-Linear**
> Centro de Informática · UFPB · Prof. Felipe A. G. Moreno

---

## 👥 Grupo

| Nome |
|------|
| Antônio |
| Andre |
| Jonathan |
| Fred |
| Victor |

---

## 📌 Descrição do Problema

Em grandes centros urbanos como João Pessoa, ruas com nomes muito semelhantes causam problemas cotidianos: entregas em endereços errados, falhas em cadastros e ambiguidades em sistemas de georeferenciamento.

Este projeto propõe uma solução baseada em **aprendizado de máquina supervisionado** para identificar automaticamente quando dois nomes de logradouro representam o mesmo endereço.

---

## 🎯 Tipo de Problema

**Classificação Binária Supervisionada** — modelada como um problema de **Otimização Não-Linear**

| Rótulo | Significado |
|--------|-------------|
| `0` | Nomes **diferentes** (endereços distintos) |
| `1` | Nomes **semelhantes** (mesmo endereço) |

---

## 🧠 Metodologia

```
CSV de Logradouros
       ↓
Pré-processamento (remove prefixos: RUA, AV, ROD...)
       ↓
Cálculo de Similaridade Textual
  ├── TheFuzz (Levenshtein)
  └── Jaro-Winkler
       ↓
Filtragem de pares candidatos (score > 0.70)
       ↓
Rotulagem automática (média ≥ 0.75 → semelhante)
       ↓
Treinamento
  ├── Regressão Logística (sklearn)
  └── Método de Newton (implementação manual)
       ↓
Avaliação: Acurácia · Curva ROC · AUC
       ↓
Verificação Matemática: Condições KKT
```

---

## 📊 Resultados

| Modelo | Acurácia | AUC-ROC |
|--------|----------|---------|
| Regressão Logística (sklearn) | **92.68%** | ~0.99 |
| Método de Newton (manual) | **92.68%** | ~0.99 |

### Verificação das Condições KKT

| Condição | Valor | Status |
|----------|-------|--------|
| Estacionaridade `‖∇J(θ*)‖` | `7.12 × 10⁻⁹` | ✅ Satisfeita |
| Hessiana positiva definida | `λ_min = 5.69 × 10⁻¹³` | ✅ Confirmada |

> O Método de Newton convergiu para o **mínimo global** da função de custo, confirmado matematicamente pelas condições KKT.

---

## 🗂️ Estrutura do Repositório

```
📦 trabalho_pratico_cadeiraONl
 ┣ 📓 Cópia_de_Trabalho_onl.ipynb   # Notebook com implementação completa
 ┣ 📄 Relatorio_Logradouros_JP.docx  # Relatório formal do projeto
 ┗ 🗃️ Logradouro_gerais.csv          # Base de dados de logradouros de JP
```

---

## 🛠️ Tecnologias Utilizadas

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)

| Biblioteca | Uso |
|-----------|-----|
| `thefuzz` | Similaridade via distância de Levenshtein |
| `jarowinkler` | Similaridade especializada em nomes próprios |
| `scikit-learn` | Regressão Logística e métricas de avaliação |
| `numpy` | Implementação manual do Método de Newton |
| `matplotlib` / `seaborn` | Visualizações (ROC, superfície de decisão) |
| `statsmodels` | Curvas logísticas |

---

## ⚙️ Como Executar

```bash
# 1. Clone o repositório
git clone https://github.com/fredmartins12/trabalho_pratico_cadeiraONl.git
cd trabalho_pratico_cadeiraONl

# 2. Instale as dependências
pip install thefuzz jarowinkler scikit-learn numpy pandas matplotlib seaborn statsmodels

# 3. Abra o notebook
jupyter notebook "Cópia_de_Trabalho_onl.ipynb"
```

---

## 📚 Referências

1. SUN, S. et al. *A Survey of Optimization Methods From a Machine Learning Perspective*. IEEE Transactions on Cybernetics, 2019.
2. GAMBELLA, C. et al. *Optimization Problems for machine learning: A survey*. European Journal of Operational Research, 2021.
3. COHEN, W. W. et al. *A comparison of string distance metrics for name-matching tasks*. IJCAI, 2003.
4. WINKLER, W. E. *String Comparator Metrics and Enhanced Decision Rules*. ASA, 1990.
5. PEDREGOSA, F. et al. *Scikit-learn: Machine Learning in Python*. JMLR, 2011.

---

<p align="center">
  <sub>Universidade Federal da Paraíba · Centro de Informática · 2026</sub>
</p>
