1. Quando clicar em um arquivo pdf ele abre no navegador, porém, baixa uma cópia em uma pasta no computador.

Isso acontece quando o site envia o PDF com o cabeçalho Content-Disposition: attachment. Nesse caso, o Firefox baixa o arquivo primeiro, salva na pasta e só depois o abre no visualizador. É o mesmo problema que mencionei antes, só que o PDF abre e a cópia continua na pasta.

Existe uma opção escondida que faz o Firefox abrir esses PDFs direto na aba, sem salvar:

1. Digite about:config na barra de endereço e aceite o aviso.
2. Pesquise por browser.download.open_pdf_attachments_inline.
3. Se ela existir, clique no botão de alternar para deixá-la como true. Se não aparecer, crie uma nova preferência do tipo Booleano com esse nome e valor true.
