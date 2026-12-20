# Laboratório de segurança de autenticação

Registro de estudo baseado no documento **Projeto DIO: simulando um ataque de brute force de senhas com Medusa e Kali Linux**. O foco deste repositório é compreender os riscos de autenticação e documentar medidas defensivas em um laboratório próprio e isolado.

> **Escopo:** este laboratório é destinado somente às máquinas virtuais configuradas para o estudo. Não teste credenciais em sistemas ou contas de terceiros.

## Objetivos de aprendizagem

- Diferenciar, em nível conceitual, força bruta, ataque de dicionário, ataque híbrido, password spraying e credential stuffing.
- Entender como escolhas de autenticação e senhas influenciam o risco.
- Reconhecer limitações das ferramentas e validar cuidadosamente os resultados antes de registrá-los.
- Documentar recomendações para reduzir tentativas não autorizadas de acesso.

## Ambiente

| Componente | Configuração |
| Hipervisor | Oracle VirtualBox |
| Máquina de auditoria | Kali Linux |
| Máquina vulnerável de laboratório | Metasploitable 2 |
| Rede | Host-only |
| Conectividade básica entre as VMs | Verificada; a captura mostra respostas sem perda de pacotes |
| DVWA | Tela de login acessível; teste com Hydra relatado |


## Conceitos estudados

- **Força bruta:** tentativa repetida de combinações de senha.
- **Ataque de dicionário:** teste de senhas a partir de uma lista de palavras.
- **Ataque híbrido:** combinação de palavras com variações.
- **Password spraying:** teste de poucas senhas comuns contra várias contas; pode causar bloqueios e deve ser tratado como comportamento suspeito.
- **Credential stuffing:** tentativa de reutilizar credenciais expostas em outros serviços.
- **Autenticação stateful, stateless e federada:** modelos diferentes para manter ou delegar o estado e a identidade de uma sessão.

## Observações sobre ferramentas e validação

O documento do desafio apresenta o Medusa para auditoria de autenticação em serviços de rede. Também destaca que ferramentas e módulos não são intercambiáveis: um resultado depende de o método de autenticação ser compatível e estar configurado corretamente.

Um resultado de ferramenta, por si só, não comprova que um acesso foi válido. Registre limitações, erros e evidências observáveis; não inclua credenciais no repositório.

## Cenário web: DVWA

O cenário escolhido foi o formulário de login do DVWA, que é uma aplicação web e não um serviço FTP. O material local registra que a página estava acessível e que uma ferramenta reportou uma combinação válida; a validação independente no navegador não está evidenciada, então esse resultado não deve ser tratado como prova conclusiva.

O material do desafio alerta que o módulo HTTP do Medusa não equivale automaticamente a um módulo de autenticação de formulários. A escolha de ferramenta e a interpretação do resultado precisam considerar essa limitação. Os arquivos originais do laboratório não são publicados; este README não reproduz comandos nem dados de teste.


## Cenário SMB

O material local registra enumeração de informações SMB, resultados de autenticação reportados por ferramenta e uma consulta de compartilhamentos. Esses resultados pertencem ao ambiente de laboratório e devem ser validados; os arquivos originais não são publicados por conterem dados operacionais que precisam ser sanitizados.


## Evidências e publicação

As capturas originais do laboratório ficam na pasta local `images/`, que é ignorada pelo Git. Algumas exibem endereços de rede, nomes de usuário, candidatos a senha e comandos executáveis; por isso, não devem ser publicadas sem sanitização.

Se o professor exigir imagens no repositório, crie cópias sanitizadas e confira cada uma antes de compartilhar. Remova credenciais, endereços identificáveis, comandos/parâmetros reutilizáveis e qualquer informação pessoal. Não altere os originais; mantenha a entrega completa em um canal privado aprovado pelo professor, se necessário.


## Recomendações defensivas

- **Autenticação multifator:** habilitar MFA para contas e serviços que ofereçam suporte. Para serviços que não oferecem MFA diretamente, aplicar controles na camada de acesso ou identidade, quando possível.
- **Senhas:** exigir senhas longas, únicas e não reutilizadas; recomendar um gerenciador de senhas. Trocar credenciais quando houver suspeita de exposição ou comprometimento, em vez de exigir trocas periódicas sem motivo.
- **Tentativas de login:** aplicar limitação de tentativas, atrasos progressivos e bloqueios temporários. Bloqueios por IP podem complementar esses controles, mas devem considerar usuários atrás de IPs compartilhados e o risco de negar acesso legítimo.
- **Monitoramento:** centralizar e revisar logs de autenticação; criar alertas para falhas repetidas e padrões incomuns. Análises automatizadas ou IA podem apoiar a triagem, mas precisam de validação humana e não substituem controles básicos.
- **Segmentação:** restringir o acesso a serviços internos aos equipamentos e redes que realmente precisam deles; não expor serviços administrativos diretamente à internet.
- **Serviços e protocolos:** desativar serviços desnecessários, manter os sistemas atualizados, desabilitar SMB1 e sessões SMB anônimas, e revisar regularmente as permissões dos compartilhamentos.
- **Auditorias:** realizar revisões periódicas de configuração, logs e controles. Ferramentas como Medusa são instrumentos de teste, não medidas de proteção; seu uso deve ocorrer apenas com autorização explícita, escopo definido e contas de teste, nunca contra sistemas ou credenciais de terceiros.
- **Proteção contra bloqueio indevido:** calibrar os controles para reduzir tentativas abusivas sem permitir que alguém provoque bloqueios de contas legítimas com facilidade.

## Resultados e aprendizados

Os resultados observados mostram por que credenciais padrão ou fracas, sessões anônimas e protocolos legados representam risco. As saídas das ferramentas devem ser tratadas como evidência a validar, não como prova isolada. Não registre senhas nem instruções para testar serviços fora do laboratório.

## Referências

- [Kali Linux](https://www.kali.org/)
- [DVWA](http://www.dvwa.co.uk/)
- [Documentação do Medusa](http://www.foofus.net/jmk/medusa/medusa.html)
- [Manual do Nmap](https://nmap.org/book/)
