# Socket Client/Server em C#

Projeto simples de comunicação **Cliente/Servidor utilizando Sockets TCP em C#**, desenvolvido com o objetivo de aprofundar conhecimentos em redes e comunicação via protocolo TCP/IP.


A aplicação permite que um cliente se conecte ao servidor local (`127.0.0.1:1234`) e envie uma mensagem, que será recebida e exibida pelo servidor.

## Conceitos Praticados

- Comunicação TCP
- Arquitetura Cliente/Servidor
- Manipulação de bytes
- Conversão de dados com `Encoding`
- Controle manual de conexões
- Tratamento básico de exceções
- Encerramento de sockets

---

## Tecnologias Utilizadas

- C#
- .NET
- `System.Net`
- `System.Net.Sockets`

---

## Como executar
E deve ser executado em guias separadas do compilador, assim havendo dois terminais.
Em uma das guias rode o SocketCliente e em outra rode o SocketServer.
