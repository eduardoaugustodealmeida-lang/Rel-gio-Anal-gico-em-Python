# Relógio Analógico em Python

Este projeto consiste em um relógio analógico desenvolvido em Python utilizando a biblioteca Tkinter para a interface gráfica. A aplicação exibe a hora atual por meio de ponteiros de horas, minutos e segundos, que são atualizados automaticamente em tempo real com base no horário do sistema.

O movimento dos ponteiros é calculado utilizando funções trigonométricas da biblioteca Math, permitindo representar com precisão a posição correspondente de cada unidade de tempo sobre o mostrador do relógio. O ponteiro das horas também considera os minutos e segundos para produzir uma movimentação mais suave e realista.

A interface utiliza um mostrador personalizado carregado por meio de uma imagem de fundo, enquanto os ponteiros são desenhados dinamicamente em um Canvas do Tkinter. A atualização ocorre a cada segundo utilizando o método `after()`, garantindo baixo consumo de recursos e funcionamento contínuo da aplicação.

Este projeto foi desenvolvido com o objetivo de praticar conceitos de programação gráfica, manipulação de tempo, geometria, trigonometria e atualização dinâmica de elementos visuais em aplicações desktop desenvolvidas com Python.

## Tecnologias Utilizadas

* Python 3
* Tkinter
* Math
* Time

## Funcionalidades

* Exibição da hora atual do sistema
* Ponteiro de segundos atualizado em tempo real
* Ponteiro de minutos com posicionamento preciso
* Ponteiro de horas com movimento suave
* Mostrador personalizado através de imagem
* Interface gráfica desenvolvida com Tkinter
* Atualização automática a cada segundo

## Conceitos Aplicados

* Programação orientada a eventos
* Interfaces gráficas (GUI)
* Manipulação de tempo em Python
* Trigonometria aplicada à computação gráfica
* Atualização dinâmica de componentes visuais

Este projeto possui finalidade educacional e demonstra como utilizar Python para criar aplicações gráficas interativas que simulam objetos do mundo real de forma simples e eficiente.
