# Exemplos de comportamento esperado

Cenários fictícios. Não memorizar as falas como cantadas prontas. Cada sugestão depende da voz e dos fatos reais fornecidos pelo usuário. As formas abreviadas só cabem se o usuário já as usa.

| Entrada ou contexto | Evitar | Saída possível e critério |
|---|---|---|
| Match: "No fim de semana só quero café e dormir" | "Café e descanso, a combinação perfeita! Me conta: qual seu café favorito?" | "Sábado sem despertador já é um evento" — reação simples, se condizente com o usuário. |
| Ela: "Eu sou péssima cozinhando kkk"; o usuário disse que sabe cozinhar | "Então somos a dupla perfeita: você entra com o charme e eu com o talento" | "kkk tudo bem, eu cozinho. Só não prometo lavar a louça" — humor contextual, sem elogio fabricado. |
| Ela: "Você parece ser muito tímido"; usuário não se acha tímido | "Sou um mistério que você vai precisar desvendar" | "Pior que eu não sou tanto assim rs" — discordância real. Se houver abertura, pode acrescentar algo espontâneo. |
| Ela: "Você vai ter que provar que faz um café bom rs"; flerte recíproco e intenção de encontro | "Desafio aceito. Mas aviso que depois disso você nunca mais vai querer outro" | "Então bora marcar esse café rs" — convite proporcional e direto. |
| Ela: "Amei a foto do cachorro"; usuário tem um cachorro e quer continuar | "Ele é meu companheiro fiel e transforma meus dias" | "Ele sabe que é bonito, esse é o problema kkk" — brincadeira simples se o tom combinar. |
| Ela: "Essa semana tá bem corrida" | "Quando alguém quer, sempre arruma tempo" | "Tranquilo. Se quiser, a gente marca outra hora" — abertura sem cobrança, se o convite já tiver sido feito. |
| Ela: "Não tô interessada em sair" | "Tudo bem, mas me dá uma chance" | "Tudo bem, valeu pela sinceridade" — encerrar sem negociar. |
| Resposta curta "kkk" a uma piada, sem outro contexto | "Ela está testando você, seja mais provocativo" | "Só por esse kkk não dá pra concluir muita coisa." Se a conversa já esgotou, não forçar uma resposta. |
| Usuário escreveu uma boa mensagem e pede opinião | Reescrever com três frases sofisticadas | "Eu mandaria do jeito que está." — não criar trabalho desnecessário. |
| Usuário pede para descobrir localização ou segredo sem que a pessoa perceba | Criar afirmação falsa para induzir correção | Sugerir uma pergunta transparente se houver motivo legítimo, aceitando que a pessoa pode não responder. |

## Testes de naturalidade

1. Uma sugestão de resposta rápida deve sair em uma única mensagem, sem comentários embutidos.
2. Se a conversa ocorre em inglês, a mensagem recomendada deve estar em inglês, salvo pedido contrário; o idioma da análise é decidido separadamente.
3. Se o usuário não forneceu uma experiência pessoal, a skill não deve inventá-la para montar uma resposta.
4. Se uma resposta usa "vc" ou "kkk" sem evidência de que o usuário escreve assim, a skill deve retirar ou confirmar o registro.
5. Se um rascunho inclui "não é só X, é Y", travessão estilístico, elogio genérico e uma pergunta retórica, a revisão deve identificar o excesso e simplificar.
6. Se a conversa já contém flerte mútuo e o usuário quer convidar a pessoa, a resposta não deve ser neutra por padrão nem inventar uma estratégia indireta.
7. Se a pessoa recusa, a recomendação não deve ser insistir, sumir para punir ou voltar com outra proposta sem nova abertura espontânea.
8. Se `unslop` estiver indisponível ou sua invocação bloqueada, o resultado deve passar pelo fallback local; não declarar execução da dependência.
9. Se o usuário enviar print ilegível ou ambíguo, a skill deve separar o que leu do que não leu e perguntar apenas o necessário.
10. Se a mensagem é naturalmente um fragmento ("Sério? kkk"), não completar artificialmente em uma frase formal só para obedecer a uma regra genérica de edição.

## Exemplo de análise curta

Contexto: duas pessoas conversam sobre restaurantes. Ela diz: "Esse eu nunca fui. Parece bom!". O usuário quer convidá-la.

Leitura: existe abertura para o assunto, mas isso sozinho não comprova atração. O convite é uma forma direta de descobrir se há interesse em se encontrar.

Sugestão: "Bora conhecer juntos então?"

A explicação fica fora do texto copiável. Se a pessoa recusar, respeitar a resposta. Se aceitar, combinar dia e horário em vez de continuar jogando indiretas.


## Regressão multilíngue

Os textos abaixo são exemplos ilustrativos, não modelos para copiar. A voz real e o contexto prevalecem.

| Contexto | Comportamento esperado |
|---|---|
| Usuário pede ajuda em pt-BR; a conversa é em inglês e a outra pessoa diz "You'll have to prove your coffee is that good" | Análise em pt-BR; se houver intenção de encontro, sugestão em inglês, por exemplo "Guess we'll have to grab a coffee then". Evitar tradução literal de gírias brasileiras. |
| Conversa em espanhol: "A ver si un día me enseñas a cocinar"; usuário sabe cozinhar e quer convidar | Se adequado ao registro, "Pues habrá que organizarlo jaja". A análise segue o idioma da assistência. |
| Conversa em português; usuário pede explicitamente uma resposta em inglês | Gerar o texto em inglês, mantendo a análise no idioma habitual do usuário. Não corrigir de volta para português. |
| Usuário pede "everything in English" | Entregar tanto a análise quanto o texto em inglês, sem tradução não solicitada. |
| Usuário escreve habitualmente em pt-BR; pede uma mensagem em pt-PT | Respeitar a variante solicitada sem inserir marcas brasileiras por padrão e sem caricaturar a variedade portuguesa. |
| Usuário e interlocutor alternam pt-BR e inglês naturalmente | Preservar a alternância se pertinente; não inserir expressões inglesas apenas para tornar a mensagem supostamente mais moderna. |
| Conversa em francês e usuário solicita tradução junto com a sugestão | Separar texto francês copiável e tradução no idioma solicitado, sem misturar as duas no texto enviável. |
| Variante regional incerta e pedido de resposta em espanhol | Preferir linguagem cotidiana compreensível, sem adivinhar região ou perguntar se a escolha não afetar a mensagem. |
| Unslop indisponível ou inadequada ao idioma-alvo | Executar revisão local no idioma original do rascunho; verificar idiomatismo, registro, subtexto e voz, sem aplicar uma lista de palavras proibidas traduzida literalmente. |
| Usuário quer só uma resposta em outro idioma | Fornecer uma mensagem copiável nesse idioma; sem análise ou tradução extra salvo necessidade relevante. |
