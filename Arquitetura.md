# Arquitetura do sistema

A arquitetura do bot é resumidamente simples. Um usuário poderá inserir comandos de `input` via interface do Discord. Os comandos são processados pelo próprio bot, podendo ser devolvidos diretamente para a interface do Discord ou, dependendo do comando solicitado, o bot fará uma requisição à uma API externa solicitando pelos dados necessários à construção da resposta ao comando solicitado.

O diagrama de caso de uso a seguir ilustra a arquitetura básica que o sistema utiliza:

![](https://i.imgur.com/TWENtK0.png)

Determinados comandos podem solicitar dados que serão processados pelo próprio bot e devolvidos à interface do Discord. Comandos que armazenam informações (como o `/quote`) são encaminhados à API [Lisa](https://github.com/brunolcarli/Lisa) onde os dados são processados e armazenados.