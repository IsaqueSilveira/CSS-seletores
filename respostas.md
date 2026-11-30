Qual a diferença entre .atividade.destaque e .atividade .destaque?

R- O .atividade.destaque seleciona o elemento que possui as duas classes, já o .atividade .destaque seleciona os elementos filhos do elemento de classe .atividade que possuem a classe .destaque

Por que .atividade p alcança nove elementos e .atividade > p alcança seis?

R- Porque o .atividade p seleciona todos os p filhos do elemento cuja classe é .atividade, já o .atividade > p seleciona apenas os elementos p filhos direto de .atividade

Qual a diferença entre + e ~? O que os elementos precisam ter em comum?

R- O + seleciona o próximo irmão imediato, o ~ seleciona todos os irmão depois 

Em input:checked + span, qual elemento recebe a formatação?

R- O elemento span recebe a formatação, desde que ele seja o próximo irmão do input marcado

Por que o aviso continua azul mesmo se uma regra .recado com outra cor for movida para o final?

R- Porque existe uma regra que é mais especifica que .recado, ou seja, existe uma regra que tem maior prioridade que .recado.