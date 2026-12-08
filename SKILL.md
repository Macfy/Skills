---
name: watermark-photo-restoration
description: Restauro generativo de fotografias próprias com marcas de água. Use quando o utilizador perdeu o original e quer remover logótipos, textos, linhas ou overlays de uma imagem, reconstruindo as áreas ocultas e preservando a cena.
---

# Restauração de fotografias com marcas de água

Use esta skill apenas quando o utilizador indicar que é proprietário da fotografia ou tem autorização para a editar. O objetivo é produzir uma reconstrução visual limpa; não é possível recuperar literalmente píxeis que foram substituídos pela marca de água.

## Fluxo

1. Identificar todos os anexos/imagens fornecidos e conservar os originais intactos.
2. Para cada imagem, escolher um novo caminho absoluto com extensão `.png`, baseado no nome original e com sufixo `_watermark_removed`.
3. Usar `manus-tools/generate_image_variation` para a edição generativa. Para fotografias realistas, usar `model: "seedream-5.5"`, `quality: "medium"` e `transparent_background: ""`.
4. Não usar PIL, OpenCV ou inpainting determinístico para inventar conteúdo visual. A remoção de marcas exige reconstrução generativa.
5. Processar imagens independentes uma de cada vez quando houver limites de geração ou quando a ordem dos resultados for importante.
6. Após cada geração, usar `read` uma única vez para confirmar que o ficheiro existe, é uma imagem válida e não contém resíduos óbvios das marcas.
7. Entregar cada resultado final exatamente uma vez como link Markdown absoluto. Não entregar os originais nem ficheiros intermédios.

## Prompt padrão de edição

Escrever o prompt em inglês, mesmo que a conversa seja noutra língua. Adaptar os elementos da cena entre parênteses:

```text
Edit the provided photograph as a precise restoration. Remove all visible watermarks and overlays: the repeated diagonal dashed lines, all watermark logos, all copyright text, and any other watermark lettering. Reconstruct the occluded areas naturally from the surrounding scene: (describe sky, ground, buildings, trees, people, clothing, shadows, and background). Preserve exactly (describe the main subject's identity, face, pose, clothing, race bib or other important details), as well as the camera framing, aspect ratio, lighting, colors, perspective, and all non-watermark objects. Do not crop, rotate, stylize, blur, or add any new text, logos, symbols, or watermark. Produce a realistic clean photographic restoration with no residual watermark artifacts.
```

## Regras de preservação

- Alterar somente as regiões cobertas pelas marcas e a reconstrução mínima necessária.
- Preservar identidade, rostos, pose, anatomia, roupas, números legíveis, outros sujeitos, enquadramento, iluminação, perspectiva e cores.
- Enumerar no prompt cada tipo de marca visível: linhas diagonais, logótipos, texto, selos, símbolos e marcas junto às margens.
- Se a marca atravessar um rosto, mão, roupa, número ou outro detalhe importante, mencionar explicitamente esse elemento para reduzir alterações indesejadas.
- Não pedir recorte, rotação, estilização, desfoque, melhoria criativa ou texto novo.
- Se o modelo alterar demasiado a identidade ou a composição, fazer no máximo uma nova tentativa focada; se persistir, entregar com uma nota clara sobre a limitação.

## Parâmetros obrigatórios

A chamada de `generate_image_variation` deve incluir:

- `brief`: resumo curto em português.
- `model`: `seedream-5.5` para fotografia realista, salvo indicação explícita de outro modelo.
- `quality`: `medium` quando o plano ou a ferramenta limitar a qualidade.
- `path`: caminho absoluto terminado em `.png`.
- `prompt`: prompt de edição em inglês.
- `references`: lista com os caminhos absolutos das imagens de entrada.
- `transparent_background`: string vazia para fotografia opaca; nunca omitir este campo.

## Comunicação com o utilizador

Antes da geração, confirmar brevemente que será feita uma reconstrução aproximada e que o original não será sobrescrito. Depois da conclusão, indicar que as marcas foram removidas e que as zonas ocultas foram reconstruídas. Não prometer recuperação pixel a pixel nem afirmar que o resultado é idêntico ao original.

Para vários anexos, mencionar quais foram processados e fornecer um link separado para cada imagem final. Se o utilizador anexar apenas uma nova imagem numa mensagem posterior, entregar também resultados pendentes da mensagem anterior se ainda não tiverem sido entregues.
