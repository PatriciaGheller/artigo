# Primeiros passos com Python para back-end

## Introdução

### Contextualização: por que Python é tão usado no back-end

Python é como aquele brinquedo fácil de montar: simples, mas poderoso. Ele ajuda a criar sites, apps e sistemas sem complicar. Por isso, muita gente usa no back-end, que é a parte “invisível” que faz tudo funcionar.

### Breve visão geral: ambiente, scripts básicos e lógica inicial

Antes de brincar com código, você precisa montar seu “parquinho”: instalar Python, escolher um editor e aprender comandos básicos. Depois, começa a escrever scripts e entender a lógica que faz o computador obedecer.

---

## Preparando o Ambiente de Desenvolvimento

### Instalação do Python

Baixe no site oficial [python.org](https://www.python.org).  
A versão recomendada é sempre a mais nova estável (ex.: 3.12).  
Instalar é só clicar “next” até o fim.

### Editor de código

- **VS Code**: leve e cheio de extensões.
- **PyCharm**: robusto e completo.  
  Ambos são ótimos para começar.

### Gerenciamento de pacotes: pip e venv

O `pip` instala “caixinhas de ferramentas” extras.  
O `venv` cria ambientes isolados, como se fosse uma mochila só para aquele projeto.

bash

## Criar ambiente virtual

python -m venv venv

### Ativar

source venv/bin/activate # Linux/Mac
venv\Scripts\activate # Windows

## Instalar pacotes

pip install requests

Organização de pastas

Crie uma pasta para cada projeto.
Dentro dela, tenha:

- src/ → código

- tests/ → testes

- README.md → explicação do projeto

---

## Primeiros Passos com Scripts

### Hello World em Python

print("Hello, World!")

## Estrutura de um script

Salve como meu_script.py e rode:

python meu_script.py

## Entrada e saída de dados

nome = input("Qual seu nome? ")
print("Olá,", nome)

## Exemplo prático

nome = input("Digite seu nome: ")
print(f"Seja bem-vindo(a), {nome}!")

## Entendendo a Lógica Inicial

### Variáveis e tipos de dados

- String: "texto"

- Inteiro: 10

- Float: 3.14

- Booleano: True ou False

### Estruturas de controle

idade = 12
if idade >= 18:
print("Maior de idade")
else:
print("Menor de idade")

### Laços de repetição

for i in range(3):
print("Repetindo:", i)

### Funções

def saudacao(nome):
return f"Olá, {nome}!"
print(saudacao("Patrícia"))

### Exemplo prático: menu interativo

while True:
print("1 - Dizer oi")
print("2 - Sair")
escolha = input("Escolha: ")
if escolha == "1":
print("Oi!")
elif escolha == "2":
break

## Conectando ao Back-End

### O que é back-end

É como a cozinha de um restaurante: você não vê, mas é lá que tudo acontece.
APIs e servidores fazem o site funcionar.

## Primeiro passo com FastAPI

from fastapi import FastAPI
app = FastAPI()

@app.get("/")
def home():
return {"mensagem": "Olá, mundo!"}

## Boas práticas

- Use comentários para explicar.

- Versione com Git/GitHub.

- Teste pequenos trechos antes de projetos grandes.

- Peça feedback e continue aprendendo.

---

## Conclusão

Você viu como montar ambiente, criar scripts e entender lógica básica.
Agora é hora de explorar frameworks e bancos de dados.
Compartilhe seus projetos, aprenda com a comunidade e cresça como dev!

---

## Fontes de produção

- Ilustrações de capa: gerada pela lexica.art

- Conteúdo gerado por: Copilot + revisões humanas

---

## Redes sociais

👉 Me acompanhe para mais dicas e conteúdos:

- [LinkedIn](https://www.linkedin.com/in/patricia-ghellerbackend)
- [GitHub](https://github.com/PatriciaGheller/artigo)
- [DIO](https://web.dio.me/articles/ambiente-scripts-e-logica-o-kit-inicial-do-dev-python-junior-f8868a6d0f3e)

---

#### Hashtags

# PythonBackend #DevJunior #AprendizadoContínuo
