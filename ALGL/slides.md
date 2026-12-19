<!-- .slide: data-background-gradient="linear-gradient(135deg,#14144a 0%,#3333b3 100%)" -->

# Slides com HedgeDoc
### Do Markdown à publicação na web em minutos

*Use as setas ou a barra de espaço para navegar.*

---

## Passo 1: Criar e Configurar a Nota

1. Acesse sua instância do HedgeDoc e clique em **+ Nova Nota**.
2. No topo do editor, insira os metadados YAML, delimitados por `---`.
3. Defina `type: slide` para ativar o modo de apresentação.
4. Para manter a aparência inspirada no Madrid, use o tema `white`.

```yaml
type: slide
slideOptions:
  theme: white
  transition: slide
  slideNumber: true
  controls: true
  progress: true
```

---

## Passo 2: Estruturar os Slides

O HedgeDoc usa hifens para dividir a apresentação:

* **Novo slide horizontal:** três hifens (`---`) em uma linha isolada.
* **Sub-slide vertical:** quatro hifens (`----`) em uma linha isolada.

----

### Exemplo de Sub-slide Vertical

Você chegou aqui usando a **seta para baixo** (ou a barra de espaço).

Use slides verticais para aprofundar um tópico sem interromper o fluxo principal.

---

## Passo 3: Recursos Visuais e Código

Como o motor de apresentação é o Reveal.js, você pode enriquecer o conteúdo:

* **Fórmulas matemáticas:** $\int_{a}^{b} x^2\,dx$
* **Diagramas:** Mermaid e Graphviz, conforme o suporte habilitado na instância.
* **Aparição gradual:** aplique a classe `fragment` ao elemento desejado.

*Este item aparece gradualmente.* <!-- .element: class="fragment" -->

----

<!-- .slide: data-background="#1A237E" data-transition="zoom" -->

### Personalizar um Slide Único

Coloque os comentários especiais diretamente no slide, não dentro de um bloco de código. Por exemplo, para definir o fundo e a transição deste slide:

> Este slide usa um fundo azul escuro. Ajuste a cor do texto se necessário para garantir contraste.

---

## Passo 4: Revisar e Ajustar Permissões

Antes de compartilhar, confira as permissões da nota no menu do HedgeDoc. Os nomes e as opções podem variar conforme a versão ou configuração da instância:

* **Freely:** pessoas com o link podem editar.
* **Editable:** edição permitida a usuários autenticados, conforme a configuração.
* **Locked:** leitura para o público; edição restrita ao proprietário ou a quem tiver permissão.
* **Private:** acesso restrito.

---

## Passo 5: Publicar e Compartilhar

1. **Apresentar:** abra a nota no modo de slides e compartilhe o endereço correspondente.
2. **Exportar para PDF:** no modo de apresentação, use `?print-pdf` no endereço e imprima pelo navegador, se esse recurso estiver disponível na instância.

---

## Atalhos Úteis na Apresentação

* **`F`**: tela cheia.
* **`Esc` ou `O`**: visão geral dos slides.
* **`B` ou `.`**: escurece a tela temporariamente.
* **`S`**: abre as notas do apresentador.

---

## Bônus: Blocos no Estilo Madrid

> **Teorema**
>
> Blocos azuis aceitam *Markdown* e fórmulas como $e^{i\pi}+1=0$.

> **[alerta] Atenção**
>
> Bloco de alerta, em vermelho.

> **[exemplo] Exemplo**
>
> Bloco de exemplo, em verde.

---

<!-- .slide: data-background-gradient="linear-gradient(135deg,#14144a 0%,#3333b3 100%)" -->

# Fim da Apresentação!
### Edite o arquivo slides.md e a apresentação se atualiza sozinha.
