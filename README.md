<div align="center">

<img src="icon-192.png" width="96" alt="Ícone do Samsa">

# Samsa

**Esquema corporal pericial em 3D e ficha de local de crime, para o celular.**

Marque as lesões no manequim e o app dá a região anatômica pelo POP, numera em ordem craniocaudal e monta a ficha, as imagens e o parágrafo do laudo. Funciona sem internet.

[![Versão](https://img.shields.io/badge/vers%C3%A3o-1.4-0B6E7F)](CHANGELOG.md)
[![Abrir o app](https://img.shields.io/badge/abrir-no%20navegador-0B6E7F)](https://xerloki.github.io/esquema-corporal/)
![Offline](https://img.shields.io/badge/funciona-offline-2E7D32)
![Sem servidor](https://img.shields.io/badge/dados-s%C3%B3%20no%20aparelho-555)
![Direitos reservados](https://img.shields.io/badge/direitos-reservados-B3261E)

**[Abrir o app](https://xerloki.github.io/esquema-corporal/)** · [Guia rápido](docs/GUIA.md) · [Validação das regiões](docs/VALIDACAO.md) · [Novidades](CHANGELOG.md)

<img src="docs/img/tela-lesoes.webp" width="860" alt="Manequim 3D com cinco lesões marcadas e a lista à direita, cada uma com a região anatômica">

</div>

---

## O que o Samsa faz

| | |
|---|---|
| **Lesões no manequim 3D** | Masculino ou feminino, com vistas de corpo inteiro, cabeça, orelhas, mãos e pés. Toque para marcar; a S Pen permite marcar lesões muito próximas. |
| **Região anatômica automática** | Cada lesão recebe o nome e o número da região conforme o POP *Perícia Criminal: Local de Crime*, vol. 6 (MJSP/SENASP, 2024). O modo **Regiões** mostra o mapa sobre o corpo. |
| **Numeração craniocaudal** | As lesões são renumeradas sozinhas, da mais alta para a mais baixa. |
| **Tipos de lesão** | PAF (entrada, saída, tangencial), perfurocortante, incisa, corto-contusa, contusa, escoriação, queimadura e outro achado, com entrada e saída de PAF vinculadas. |
| **Trajetórias e posição** | Trajetória de projéteis entre entrada e saída e posição do cadáver. |
| **Ficha de local** | Modo *No local* em tela única, com botões **Acionado / Cheguei / Terminei** que gravam hora e coordenadas (graus, minutos e segundos), ditado das informações preliminares e conferência antes de sair. Naturezas: homicídio, suicídio, afogamento, achado de cadáver e outra. |
| **Saídas** | PDF da ficha, imagens 4:3 em 300 dpi (vistas e imagem consolidada) e o parágrafo das lesões redigido, pronto para o laudo. |
| **Uso em campo** | Modo sol (alto contraste), botões grandes, gravação a cada alteração e aviso imediato se o aparelho parar de gravar. |

<table>
<tr>
<td width="50%"><img src="docs/img/tela-regioes.webp" alt="Modo Regiões: o mapa do POP colorido sobre o manequim, com os números das regiões"></td>
<td width="50%"><img src="docs/img/tela-orelha.webp" alt="Vista da orelha esquerda com as oito regiões do pavilhão auricular"></td>
</tr>
<tr>
<td><sub>Modo Regiões: o mapa do POP sobre o corpo.</sub></td>
<td><sub>Vista própria das orelhas, com as regiões do pavilhão.</sub></td>
</tr>
<tr>
<td><img src="docs/img/tela-ficha.webp" alt="Ficha de local de crime no modo No local"></td>
<td><img src="docs/img/tela-resumo.webp" alt="Resumo com o parágrafo das lesões redigido para o laudo"></td>
</tr>
<tr>
<td><sub>Ficha no modo <i>No local</i>.</sub></td>
<td><sub>Resumo com o parágrafo do laudo.</sub></td>
</tr>
</table>

<sub>Capturas feitas com dados fictícios.</sub>

## Como usar

Abra **https://xerloki.github.io/esquema-corporal/** no Chrome.

No celular, toque em **⋮ → Adicionar à tela inicial**: o Samsa passa a abrir como um app e funciona sem internet, inclusive com GPS e microfone.

Na primeira abertura o Samsa pede o nome e a matrícula do perito, que passam a entrar em cada ocorrência. O [guia rápido](docs/GUIA.md) mostra o fluxo completo, do acionamento ao PDF.

## Privacidade e dados

- **Nada sai do aparelho.** Não há servidor, conta, nuvem ou estatística de uso. As ocorrências ficam guardadas no navegador do próprio aparelho.
- A única conexão opcional é a busca do **endereço** a partir das coordenadas, feita só quando o perito toca no botão.
- Para trocar de aparelho: **Ocorrências → Backup de todas** e, no outro, **Importar arquivo**.
- Limpar os dados do navegador apaga as ocorrências. Faça backups.

## Validação das regiões anatômicas

As regiões foram conferidas contra as pranchas do POP em 34 pontos anatômicos inequívocos, nos modelos masculino e feminino, e por comparação pixel a pixel com as pranchas de detalhe. Resultados, defeitos encontrados e limites conhecidos: **[docs/VALIDACAO.md](docs/VALIDACAO.md)**.

> [!IMPORTANT]
> O Samsa é uma ferramenta de apoio ao registro. A descrição e a conclusão periciais são do perito: confira a região sugerida, principalmente em lesões próximas ao limite entre duas regiões.

## Autoria e direitos

**© 2026 Nazareno Santos. Todos os direitos reservados.**
Instagram [@nazareno.rar](https://instagram.com/nazareno.rar) · nazarenoferreira09@gmail.com

Este aplicativo é disponibilizado **apenas para uso**, pela página acima. O código **não** é aberto: não é permitido copiar, modificar, redistribuir ou publicar o código, no todo ou em parte, sem autorização expressa do autor. Para usar em outra instituição ou integrar a outro sistema, fale comigo. Ver [COPYRIGHT.md](COPYRIGHT.md).

O código publicado neste repositório está compactado. O modelo 3D usa a biblioteca [Three.js](https://threejs.org/) (© three.js authors, licença MIT), cuja autoria é mantida no arquivo.

## Referência

Brasil. Ministério da Justiça e Segurança Pública. Secretaria Nacional de Segurança Pública. *Procedimento Operacional Padrão: Perícia Criminal — Local de Crime*, vol. 6. Brasília: MJSP/SENASP, 2024.
