# Boas práticas de Kubernetes

**Como manter a consulta de um protocolo disponível se o serviço que extrai o texto da petição parar ou ficar sobrecarregado?** Essa pergunta orienta um estudo teórico sobre o uso de Kubernetes gerenciado em nuvem pública.

O trabalho reúne 18 recomendações para o desenho, a instalação e a manutenção do ambiente. Em cada fase, examina rede, armazenamento, disponibilidade, gestão de permissões, facilidade de implantação e manutenibilidade. A triagem de petições é um exemplo hipotético inspirado na experiência profissional do autor. Os testes descritos são propostas de validação futura.

## Materiais

| Material | Leitura | Versão editável |
| --- | --- | --- |
| Trabalho acadêmico | [PDF](proposta.pdf) · [Markdown com figuras e quadros](proposta.md) | [Word](proposta.docx) |
| Apresentação | [PDF dos 16 slides](apresentacao.pdf) | [PowerPoint com notas de fala](apresentacao.pptx) |

[**Abrir ou baixar o vídeo da apresentação**](https://raw.githubusercontent.com/christianocarrilho/atv-final-kubernetes/main/apresentacao.mp4) (MP4, 24 minutos, 71 MB)

[Roteiro da apresentação com os tempos do vídeo (24 minutos)](roteiro.md)

## Guia de leitura

As páginas abaixo seguem a numeração impressa no trabalho.

- **Páginas 6 a 9** — objetivo, fluxo da petição, responsabilidades na nuvem e comparação dos perfis de segurança.
- **Páginas 10 a 18** — decisões por fase, com justificativas e exemplos. A Figura 2, na página 15, mostra uma atualização gradual.
- **Página 19** — o Quadro 2 permite acompanhar cada tema do desenho à manutenção.
- **Páginas 20 a 25** — conclusão, limites do estudo, testes propostos e referências.

## Identificação

Trabalho individual de **Christiano Henrique Carrilho Lopes da Silva**, apresentado na Unidade II da disciplina de Conteinerização e Orquestração com Kubernetes, ministrada pelo professor Fernando Augusto Medeiros Silva, no curso de Engenharia de Inteligência Artificial e MLOP da PUC Minas.
