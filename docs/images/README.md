# Imagens da documentação

As imagens `schematic-*.png` são renderizações das 13 folhas do [ECTU.pdf](../../ECTU.pdf), exportado em 23/12/2026, sem redesenhar ou alterar os circuitos. Os arquivos `*-detail.png` são recortes renderizados diretamente da folha 11, para facilitar a leitura de J11, J12 e dos quatro conectores EGT. As páginas, coordenadas dos recortes e os hashes SHA-256 do PDF e da netlist estão em [sources.json](sources.json).

O diagrama `architecture` descreve a organização do hardware, e `connector-partition` mostra a divisão do chicote entre J11, J12 e as conexões EGT dedicadas. O diagrama `communication-flow` apresenta uma proposta de firmware que ainda depende de testes de integração. Cada diagrama possui uma versão SVG editável e uma PNG para visualização no GitHub.

A folha 3 mostra as entradas de pressão de freio em U7 e a folha 13 apresenta o BSPD. O PDF e a netlist foram exportados antes da atualização dos sinais de freio em U12. Consulte a [folha editável](../../ExternalInterface.SchDoc) para conferir essa ligação.

Ao trocar o PDF, confira a ordem das páginas, os recortes, o conteúdo dos diagramas e a data no [gerador](../generate_readme_images.py). Para gerar as imagens, execute os comandos abaixo na raiz do repositório.

```bash
python -m pip install pymupdf
python docs/generate_readme_images.py
```

O script lê o PDF, calcula os hashes do PDF e da netlist, e grava as imagens e o manifesto nesta pasta. Os arquivos de origem permanecem intactos.
