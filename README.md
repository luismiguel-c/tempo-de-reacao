# Tempo de reação e tecnologia

Você reage mais rápido a uma mudança de cor ou a um bipe? Na disciplina de Computadores e Sociedade, nossa equipe desenvolveu uma aplicação web e levou essa pergunta a uma escola como parte de um projeto de extensão. Os estudantes realizaram os testes e a equipe usou os tempos registrados para discutir atenção, variabilidade e interpretação de dados.

![Experimento com 11 participantes, dois estímulos e três tentativas por estímulo. A coleta reuniu 66 medições.](infografico.png)

## O que produzimos

- **Aplicação web.** Criamos dois testes em HTML, CSS e JavaScript. Após uma espera aleatória, a tela muda de cor ou o navegador emite um bipe. O sistema mede em milissegundos o intervalo até a resposta por mouse, toque ou teclado.
- **Coleta em sala de aula.** Organizamos a participação por códigos e registramos informações sobre o equipamento e a condição do teste. O CSV permite reunir em uma tabela os registros de vários aparelhos.
- **Painel de resultados.** A aplicação calcula médias e medianas, mostra a distribuição dos tempos em um histograma e permite observar como os resultados variam entre tentativas.
- **Apresentação da experiência.** Organizamos os resultados das aplicações antes e depois de uma atividade prática de atenção. Apresentamos ao professor o método, os resultados do grupo e o efeito de tempos extremos sobre a média.

## Aplicação na escola

![Notebook sobre uma carteira escolar exibindo o painel do experimento, com uma tabela e um histograma dos tempos de reação.](painel-na-escola.jpg)

*Painel de resultados do experimento durante a atividade de Computadores e Sociedade na escola.*

O arquivo consolidado de uma coleta reúne 11 participantes. Cada estudante fez três tentativas visuais e três sonoras, totalizando 33 registros por estímulo. Nos testes visuais dessa coleta, a mediana foi de 267 ms e a média foi de 388,6 ms. Uma tentativa chegou a 3.393 ms, o que ajuda a explicar por que a média ficou acima da mediana.

## Equipe

Eduardo Müller Candaten, Juan Bertoldo, Vitor Marmentini, [Luis Miguel](https://github.com/luismiguel-c) e Anderson Provedello.

## Como experimentar

1. Abra `index.html` no navegador e clique em **Iniciar experimento**.
2. Informe um código de participante. Se vários aparelhos forem usados, distribua códigos únicos para a turma inteira.
3. Faça três tentativas no modo visual e três no sonoro. Aguarde o sinal e responda com um clique, um toque ou a barra de espaço com o painel em foco. Ative o volume para ouvir o bipe.
4. Para ver o relatório, clique em **Encerrar experimento** e confirme. O painel apresenta medianas, médias, um histograma e os resultados por tentativa.

## Dados e interpretação

O navegador guarda as medições localmente. Para reunir os resultados de vários aparelhos, use **Copiar CSV** em cada um e importe os registros no aparelho que concentrará os dados. O relatório também pode ser impresso ou salvo em PDF pelo navegador.

Respostas abaixo de 100 ms ficam registradas e ocupam uma tentativa, mas são excluídas das estatísticas de tempo. A tela, a saída de áudio e o dispositivo de entrada podem introduzir atrasos. Considere essas diferenças ao interpretar os resultados da turma.
