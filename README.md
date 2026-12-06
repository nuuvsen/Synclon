# SyClon Visor

Monitor de hardware e controle de ventoinhas para Windows.

Mede temperatura, rotação, tensão e consumo direto do chip de monitoramento da
placa-mãe, desenha curvas de ventoinha, dispara alertas e guarda um resumo do
que o PC estava fazendo quando cada alerta aconteceu.

Este repositório serve para **distribuir o instalador**. O app consulta os
releases daqui uma vez por dia e avisa quando há versão nova.

## Instalar

Baixe o instalador mais recente em **[Releases](../../releases/latest)**,
extraia o `.exe` para uma pasta e execute. O Windows vai pedir permissão de
administrador — ela é necessária para falar com o chip de monitoramento da
placa-mãe, que é o que permite ler temperatura e controlar ventoinha.

Instalar por cima preserva painéis, curvas, histórico e a biblioteca de
sensores.

## Atualização automática

Dentro do app, em **Configurações › Programa e gravação › Atualização pelo
GitHub**, aponte para este repositório no formato `dono/repositorio`.

O app passa a conferir os releases uma vez por dia e avisa quando sai versão
nova, mostrando as notas. **Baixar e instalar só acontece com o seu clique.**
Antes de executar qualquer coisa, ele confere três pontos: que o link do anexo
pertence ao repositório configurado, que o tamanho baixado bate com o
anunciado, e que o arquivo começa com a assinatura de um executável do Windows.
Qualquer divergência cancela e apaga o download.

## O que ele faz

- **Painel** com velocímetros, gráficos e tabelas, arrastáveis e redimensionáveis,
  em várias páginas.
- **Controle de ventoinhas** por curva, com calibração, histerese, piso mínimo,
  temperatura de emergência e devolução do controle à BIOS ao encerrar.
- **Alertas** avaliados pelo agente, não pelo navegador — continuam valendo com
  o jogo em tela cheia e o painel fechado. Aceitam duas condições somadas.
- **Resumo** que liga cada alerta ao que o PC estava fazendo: aplicativo em
  foco, se era jogo, temperatura, consumo, rede e ping do momento.
- **Ping** de até 8 destinos, cada um virando sensor de latência, variação e
  perda. O destino do roteador se descobre sozinho.
- **Acesso pela rede** para abrir o painel no celular ou no tablet, em modo
  somente leitura.
- **Vigia** que reabre o agente se ele travar, sabendo diferenciar travamento de
  encerramento proposital.

## Requisitos

Windows 10 ou 11, com o .NET Framework que já vem no sistema. Na primeira
execução o app baixa cerca de 1 MB de biblioteca de leitura de sensores e a
guarda em `%LOCALAPPDATA%`, então não baixa de novo nas próximas versões.
