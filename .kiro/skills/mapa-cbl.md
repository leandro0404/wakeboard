# Skill: Mapa SVG da pista CBL

Use este skill sempre que precisar gerar ou editar um mapa SVG da pista CBL.

---

## Geometria canônica da pista

A pista CBL é um circuito fechado, sentido **horário**, com 5 torres.

### Torres — posições de referência (viewBox 760×760)

| Torre | Posição na pista | cx  | cy  |
|-------|-----------------|-----|-----|
| T1    | base esquerdo   | 155 | 570 |
| T2    | meio esquerdo   | 155 | 310 |
| T3    | topo centro     | 380 | 170 |
| T4    | meio direito    | 555 | 310 |
| T5    | base direito    | 555 | 570 |

Sentido horário: **T1 → T2 → T3 → T4 → T5 → T1**

### Cabo (traçado)
```
T1→T2: M 155 570 L 155 310   (lateral esquerda, de baixo pra cima)
T2→T3: M 155 310 L 380 170   (diagonal esq→topo)
T3→T4: M 380 170 L 555 310   (diagonal topo→dir)
T4→T5: M 555 310 L 555 570   (lateral direita, de cima pra baixo)
T5→T1: M 555 570 L 155 570   (base, dir→esq)
```
Estilo: `stroke="#1a6fbb" stroke-width="3" stroke-dasharray="8 4"`

---

## Obstáculos — posição e lado do cabo

### Lateral esquerda (T2→T5, cabo em x=155, de cima pra baixo)
- **fora da pista** = esquerda do cabo (x < 155)
- **dentro da pista** = direita do cabo (x > 155)

| Obstáculo   | Lado   | y aprox | Cor      | Forma                  |
|-------------|--------|---------|----------|------------------------|
| Flat Bar 1  | fora   | 340–395 | #8e44ad  | rect vertical 10×55    |
| Flat Bar 2  | dentro | 375–430 | #8e44ad  | rect vertical 10×55    |
| Kicker 1    | fora   | 448–474 | #e67e22  | rect 34×26             |
| Dock Start  | fora   | 490–516 | #1a2e44  | rect 90×26 (label)     |
| Kicker 2    | dentro | 492–518 | #e67e22  | rect 34×26             |

### Lateral direita (T3→T4→T5, cabo em x=555, de cima pra baixo)
- **fora da pista** = direita do cabo (x > 555)
- **dentro da pista** = esquerda do cabo (x < 555)

| Obstáculo | Lado   | y aprox | Cor     | Forma               |
|-----------|--------|---------|---------|---------------------|
| Rooftop   | fora   | 335–420 | #2c3e50 | rect vertical 26×85 |
| Transfer  | dentro | 405–490 | #16a085 | rect vertical 10×85 |
| Fibonat   | fora   | 455–515 | #c0392b | rect vertical 26×60 |

### Base (T5→T1, y=570)
- **Incliner**: abaixo da base (y > 570), centro-esquerda entre T1 e T5
  - Triângulo apontando ↘: `polygon points="290,598 340,598 310,635"`
  - Cor: `#2ecc71`

---

## Paleta de cores dos obstáculos

| Obstáculo  | Cor fill  | Nível        |
|------------|-----------|--------------|
| Flat Bar   | #8e44ad   | Iniciante    |
| Kicker     | #e67e22   | Inic/Médio   |
| Transfer   | #16a085   | Médio        |
| Fibonat    | #c0392b   | Médio        |
| Rooftop    | #2c3e50   | Avançado     |
| Incliner   | #2ecc71   | Iniciante    |
| Dock Start | #1a2e44   | Entrada      |
| Torres     | #ff6b35   | —            |

---

## Tipos de mapa que podem ser gerados

### 1. Mapa geral (já existe em `v2/index.html`)
Visão completa da pista com todos os obstáculos, torres numeradas e legenda.
viewBox recomendado: `760 760`

### 2. Zoom em obstáculo
Foco em uma seção da pista. Recorte do viewBox na área do obstáculo com margem de ~80px.
Adicionar: seta de entrada, label de cavada, indicação de lado do cabo.
Exemplo de recorte para Flat Bar 1: `viewBox="30 280 220 220"`

### 3. Mapa de abordagem
Mostra o trecho de aproximação (~150px antes do obstáculo) + o obstáculo.
Incluir:
- Linha do cabo destacada
- Seta de cavada (heelside/toeside) com label
- Indicação "soltar uma mão" se aplicável
- Cor de destaque no obstáculo alvo (stroke mais grosso, sem opacity)

### 4. Mapa de sequência
Destaca a ordem dos obstáculos na lateral esquerda com numeração de passagem (1º, 2º, 3º...).

---

## Regras de construção

1. **Sempre** usar `fill="none"` nos paths do cabo.
2. Torres são `circle r="15"` com número centralizado em branco.
3. Obstáculos verticais (flat bar, transfer, fibonat) usam `rect` com largura estreita (8–12px) e altura maior.
4. Obstáculos horizontais (kicker, rooftop, dock start) usam `rect` mais largo.
5. Labels de obstáculo ficam **fora** do rect, no lado com mais espaço.
6. Legenda sempre na parte inferior do SVG, fundo branco `opacity="0.88"`.
7. Fundo do SVG: `fill="#d6eeff"` (água).
8. Texto de nível: cores correspondentes à paleta acima.
9. Para zoom, omitir a legenda completa — usar apenas tooltip inline no obstáculo.
10. Manter `xmlns="http://www.w3.org/2000/svg"` e `class="mapa-svg"` no elemento svg.

---

## Exemplo de uso

> "Cria um zoom do Flat Bar 1 mostrando a abordagem com cavada leve partindo de baixo do cabo"

→ Recortar viewBox na lateral esquerda, destacar o Flat Bar 1, desenhar seta de entrada vindo de baixo do cabo (x < 155), adicionar label "cavada leve" e "entra neutro".
