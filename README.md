# Podcast com IA Generativa

Projeto desenvolvido como entrega do desafio da DIO para criar um podcast com apoio de ferramentas de IA. Este repositório concentra os prompts usados no processo criativo, a organização dos arquivos do projeto e o local para publicar o audio final editado.

## Objetivo

Produzir um podcast curto em portugues sobre tecnologia usando uma esteira simples de producao:

1. definicao do tema e do titulo
2. geracao do roteiro com IA
3. geracao da arte de capa
4. sintese da narracao
5. edicao final do episodio

## Tema do episodio

**IA generativa no dia a dia de quem programa**

Proposta do episodio: mostrar, de forma objetiva, como usar IA para pesquisa, prototipacao, documentacao e automacao sem depender cegamente das respostas.

## Tecnologias utilizadas

- ChatGPT para ideacao, titulo e roteiro
- Midjourney para conceito visual da capa
- ElevenLabs para voz sintetica
- CapCut para edicao do episodio

## Estrutura do repositorio

```text
.
|-- assets/
|   `-- README.md
|-- output/
|   `-- README.md
|-- src/
|   `-- prompts/
|       |-- README.md
|       |-- chatgpt/
|       |   |-- roteiro.md
|       |   `-- titulo.md
|       |-- elevenlabs/
|       |   `-- narracao.md
|       |-- roteiros/
|       |   `-- episodio-01.md
|       `-- midjourney/
|           `-- capa.md
`-- .gitignore
```

## Como este projeto foi feito

- O titulo foi refinado com um prompt focado em impacto e clareza.
- O roteiro foi estruturado em blocos curtos para facilitar a locucao.
- A capa foi pensada para comunicar tecnologia e criatividade sem excesso visual.
- O audio foi planejado para ser gerado com uma voz natural e pausas curtas.
- A edicao final deve adicionar trilha leve, limpeza de ruido e ajuste de volume.

## Prompts usados

Os prompts estao na pasta [src/prompts](src/prompts).

- [Titulo](src/prompts/chatgpt/titulo.md)
- [Roteiro](src/prompts/chatgpt/roteiro.md)
- [Capa](src/prompts/midjourney/capa.md)
- [Narracao](src/prompts/elevenlabs/narracao.md)

## Roteiro final

Um roteiro pronto para narracao foi incluido em [src/roteiros/episodio-01.md](src/roteiros/episodio-01.md).

## Resultado esperado

Para concluir a entrega, adicione ao repositorio:

- a imagem final da capa em [assets](assets)
- o audio editado final em [output](output)
- opcionalmente, o roteiro final exportado em PDF ou TXT

## Checklist de entrega

- Repositorio publicado no GitHub
- Prompts utilizados documentados
- Audio final salvo no repositorio
- README explicando tema, processo e ferramentas
- Link do repositorio enviado na plataforma da DIO

## Referencias

- Repositorio base da live: <https://github.com/felipeAguiarCode/prompts-for-podcast-generate-by-ia>
- Desafio original da DIO sobre podcast com IA generativa

## Materiais de apoio da DIO

- [Por que criar um podcast?](https://hermes.dio.me/files/assets/7066fb87-e9f3-4f95-a0aa-77ca979ff7b5.pdf)
- [Definicao de um grupo](https://hermes.dio.me/files/assets/c4f55e2c-10ac-4224-ad84-779477646e1b.pdf)
- [O que e prompt engineering](https://hermes.dio.me/files/assets/5c902c80-9511-4fd1-98f5-06c05bfded20.pdf)
- [Como escrever prompts melhores](https://hermes.dio.me/files/assets/dc31bf1e-727c-4b7b-ac74-75de03f9c89f.pdf)
- [Conceitos avancados de prompt](https://hermes.dio.me/files/assets/ab8772a4-afc0-4234-9e69-530bdfbea40d.pdf)
- [Criando um titulo poderoso](https://hermes.dio.me/files/assets/b2e213b5-ba7d-4f50-bfeb-41245b81cd29.pdf)
- [Imagem de capa e dicas de Midjourney](https://hermes.dio.me/files/assets/ccfd6424-d209-4941-ab16-95ee9eaaf955.pdf)
- [Criando um roteiro com variaveis](https://hermes.dio.me/files/assets/15eea54d-735a-48dc-8ac2-2381a39011c1.pdf)
- [Gerando o audio com ElevenLabs](https://hermes.dio.me/files/assets/f040425c-5290-43aa-b7ca-cdddc055429e.pdf)
- [Editando seu podcast de maneira facil](https://hermes.dio.me/files/assets/9032edfb-2ee4-42bf-8574-97e81dd195e3.pdf)
- [Como entregar o projeto e onde publicar](https://hermes.dio.me/files/assets/6d5ecca1-dc75-4b8e-ad97-7f4bbe8d1e8c.pdf)

## Melhorias aplicadas neste repositorio

- Estrutura mais direta para avaliacao
- Prompts separados por ferramenta e objetivo
- README adaptado para servir como documentacao de portfolio
- Checklist final para evitar entrega incompleta

## Proximos passos

1. Gerar a capa final e salvar em `assets/cover.png`
2. Gerar a narracao com o texto do roteiro
3. Editar o episodio e salvar em `output/episodio-final.mp3`
4. Publicar o repositorio no GitHub e compartilhar o link