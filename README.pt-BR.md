# kingston-fury-rgb-off

Apaga os LEDs RGB de memórias Kingston FURY DDR5 no Linux com um script Bash pequeno, que fala só com os controladores de LED. Sem OpenRGB e sem descarregar o `spd5118`.

[English](README.md) · [Evidências](docs/evidence.md)

> **Use por sua conta e risco.** O protocolo vem de engenharia reversa da comunidade, não é documentado pela Kingston. Escrever no dispositivo errado via SMBus pode danificar o hardware, inclusive a memória.

## Testado em uma única máquina

ASRock B650M PG Riptide (BIOS 3.01), 2 × 8 GB `KF560C36-8`, kernel 7.2.15-4-omarchy, LEDs em `0x61` e `0x63`.

O desligamento manual funciona, e o serviço rodou com sucesso no único boot testado. **Suspender e retomar não foi testado.**

## Limitações

- O módulo não guarda o ajuste: os LEDs ficam acesos desde o power-on até o serviço rodar.
- Nome do adaptador, endereços e número de módulos estão **fixos para a máquina acima**. Não use em outra sem adaptar.
- Se falhar apenas o último comando (encerrar a transação), o script ainda retorna sucesso.

Instalação, uso, backup do SPD e remoção: veja os comandos no [README em inglês](README.md).

## Por que não outras opções

| Opção | Motivo |
|---|---|
| BIOS | Não encontramos controle do RGB da memória nesta placa (menus não revisados por completo) |
| Software oficial | Windows; reaplica o ajuste a cada boot |
| OpenRGB | Sonda vários tipos de hardware no barramento e tem relatos de problemas com DDR5 |
| Fita no difusor | Opção mais segura e definitiva, se você aceitar cobrir o pente |

## Licença

GPL-2.0-or-later. Sem afiliação com Kingston ou ASRock.
