# Carimbos de data

Este repositório guarda só impressões digitais (SHA-256) de documentos privados, com a data em que
foram registrados. Serve para provar que um documento já existia, exatamente com aquele conteúdo,
antes de uma certa data. A impressão não revela nada do conteúdo.

Cada arquivo em `lotes/` é um lote: uma linha por impressão (data UTC e SHA-256). Ao lado de cada lote
fica o carimbo `.ots` do [OpenTimestamps](https://opentimestamps.org), que grava o lote no blockchain do
Bitcoin. Assim a data não depende deste repositório.

Como conferir um documento que o dono mostrar:

1. calcule o SHA-256 do documento: `shasum -a 256 documento`;
2. procure a impressão nos lotes;
3. confira o carimbo do lote: `ots verify lotes/NOME.txt.ots`.
