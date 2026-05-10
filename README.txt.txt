================================================================================
                             LIBRASLAB - ATIVIDADE ACADÊMICA
                             =================================

PROJETO: Site interativo para aprendizado visual da Língua Brasileira de Sinais
ALUN(A): Juliana R.A
CONTEXTO: Atividade universitária – Desenvolvimento Front-end e Acessibilidade

================================================================================
1. DESCRIÇÃO DO SITE
================================================================================

O LibrasLab é uma ferramenta educacional que reúne:

• Imagens representando os movimentos das mãos para o ALFABETO MANUAL (A–Z) 
  e para os NÚMEROS (0–10) em Libras.
• VÍDEOS RECOMENDADOS do YouTube (verbos, frases, saudações, números, família).
• ÁUDIO DESCRITIVO: botões "Ouvir letra" / "Ouvir número" com síntese de voz.
• QUIZ INTERATIVO: perguntas aleatórias sobre os movimentos das letras.
• MODO ESCURO / CLARO com persistência via localStorage.
• Layout responsivo (funciona em celulares, tablets e desktops).

O projeto NÃO utiliza backend nem banco de dados – todo o conteúdo estático 
é gerado via JavaScript no navegador.

================================================================================
2. ESTRUTURA DE ARQUIVOS (sugerida)
================================================================================

Para que o site funcione corretamente, os seguintes arquivos de imagem DEVEM 
estar presentes na pasta "imagens/" (relativa ao arquivo HTML):

pasta raiz/
│
├── index.html               (código completo do site – este arquivo)
├── imagens/                 (pasta obrigatória)
│   ├── letraA.png, letraB.png, ..., letraZ.png   (alfabeto)
│   ├── 0.png, 1.png, 2.png, ..., 9.png          (números)
│   ├── 50_FRASES_EM_LIBRAS.avif                  (thumb do vídeo)
│   └── (outras thumbs caso deseje substituir as URLs automáticas)
│
└── README.txt               (este arquivo)

OBSERVAÇÃO: As thumbs dos vídeos são, em sua maioria, carregadas via URL 
direta do YouTube (img.youtube.com). Apenas uma thumb local está referenciada 
(50_FRASES_EM_LIBRAS.avif). Caso não disponha das imagens, você pode:
  - Substituir os caminhos no array "videosRecomendados" (linha ~460)
  - Ou simplesmente deixar que o JavaScript use as thumbs automáticas.

================================================================================
3. COMO EXECUTAR
================================================================================

1. Salve o código HTML em um arquivo chamado "index.html".
2. Crie uma pasta "imagens" no mesmo diretório do index.html.
3. Adicione as imagens (alfabeto e números) na pasta "imagens/".
4. Abra o arquivo "index.html" em qualquer navegador moderno (Chrome, Edge, 
   Firefox, Safari). Não é necessário servidor web.

Alternativamente, você pode hospedar o site em qualquer serviço de hospedagem 
estática (GitHub Pages, Netlify, Vercel). Basta enviar a pasta com o HTML 
e a pasta "imagens".

================================================================================
4. TECNOLOGIAS UTILIZADAS
================================================================================

• HTML5 semântico e CSS3 (Flexbox, Grid, variáveis, responsividade).
• JavaScript puro (ES6+) – sem frameworks ou bibliotecas externas, exceto:
   - Google Fonts (Inter)
   - Font Awesome 6 (CDN)
• Web Speech API (síntese de voz para os botões de áudio).
• LocalStorage para salvar a preferência do modo escuro.
• Vídeos incorporados via links do YouTube (abrem em nova aba).

================================================================================
5. FUNCIONALIDADES DETALHADAS
================================================================================

5.1. ALFABETO MANUAL
--------------------
Cada letra possui:
- Imagem da configuração da mão (se disponível).
- Descrição textual do movimento.
- Botão para ouvir a descrição em voz alta (pt-BR).
- Dica visual "Conf. manual".

5.2. NÚMEROS EM LIBRAS (0–10)
-----------------------------
Mesmo esquema do alfabeto, com imagens e áudio descritivo.

5.3. VÍDEOS RECOMENDADOS
------------------------
Cards com thumbnail, título, canal, dica de estudo e botão "Assistir vídeo".
Os vídeos abrem em nova aba através do link original do YouTube.

5.4. QUIZ INTERATIVO
--------------------
Gera perguntas aleatórias sobre o movimento correto de letras do alfabeto.
Ao responder, mostra feedback imediato (certo/errado) e a resposta correta.
Exibe pontuação final e permite recomeçar.

5.5. MODO ESCURO
----------------
Botão no cabeçalho alterna entre temas claro e escuro. A preferência fica salva.

================================================================================
6. PERSONALIZAÇÃO / MANUTENÇÃO
================================================================================

• Para adicionar novos vídeos, edite o array "videosRecomendados" (a partir da 
  linha ~430). Siga o mesmo formato: titulo, canal, videoUrl, dica, thumb.

• Para alterar as imagens do alfabeto, edite o objeto "alphabetImages" e altere
  a propriedade "imgUrl" de cada letra.

• Para adicionar mais números (ex: 11-20), estenda o objeto "numberImages".

• O quiz pode ser modificado para incluir números ou sinais de verbos – altere
  a função "buildQuizBank" (linha ~525) e a lógica de opções.

================================================================================
7. CRÉDITOS E AGRADECIMENTOS
================================================================================

Desenvolvido por Juliana como parte de atividade universitária.

Inspiração: canais de ensino de Libras (Neto Libras, Academia Libras,
LIBRA COM CICI, Instituto Lepee, entre outros).

Ícones: Font Awesome 6 (free license).
Fontes: Google Fonts (Inter).

================================================================================
8. LICENÇA
================================================================================

Este projeto pode ser utilizado livremente para fins educacionais e não 
comerciais. Ao modificar ou redistribuir, mantenha os créditos originais.

================================================================================
                               FIM DO README
================================================================================