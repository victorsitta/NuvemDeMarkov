<div align="center">

# Nuvem de Markov

**O tempo de amanhã depende do tempo de hoje.**

Simulador que sorteia uma sequência de dias de sol, nuvem e chuva<br>
com uma cadeia de Markov.

[Wiki](docs/wiki/Home.md) · [Como funciona](#como-funciona) · [Rodar no computador](#rodar-no-computador)

![Python](https://img.shields.io/badge/Python_3-1c5cab?logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-1c5cab?logo=numpy&logoColor=white)
![Cadeia de Markov](https://img.shields.io/badge/cadeia_de_Markov-1c5cab)

<img src="docs/imagens/matriz.webp" width="760" alt="Matriz: de ensolarado, 80% segue ensolarado, 15% nublado, 5% chuvoso; de nublado, 20%, 60% e 20%; de chuvoso, 25%, 25% e 50%">

<sub>As probabilidades são um exemplo didático, não dados meteorológicos.</sub>

</div>

## A ideia

Em uma cadeia de Markov, o próximo estado depende só do atual, não de como se chegou até ele. Aqui há três estados e uma tabela com a chance de passar de um para outro. Com isso já dá para simular quantos dias você quiser.

## Como funciona

```mermaid
stateDiagram-v2
  direction LR
  Ensolarado --> Nublado: 15%
  Ensolarado --> Chuvoso: 5%
  Nublado --> Ensolarado: 20%
  Nublado --> Chuvoso: 20%
  Chuvoso --> Ensolarado: 25%
  Chuvoso --> Nublado: 25%
```

O programa começa em um dia de sol, pega a linha da tabela correspondente, sorteia o dia seguinte com esses pesos e repete até completar 15 dias. O que falta para 100% em cada estado é a chance de o tempo não mudar.

<table>
  <tr>
    <td width="38%"><img src="docs/imagens/terminal.webp" alt="Execução com 15 dias simulados"></td>
    <td><b>Uma execução.</b> Como há sorteio, cada vez sai uma sequência diferente.<br><br><img src="docs/imagens/longo-prazo.webp" alt="No longo prazo: 52,2% ensolarado, 30,4% nublado e 17,4% chuvoso"><br><b>No longo prazo.</b> Com muitos dias, as proporções se aproximam destas, seja qual for o primeiro dia.</td>
  </tr>
</table>

## Rodar no computador

```bash
git clone https://github.com/victorsitta/NuvemDeMarkov.git
cd NuvemDeMarkov
pip install numpy
python index.py
```

Para mudar o primeiro dia, a quantidade de dias ou as chances, edite `initial_state`, `num_days` e `transition_matrix` no começo do `index.py`.

## Documentação

| Página | O que tem |
| --- | --- |
| [A matemática](docs/wiki/01-a-matematica.md) | Matriz, previsão para vários dias e longo prazo |
| [Código e ajustes](docs/wiki/02-codigo-e-ajustes.md) | As funções, o que mudar e os limites |

## Em que pé está

- **Pronto:** a simulação no terminal.
- **É um estudo:** não prevê o tempo de verdade. Para isso, as chances teriam de vir de dados históricos, e estação do ano e região teriam de entrar na conta.

---

Projeto de João Victor Sitta no programa Tech Builder. Licença [MIT](LICENSE).
