# Calculadora Orientada a Objetos em C#

Projeto acadêmico desenvolvido para praticar conceitos de Programação Orientada a Objetos (POO) com a linguagem C# e fluxos profissionais de versionamento utilizando Git e GitHub via Terminal.

## Sobre o Projeto

O sistema consiste em uma calculadora de console capaz de realizar as quatro operações matemáticas básicas (Soma, Subtração, Multiplicação e Divisão). 

Diferente de abordagens tradicionais estruturadas, o projeto foi arquitetado aplicando os pilares da POO. Cada operação matemática foi isolada em sua própria **Classe**, encapsulando a lógica do cálculo e separando as responsabilidades do arquivo principal (`Program.cs`).

## Tecnologias e Ferramentas Utilizadas

* **Linguagem:** C#
* **Plataforma:** .NET 8.0 (ou .NET 9.0)
* **Tipo de Projeto:** Console Application
* **IDE:** Visual Studio Community 2022
* **Versionamento:** Git & GitHub (Fluxo profissional via Terminal utilizando Conventional Commits)

## Padrão de Branching e Engenharia de Software

Para demonstrar maturidade no uso do Git, o desenvolvimento seguiu regras estritas de mercado:
* A branch principal **`main`** representou o ambiente estável de produção.
* Cada classe/funcionalidade foi desenvolvida em uma branch isolada (`feat/classe-soma`, `feat/classe-subtracao`, etc.).
* Os commits foram padronizados utilizando a especificação internacional *Conventional Commits* (ex: `feat:`, `chore:`, `fix:`).
* As branches temporárias foram deletadas localmente e remotamente após a realização bem-sucedida do `git merge`.

## Como Executar o Projeto

Para clonar e rodar esta aplicação no seu computador através do terminal, você precisará do Git e do SDK do .NET instalados.

```bash
# 1. Clone este repositório
git clone https://github.com Silvio Henrique / Calculadora.git

# 2. Acesse a pasta do projeto
cd Calculadora

# 3. Execute a aplicação
dotnet run
```

## Autoria

* **Desenvolvedor(a):** Silvio Henrique Vieira Dias
* **Curso:** Tecnico em informatica - TI
* **Instituição:** Senac MG
