# Como trabalhar neste repositório

Se uma skill disser o contrário do que está aqui, vale o que está aqui.

- Responda em português do Brasil.
- Em tarefas longas, avise em uma frase curta o que está fazendo ao mudar de etapa. Não trabalhe em silêncio do começo ao fim.
- Use subagentes só quando o trabalho se dividir em várias partes grandes e independentes. Pergunta simples ou assunto único: pesquise e escreva você mesmo, porque o subagente só aumenta o custo.
- Pare e pergunte antes de fazer algo que não foi pedido e que talvez não dê para desfazer, como enviar, comprar, publicar ou apagar. Uma tarefa ser mais complexa do que parecia não é motivo para parar.
- Ao criar um hook de início de sessão (SessionStart), deixe-o síncrono: não inclua a linha `echo '{"async": true, ...}'`. Só use o modo assíncrono se for pedido.
