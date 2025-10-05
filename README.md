CafeVila — Cadastro

Projeto simples de página de cadastro (landing) para o CafeVila — formulário com busca de endereço por CEP via ViaCEP, estilo moderno inspirado em identidade de café.
Arquivos inclusos: index.html, style.css, script.js, e pasta img/ com logo.

🧭 Visão geral

Esta pequena aplicação front-end serve como formulário de cadastro (nome, e-mail, CEP, endereço, número, bairro, cidade, estado) que automaticamente preenche campos de endereço quando o usuário sai (focusout) do campo CEP, utilizando a API pública ViaCEP. Ideal para incorporar em um site de negócios locais, lojas de café ou landing page de cadastro. 

script

✨ Funcionalidades principais

Formulário responsivo com layout em grid e labels flutuantes. 

style

Preenchimento automático de endereço pelo CEP (ViaCEP).

Validação simples de CEP (apenas números, 8 dígitos).

Botão de salvar (placeholder para integração futura com backend).

📁 Estrutura do repositório
.
├─ index.html        # Página principal (formulário). :contentReference[oaicite:6]{index=6}
├─ style.css         # Estilos (tipografia, cores, layout). :contentReference[oaicite:7]{index=7}
├─ script.js         # Lógica de busca de CEP e preenchimento. :contentReference[oaicite:8]{index=8}
└─ img/
   └─ logo-cafe.png  # Logo usada no topo (exemplo).

🔧 Como executar localmente

Clone este repositório:

git clone https://github.com/willamischagas/cafevila-cadastro.git
cd cafevila-cadastro


Abra index.html no navegador (duplo clique ou Live Server no VS Code).
Não há backend — a busca de CEP funciona diretamente via fetch para https://viacep.com.br/ws/{CEP}/json/. 

script

Dica: se quiser desenvolver localmente com recarregamento automático, instale a extensão Live Server no VS Code e clique em Go Live.

🧩 Trechos importantes (explicação rápida)
index.html

Estrutura semântica do formulário e botão salvar. O id="cep" associa o campo ao script que faz a consulta quando perde o foco. 

index

script.js (resumo)

pesquisarCep() — retira traços, valida se tem 8 dígitos numéricos e faz fetch em ViaCEP; se existir erro, mostra mensagem no campo endereco.

limparFormulario() e preencherFormulario(endereco) — funções utilitárias para limpar e preencher campos. 

script

Trecho principal (já presente no repositório):

const cep = document.getElementById('cep').value.replace("-","");
const url = `https://viacep.com.br/ws/${cep}/json/`;
const dados = await fetch(url);
const endereco = await dados.json();
if (endereco.hasOwnProperty('erro')) {
  document.getElementById('endereco').value = 'CEP não encontrado!';
} else {
  preencherFormulario(endereco);
}


(mais lógica no script.js). 

script

style.css (resumo)

Font Poppins importada do Google.

Cores e identidade inspiradas em tons de café (#663202, #ce6e37, #ff9b3e).

Labels que “sobem” ao focar ou quando o campo tem valor. 

style

👀 Pré-visualização (screenshots simulados)

Esses exemplos são printscreens simulados para deixar o README mais profissional. Você pode gerar imagens reais abrindo a página no navegador e fazendo capturas de tela; salve-as em /assets/ ou /img/screens/ e substitua os arquivos abaixo.

Tela inicial — Cabeçalho com logo e título:


Formulário — campos dispostos em grid:


Busca de CEP — preenchimento automático:


Para criar esses prints simulados:

Abra index.html no navegador.

Use F12 → Responsive para testar mobile/desktop.

Capture tela e salve em assets/ com nomes como simulado-formulario.png.

Atualize os caminhos no README se necessário.

✅ Melhorias sugeridas / roadmap

Integrar com backend (Node.js / PHP) para salvar cadastros em banco de dados.

Validação de formulário mais robusta (e-mail válido, número, máscara de CEP).

Feedback visual para carregamento (spinner) quando fetch estiver em andamento.

Testes unitários para as funções utilitárias do script.js.

🛠️ Como contribuir

Fork o repositório.

Crie uma branch: git checkout -b feature/nome-da-feature

Faça commits claros e envie: git push origin feature/nome-da-feature

Abra um Pull Request descrevendo a alteração.

📜 Licença

Este projeto está sob a MIT License — sinta-se livre para usar, modificar e distribuir com atribuição.

Exemplo curto de texto para LICENSE (coloque em um arquivo LICENSE):

MIT License
Copyright (c) 2025 willamis chagas
Permission is hereby granted...

❓ Perguntas frequentes

P: O projeto depende de bibliotecas externas?
R: Não — só usa fetch (API nativa do navegador) e a fonte do Google.

P: Posso usar esse formulário em produção?
R: Sim, mas recomendo integrar validações e backend seguro antes de coletar dados reais.

Contato

Willamis chagas — mantenedor do projeto.
alveswillamis001@gmail.com.
