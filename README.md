# Visão 360º

O repositório tem o intuito de hospedar uma página onde possam
ser visualizadas fotos esféricas utilizando o giroscópio/sensor de rotação do celular.

*Link de acesso:* [https://jbsm.inf.ufsm.br/360/](https://jbsm.inf.ufsm.br/360/)

> Em celulares, a visão usa os sensores de movimento. Se a permissão for negada ou os sensores não estiverem disponíveis, arraste com o dedo para olhar em volta.

> Em desktops e notebooks, arraste com o mouse para olhar em volta.

> O site **não** funciona no navegador Brave em dispositivos móveis

## Como Usar

Para adicionar mais fotos é necessário editar o arquivo `panoramas.json` com o nome amigável (é mostrado na interface final) e a URI que aponta para a imagem final. Pode ser hospedada na própria página ou um site separado.

> **Aviso:** Hospedagem fora do Github Pages não foi testada.

A estrutura de cada item no `panoramas.json` é assim:
```json
{
    // nome User-Friendly do panorama que irá aparecer na interface do usuário
    "name": "Área 1", 
    // url que aponta para a imagem do panorama
    "path": "skyboxes/area-1.png", 
    // define se este panorama deve ser mostrado na interface
    "enabled": true,
    // opcional: pontos flutuantes que levam a outros panoramas
    "links": [
        { "target": "Área 2", "x": 0.5, "y": 0.6 }
    ]
}
```

### Hotspots (navegação entre panoramas)

Cada item de `links` cria uma bolinha flutuante no panorama atual. O primeiro
toque expande o nome do panorama de destino; o segundo toque navega para ele.
Toques fora da bolinha recolhem o rótulo.

* `target`: **obrigatório**. Nome do panorama de destino (ou o índice dele no
  array, ou o `path` da imagem).
* Posição: use **uma** das formas abaixo.
  * `x` e `y`: coordenadas cartesianas da imagem equirretangular. Use valores
    de `0` a `1` (`0,0` = canto superior esquerdo; `0.5,0.5` = centro) ou
    valores em pixels da imagem (qualquer valor maior que `1`).
  * `yaw` e `pitch`: coordenadas esféricas em graus. `yaw` é o giro horizontal
    (`0` = centro da imagem, positivo para a direita) e `pitch` é a altura
    (`0` = horizonte, positivo para cima, `-90`/`90` = baixo/cima).
  * `theta` e `phi` são aceitos como apelidos de `yaw` e `pitch`.

O raio e a orientação são calculados para bater com a imagem equirretangular,
então basta indicar onde o ponto aparece na foto. Os links do `panoramas.json`
atual são apenas exemplos: ajuste as coordenadas conforme cada imagem.

### Ferramenta de desenvolvimento (`dev.html`)

Abra `dev.html` para descobrir as coordenadas de um hotspot sem precisar fazer
contas:

1. Arraste um panorama equirretangular para a página, abra uma imagem, cole com
   `Ctrl+V` ou escolha um panorama do projeto.
2. Clique (ou arraste com o mouse) no ponto desejado da imagem.
3. O painel mostra os valores em pixels, `x`/`y` normalizados, `yaw`/`pitch` e
   dois snippets prontos para colar em `links`.
4. Use **Ajustar** / **Tamanho real** para dar zoom e **Limpar** para remover o
   ponto.

Tudo é processado localmente no navegador; nenhuma imagem é enviada a servidor.

Para criar as fotos panorâmicas, foi utilizado:
* Celular com câmera
* Tripé com ajuste fino de rotação
* Software `Kolor Autopano Giga`

