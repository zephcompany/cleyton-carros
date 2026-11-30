# AutoWeb

Landing page de vendas da AutoWeb: sistema para revendas de veículos.

Site estático (HTML + imagens).

- `index.html` — a página inteira (estilos, scripts, ícones e logo inclusos)
- `assets/` — logo e símbolo da AutoWeb em SVG; as fotos e os prints do sistema entram aqui
- Fotos: cada espaço da página é um `<figure class="foto">` com a linha da imagem comentada dentro.
  Coloque o arquivo em `assets/` e tire o comentário; a etiqueta do espaço some sozinha.
- Links: constantes no fim do `index.html`.
  `CHECKOUT` é o link de contratação (vazia, os botões rolam até o preço).
  `WHATSAPP` é o número com DDI + DDD, só dígitos (vazia, o botão flutuante fica escondido).

## Deploy

No ar em https://autowebplus.com.br (Hostinger).

`deploy.php` baixa a branch `main` deste repositório e atualiza os arquivos do site.
Ele fica na pasta do site (`public_html`) e é chamado por um webhook do GitHub (evento push, JSON)
em `https://autowebplus.com.br/deploy.php`: cada envio para a `main` vai para o ar sozinho.

Os arquivos `README.md` e `.gitignore` ficam só aqui no GitHub.
