# Landing page: Alarcek Serviços Elétricos

Site estático (HTML, CSS e JS, sem dependências) do eletricista Alarcek, em Franca-SP.

## Estrutura
- `index.html`: página única com SEO local, Open Graph e dados estruturados (Electrician, WebSite, FAQPage)
- `assets/css/styles.css`, `assets/js/main.js`
- `assets/img/`: logo em SVG, fotos em WebP e imagem de compartilhamento (`og-alarcek.jpg`)
- `robots.txt`, `sitemap.xml`, `site.webmanifest`, `favicon.svg`

## Antes de publicar
1. Trocar o domínio `https://www.alarcek.com.br/` pelo domínio real em `index.html`, `robots.txt` e `sitemap.xml`.
2. Confirmar o endereço (bairro e CEP) e o horário de atendimento. Com isso, dá para adicionar `postalCode` e `openingHoursSpecification` ao JSON-LD.
3. Confirmar o e-mail (`ceciliosotnas@hotmail.com`, como está no WhatsApp Business).
4. Substituir as fotos (recortadas de capturas de tela) pelos arquivos originais em alta resolução.
5. Depois de publicar: cadastrar o site no Google Search Console, enviar o sitemap e colocar o link no Perfil da Empresa no Google e na bio do Instagram.

## Rodar localmente
```
python3 -m http.server 8000
```
