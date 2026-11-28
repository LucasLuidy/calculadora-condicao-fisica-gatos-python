# Calculadora de condição física para gatos
Programa em Python que calcula o Percentual de Gordura Corporal Felina (PGCF) a partir de duas medidas do animal. Para cada gato, exibe o percentual e a classificação prevista no exercício. Ao final, mostra quantos animais ficaram em cada categoria e a média dos percentuais de cada grupo.

### Sobre a atividade
Este projeto foi desenvolvido em **2023** para a disciplina de **Algoritmos e Estruturas de Dados I**, no **IFNMG Campus Salinas**. O exercício propunha uma aplicação de avaliação corporal de gatos, em um cenário de uma ONG de proteção animal, para praticar estruturas de repetição e decisão.

A entrega pedia versões em **C** e **Python** e uma simulação com pelo menos quatro animais. Na versão em Python, a orientação era trabalhar com variáveis simples, sem listas, tuplas ou dicionários. Por isso, o programa calcula os totais e as médias usando contadores e somas acumuladas durante a leitura dos dados. [Ver a versão em C](https://github.com/LucasLuidy/calculadora-condicao-fisica-gatos-c)

### Como funciona
Primeiro, você informa a quantidade de gatos. Depois, para cada animal, o programa pede duas medidas em centímetros.

| Sigla | Medida |
| --- | --- |
| CT | Circunferência torácica |
| DCP | Distância entre o calcâneo e a patela |


A função `calcular_PGCF` aplica a fórmula fornecida no enunciado.
```python
  def calcular_PGCF(CT, DCP):
      return (((CT / 0.7067) - DCP) / 0.9156) - DCP
```

As faixas de classificação também seguem o enunciado.

| PGCF | Classificação |
| --- | --- |
| Menor que 20 | Abaixo do peso |
| De 20 até menos de 27 | Peso ideal |
| A partir de 27 | Acima do peso |

Ao final, o programa mostra apenas as categorias que tiveram animais registrados. Pressione Enter para executar novamente ou digite qualquer texto e pressione Enter para sair.

### Como executar
Com o **Python 3** instalado, execute os comandos abaixo no terminal. O programa usa apenas recursos da própria linguagem.

```bash
  git clone https://github.com/LucasLuidy/calculadora-condicao-fisica-gatos-python.git
  cd calculadora-condicao-fisica-gatos-python
  python3 main.py
```
### Exemplo com quatro gatos
Informe 4 como quantidade de animais e use as medidas abaixo, na ordem da tabela. São valores de exemplo para acompanhar o cálculo do programa.

| Gato | CT (cm) | DCP (cm) | PGCF calculado | Classificação |
| --- | --- | --- | --- | --- |
| 1 | 30 | 16 | 12.89 | Abaixo do peso |
| 2 | 35 | 16 | 20.62 | Peso ideal |
| 3 | 40 | 16 | 28.34 | Acima do peso |
| 4 | 36 | 16 | 22.16 | Peso ideal |


Para esses valores, a saída é:

```text
  Abaixo do Peso: 1 animais, PGCF médio: 12.89
  Peso Ideal: 2 animais, PGCF médio: 21.39
  Acima do Peso: 1 animais, PGCF médio: 28.34
```

### O que foi praticado
- Repetição com `for` para processar os animais e `while` para repetir a execução e a leitura das medidas.
- Condições com `if` , `elif` e `else` para classificar os resultados.
- Contadores e acumuladores para calcular a quantidade e a média por categoria.
- Uma função para reunir o cálculo do PGCF.
- Tratamento de `ValueError` para pedir novamente medidas inválidas.

### Limitação da versão atual
As medidas são verificadas e precisam ser maiores que zero. A quantidade de gatos ainda precisa dessa validação. Uma entrada em texto nessa etapa encerra o programa com erro. Se a quantidade for menor ou igual a zero, nenhum animal é analisado.

### Referência da atividade
O enunciado foi baseado no artigo Comparação dos diferentes métodos de avaliação corporal em felinos, de Aptekmann e colaboradores, publicado na Revista Brasileira de Medicina Veterinária, volume 36, número 2, páginas 215–218, em 2014.

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=ffdd54)](https://github.com/LucasLuidy?tab=repositories&language=python)
