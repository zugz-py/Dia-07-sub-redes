# Dia 07 — Cálculo de sub-redes

## Objetivo

Aprender a dividir redes em sub-redes e identificar endereços de rede, broadcast e intervalos de hosts válidos.

## Conceitos estudados

| Conceito | Função |
|---|---|
| CIDR | Identificar o comprimento do prefixo |
| Máscara | Separar rede e host |
| Endereço de rede | Identificar uma sub-rede |
| Broadcast | Comunicação destinada à sub-rede IPv4 |
| Hosts válidos | Endereços disponíveis para dispositivos |

## Máscaras e quantidade de hosts

| CIDR | Máscara | Hosts utilizáveis |
|---|---|---:|
| /24 | 255.255.255.0 | 254 |
| /25 | 255.255.255.128 | 126 |
| /26 | 255.255.255.192 | 62 |
| /27 | 255.255.255.224 | 30 |

## Exercício de sub-redes

Durante os estudos, utilizei a rede 192.168.125.0/24 para praticar sua divisão em quatro sub-redes /26.

| Rede | Primeiro host | Último host | Broadcast |
|---|---|---|---|
| .0 | .1 | .62 | .63 |
| .64 | .65 | .126 | .127 |
| .128 | .129 | .190 | .191 |
| .192 | .193 | .254 | .255 |

Todos os endereços da tabela começam com 192.168.125.

Também pratiquei a divisão de uma rede /24 em oito sub-redes /27.

## Dificuldades encontradas

Tive dificuldade inicial para calcular os intervalos de hosts e identificar o início e o final de cada sub-rede.

Realizei vários exercícios para fixar os cálculos.

## O que aprendi

Consegui compreender melhor a divisão de redes, calcular intervalos de endereços e identificar o broadcast.

Também revisei endereços públicos e privados e os conceitos de portas abertas e fechadas.

## Evidências

Registros dos exercícios de cálculo serão organizados posteriormente.
