# Controle Digital de Lacres (demonstração)

Demonstração de um sistema de controle de lacres de segurança, criado a partir de uma
necessidade real que observei trabalhando com portaria e controle de acesso: o registro
de lacres era feito em papel, difícil de buscar e de conferir depois.

> **Atenção:** esta é uma versão de demonstração para portfólio, com dados fictícios.
> Não contém nome, logo nem nenhum dado de empresa real.

## O problema que resolve

- Lacre registrado em caderno se perde, borra e não tem busca.
- Na troca de turno, ninguém sabe rápido quais lacres ainda não foram conferidos.
- Sem registro digital, não há histórico de quem lacrou, onde e quando.

## O que a demonstração faz

- Registrar lacre com número, local, responsável, observação e data/hora automática
- Impedir número duplicado em lacre ainda ativo
- Listar com busca por número, local ou responsável
- Filtrar por "aguardando conferência" e "conferidos"
- Marcar como conferido (guarda data/hora da conferência)
- Contadores no topo: total, pendentes e conferidos
- Dados salvos no navegador (`localStorage`), com botão para restaurar os exemplos

## Tecnologias

- HTML, CSS e JavaScript em um único arquivo (`index.html`)
- Sem servidor e sem banco de dados nesta demonstração
- Layout pensado primeiro para o celular

## Como rodar

Abra o `index.html` em qualquer navegador, ou acesse pela página publicada no
GitHub Pages deste repositório. Não precisa instalar nada.

## O que aprendi

- Modelar um registro simples com estados (registrado → conferido)
- Validar entrada para evitar duplicidade
- Guardar e recuperar dados no navegador com `localStorage`
- Pensar a tela para quem usa em pé, no celular, com pressa

## Próximos passos (versão real)

- Login por usuário e registro de quem conferiu
- Banco de dados compartilhado entre turnos
- Leitura do número do lacre pela câmera

---

Projeto de estudo e portfólio de Fabio Santos, estudante de Engenharia de Software.
