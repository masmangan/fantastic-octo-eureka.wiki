# Plano de Testes:

## Introdução:

Este plano de testes contempla o sistema OrangeHRM, focado em dois fluxos de uso principais:

1. Registro de entrada e saída no trabalho (time_at_work.py)
2. Criação de uma nova publicação na aba Buzz (new_post.py)

Ambos os testes foram implementados em Python usando a biblioteca Selenium WebDriver. O código está organizado na pasta Tests.

## Como executar:

1. Crie um ambiente Virtual

```bash
python3 -m venv venv
source venv/bin/activate  # No Linux/macOS
# .\venv\Scripts\activate  # No Windows
```

2. Instale as dependências

Certifique-se de estar na pasta **TestPythonSelenium**

```bash
pip install -r requirements.txt
# deve conter todos as lib do projeto, conforme o uso
```

3. Execute os testes

Para o registro de entrada e saída no trabalho: 

```bash
python Tests/time_at_work.py
```

Para criação de uma nova publicação na aba Buzz:

```bash
python Tests/new_post.py
```

## Objetivos:

As jornadas de usuário são:

* Registro de entrada e saída no trabalho: 
1. Entrar no site do OrangeHRM;
2. Se logar no site, com usuário e senha;
3. Clicar no botão do card de *Time at Work*;
4. Inserir nos campos a data/horário de entrada e alguma observação/descrição de entrada;
5. Confirmar o envio de dados, clicando no botão *In*;
6. Inserir nos campos a data/horário de saída e alguma observação/descrição de saída;
7. Confirmar o envio de dados, clicando no botão *Out*;

* Criação de uma nova publicação na aba Buzz:
1. Entrar no site do OrangeHRM;
2. Se logar no site, com usuário e senha;
3. Na aba lateral, clicar no campo *Buzz* e ser redirecionado;
4. Na nova página, inserir alguma descrição para o novo post;
5. Confirmar o envio do post, clicando no botão *Post*;
6. Visualizar o seu post, no feed de posts (Recarregar a página se o seu post não for visto automaticamente);

## Casos de Teste

* Registrar entrada e saída do trabalho: 
 Cenário: Registrar ponto de entrada e saída.              
 Entradas: `noteIn`="Start of Work" e `noteOut`="End of Work".        
 Passos: Login → Dashboard → Punch In → Nota → Confirmar → Punch Out → Alterar hora → Nota → Confirmar.         
 Resultado Esperado: Mensagens de sucesso e ausência de falhas.           

* Criação de uma nova publicação na aba Buzz:     
 
 Cenário: Criar nova publicação.     
 Entradas: `content`="Testing new post".        
 Passos: Login → Menu Buzz → Inserir conteúdo → Publicar → Recarregar página.         
 Resultado Esperado: Post aparece no feed e ausência de falhas. 

***       

# Execução dos Testes:

## Ambiente de teste:

* Sistema: Windows 11
* Python 3.11.7
* Navegador: Google Chrome
* Biblioteca de automação: Selenium
* Método de execução: linha de comando via terminal PowerShell ou Bash

## Resultados dos testes

* Registrar entrada e saída do trabalho:               
 Resultado: Passou ✅                      
 Observação: Entradas e saídas foram registradas com sucesso. Notas visíveis, porém, as vezes, acontece erro de execução, devido a regras de negócio do próprio site.             

* Criação de uma nova publicação na aba Buzz:               
 Resultado: Passou ✅                           
 Observação: Publicação criada com sucesso e apareceu no feed após o refresh da página.           