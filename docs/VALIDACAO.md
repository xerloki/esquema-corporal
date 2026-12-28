# Validação das regiões anatômicas

Avaliação da versão 1.4 contra as pranchas do POP *Perícia Criminal: Local de Crime*, vol. 6 (MJSP/SENASP, 2024).

## Resumo

| Medida | Resultado |
|---|---|
| Pontos de controle (34 pontos × 2 modelos) | **65 de 68** corretos |
| Concordância pixel a pixel com as pranchas de detalhe | **76% a 90%** (80% a 100% com tolerância de 2 mm) |
| Regiões que podem ser marcadas | **324 de 324** (a Escrotal só no modelo masculino) |

## Pontos de controle

Cada ponto é um lugar onde a região não admite dúvida. O teste toca o manequim ali, na vista em que a prancha o desenha, e lê a região atribuída.

| Ponto | Região esperada (POP) | Masculino | Feminino |
|---|---|---|---|
| Centro da testa | Frontal | ✓ | ✓ |
| Pálpebra / olho direito | Orbital | ✓ | ✓ |
| Dorso do nariz | Nasal | ✓ | ✓ |
| Lábio superior | Labial | ✓ | ✓ |
| Queixo | Mentoniana | ✓ | ✓ |
| Maçã do rosto, abaixo do olho | Malar | ✓ | ✓ |
| Pescoço, logo acima da fúrcula | Infra-hióidea | ✓ | ✓ |
| Têmpora direita | Temporal | ✗ Parietal | ✗ Parietal |
| Atrás da orelha direita | Mastoidiana | ✓ | ✓ |
| Nuca | Cervical | ✓ | ✓ |
| Pescoço, face posterolateral | Nuca ou Cervical | ✓ | ✗ Fossa supraclavicular maior |
| Lóbulo da orelha esquerda | Lóbulo | ✓ | ✓ |
| Borda superior da orelha esquerda | Hélix | ✓ | ✓ |
| Centro da palma direita | Palmar média | ✓ | ✓ |
| Eminência tenar direita | Tenar | ✓ | ✓ |
| Eminência hipotenar direita | Hipotenar | ✓ | ✓ |
| Dorso da mão direita | Dorso da mão | ✓ | ✓ |
| Polpa do dedo médio direito | Face palmar da falange distal | ✓ | ✓ |
| Maléolo lateral direito | Maleolar externa | ✓ | ✓ |
| Calcanhar, face lateral | Calcâneo ou Calcânea | ✓ | ✓ |
| Maléolo medial direito | Maleolar interna | ✓ | ✓ |
| Calcanhar, face medial | Calcâneo | ✓ | ✓ |
| Calcanhar, por trás | Calcânea | ✓ | ✓ |
| Planta do pé, centro | Mediopé (planta) | ✓ | ✓ |
| Linha média do esterno | Esternal | ✓ | ✓ |
| Mamilo direito | Mamilar | ✓ | ✓ |
| Patela direita | Rotuliana | ✓ | ✓ |
| Fossa poplítea direita | Poplítea | ✓ | ✓ |
| Nádega direita | Glútea | ✓ | ✓ |
| Escápula direita | Escapular | ✓ | ✓ |
| Prega do cotovelo direito | Prega do cotovelo | ✓ | ✓ |
| Ponta do cotovelo direito | Cotovelo | ✓ | ✓ |
| Occipício | Occipital | ✓ | ✓ |
| Ombro direito, por fora | Deltoidiana | ✓ | ✓ |

## Concordância por prancha

Fração da superfície do manequim que cai na mesma região que a prancha desenha no ponto correspondente.

| Prancha do POP | Masculino | Masc., ±2 mm | Feminino | Fem., ±2 mm |
|---|---|---|---|---|
| Face anterior da cabeça | 86% | 90% | 89% | 93% |
| Pavilhão auricular | 90% | 100% | 90% | 100% |
| Palma da mão direita | 85% | 88% | 87% | 90% |
| Pé direito, face lateral | 79% | 83% | 85% | 89% |
| Pé direito, face medial | 85% | 88% | 76% | 80% |

O índice compara o manequim com o desenho, que têm proporções diferentes; por isso não chega a 100% mesmo com a classificação certa. Os pontos de controle são a medida principal.

## Como foi medido

- **Pranchas.** As pranchas da face anterior da cabeça, pavilhão auricular, mão e pés foram segmentadas região por região a partir dos números impressos e das linhas tracejadas. Esses mapas são os que o app consulta.
- **Pontos de controle.** Definidos pela anatomia do manequim (olhos, boca, queixo, mamilo, maléolos, calcanhar, punho), e não pelos mapas.
- **Concordância por pixel.** O manequim foi desenhado na mesma vista da prancha e alinhado só por pontos anatômicos independentes, com uma única escala horizontal.
- **Cobertura.** Uma varredura de toda a malha confirmou que cada região da tabela pode ser marcada.

## Limites conhecidos

- **Lesão no limite entre duas regiões.** O app dá uma só; confira o nome.
- **Face lateral da cabeça.** A têmpora sai como Parietal e, no modelo feminino, a face posterolateral do pescoço pode sair como Fossa supraclavicular maior.
- **Orelha.** Para registrar hélix, lóbulo, concha etc., marque na vista *Orelha D* ou *Orelha E*; em qualquer outra vista, a lesão no pavilhão sai como Auricular.
- **Proporções médias.** Em cadáver de proporções muito diferentes (criança, obesidade acentuada), marque pela anatomia e confira a região.
- **Pés.** São as áreas de menor concordância por pixel: o desenho do pé no POP é pequeno e de baixa resolução.
