# Landing — David Rodrigues

Landing page comercial de David Rodrigues de Sousa. O site apresenta serviços de automação, inteligência artificial e integração entre sistemas para empresas.

## Acesso

- Site: https://davidrodrigues.dev.br/
- GitHub: https://github.com/odavid062
- LinkedIn: https://www.linkedin.com/in/david-rodrigues-00b988214/

## Conteúdo

- Atendimento no WhatsApp com agentes de IA (destaque)
- Automação de rotinas, CRM com WhatsApp, integrações, e sistemas e painéis sob medida
- Como funciona, perguntas frequentes, apresentação e contato

Em 22/12/2026 saíram da página a Sapientia, o Malassombro e o app de fisioterapia, que estão pausados ou encerrados, e o Controle de Finanças, que não está sendo divulgado.

## Tecnologias do site

- HTML5, CSS3 responsivo e JavaScript puro, sem etapa de build
- Vercel para hospedagem e deploy contínuo

## Executar localmente

Como o projeto é estático, abra `index.html` no navegador. Para usar um servidor local:

```bash
npx serve .
```

## Publicação

O repositório está conectado à Vercel (projeto `portfolio-david`). Cada push para a branch `master` gera uma nova implantação de produção automaticamente, servida em `davidrodrigues.dev.br`. Pushes em outras branches geram implantações de preview.

## Estrutura

- `index.html` — conteúdo da página, metadados de SEO, dados estruturados (Person, WebSite e Service) e a arte do hero em SVG inline (fluxos de automação)
- `style.css` — estilos, incluindo a animação dos pulsos da arte
- `script.js` — menu mobile e animações de entrada
- `og-image.jpg` — imagem de compartilhamento (1200×630) com a mesma arte do hero
- `hero.webp` — foto usada no hero anterior; não é mais referenciada pela página
- `robots.txt` e `sitemap.xml` — rastreamento e indexação
- `vercel.json` — configuração de hospedagem
- `README.md` — documentação do projeto

Para atualizar o conteúdo, edite `index.html` (e `style.css` para o visual) e faça push para `master`.
