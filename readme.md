### Desafio II CyberSecurity 2025 Santander 

* Implementação do script que simula um ransoware simplificado
* Implementação do script de de descriptografia utilizando a chave
* Keylogger local  
* Keylogger via email

## Ransomware em Python

```
Criamos um arquivo de texto contendo dados , senhas etc...
```

![This is an alt text.](/images/senhas_geradas_texto.png )

<br>

```
Implementamos e executamos, o Ransomware proposto em Python veja os dados como ficam ilegiveis após a execução do mesmo.
```
![This is an alt text.](/images/msg_arquivo_cripto.png )

![This is an alt text.](/images/arquivos_gerados_ransoware.png )

![This is an alt text.](/images/texto_criptografado2.png)

<br>

```
Implementamos o script de descriptografia, esse script utiliza a chave gerada pelo ransomware para descriptografar, sem essa chave fica impossivel reverter os dados.
```

![This is an alt text.](/images/msg_descriptografados.png )

![This is an alt text.](/images/senhas_geradas_texto.png )

<br>

```
Aqui implementamos o keylogger sugerido que utiliza a biblioteca pynput, efetuamos testes de digitação no terminal e podemos ver o resultado conforme apresentado.
```
![This is an alt text.](/images/digitacao_aleatoria.png )

![This is an alt text.](/images/captura_local_key.png )



<br>

Nesse outro exemplo para um keylogger via email, o desafio necessitava de criação de uma conta de email, porem para  evitar a "fadida" decidi então utilizar o postfix, um servidor de email, retirando assim a necessidade de criar uma conta somente para isso, efetuei algumas alterações no script proposto e segue o resultado.

![This is an alt text.](/images/msg_envio_por_email.png )

![This is an alt text.](/images/email_keylogger.png )

<br>

## MEDIDAS DE SEGURANÇA

* Utilize um firewall ,pois o mesmo permitirá efetuar o controle de acesso e delimitar os recursos a serem acessados.

<br>

* Utilize Antivirus atualizado, muitas das vezes por mais que esteja com um sistema operacional, softwares desatualizados, o antivirus pode fornecer uma consideravel camada de proteção.

<br>

* Sandboxing fornece um bom isolamento, principalmente se você quer testar o comportalmente de agentes maliciosos.

<br>

* Utilize sempre senhas maiuculas minusculas com caracteres especiais e aliado com padrões númericos que some uma senha de pelo menos 12 caracteres, muitas das listas possuem senhas vazadas que podem ser utilizadas em ataques de força bruta.


