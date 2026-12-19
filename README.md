# Slides reveal.js com tema Madrid

Apresentação em Markdown, publicada no GitHub Pages.

| Arquivo | Função |
|---|---|
| `index.html` | Carrega o reveal.js, o tema e o `slides.md` |
| `slides.md` | **Seus slides** (é o único que você edita no dia a dia) |
| `madrid.css` | Tema Madrid Plus |

## Publicar no GitHub (pelo navegador, sem instalar nada)

1. Entre em github.com e clique em **New repository**. Dê um nome (por exemplo `slides`), marque **Public** e crie.
2. Na página do repositório, clique em **Add file → Upload files**, arraste os três arquivos (`index.html`, `slides.md`, `madrid.css`) e clique em **Commit changes**.
3. Vá em **Settings → Pages**. Em *Build and deployment*, escolha **Deploy from a branch**, selecione a branch `main`, a pasta `/ (root)` e salve.
4. Aguarde 1 a 2 minutos. O endereço aparece na mesma tela:
   `https://SEU-USUARIO.github.io/slides/`

Os nomes dos arquivos devem ficar exatamente assim, em minúsculas.

## Editar os slides

Abra o `slides.md` no GitHub, clique no lápis, altere e use **Commit changes**. A página atualiza em cerca de um minuto (se não mudar, force com Ctrl+F5).

## Testar no seu computador

O navegador não deixa o `index.html` ler o `slides.md` abrindo o arquivo direto. Na pasta dos arquivos, rode:

```
python -m http.server 8000
```

e abra http://localhost:8000.

## Como escrever

| Quero | Escrevo |
|---|---|
| Novo slide | `---` sozinho numa linha |
| Slide vertical | `----` sozinho numa linha |
| Título do slide | `## Título` (vira a faixa azul) |
| Slide de título | `# Título` e, antes dele, `<!-- .slide: data-background-gradient="linear-gradient(135deg,#14144a 0%,#3333b3 100%)" -->` |
| Bloco azul | `> **Título**`, linha `>` vazia e o texto |
| Bloco de alerta (vermelho) | `> **[alerta] Título**` |
| Bloco de exemplo (verde) | `> **[exemplo] Título**` |
| Item que aparece por clique | `<!-- .element: class="fragment" -->` no fim da linha |
| Fórmula | `$x^2$` |

Atenção: não escreva `---` sozinho numa linha dentro de um bloco de código, porque ele seria lido como separador de slide.

## Personalizar

- **Rodapé** (nome, título curto, ano): objeto `FOOTER` no `index.html`.
- **Cores**: variáveis no início do `madrid.css` (`--navy`, `--s`, `--sky` e outras).

## Exportar para PDF

Abra `https://SEU-USUARIO.github.io/slides/?print-pdf` no Chrome, use Ctrl+P, escolha **Salvar como PDF**, margens **Nenhuma** e marque **Gráficos de plano de fundo**.
