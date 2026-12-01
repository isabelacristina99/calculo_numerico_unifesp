**math.trunc(x)** \- Trunca x removendo a parte decimal, retornando a parte inteira (sem arredondar).  
**math.floor(x)** \- Retorna o maior inteiro menor ou igual a x (arredonda para baixo).  
**math.ceil(x)** \- Retorna o menor inteiro maior ou igual a x (arredonda para cima).  
**math.isclose(a, b, rel\_tol=1e-9)** \- Verifica se dois números são aproximadamente iguais, essencial para comparar floats.  
**math.factorial(n)** \- Calcula o fatorial de n. Usado em séries de Taylor e métodos que envolvem expansões polinomiais.  
**numpy.linspace(start, stop, num)** \- Gera num pontos igualmente espaçados entre start e stop.  
**numpy.arange(start, stop, step)** \- Gera valores espaçados por step, similar ao range() mas retorna array e aceita floats  
**numpy.linalg.solve(A, b)** \- Resolve o sistema linear Ax \= b. A é a matriz de coeficientes, b é o vetor independente.  
**numpy.array(lista)** \- Cria um array NumPy a partir de uma lista/tupla.  
**numpy.argmax(array)** \- Retorna o índice do maior valor (argmin, o menor).  
**numpy.abs(x)** \- Valor absoluto elemento a elemento.  
**pandas.DataFrame(dados)** \- Cria uma tabela de dados (linhas/colunas rotuladas) a partir de dict, array ou lista.  
**pandas.read\_csv('arquivo.csv')** \- Lê um arquivo CSV e retorna um DataFrame.  
**df.head(n)** \- Mostra as primeiras n linhas do DataFrame (tail mostra as últimas). Útil para inspecionar rapidamente os dados.  
**df.describe()** \- Retorna estatísticas descritivas (média, desvio padrão, min, max, quartis) de cada coluna numérica.  
**plt.plot(x, y, label='...')** \- (matplotlib.pyplot.plot) Plota y em função de x como linha (ou pontos, com marker). label é usado na legenda.  
**plt.grid(True)** \- (matplotlib.pyplot.grid) Adiciona uma grade ao gráfico.  
**plt.show()** \- Renderiza o gráfico na tela.  
**math.sqrt(x)** \- Calcula a raiz quadrada de x.  
**math.pow(x, y)** \- Calcula x elevado a y (retorna float).  
**math.exp(x)** \- Calcula e^x.  
**math.log(x, base=e)** \- Logaritmo natural de x (log10 e log2 para outras bases).  
**math.radians(x)** \- Converte graus para radianos (degrees faz o inverso).  
**math.pi, math.e** \- Constantes π e número de Euler com alta precisão.  
**numpy.zeros(shape)** \- Cria array preenchido com zeros.  
**numpy.polyval(p, x)** \- Avalia um polinômio com coeficientes p no ponto x.  
**scipy.optimize.newton(f, x0, fprime=None)** \- Implementa o método de Newton-Raphson (ou secante, se não passar a derivada).  
**matplotlib.pyplot.semilogy(x, y)** \- Plota com o eixo y em escala logarítmica.  
**matplotlib.pyplot.legend()** \- Mostra a legenda baseada nos label de cada plot()  
math.fabs(x) \- Valor absoluto que sempre retorna float. Mais "correto" que o abs().  
**numpy.max(array) / numpy.min(array)** \- Retorna o maior/menor valor de um array. Útil para achar o erro máximo entre iterações ou entre solução exata e aproximada.  
