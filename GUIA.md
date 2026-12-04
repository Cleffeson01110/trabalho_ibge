# Guia de execução e estudo

Use Linux x86-64 ou Ubuntu no WSL. No Windows, execute `wsl --install` no PowerShell como administrador se ainda não tiver WSL. Depois abra Ubuntu, instale `sudo apt update && sudo apt install build-essential curl` e extraia o ZIP. Abra o terminal na pasta que contém o Makefile.

```bash
make
./build/trabalho teste
./build/trabalho 1
./build/trabalho 8 --tabela
./build/trabalho
```

O último comando abre o menu. Cada questão também pode ser executada pelo número. Para salvar resultados: `./build/trabalho 1 > resultados/q1.txt`. Repita para 2, 3, 5, 6, 7 e 8. Se uma consulta falhar, execute novamente: o cache em dados/ reaproveita as consultas bem-sucedidas. A questão 7 exige milhares de consultas e pode ser demorada. Não apague o cache sem necessidade. Não considere uma saída incompleta como resultado final.

## Onde alterar

Abra src/trabalho.c. No início estão as constantes PAU, MOSSORO, NATAL, JOAO, TOP_Q2 e LIMITE_Q3/Q5/Q6/Q7. Após qualquer mudança, rode `make` novamente. Para desfazer, restaure o valor original.

- Q1: troque PAU ou MOSSORO por outro código IBGE; observe que essas constantes também são usadas em outras questões.
- Q2: troque TOP_Q2 de 10 para 5. A função comparar e qsort ordenam por distância.
- Q3: troque LIMITE_Q3 de 100.0 para 80.0. O operador && exige que ambas as condições sejam verdadeiras.
- Q5: troque LIMITE_Q5 de 20.0 para 25.0. BFS usa uma fila e marca cidades visitadas. O vetor pai recupera a rota.
- Q6: troque LIMITE_Q6 de 30.0 para 40.0. Dijkstra escolhe a menor distância acumulada e relaxa arestas. O modo gargalo encontra o menor limite que permite uma rota.
- Q7: troque LIMITE_Q7 de 15.0 para 10.0. Cada par é contado uma vez, somando grau para os dois municípios. fora conta vizinhos interestaduais.
- Q8: Held-Karp usa máscaras de bits para representar os subconjuntos visitados. A matriz w contém as distâncias. dp guarda o menor custo para cada subconjunto e destino. O vetor pai reconstrói o circuito. O modo --tabela usa as coordenadas do enunciado sem internet. Abra resultados/mapa_q8.html no navegador: é uma projeção geográfica dos pontos, sem mapa-base rodoviário.

## Relatório

Inclua nomes dos três integrantes, link do GitHub, metodologia Haversine, resultados reais de cada questão e mapa da questão 8. O arquivo resultados/q8_tabela.txt contém resultado validado com a tabela do enunciado. As questões 1–7 ainda precisam ser executadas com acesso à API. Não invente resultados. Distância geográfica não é rodoviária.
