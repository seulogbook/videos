# Vídeos de execução · Seu Logbook

Arquivos de vídeo dos exercícios usados pelo aplicativo Seu Logbook.
Este repositório só guarda os vídeos; o aplicativo fica em `seulogbook/seulogbook.github.io`.

## O que há aqui

- `<exercício>.mp4`: vídeo de execução (720×1280, 60 quadros por segundo, H.264, sem áudio), renderizado pelo lote do estúdio 3D (`app/painel/3d/fonte/blender/pod/pipeline.py`).
- `<exercício>.jpg`: capa (720×1280).
- `indice.json`: lista dos vídeos deste repositório, com tamanho e duração.
- `codigos.json`: lista fixa dos códigos usados nos links curtos. Só acrescente no fim; nunca reordene. É a mesma ordem da lista `VCOD` do app.
- `ver.html`: página que o aluno abre pelo link de vídeos. Exercício que ainda não tem vídeo aqui usa o vídeo anterior, em `anabtech.github.io/videos`.

Endereço público: `https://seulogbook.com.br/videos/<exercício>.mp4`.
