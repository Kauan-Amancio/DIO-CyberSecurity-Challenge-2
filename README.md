# Desafio de Cibersegurança — Keylogger

Segue o registro do meu passo a passo durante o desafio. Mais do que apresentar o resultado, quis registrar as dificuldades, as revisões que precisei fazer e os erros que fui percebendo pelo caminho. No final, deixei algumas possíveis mitigações para os riscos identificados.

## Instalação e primeiros ajustes

Uma das primeiras dificuldades que encontrei foi instalar e preparar o `pynput`, dependência usada no projeto. Precisei rever essa etapa antes de conseguir avançar com o código. Tive muitos problemas por causa de uma instalação errada do python onde eu tinha mais de uma versão que ficava dando conflito na minha instalação do `pynput`.

## Revisões no código

Depois de começar a trabalhar na primeira versão, voltei ao código algumas vezes para revisar o tratamento das teclas. Caracteres comuns e teclas como espaço, Enter, Tab e Backspace não se comportam da mesma forma, então precisei conferir como cada caso estava sendo tratado, obtive alguns erros no log.txt de caractéres não identificados por exemplo.

Nessa revisão, encontrei um erro meu na versão que grava em `log.txt`: o Backspace estava sendo registrado como um espaço, em vez de corrigir o conteúdo anterior. Na versão de e-mail, ele também é representado por uma marcação, não como uma correção do texto.
## Erro de segurança encontrado

Um dos itens de segurança que deve ser melhorada e credencial SMTP diretamente no código. Pois qualquer pessoa que acessace ao arquivo poderia encontrá-la. Mas a credêncial do código já foi apagada no site do google por segurança.

Durante esse processo, também contei com ferramentas de apoio para levantar possíveis causas e indicar trechos que estava apresentando erros. Tive dificuldades em encontrar os erros pois ao rodar o arquivo o programa não me retornava algum tipo de log ou resposta sobre o que estava errado algumas vezes.

## Possíveis mitigações

- **Trocar a credencial exposta:** revogar a credencial SMTP, verificar a atividade da conta e encerrar sessões ou tokens associados.
- **Remover segredos do repositório:** retirar a credencial do código e do histórico. Em outros projetos que realmente precisem de autenticação, usar um gerenciador de segredos e permissões mínimas. Vi também que é uma boa prática utilizar variáveis de ambiente, mas não pesquisei a fundo como utiliza-las.
- **Proteger os registros:** não guardar dados sensíveis sem necessidade. Se registros de teste precisarem ser mantidos, restringir o acesso e apagá-los ao final.
- **Revisar antes de compartilhar:** conferir arquivos, logs e histórico do repositório para evitar publicar credenciais ou informações pessoais.
- **Em caso de suspeita no computador:** evitar digitar senhas nele, buscar ajuda da equipe de TI ou segurança e usar outro dispositivo confiável para trocar senhas potencialmente expostas, encerrar sessões e habilitar autenticação multifator.

