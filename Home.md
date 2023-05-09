# Caderno Python
Este é o exemplo de código em python para exibir uma mensagem na tela:

print("Olá Mundo")

No sistema operacional Windows o interpretador Python deverá ser instalado para que possa ser utilizado, nos sistemas operacionais derivados de Linux na sua maioria já vem com o interpretador Python instalado por padrão, no macOS também. Para saber se o interpretador Python está instalado e qual sua versão utilize o comando a seguir:

python --version 

Caso não tenha o interpretador Python instalado, faça a instalação, é um pré-requisito para poder construir programas e scripts em Python.

Para entrar no prompt de comando do windows devo digitar cmd na barra de pesquisa do windows:

cmd

Para entrar no prompt do python digitar python:

python

Para sair do prompt do python digitar:

exit()

Identação no python(TAB) significa um bloco de código, em outras linguagens de programação usa-se {} em python usa-se a identação(TAB)

Para mostrar um bloco de codigo o python utliza a identaçao em outas linguagens eles utilizam {} ja no python utilizasse o TAB ex: if 5>2: print("cinco é maior que cinco")

2-Exercicio de programaçao
1 - Faça um programa que receba a como entrada dois números inteiros e faça a multiplicação entre esses dois números 

Resposta: https://github.com/thiiagodantas/caderno-do-thii/blob/main/queen%20bi/multiplicacao.py

2.2 - Faça um programa que pergunte ao usuario sua idade, o programa responde se ele é de maior ou menor de idade

Resposta:https://github.com/thiiagodantas/caderno-do-thii/blob/main/queen%20bi/idade.py

3 - Jogo RENPY
Perguntas:

3.1 - O que é RENPY?

R:O Ren'Py Visual Novel Engine é uma ferramenta de construção de jogos [open source]que facilita a criação de [visual novels], um sub-gênero de jogos de aventura, onde o jogador assume o lugar do personagem principal, cuja, interações se dão mais por escolhas narrativas.

3.2 - Como feito para instalar e criar um novo jogo no RENPY?

R: Para a instalação do RENPY é só pesquisar pelo site oficial da RENPY e instalar o aplicativo; A criação de um novo jogo está visível na pagina inicial da RENPY: Create New Project

3.3 - Qual o comando para criar um novo personagem?

R:define e = Character('Jennie')

3.4 - Como exibir a fala do personagem?

R:: label start:

     f "olá eu sou o Fulano. Qual seu nome?"

     c "Meu nome é Ciclano, prazer em conhece-lo Fulano"

     "Eu sou o narrador, a fala é dita diretamente sem especificar o personagem"

4 - Menu interativo RENPY

4.1 - Descreva como Criar um menu interativo na Engine RENPY, mostre um exemplo de código:

R:Primeiro temos que decidir a pergunta a ser feita, depois disso determinar as respostas, uma para sim e outra para não, após isso colocar aas ações a serem feitas depois da decisão tomada. A seguir um exemplo do codigo. menu:

`"Claro que sim,vamos.":`
    `jump ensaio1`

`"Me desculpe, eu adoraria mas irei ensaiar com o meu grupo.":`
    `jump ensaio2`

label ensaio1:

    b "Vamos então as meninas vão amar te conhecer"
    jump marry

label ensaio2:

    b "Tudo bem, nos vemos por ai."

    jump marry

label marry:

    b "De qualquer modo é melhor irmos logo."

Fluxograma:https://drive.google.com/file/d/1-DPBaAfxQ-VKovfOnKmAY57WNhlrP-Pu/view?usp=sharing

5 - Exercícios Python
5.1 - Faça um programa que pergunte o nome do usuário e responda o usuário com: Seja bem vindo[nome do usuário]. R:nome=input ("Qual seu nome?") print ('Seja bem vindo/a, ' + nome)

5.2 - Faça um Programa que peça a temperatura em graus Fahrenheit, transforme e mostre a temperatura em graus Celsius.

C = 5 * ((F-32) / 9). f=input ("Qual a temperatura em °F?") x=float(f) print(x) c= 5 * ((f-32) / 9) print (c)

5.3 - Faça um programa que peça para o usuário digite uma letra e verifique se a letra é vogal ou consoante

letrinha= input ("digite uma letra\n")
print ("voce digitou", letrinha)
if letrinha== "a":
        print("voce digitou uma vogal")
elif letrinha== "e" :
        print("voce digitou uma vogal")
elif letrinha== "i" :
        print("voce digitou uma vogal")
else:
        print("voce digitou uma consoante")
    