# Romeu Beauty

Site institucional da Romeu Beauty em Perdizes, São Paulo, com páginas de serviços, profissionais, resultados e blog.

O diretório `site/` contém as páginas HTML, os estilos, o JavaScript e a mídia da versão publicada incluída no backup de 17/11/2026.

## Prévia local

Na raiz do repositório, execute `python -m http.server 8000 --bind 127.0.0.1 --directory site` e abra <http://127.0.0.1:8000/>.

## Publicação

A Vercel serve diretamente o diretório `site/`. O `vercel.json` mantém o redirecionamento do domínio antigo e configura as rotas com barra final. O endereço canônico é <https://romeubeauty.com.br/>.

## Galerias pelo Google Drive

O módulo de `site/assets/site.js` pode carregar o manifesto público de `https://app.romeubeauty.com.br/api/portfolio/` e montar uma galeria por profissional, com ampliação das fotos. A credencial e os IDs privados ficam no backend Django, não neste repositório.

A ativação depende da conta de serviço leitora, das pastas privadas no Gmail do salão e de uma sincronização real bem-sucedida em Configurações → Fotos do site. As pastas são Romeu Ferrazin, Gláucia, Giovana, Juliana e Marla, todas dentro de `Romeu Beauty - Fotos do site`.

A configuração do backend deve ser concluída antes de publicar este módulo. O HTML estático de `#portfolio-glaucia` e seus links estáticos foram retirados. Com a integração ativada, as galerias e os links são criados a partir do manifesto, inclusive para Giovana quando houver fotos. A rotina do backend preserva a última galeria se o Google falhar. Não usar a galeria estática como fallback após ativar para evitar reapresentar fotos já retiradas do Drive.
